# EMCU 守护进程（emcu_run）框架与运行流程

> 适用代码：`lib/emcu_daemon/*`、`lib/emcu_icd/*`、`lib/emcu_notify/*`、`tools/emcu_run/`
> 进程：`emcu_run`（由 `usr-emcu.service` 拉起，Type=simple，restart always，前台运行）
> 本文按「总 → 分」组织：先讲主干与线程拓扑，再拆状态机与采集，最后讲落地链路和对外接口。

## 责任范围（阅读前先看这张表）

| 范围 | 涉及模块 | 本文覆盖程度 |
| --- | --- | --- |
| **本人负责**：飞行状态机轮转 | `emcu_state.c`、`emcu_disc.c` | 第 2 章（逐条讲清） |
| **本人负责**：日志/数据收集 | `emcu_collect.c`、`emcu_sched.c`、`emcu_landing.c` | 第 3 章、4.2（逐条讲清） |
| **本人负责**：归档、打包与上传 | `emcu_store.c`、`emcu_upload.c` | 第 4 章（逐条讲清） |
| 非本人负责：WEB 命令（IPC） | `emcu_ipc.c`、`emcu_ipc_upgrade.c` | 第 5 章仅接口速览 |
| 非本人负责：WEB 状态推送 | `emcu_status.c`、`emcu_status_json.c`、`emcu_push.c` | 5.2 仅接口速览 |
| 非本人负责：地面功能测试 | `emcu_test.c` | 5.3 仅接口速览 |

> ⚠️ **待改造（代码尚未修改）**：离散量由 3 路扩为 4 路（新硬件取消了原来 EN5G 与第 4 路的硬件与操作），详见 [2.9](#29-待改造离散量由-3-路扩为-4-路)。

## 快速索引

| 想了解的内容 | 直接看 |
| --- | --- |
| 进程怎么起来、起了哪些线程 | [1.1](#11-进程入口)、[1.3](#13-线程拓扑) |
| 所有线程共享哪些变量 | [1.4 共享上下文 `g_emcu`](#14-共享上下文-g_emcu) |
| 起飞/落地怎么判定、状态怎么轮转 | [第 2 章](#第-2-章-主干状态机飞行窗口的开启与关闭) |
| 离散量为什么要改成 4 路、改哪些文件 | [2.9](#29-待改造离散量由-3-路扩为-4-路) |
| 采集为什么要拆成 4 条线程、各自节拍 | [3.1](#31-四条采集线程的分工与节奏) |
| 落地日志、封存、打包、5G 上传 | [第 4 章](#第-4-章-落地链路日志封存打包与回传) |
| WEB 命令 / 状态推送（非本人负责） | [第 5 章](#第-5-章-控制面与其他线程非本人负责仅接口速览) |

## 与旧版文档的主要差异（本次更新）

| # | 旧版描述 | 现版本（以代码为准） |
| --- | --- | --- |
| 1 | 常驻线程 5 条，poll 线程做"报告 + 发现 + 状态轮询 + 对时" | 常驻线程 **9 条**：serve×dev_cnt、poll、ctrl、stts、upload、ipc、disc、push、test；**阻塞事务全部移出 poll** |
| 2 | poll 每秒发 0x1508 + 轮转一个 SPU 的 0x1502 | poll **只做报告 drain + 状态快照发布 + 墙钟跳变检测**；状态轮询在 `emcu-stts`（2 s/设备 + 20 s 轮间暂停） |
| 3 | 发现与对时都在 poll；每次起飞 `discover_idx=0` 重跑 | 发现/对时在 `emcu-ctrl`；**首报后延时 60 s 武装发现**，起飞不再重跑发现（重连才重跑） |
| 4 | 报告环深度 8 | 报告环深度 **16**，且每条报告带 **serve 线程的到达时间戳** |
| 5 | 每次起飞新航段一定有 CONFIG 记录 | 不保证：只有守护进程首启 / EMCU 重连才重新发现配置 |
| 6 | 日志单包最多 30 条 | `ECMU_LOG_MAX_PER_REQ = 32` |
| 7 | 上传用 OpenSSH sftp + SSH_ASKPASS | 改用 **curl 的 sftp 后端**（`-u`/`-k`/`--connect-timeout 20`/`--max-time 300`）；校验消息可用 `emcu_commu_port=0` 关闭 |
| 8 | 封存只附 `flight.info`（后续加 bsp.log） | 封存时附 `flight.info + bsp.log + factory.data` |
| 9 | 上传有 `EMCU_BENCH_TEST=1` 台架分支 | **已删除**，`emcu_upload.c` 只有正式路径 |
| 10 | 无状态推送、无 getStatusList、无功能测试任务 | 新增 `emcu_status*` / `emcu-push` / `getStatusList` / `emcu-test`（非本人负责） |
| 11 | `emcu_max_spu_addr` 默认 60 | 默认 **20**（`EMCU_DEFAULT_MAX_SPU`），代码内再钳到 `EMCU_MAX_SPU (60)` |

**线程总览（先记住这张表）**

| 线程名（`pthread_setname_np`） | 入口函数 | 数量 | 阻塞/节拍 | 一句话职责 |
| --- | --- | --- | --- | --- |
| `main`（主线程） | `emcu_state_monitor()` | 1 | `sleep(1)` | 飞行状态机 + 打包调度器，**进程活着的唯一理由** |
| `emcu-serve` | `emcu_client_serve()` | 每 EMCU 一个 | `poll(fds,2,100ms)` | UDP 收发、事务应答分发、报告入环（带到达时间戳） |
| `emcu-poll` | `emcu_collect_poll_task()` | 1 | `sleep(1)`，**严格 1 s** | 只做报告 drain + 状态快照发布 + 墙钟跳变检测 |
| `emcu-ctrl` | `emcu_collect_control_task()` | 1 | `sleep(1)`（可被 3 s 事务拉长） | 对时 0x1506 + 配置发现 0x1504 |
| `emcu-stts` | `emcu_collect_status_task()` | 1 | 2 s/时隙 + 20 s 轮间暂停 | 状态轮询 0x1508/0x1502（WEB 需求） |
| `emcu-upload` | `emcu_upload_task()` | 1 | `sleep(1)` | 落地包 5G/SFTP 回传，完成后把状态推回 `GROUND` |
| `emcu-ipc` | `emcu_ipc_task()` | 1 | `accept()` | WEB sysapi（unix socket）命令服务 |
| `emcu-disc` | `emcu_disc_task()` | 1 | `recvfrom()` | 接收 data_daemon 推送的 WOW/GATE/EN5G（待扩为 4 路） |
| `emcu-push` | `emcu_push_task()` | 1 | `accept()` | WEB 状态实时推送（快照 JSON 行） |
| `emcu-test` | `emcu_test_task()` | 1 | `sleep(1)` | 地面功能测试（报告 + 上传） |
| （临时） | `landing_sequence_thread()` | 每次落地 1 个 | 拉完即退出 | 落地日志增量拉取 |
| （临时） | `conn_thread` / `push_client_thread` | 每连接 1 个 | 连接结束退出 | IPC / 推送的连接处理 |

> 注意：常驻线程是 **9 条**（serve×dev_cnt + poll + ctrl + stts + upload + ipc + disc + push + test）；`landing` 与其他"每连接"线程都是短生命周期线程。

---

# 第 1 章 总体架构：主干与 9 条常驻线程

**本章回答**：进程如何启动、各模块怎么分工、主干与线程之间靠什么通信、共享变量有哪些。

## 1.1 进程入口

`tools/emcu_run/emcu_run.c`：

```c
int main(int argc, char *argv[])
{
    (void)syslog_init();
    if (emcu_daemon_main(argc, argv) != OK) {
        printf("emcu_run start failed\n");
        return -1;
    }
    return 0;
}
```

`emcu_daemon_main()` 返回即进程退出，因此**主干必须阻塞**——实际就是 `emcu_state_monitor()` 的 `while(1)`。

## 1.2 主干启动时序（`emcu_daemon.c: emcu_daemon_main`）

```c
pthread_mutex_init(&g_emcu.disc_mutex, NULL);
load_daemon_config();          // 1) 读 local.conf 的 emcu_* 键
emcu_store_init();             // 2) 建 /mnt/data2、/mnt/data3 记录目录骨架
emcu_status_init();            // 3) 清空 WEB 状态聚合表（非本人负责）
g_emcu.collecting = 1;         // 4) 打开记录写开关
create_udp_clients();          // 5) 每个 EMCU IP 建一个 client + 一对本地 UDP 端口
spawn_detached_thread(...);    // 6) 派生 9 条常驻线程（见下）
return emcu_state_monitor();   // 7) 主线程进入状态机（永不返回）
```

逐步说明：

1. **配置装载** `load_daemon_config()`
   - 先 `memset(&g_emcu.cfg, 0, ...)`，再逐项 `getDeviceConfig(key, ...)`，失败则用默认值并打 `WARN`。
   - `emcu_ip` 支持逗号分隔多机（当前机型 `EMCU_MAX_EMCU = 1`）。
2. **存储初始化** `emcu_store_init()`
   - 用 `access("/mnt/data2", W_OK)` 判定主盘/镜像盘就绪，置 `s_primary_disk_ready` / `s_mirror_disk_ready`（未挂载不致命，只是丢记录）。
   - `create_live_tree()`：在 data2/data3 上建立 `dev<N>/{report,spu,usbou,config,logstatus}` 及 7 个记录文件（`append_one_record` 只追加到已存在文件，缺文件会静默丢记录）。
   - 另建 `emcu_flight/`、`emcu_archive/untreated`、`emcu_archive/done`。
3. **状态表初始化** `emcu_status_init()`：清空 WEB 状态聚合表（`emcu_status.c`，非本人负责）。
4. **打开采集开关** `g_emcu.collecting = 1`：`emcu_store_record()` 的唯一总闸，封存期间临时置 0。
5. **建立 UDP 客户端** `create_udp_clients()`
   ```c
   device->client = emcu_client_create(ip,
                        cfg.emcu_port,                  // 目的端口，EMCU 固定 9110
                        cfg.resp_port + device_index,   // 本地应答端口 9111+i
                        cfg.report_port + device_index);// 本地报告端口 9120+i
   ```
   每个 client 内部持有 `sock_resp`（发请求/收应答）与 `sock_report`（收 0x3900 报告）两个 socket，天然隔离两类流量。
6. **派生线程**（按代码顺序）：

   | 顺序 | 线程名 | 入口 | 数量 |
   | --- | --- | --- | --- |
   | 1 | `emcu-serve` | `emcu_client_serve` | `dev_cnt` |
   | 2 | `emcu-poll` | `emcu_collect_poll_task` | 1 |
   | 3 | `emcu-ctrl` | `emcu_collect_control_task` | 1 |
   | 4 | `emcu-stts` | `emcu_collect_status_task` | 1 |
   | 5 | `emcu-upload` | `emcu_upload_task` | 1 |
   | 6 | `emcu-ipc` | `emcu_ipc_task` | 1 |
   | 7 | `emcu-disc` | `emcu_disc_task` | 1 |
   | 8 | `emcu-push` | `emcu_push_task` | 1 |
   | 9 | `emcu-test` | `emcu_test_task` | 1 |

   `spawn_detached_thread()`：`pthread_create` + `pthread_setname_np` + `pthread_detach`，失败仅打日志不退出。
7. **主线程进状态机**。

## 1.3 线程拓扑

```mermaid
graph TD
    A[usr-emcu.service] --> B[emcu_run / main]
    B --> C[emcu_daemon_main]
    C --> D["配置 + 存储/状态表初始化 + 建 client"]
    D --> E{{"9 条常驻线程"}}
    E --> F["emcu-serve × dev_cnt<br/>UDP 收发/事务分发/报告入环"]
    E --> G["emcu-poll<br/>1 s 报告 drain + 快照发布"]
    E --> H["emcu-ctrl<br/>对时 + 配置发现"]
    E --> I["emcu-stts<br/>2 s/设备状态轮询"]
    E --> J["emcu-upload<br/>5G 回传"]
    E --> K["emcu-ipc<br/>WEB 命令"]
    E --> L["emcu-disc<br/>离散量接收"]
    E --> M["emcu-push<br/>WEB 状态推送"]
    E --> N["emcu-test<br/>地面功能测试"]
    C --> O["主线程 emcu_state_monitor<br/>飞行状态机 + 打包调度"]
    O -.落地事件.-> P["landing 线程<br/>日志增量拉取"]
    Q[data_daemon<br/>emcu_disc_notify 1Hz] --> L
    R[EMCU 设备] <--> F
    F -->|报告环 0x3900| G
    G -->|REPORT 记录| S[(data2/data3 记录)]
    H -->|CONFIG 记录| S
    I -->|SPU/EMCUSTATUS 记录| S
    P -->|LOGSTATUS/LOGDATA 记录| S
    O -->|封存/打包| S
    S --> J
    T[WEB tools/sys-api] <--> K
    T <--> M
    K -->|事务| F
```

## 1.4 共享上下文 `g_emcu`

定义在 `include/internal/emcu_daemon.h`，**全进程唯一实例**（定义在 `emcu_state.c`）。

```c
typedef struct {
    emcu_config_t cfg;                 // 启动时一次性装载，运行期只读
    uint8_t  dev_cnt;
    emcu_dev_t dev[EMCU_MAX_EMCU];     // 每 EMCU 的运行上下文

    volatile int32_t state;            // emcu_flight_state_t
    time_t takeoff_ts;                 // 起飞墙钟（写 flight.info）
    time_t landing_ts;                 // 落地墙钟（拼 segment 名）
    time_t landing_mono_ts;            // 落地单调钟（post 窗口计时）
    volatile int32_t land_seq_done;    // 落地序列完成
    volatile int32_t land_gen;         // 落地代际（防串扰）
    volatile int32_t packaged;         // 本次航班 .enc 已就绪

    volatile int32_t collecting;       // 0 = 封存期间冻结写记录

    pthread_mutex_t disc_mutex;
    uint32_t disc_vals[EMCU_DISC_NUM]; // WOW/GATE/EN5G（0/1，当前 3 路，待扩 4 路）
    volatile int32_t disc_recv;        // 是否收到过推送
} emcu_ctx_t;
```

`emcu_dev_t`（每个 EMCU 一份）：

| 字段 | 写者 | 读者 | 说明 |
| --- | --- | --- | --- |
| `client` | 主干 | 全部线程 | UDP 客户端句柄 |
| `ip` | 主干 | 日志 | 设备 IP |
| `report_seen` | poll | ctrl / stts / landing | 收到首报（或重连），采集的**总使能位** |
| `sync_done` | poll / 主干置 0，ctrl 置 1 | ctrl | 0x1506 对时是否完成 |
| `discover_idx` | poll 置 0 / ctrl 推进 | ctrl | 发现游标：0=EMCU，1..max=SPU，>max=完成 |
| `discover_due_s` | poll 武装 / ctrl 清 0 | ctrl | 发现开始时刻（首报 + 60 s），0=未武装 |
| `spu_addrs[] / spu_cnt` | ctrl | landing / test | 已发现的 SPU 编号（1..60） |
| `usbou_addrs[] / usbou_cnt` | ctrl | —（暂未使用） | 已发现的 USBOU 地址（`x<<8|y`） |
| `log_quality` | landing | 封存时写 flight.info | 0=跳过 1=完整 2=有失败 |

**同步原语清单**

| 原语 | 保护对象 | 备注 |
| --- | --- | --- |
| `g_emcu.disc_mutex` | `disc_vals` / `disc_recv` | 生产者 disc 线程，消费者状态机 |
| `s_store_mutex`（store.c） | 记录追加 vs 过滤重写/封存移动 | 防止 seal 期间漏写 |
| `s_log_index_mutex`（landing.c） | `emcu_log_idx.cfg` | ctrl 刷新与 landing 读写并发 |
| `s_mutex / s_cond`（status.c，非本人负责） | 状态聚合表 / 快照代际 | 生产者 poll·ctrl·stts，消费者 push 线程 |
| `cli->mutex + cli->cond`（client.c） | 事务槽表、报告环 | 条件变量绑定 `CLOCK_MONOTONIC` |
| `volatile` 标志位 | `state`/`packaged`/`land_seq_done`/... | **只保证可见性，不是原子操作**；靠"单写者 + 幂等判断"收敛 |

## 1.5 配置项（`local.conf`）

| 配置键 | 结构字段 | 默认值 | 用途 |
| --- | --- | --- | --- |
| `emcu_ip` | `cfg.emcu_ip` | `172.16.0.5` | 逗号分隔的 EMCU 列表 |
| `emcu_port` | `cfg.emcu_port` | 9110 | EMCU 侧目的端口 |
| `emcu_resp_port` | `cfg.resp_port` | 9111 | 本地应答端口基值（+i） |
| `emcu_report_port` | `cfg.report_port` | 9120 | 本地报告端口基值（+i） |
| `emcu_max_spu_addr` | `cfg.max_spu_addr` | **20** | 发现/状态遍历上界（代码内再钳到 `EMCU_MAX_SPU = 60`） |
| `emcu_pre_takeoff_s` | `cfg.pre_takeoff_s` | 300 | 地面滚动裁剪保留窗 / 空中重启回填 |
| `emcu_post_landing_s` | `cfg.post_landing_s` | 60 | 落地后封存等待窗 |
| `emcu_disk_used_max` | `cfg.disk_used_max` | 80 | 使用率水位，超过则拒绝封存 |
| `emcu_remote_ip` | `cfg.remote_ip` | 空 | 为空则上传功能关闭 |
| `emcu_remote_port` | `cfg.remote_port` | 22 | 地面 SFTP 端口 |
| `emcu_remote_user/password` | `cfg.remote_user/passwd` | `admin/admin` | 地面登录凭据（口令不得含单引号） |
| `emcu_remote_dir` | `cfg.remote_dir` | 空 | SFTP 登录目录下的子目录；空=登录目录根 |
| `emcu_commu_port` | `cfg.commu_port` | 53001 | 校验消息通道；**0 = 地面无校验服务，传输成功即完成** |
| `flight_tail` | `cfg.tail` | `EMCU` | 航段名 / 校验消息尾号 |
| `emcu_flight_data_count_max` | — | — | `board_para` 已解析，守护进程未使用 |

## 1.6 端到端数据流（一张图看懂）

```mermaid
flowchart LR
    EMCU -->|"0x3900 报告 @report_port"| SERVE[serve 线程<br/>校验 + 到达时间戳入环]
    SERVE -->|"ring(16)"| POLL[poll 线程<br/>每秒 drain + 快照发布]
    CTRL[ctrl 线程] -->|"0x1506 / 0x1504"| EMCU
    STTS[stts 线程] -->|"0x1508 / 0x1502"| EMCU
    LAND[landing 线程<br/>0x1507/0x1505] --> STORE[记录层<br/>data2 + data3 双写]
    POLL --> STORE
    CTRL --> STORE
    STTS --> STORE
    STORE -->|"封存 rename"| SEG[emcu_flight/seg<br/>+ flight.info/bsp.log/factory.data]
    SEG -->|"tar + openssl"| PKG["untreated/xxx.enc"]
    PKG -->|"curl sftp"| GND[地面服务器]
    PKG -->|"成功"| DONE[untreated → done]
```

---

# 第 2 章 主干状态机：飞行窗口的开启与关闭

**本章回答**：状态有哪几个、由什么驱动、每秒钟做了什么、涉及哪些变量、谁把状态推到下一格。

## 2.1 状态定义

`emcu_daemon.h`：

```c
typedef enum {
    EMCU_ST_GROUND = 0,   // 地面，滚动裁剪地面数据
    EMCU_ST_INFLIGHT,     // 空中，全量记录
    EMCU_ST_LANDED,       // 已落地，等日志拉取完成 + post 窗口
    EMCU_ST_PACKAGED      // 已打包，等 5G 上传
} emcu_flight_state_t;
```

## 2.2 输入：离散量推送与 11 拍去抖

GPIO 的 WOW/GATE/EN5G 三根线由 **start 进程（data_daemon）独占**，本进程拿不到（gpiolib 排他），所以走推送：

- 发送端：`emcu_notify.c: emcu_disc_notify()`，每秒一次，`"DISC %u %u %u\n"`；
- data_daemon 侧的通道号：0 = WOW（RF_CTL_2）、2 = GATE（RF_CTL_4）、3 = EN5G（旧机为 RF_CTL_1&3）；
- 接收端：`emcu_disc_task()` → `disc_vals_store()`，加锁写 `g_emcu.disc_vals[]` 并置 `disc_recv = 1`。

去抖（`emcu_state.c`）：

```c
static void debounce_discrete_input(uint32_t input_index,
                                    uint32_t *valid_samples,
                                    uint32_t *invalid_samples,
                                    uint32_t *debounced_status)
```

- 每拍读一次值；连续同值计数，**计数 > 10 才改状态**（即约 11 拍 ≈ 11 s）。
- 三路都仍是 `UNKNOWN` 时（首启/推送中断），状态机 `continue` 空转，**不迁移状态**。
- 判定落地：`is_aircraft_on_ground()` 要求三路同时 `DISCRETE_VALID`；任一失效即视为空中。

> 关键差异：地面判定要求"三路全有效且去抖后"，空中判定是"任一路失效"，因此空中判定更灵敏（起飞瞬间即可开窗），落地判定必须等三路稳定 11 s。

> ⚠️ 新硬件把原来的"硬件与"拆开，离散量需要扩为 **4 路**（代码尚未修改），见 [2.9](#29-待改造离散量由-3-路扩为-4-路)。

## 2.3 状态迁移表

| # | 迁移 | 触发条件 | 主线程动作 | 执行者 |
| --- | --- | --- | --- | --- |
| 1 | `GROUND → INFLIGHT` | 去抖后非全有效 | `takeoff_ts = now`（空中重启则 `boot_time - pre_takeoff_s`）；清 `land_seq_done/packaged/s_landing_sealed`；**每设备 `sync_done=0`**（重新对时）。**注意：不再重置 `discover_idx`**——发现由首报/重连重新武装（见 3.3.1） | 主线程 |
| 2 | `INFLIGHT → LANDED` | 三路全有效 | `landing_ts = time(NULL)`；`landing_mono_ts = CLOCK_MONOTONIC`；`land_gen++`；`land_seq_done = 0`；`emcu_landing_start()` 派生 landing 线程 | 主线程 |
| 3 | `LANDED → PACKAGED` | `land_seq_done && s_landing_sealed && !packaged`，且 `emcu_store_pkg_pending()` 返回 OK | `packaged = 1; state = PACKAGED` | 主线程（`run_package_scheduler`） |
| 4 | `LANDED → INFLIGHT` | 再次起飞（未打包完） | 若 `land_seq_done && !s_landing_sealed` 先 `seal_finished_flight()`；再走迁移 1（`booted_in_air=0` 分支） | 主线程 |
| 5 | `PACKAGED → INFLIGHT` | 下一架次起飞 | 直接 `enter_inflight_state(0, ...)` | 主线程 |
| 6 | `PACKAGED → GROUND` | 两个 `untreated` 目录都不含 `.enc` | `state = GROUND; packaged = 0` | **upload 线程** |
| 7 | `LANDED → GROUND`? | 不存在 | 打包必须经过 `PACKAGED`，即使打包失败也只是重试 | — |

```mermaid
stateDiagram-v2
    [*] --> GROUND
    GROUND --> INFLIGHT : 任一路离散失效(去抖后)<br/>takeoff_ts=now(空中重启则回填)
    INFLIGHT --> LANDED : WOW&GATE&EN5G（待扩 4 路）全有效<br/>landing_ts, land_gen++, 启动 landing 线程
    LANDED --> PACKAGED : land_seq_done && 已封存<br/>&& post 窗口结束 && 打包成功
    PACKAGED --> GROUND : 上传完成，untreated 清空
    LANDED --> INFLIGHT : 未打包又起飞：先封存
    PACKAGED --> INFLIGHT : 下一架次
```

> 与旧版差异：起飞**不再**把 `discover_idx` 清 0 重跑发现，因此后续航段不一定有新的 CONFIG 记录；只有守护进程首启或 EMCU 重连（报告中断 > 3 s）才会重新发现配置。

## 2.4 主循环每拍执行顺序

`emcu_state_monitor()` 的 `while (1)`：

```c
1  debounce_discrete_input(WOW);
2  debounce_discrete_input(GATE);
3  debounce_discrete_input(EN5G);
4  if (三路有一路 UNKNOWN) { sleep(1); continue; }
5  if (on_ground) {
5a     booted_in_air = 0;                       // 已在地面观察到
5b     if (state == INFLIGHT)  -> 切 LANDED + 起 landing 线程
5c     if (state == GROUND)    -> 每 60 拍做一次 emcu_store_ground_trim()
   } else {
5d     if (state == GROUND)    -> enter_inflight_state(booted_in_air, boot)
5e     else if (LANDED)        -> 必要时先 seal，再 enter_inflight_state(0, boot)
5f     else if (PACKAGED)      -> enter_inflight_state(0, boot)
5g     booted_in_air = 0;                       // 只在首拍生效
   }
6  run_package_scheduler();                     // 封存 + 打包 + 转 PACKAGED
7  sleep(1);
```

## 2.5 涉及变量一览

**函数内局部（每次调用重建，跨拍靠 static 或全局保存）**

| 变量 | 作用 |
| --- | --- |
| `wow/gate/en5g_valid_count`、`*_invalid_count` | 去抖计数器（局部，常驻栈） |
| `wow/gate/en5g_status` | 去抖后状态（`UNKNOWN/VALID/INVALID`） |
| `ground_trim_ticks` | 地面裁剪节拍，满 60 触发一次 |
| `booted_in_air` | 启动后是否从未观测到地面（初值 1） |
| `boot_time_s` | 进程启动墙钟，用于空中重启回填起飞时间 |

**state.c 文件级 static**

| 变量 | 作用 |
| --- | --- |
| `s_package_failure_count` | 连续打包失败次数，决定退避 |
| `s_package_retry_monotonic_s` | 下次允许尝试的单调时刻 |
| `s_landing_sealed` | 本次落地是否已封存（每次起飞清 0） |
| `s_landing_segment_name` | 本次封存得到的航段名（仅日志用） |

**跨线程全局**：`state`、`packaged`、`land_seq_done`、`land_gen`、`takeoff_ts/landing_ts/landing_mono_ts`、`collecting`。

## 2.6 打包调度器 `run_package_scheduler()`

每拍最多做三件事，**全部以 `CLOCK_MONOTONIC` 计时**（避免 data_daemon 网络对时把墙钟阶跃带进窗口计算）：

1. **退避检查**：`now_mono < s_package_retry_monotonic_s` 直接返回。退避值 `15s << fail_count`（fail_count 封顶 5），上限 300 s。
2. **封存（一次）**：条件 `state == LANDED && land_seq_done && !packaged && !s_landing_sealed`：
   - 还要满足 `now_mono - landing_mono_ts >= post_landing_s`；
   - 调 `seal_finished_flight()`：`collecting = 0` → `emcu_store_seal()` → `collecting = 1`（只有 rename 的几毫秒冻结写入，tar/openssl 在封存后的航段上做，不阻塞采集）；
   - 失败则 `fail_count++` 并推后重试，**原始记录不受影响**。
3. **打包+状态推进**：`emcu_store_pkg_pending()` 打包所有待处理航段；失败则退避返回；成功后清零计数，并在 `LANDED && land_seq_done && s_landing_sealed && !packaged` 时置 `packaged=1; state=PACKAGED`。

## 2.7 边界场景（代码里专门处理过的）

| 场景 | 处理方式 | 代码位置 |
| --- | --- | --- |
| **空中重启**（启动时飞机已在天上） | `booted_in_air` 保持 1，首次判空中时 `takeoff_ts = boot_time - pre_takeoff_s`，保证地面 5 分钟数据也算本航段 | `enter_inflight_state()` |
| **未打包又起飞** | 起飞分支里先 `seal_finished_flight()` 把上一段落地数据切出去，打包由调度器在空中继续做（post 窗口失效） | `emcu_state_monitor()` else 分支 |
| **landing 线程还没跑完就起飞** | 不封存（否则日志记录会被搬进下一航段），等 `land_seq_done` | 同上 |
| **上一次 landing 线程串到新一次落地** | `land_gen` 代际号：线程启动时快照 `gen`，结束时 `gen != g_emcu.land_gen` 就丢弃结果 | `landing_sequence_thread()` |
| **墙钟跳变** | post 窗口用 monotonic；对时由 `check_wall_clock_jump()`（在 `emcu-poll`）检测后置 `sync_done=0` | `emcu_collect.c` / `emcu_sched.c` |
| **起飞不重跑发现** | 配置发现只在首报/重连后 60 s 武装一次；跨航段依赖 EMCU 持续供电，CONFIG 记录可能只在首启后那段出现 | `emcu_state.c` / `emcu_collect.c` |
| **磁盘将满** | 使用率 ≥ `disk_used_max` 拒绝封存，记录继续写（降级但不丢） | `emcu_store_seal()` |
| **航段积压** | 待打包 ≥ `EMCU_SEG_PENDING_MAX (8)` 拒绝新封存 | `emcu_store_seal()` |

> 已知时序细节：若起飞发生在 landing 线程仍在跑的时候，`enter_inflight_state()` 不会递增 `land_gen`，该线程随后会把 `land_seq_done` 置 1（属于上一架次的完成信号）。由于空中不会触发封存、下次落地又会重置该标志，功能上无影响，但日志可能跨航段落入下一个 `log_data.dat`。

## 2.8 地面滚动裁剪

`state == GROUND` 时每 60 拍调用一次 `emcu_store_ground_trim()`：

- 只裁 `REPORT / SPU / USBOU / EMCUSTATUS` 四类（1 Hz 的 EMCU 状态不裁会无限增长）；
- 保留窗口 `[now - pre_takeoff_s - 300, now]`，双盘都裁；
- 用 `filter_record_file()`：读源 → 写 `.tmp` → `rename` 原子替换，写失败保留源文件。

## 2.9 待改造：离散量由 3 路扩为 4 路

> 本节是**已知的下一步改动**，当前代码仍是 3 路。新硬件取消了原来两路离散量之间的硬件"与"，软件必须自己读满 4 路。

**硬件/信号背景**（通道名取自 data_daemon 现有宏与日志）

| data_daemon 通道 | 旧机含义 | 新机含义 |
| --- | --- | --- |
| 0 | RF_CTL_2（WOW） | 不变 |
| 1 | **未使用** | **RF_CTL_1（第 4 路，新增）** |
| 2 | RF_CTL_4（GATE） | 不变 |
| 3 | RF_CTL_1**&**RF_CTL_3（EN5G） | **仅 RF_CTL_3** |

> 注意：`g_emcu.disc_vals[]` 的下标是 **EMCU 内部数组槽位**（当前 0/1/2），data_daemon 的通道号是 **GPIO 线序**（0/2/3），两套编号不要混用。

旧机的 3 号通道在硬件上做了 `RF_CTL_1 & RF_CTL_3`，所以软件只需 3 路；新机板上去掉了这个与门，RF_CTL_1 单独出现在通道 1。若软件仍按 3 路处理，会丢失第 4 路，EN5G 的语义也退化为"只看 RF_CTL_3"，起飞/落地判定不再完整。

**改造点清单（按数据流顺序）**

| # | 文件 | 当前 | 需改为 |
| --- | --- | --- | --- |
| 1 | `include/internal/emcu_daemon.h` | `EMCU_DISC_NUM 3`，数组槽 0/1/2 = WOW/GATE/EN5G | `EMCU_DISC_NUM 4`，新增第 4 个数组槽（如 `EMCU_DISC_RFCTL1_INDEX 3`）；`disc_vals[]` 随宏自动扩容 |
| 2 | `include/internal/emcu_notify.h` | `emcu_disc_notify(wow, gate, en5g)`；`"DISC %u %u %u\n"` | 增加第 4 个参数；消息改为 `"DISC %u %u %u %u\n"`（`EMCU_DISC_MSG_MAX 32` 够用） |
| 3 | `lib/emcu_notify/emcu_notify.c` | `snprintf(..., "DISC %u %u %u\n", ...)` | 同步改为 4 个值 |
| 4 | `lib/data_daemon/data_daemon.c` | 只读通道 0/2/3 并推送 3 值 | 增加 `get_disc_input(通道 1)`，1 Hz 推送 4 值 |
| 5 | `lib/emcu_daemon/emcu_disc.c` | `sscanf("DISC %u %u %u") == 3`；`disc_vals_store(3 参)` | 解析 4 个值、写入 4 个槽位；建议严格校验 `== 4`（新旧混跑时可临时兼容 3/4 两种帧） |
| 6 | `lib/emcu_daemon/emcu_state.c` | 3 组去抖变量、`discretes_known` 判 3 路、`is_aircraft_on_ground()` 要求 3 路全有效 | 4 组去抖变量、判 4 路、地面判定要求 **4 路全有效**；空中仍是"任一路失效" |

**改造后的判定语义**

- 地面（LANDED 触发）：4 路去抖后**全部 VALID**；
- 空中（INFLIGHT 触发）：4 路中**任一路 INVALID**；
- 去抖门限仍是"连续同值 > 10 拍（≈11 s）"；
- 4 路全部 `UNKNOWN`（首启/推送中断）时状态机保持不动。

> 注意：data_daemon 侧已有历史命名（`DISC_WOW_INDEX 0`、`DISC_GATE_INDEX 2`、`DISC_EN5G_INDEX 3`），改造时**不要把 3 号通道的索引改成 1**，否则会与线序错位；新增的通道 1 单独定义宏即可。

---

# 第 3 章 采集面：serve / poll / ctrl / stts 四条线程

**本章回答**：UDP 报文怎么进出、事务怎么匹配、报告怎么落盘、发现/对时/状态轮询各自由谁按什么节拍执行。

## 3.1 四条采集线程的分工与节奏

旧版本把所有采集工作放在一条 poll 线程里，一次 3 s 的事务超时就会把"1 s 一条报告"的节奏拉长。现在按"是否可能阻塞"拆成四条线程：

| 线程 | 允许阻塞 | 节拍 | 负责的报文 |
| --- | --- | --- | --- |
| `emcu-serve` | 否（`poll` 100 ms） | 事件驱动 | 收 0x3900 报告（入环）、收应答（唤醒事务槽） |
| `emcu-poll` | **否**（只有 `sleep(1)`） | 严格 1 s | drain 报告环、发布状态快照、墙钟跳变检测 |
| `emcu-ctrl` | 是（单次事务最长 ~3 s） | 1 s 起拍，可被拉长 | 0x1506 对时、0x1504 配置发现（每拍一条） |
| `emcu-stts` | 是（单次事务最长 ~3 s） | 2 s/时隙 + 20 s 轮间暂停 | 0x1508、0x1502（WEB 状态需求） |

设计原则：

- poll 线程**不发起任何请求**，所以 `sleep(1)` 的节拍不会被事务超时破坏；
- 报告在 serve 线程就打好**到达时间戳**，poll 只是搬运，落盘时间与真实接收时间一致；
- ctrl / stts / landing / ipc 的所有请求共用同一批 client 实例（每 EMCU 一套 8 个事务槽）。

## 3.2 `emcu-serve`：UDP 收发与事务分发

入口 `emcu_client_serve(cli)`，**每个 EMCU 一条**。

```c
fds[0] = sock_resp;    // 收应答（0x9xxx）
fds[1] = sock_report;  // 收 0x3900 报告
while (1) {
    poll(fds, 2, 100);                       // 100 ms 超时，顺带做 60 s 统计
    if (resp 可读)   response_dispatch(...); // 按 seq + 期望码匹配事务槽，唤醒等待者
    if (report 可读) emcu_report_validate() ? report_push(..., time(NULL))
                                            : invalid_report++;
}
```

### 3.2.1 事务模型（请求/应答）

调用方（ctrl / stts / landing / ipc）统一走：

```c
int32_t emcu_transaction_ex(emcu_client_t *cli, uint16_t req_code,
                            const uint8_t *payload, uint16_t payload_len,
                            uint32_t time_tag, uint8_t *resp_frame,
                            uint16_t *resp_len, int32_t *reason);
```

1. `seq = ++cli->seq`；
2. `slot_register()` 在 8 个槽里登记"期望的应答码"（如 0x1502 → 0x9502）；返回值是槽下标，**只有负值**才表示无空闲槽；
3. `emcu_frame_build()` 组帧（20 B 头 + 载荷 + `0x7E`）；
4. 最多 **3 次**发送（`ECMU_TIMEOUT_MS=1000` × `ECMU_MAX_RETRY=2`），每次 `slot_wait()`；
5. `slot_wait()` 用绑定 `CLOCK_MONOTONIC` 的条件变量等待；**单次**等待超时保留槽位（让下一次重传仍能匹配），3 次都失败后统一释放；
6. 失败原因写回 `reason`：`EMCU_TX_NO_SLOT / BUILD / SEND / TIMEOUT / BAD_RESP`，上层用 `emcu_tx_reason_str()` 打日志。

> 一次事务最坏 ≈ **3 s**（3 × T1）。这正是把 ctrl/stts 与 poll 分开的原因。

### 3.2.2 报告环（16 条 + 到达时间戳）

```c
#define EMCU_REPORT_RING 16
static void report_push(emcu_client_t *cli, const uint8_t *frame,
                        uint16_t frame_len, time_t ts);
int32_t emcu_client_report_recv(emcu_client_t *cli, uint8_t *buf,
                                uint16_t *len, time_t *ts);
```

- 环形队列 16 条，满时**覆盖最旧一条**并累加 `dropped_report`；
- `ts` 是 serve 线程 `recv()` 当刻的墙钟，后续写记录、判离线间隔都用它；
- serve 线程只负责"校验 + 入环"，不解析内容；解析、落盘、喂状态表都在 poll 线程。

### 3.2.3 异常计数（60 s 限频告警）

`wrong_port_report`（0x3900 打到应答端口）、`unmatched_resp`、`dropped_report`、`invalid_report`，每分钟汇总打一条 `WARN`——用于定位"端口配错导致采集永远不启动"这类静默故障。

## 3.3 `emcu-poll`：严格 1 Hz 的轻量线程

入口 `emcu_collect_poll_task()`：

```c
while (1) {
    check_wall_clock_jump();                 // 墙钟 vs 单调钟漂移 > 2s -> 全部 sync_done=0
    for (i = 0; i < g_emcu.dev_cnt; i++) {
        drain_device_reports(&g_emcu.dev[i]);  // 把报告环取空、落盘、喂状态表
    }
    (void)emcu_status_publish();             // 重建快照 + 唤醒推送客户端（非本人负责）
    sleep(1);
}
```

### 3.3.1 报告落盘与"首报/重连"语义

```c
while (emcu_client_report_recv(dev->client, buf, &len, &recv_ts) == OK) {
    emcu_store_record_ts(EMCU_REC_REPORT, idx, buf, len, recv_ts);  // 到达时间
    emcu_status_report_update(idx, buf, len, recv_ts);
    got = 1; last_ts = recv_ts;
}
...
if (!dev->report_seen || (last_ts - s_last_report_time_s[idx] > 3)) {
    dev->report_seen = 1;          // 采集链路的使能位
    dev->sync_done = 0;            // 让 ctrl 线程对时
    dev->discover_idx = 0;         // 配置发现从头走
    dev->discover_due_s = last_ts + EMCU_DISCOVER_DELAY_S;  // 60 s 后才开始
}
```

- `report_seen` 是 **ctrl / stts / landing 的总使能位**：EMCU 未上电前不发任何请求；
- **首报**与**重连**（距上次报告 > `EMCU_STATUS_OFFLINE_REPORT_S (3 s)`）走同一分支：先对时，60 s 后再发现配置；
- 记录时间戳用 serve 线程的**到达时间**，poll 被调度延迟不影响记录时标。

### 3.3.2 墙钟跳变检测

```c
clock_drift_s = now - (last_wall + (mono_now - last_mono));
if (|drift| > 2 s) 全部 dev->sync_done = 0;
```

用"墙钟增量 - 单调钟增量"判断真实的系统时间阶跃（data_daemon 的网络对时会 step 时间）。poll 线程不阻塞，所以每拍都应约 1 s，漂移即是真的跳变。

### 3.3.3 状态快照发布（非本人负责，调用点在此）

`emcu_status_publish()` 每拍执行：重建 JSON 快照、递增代际并唤醒 `emcu-push` 的客户端、按"状态变化立即写 / 否则每 30 s 写一次"的节奏落 `/mnt/data2|data3/emcu_status.json`。细节见 5.2。

## 3.4 `emcu-ctrl`：对时与配置发现

入口 `emcu_collect_control_task()`：

```c
while (1) {
    for (i = 0; i < g_emcu.dev_cnt; i++) {
        if (!dev->report_seen) continue;        // 设备未上电
        if (!dev->sync_done && sync_device_time(dev) == OK) dev->sync_done = 1;
        run_device_discovery(dev);              // 每拍最多一条 0x1504
    }
    sleep(1);
}
```

### 3.4.1 对时（0x1506）

- 触发条件：`sync_done == 0`。置 0 的时机有三处：首报/重连、起飞（`enter_inflight_state()`）、墙钟跳变；
- `TIME_TAG = 当日毫秒`，`SYSTEM_TIME(7)` 为 BCD 墙钟；应答 `EXEC_STATUS != 0` 视为失败，下一拍重试；
- 对时与发现**互不等待**：对时成功后 `sync_done=1`，发现按自己的 60 s 延时独立推进。

### 3.4.2 发现状态机（地址遍历）

`run_device_discovery()`，受 `discover_due_s` 门控（**首报后 60 s 才武装**），每拍只发一条 0x1504：

| `discover_idx` | 行为 |
| --- | --- |
| `0` | 查 `0x0000`（EMCU 本体 CI），然后 `idx = 1` |
| `1..max_spu_addr` | 查线地址 `idx << 8`（SPU x 的 CI + 其全部 USBOU CI），`idx++` |
| `> max_spu_addr` | 遍历结束，`discover_due_s = 0`（解除武装），等下一次首报/重连再开始 |

- SPU 应答成功即证明设备在位：`add_spu_number(addr >> 8)`，并把应答里每个 USBOU 的 `equip_addr` 加入 `usbou_addrs[]`（去重）；
- 每条成功的 CONFIG 应答都会：落盘 `CONFIG` 记录、`emcu_log_idx_refresh(addr, serial)` 刷新日志账本、`emcu_status_config_update()` 填状态表；
- **起飞不再重跑发现**（旧版行为已取消）：只有守护进程首启或 EMCU 重连（报告中断 > 3 s）才会重新走一遍；
- 耗时：地址在位 ≈ 1 拍（1 s）；不在位 → 事务超时 3 s。默认 `max_spu_addr = 20`，全缺时约 **63 s** 走完一轮。

### 3.4.3 发现的产物与使用方

| 产物 | 写入方 | 读取方 |
| --- | --- | --- |
| `spu_addrs[] / spu_cnt` | ctrl | landing（拉日志）、test |
| `usbou_addrs[] / usbou_cnt` | ctrl | 目前仅记录（状态表另有自己的 USBOU 表） |
| `config_info.dat` 记录 | ctrl | 归档包 |

## 3.5 `emcu-stts`：状态轮询（WEB 需求）

入口 `emcu_collect_status_task()`。

### 3.5.1 时隙与轮周期

```c
slots = max_spu_addr + 1;                       // EMCU 1 个 + SPU max 个
round_deadline = now + 2*slots + 20;            // 轮周期 = 2 s × 时隙数 + 20 s

时隙 0：     每台已上电 EMCU 发 0x1508，然后等到 slot_start+2 s
时隙 1..max：每个可能的 SPU 地址发 0x1502，然后等到 slot_start+2 s
轮尾：       等到 round_deadline（20 s 轮间暂停）
```

- **每个时隙固定 2 s**；某地址不在位时事务超时 ~3 s，该时隙超支，下一时隙立刻开始；
- 超支由轮尾的 20 s 暂停吸收：总超支 ≤ 20 s 时轮周期保持 `2×21+20 = 62 s`；超过则整轮顺延（V1.20 补偿逻辑）；
- 轮询地址是 **1..max_spu_addr 的全部可能地址**，不依赖发现结果，因此 EMCU 上电后无需等发现完成即可出状态。

### 3.5.2 落盘与状态表

- 成功的 0x1508 → `EMCUSTATUS` 记录 + `emcu_status_emcu_update()`；
- 成功的 0x1502 → `SPU` 记录 + `emcu_status_spu_update()`（含该 SPU 下全部 USBOU）；
- 失败的 0x1502 → `emcu_status_spu_timeout()`，**连续 3 轮**超时判离线；
- 0x1502 响应里已带 USBOU 状态，**USBOU 从不单独轮询**（0x1503 只留给 WEB 命令）。

## 3.6 一次典型采集时序

```mermaid
sequenceDiagram
    participant S as emcu-serve
    participant P as emcu-poll
    participant C as emcu-ctrl
    participant T as emcu-stts
    participant E as EMCU
    participant D as store
    E->>S: 0x3900 报告（report_port，1 Hz）
    S->>S: validate + ring_push(到达时间戳)
    P->>S: emcu_client_report_recv()
    P->>D: emcu_store_record_ts(REPORT)
    P->>P: emcu_status_publish()
    C->>E: 0x1506 对时（sync_done=0 时，每拍重试）
    C->>E: 0x1504 配置发现（首报 60 s 后，每拍一条）
    C->>D: emcu_store_record(CONFIG)
    T->>E: 0x1508（每轮一次）
    T->>D: emcu_store_record(EMCUSTATUS)
    T->>E: 0x1502（每轮每个 SPU 地址一次）
    T->>D: emcu_store_record(SPU)
```

## 3.7 本章涉及的关键宏

| 宏 | 值 | 含义 |
| --- | --- | --- |
| `ECMU_TIMEOUT_MS` / `ECMU_MAX_RETRY` | 1000 / 2 | 事务超时与重传（最坏 3 s） |
| `EMCU_PENDING_MAX` | 8 | 并发事务槽 |
| `EMCU_REPORT_RING` | 16 | 报告环深度 |
| `EMCU_STATUS_OFFLINE_REPORT_S` | 3 | 报告中断判据（首报/重连/离线） |
| `EMCU_TIME_JUMP_S` | 2 | 墙钟跳变阈值 |
| `EMCU_STATUS_POLL_PERIOD_S` | 2 | 状态时隙 |
| `EMCU_STATUS_ROUND_PAUSE_S` | 20 | 轮间暂停 |
| `EMCU_DISCOVER_DELAY_S` | 60 | 首报后多久开始发现 |
| `EMCU_DEFAULT_MAX_SPU` | 20 | `emcu_max_spu_addr` 默认值 |
| `EMCU_LOG_MAX_PER_REQ` | 32 | 日志单包上限（第 4 章） |
| `EMCU_DISC_DEBOUNCE_NUM` | 10 | 离散量去抖门限（>10 拍生效） |

---

# 第 4 章 落地链路：日志、封存、打包与回传

**本章回答**：落地瞬间发生了什么、日志怎么做到"不重不漏"、文件怎么变成 `.enc`、怎么回到 `GROUND`。

## 4.1 触发与总览

```mermaid
sequenceDiagram
    participant M as 主线程
    participant L as landing 线程
    participant P as emcu-poll
    participant ST as store
    participant U as upload 线程
    participant G as 地面服务器
    M->>M: INFLIGHT -> LANDED（land_gen++, land_seq_done=0）
    M->>L: emcu_landing_start()
    Note over P: poll/ctrl/stts 继续跑，落地不暂停采集
    L->>L: sleep(1) 等最后一批报告落盘
    loop 每个 report_seen 的设备
        L->>ST: 0x1507 日志状态（落盘 LOGSTATUS）
        L->>ST: 0x1505 分批拉日志（落盘 LOGDATA）
        L->>L: sleep(1) 让出事务槽
    end
    L->>M: log_quality[] + land_seq_done=1
    M->>ST: post 窗口结束 -> emcu_store_seal()（collecting 冻结几毫秒）
    ST->>ST: 航段内附 flight.info + bsp.log + factory.data
    M->>ST: emcu_store_pkg_pending() -> tar + openssl -> xxx.enc
    M->>M: state = PACKAGED, packaged = 1
    U->>G: curl sftp 上传 untreated/data2/*.enc
    U->>ST: 成功后 untreated -> done（data3 镜像直接搬运）
    U->>M: 两个目录空 -> state = GROUND, packaged = 0
```

## 4.2 landing 线程：日志增量拉取

入口：`landing_sequence_thread()`（`emcu_landing_start()` 里 `pthread_create` + `detach`）。

```c
int32_t gen = g_emcu.land_gen;     // 代际快照
sleep(1);
for (每设备) {
    quality[i] = 0;
    if (dev[i].report_seen) quality[i] = collect_device_logs(&dev[i]);  // 1=完整 2=有失败
}
if (gen != g_emcu.land_gen) return NULL;   // 已被新一次落地取代，丢弃结果
for (每设备) dev[i].log_quality = quality[i];
g_emcu.land_seq_done = 1;
```

`collect_device_logs()`：先 EMCU（地址 `0x0000`），再遍历 `spu_addrs[]`（线地址 `x << 8`）；每个设备之间 `sleep(1)` 让出事务槽（与 stts 的状态时隙共享 8 个槽）。

- 返回质量：`0` = 设备未上电跳过，`1` = 完整，`2` = 至少一个设备日志失败；
- 线程创建失败时，`emcu_landing_start()` 直接把每台设备的 `log_quality` 置 2 并置 `land_seq_done=1`，保证封存/打包不被一个失败的线程永久卡住。

### 4.2.1 拉取算法（不重不漏）

```c
query_log_status(addr, &log_status);      // 0x1507
log_data_pull(addr, log_status.current_log_number, log_status.prev_log_entry);
```

- `current_log_number`：当前日志索引；`prev_log_entry`：环形缓冲容量。
- 账本文件 `/mnt/software/emcu_log_idx.cfg`，每行 `"%04X <16位hex序列号> <已拉到的索引>"`。
- 区间计算：

| 账本情况 | 结果 |
| --- | --- |
| 无记录（首次落地） | 全环窗口 `[current-prev, current]` |
| `old_idx == current` | 无新日志，跳过 |
| `old_idx > current`（复位/换件） | 全环窗口 |
| `0 < current-old_idx <= prev` | 增量 `[old_idx+1, current]` |

- 分批 `0x1505`，每包最多 `ECMU_LOG_MAX_PER_REQ (32)` 条；条数由响应载荷长度除以 `ECMU_LOG_ENTRY_LEN (16)` 反推（不信任 LOG_LEN 字段）；连续失败 3 次放弃本轮。
- **只有整段拉完才推进账本索引**，失败则下次落地重拉同一区间。
- `emcu_log_idx_refresh()`（**ctrl 线程在配置发现时**调用）：同地址序列号变化 → 索引清 0（换件）；否则保持。

## 4.3 存储层：记录格式与双盘

`emcu_store.c`

```
记录 = [4B 时间戳(大端)][2B 帧长(大端)][原始 UDP 帧]
```

| 盘 | 角色 |
| --- | --- |
| `/mnt/data2` | 主盘，**上传源**，封存/打包都只认它 |
| `/mnt/data3` | 镜像盘，逐字节双写；打包时 `cp` 一份 `.enc` |

目录布局：

```
/mnt/data2/emcu_data/dev<N>/{report,spu,usbou,config,logstatus}/*.dat   ← 当前航段（活动文件）
/mnt/data2/emcu_flight/<tail>_<YYYYmmddHHMMSS>/...                      ← 已封存航段
/mnt/data2/emcu_archive/untreated/*.enc                                 ← 待上传包
/mnt/data2/emcu_archive/done/*.enc                                      ← 已上传包
```

7 类记录文件：`report/emcu_report.dat`、`report/emcu_status.dat`、`spu/spu_status.dat`、`usbou/usbou_status.dat`、`config/config_info.dat`、`logstatus/log_status.dat`、`logstatus/log_data.dat`。

> `usbou_status.dat` 目前没有写入者（USBOU 状态包含在 SPU 应答里），保留为空占位文件。
> `emcu_status.dat` 由 `emcu-stts` **每轮写一次**（默认 62 s 一轮），不是 1 Hz。
> 状态快照（非本人负责）写在记录树之外：`/mnt/data2/emcu_status.json`、`/mnt/data3/emcu_status.json`，不参与封存/打包。

## 4.4 封存 `emcu_store_seal()`

前置检查（任一不满足就跳过，不影响继续记录）：

1. data2 就绪；
2. 活动树里有数据（`record_tree_has_data()`，否则"无记录可封存"直接返回 OK）；
3. 磁盘使用率 < `disk_used_max`（配置为 0 = 不限制）；
4. 待打包航段数 < `EMCU_SEG_PENDING_MAX (8)`。

动作（持 `s_store_mutex`）：

```
1 生成航段名 <tail>_<landing_ts>，同秒重复则追加 _2.._9
2 create_segment_tree()（双盘建同样骨架）
3 move_live_tree_to_segment()：rename 活动文件 -> 航段目录
   （活动侧缺失的文件补空占位，保持归档结构一致）
4 写 flight.info（尾号、devCnt、起降时间、pre/post、每设备 logQuality）
5 cp /var/log/rsyslog/platform/bsp.log -> <seg>/bsp.log（双盘；缺失仅告警）
6 readFactoryData > <seg>/factory.data（双盘；失败仅告警）
7 create_live_tree()：重建空的活动树（否则下一航段全部丢记录）
```

> `bsp.log` 与 `factory.data` 都在**封存时刻**采集：打包重试时拿到的是本航段的快照，不会掺入后一架次的内容；任一附件失败只丢附件，不影响封存与打包（打包日志会注明 included/missing）。

`flight.info` 内容：

```c
tailNumber=...   devCnt=...
takeoffTime=<unix>   landingTime=<unix>
preTakeoffS=...   postLandingS=...
logQuality0=1      // 0=跳过 1=完整 2=有失败
```

## 4.5 打包 `emcu_store_pkg_pending()`

```c
package_one_segment(name):
    if (untreated/<name>.enc 已存在)  { remove_segment_tree(); return OK; }   // 崩溃后收尾
    if (航段内无数据)                 { remove_segment_tree(); return OK; }   // 空航段不打包
    compress_and_encrypt_segment():
        tar -zcf untreated/.emcu_stage.tar.gz -C <seg> .
        openssl aes-256-cbc -md md5 -salt -k Csw20#Qa -in ... -out .emcu_stage.part
        fsync(part) -> rename(part, <name>.enc) -> fsync(untreated 目录)
    cp <name>.enc /mnt/data3/emcu_archive/untreated/
    remove_segment_tree(name)        // 包落盘之后才删原始航段
```

设计要点：

- **先包后删、失败保留航段**：包失败只是延迟，永远不会丢航段；
- tar 与 openssl 分两步执行，能分别判断退出码（管道方式会把 tar 的失败掩盖成"空包"）；
- 临时文件名**不含 `enc`**，避免被 upload 线程误认为成品；
- 包文件 `fsync` 并 rename 到 `untreated/` 后，才删除原始航段；镜像盘 `cp` 失败只告警；
- 每轮 `emcu_store_pkg_pending()` 遇到第一个失败就 `break`，把调度器这一拍的时间压住，下拍按退避重试。

## 4.6 `emcu-upload`：5G 回传

入口 `emcu_upload_task()`，门控状态每秒评估一次，**只在本拍状态变化时**打一行日志：

```c
while (1) {
    if (g_emcu.packaged && g_emcu.state == EMCU_ST_PACKAGED) {
        if (cfg.remote_ip 为空)        -> "upload disabled"（WARN）
        else if (wwan_valid() != OK)   -> "upload waiting"（WARN）
        else                           -> 开始上传
    }
    sleep(1);
}
```

上传主体：

```c
if (emcu_upload_dir(UNTREATED0, DONE0) == OK)
    mirror_done_all();                            // 主盘全成功：data3 直接搬 done，不重传
else
    (void)emcu_upload_dir(UNTREATED1, DONE1);    // 主盘失败才用镜像

if (dir_enc_empty(UNTREATED0) && dir_enc_empty(UNTREATED1)) {
    g_emcu.state = EMCU_ST_GROUND;                // ← 唯一的"回地面"入口
    g_emcu.packaged = 0;
}
```

- `wwan_valid()`：接口 `wwan0_1` 存在 / UP / 有 IP 四步检查（`data_daemon.c` 同名逻辑的本地复刻）；
- `emcu_upload_dir()` 只处理 `.enc`；每传一个文件前复查 5G 链路，掉链立即中止本拍；
- `emcu_upload_one_file()` 是**完整一次上传事务**，同时被 `emcu-test` 复用。

### 4.6.1 单文件传输 `emcu_send_file()`（curl sftp）

```c
curl -sS -k -u '<user>:<passwd>' --connect-timeout 20 --max-time 300 \
     -T <file> sftp://<ip>:<port>/<remote_dir>/ 2> /tmp/emcu_curl.err
```

- 用 **curl 的 sftp 后端（libssh2）**，地面侧只要是标准 sshd + `sftp` 子系统即可；
- `-k` 跳过 host key 校验（设备无法维护 known_hosts；需要时可用 `--hostpubsha256` 固定指纹）；
- `emcu_remote_dir` 相对于登录目录；空 = 登录目录根；前导 `/` 会被剥离，结尾自动补 `/`；
- 口令**不允许包含单引号**（命令拼接），口令为空会先打 WARN；
- curl 的 stderr 落到 `/tmp/emcu_curl.err`，失败时只提取一行写 `EMCU_LOG_ERR`。

> ⚠️ 口令通过 `-u` 出现在进程命令行里，传输期间 `ps` 可见。若要消除该暴露，需改成配置文件形式（如 `-K`）或其它不落命令行的方式。

### 4.6.2 校验消息（可用 `emcu_commu_port=0` 关闭）

```c
if (cfg.commu_port != 0) groundCommInit(cfg.remote_ip, cfg.commu_port);
emcu_send_file(path);
if (cfg.commu_port != 0) emcu_check_file(path);   // md5 -> AES-128-CBC -> 等 checkResult=true
if (cfg.commu_port != 0) groundCommClose();
rename(untreated/x.enc, done/x.enc);
```

- JSON 字段：`msgType=1 / fileName / tailNumber / checkSum / dataType="emcu"`；
- `checkResult` 非 true 视为失败，文件留在 `untreated/`，下一秒重试；
- `emcu_commu_port=0` 表示地面没有校验服务：传输成功即算完成（不发送校验消息）。

## 4.7 一个航段从生到死（状态/目录对照）

| 阶段 | `g_emcu.state` | 关键目录动作 |
| --- | --- | --- |
| 地面待命 | `GROUND` | 活动树按 pre 窗口滚动裁剪 |
| 起飞 | `INFLIGHT` | 重新对时；配置发现仅在首启/重连后 60 s 执行，本航段不一定有 CONFIG 记录 |
| 落地 | `LANDED` | landing 线程拉日志；post 窗口计时 |
| 封存 | `LANDED` | 活动树 rename → `emcu_flight/<seg>/`，附 flight.info + bsp.log + factory.data，活动树重建 |
| 打包 | `LANDED` | `<seg>` → `untreated/<seg>.enc`，删除航段目录 |
| 待上传 | `PACKAGED` | `.enc` 留在 `untreated/` |
| 上传完成 | `GROUND` | `.enc` → `done/` |

---

# 第 5 章 控制面与其他线程（非本人负责，仅接口速览）

**本章回答**：WEB 命令与状态推送的接口形态、功能测试与离散量接收的边界。**本章模块不属于本人负责范围**，只列出与采集/状态机相关的边界条件，避免联调时误判。

## 5.1 `emcu-ipc`：WEB sysapi 服务

`emcu_ipc_task()`：

```c
unlink(EMCU_IPC_SOCKET_PATH);                    // /tmp/emcu_sysapi.sock
lfd = socket(AF_UNIX, SOCK_STREAM, 0);
bind(); chmod(0666); listen(lfd, 4);
while (1) {
    cfd = accept();
    pthread_create(&tid, NULL, conn_thread, cfd);   // 每连接一个 detached 线程
    pthread_detach(tid);
}
```

- **一连接一请求一应答**：`conn_read()` 读到 EOF 或缓冲满为止；客户端 `emcu_ipc_request()` 写完请求后 `shutdown(fd, SHUT_WR)`，服务端才能立刻返回应答。
- 服务端读超时 `IPC_CONN_TIMEOUT_S = 30 s`（防卡死客户端）；客户端读超时 10 s。
- 请求缓冲 `IPC_REQ_CAP = 4096`；应答由 cJSON 动态生成后直接写出（不经过固定 8192 缓冲），`getStatusList` 的客户端缓冲需给足（本机约 30 KB）。
- 请求可选字段 `"dev"`（默认 0）选择目标 EMCU：`conn_client()` 越界返回 NULL，命令直接失败。

### 5.1.1 命令表

| `cmd` | 请求字段 | ICD 报文 | 应答 `data` |
| --- | --- | --- | --- |
| `setPower` | `control` | 0x1300 | `powerStatus` |
| `setSpu` | `spuAddr`,`powerCtrl`,`usbouCtrl` | 0x1501 | `powerStatus` |
| `getSpuStatus` | `spuAddr` | 0x1502 | `spuAddr/totPwr/temp/status/usbous[]` |
| `getUsbouStatus` | `usbouAddr` | 0x1503 | `spuAddr/usbous[]`（含 pwrA/pwrC） |
| `getConfigInfo` | `equipAddr` | 0x1504 | `units[]`（地址/硬件/序列号/软件） |
| `getLog` | `equipAddr`,`logAddr`,`logLen` | 0x1505 | `equipAddr/logLen/dataHex`（最多 500 B） |
| `syncTime` | — | 0x1506 | `execStatus` |
| `getLogStatus` | `equipAddr` | 0x1507 | `currentLogNumber/prevLogEntry` |
| `getEmcuStatus` | — | 0x1508 | `spuCnt/temp/totPwr/chPwr[5]/workMode` |
| `upgrade` | `updateType`,`fwLen`,`fwCrc` | 0x150A | `fwUpgSta` |
| `upgradeData` | `fragOffset`,`dataHex` | 0x150B | `fragRecvSta/rcvCmpOffAddr` |
| `getStatusList` | —（忽略 `dev`） | 无（本地快照） | `ts/emcu[]/spus[]/usbous[]/config[]` |

统一应答格式：

```json
{"result":0,"error":"","data":{ ... }}
```

`result` 为 `OK(0)` 表示成功，非 0 时 `data` 省略。

### 5.1.2 升级命令细节（`emcu_ipc_upgrade.c`）

- `dataHex` 十六进制字符串 → 二进制（奇数长度/非法字符直接失败）；
- 单帧上限 `ECMU_UPGRADE_FRAG_MAX = 1472 - 20 - 1 - 9 = 1442` 字节，保证整包不超 ICD 的 1472 B 限制。

### 5.1.3 WEB 命令的端到端路径

```mermaid
sequenceDiagram
    participant W as WEB 页面
    participant C as tools/sys-api 客户端
    participant I as emcu-ipc 线程
    participant K as emcu_client
    participant S as emcu-serve
    participant E as EMCU
    W->>C: 调用 sys-api 程序
    C->>I: connect + 写 JSON + shutdown(WR)
    I->>I: conn_handle -> 查 cmd -> 查 dev
    I->>K: emcu_transaction(0x150x)
    K->>E: UDP 请求
    E-->>S: UDP 应答
    S->>K: response_dispatch(seq)
    K-->>I: 返回原始帧
    I->>I: parse + cJSON
    I-->>C: {"result":..,"data":..}
    C-->>W: 输出
```

> 注意：IPC 命令与 ctrl / stts / landing **共用同一批 client 实例**，共享 8 个事务槽；高峰期可能出现 `EMCU_TX_NO_SLOT`，日志里会以 `no free transaction slot` 出现。`getStatusList` 不占用事务槽，直接返回本地快照。

## 5.2 `emcu-status` / `emcu-push`：状态聚合与 WEB 实时推送

（非本人负责，仅说明与其他线程的耦合点）

- `emcu_status.c` 维护一张聚合表，输入来自：poll 的 0x3900、stts 的 0x1508/0x1502、ctrl 的 0x1504；
- 离线规则：SPU 连续 3 轮超时；USBOU 不在其 SPU 最新 0x1502 集合里（立即）或 SPU 离线；EMCU 超过 3 s 无报告；
- `emcu_status_publish()` 在 **poll 每拍**调用：重建 JSON（`ts/emcu[]/spus[]/usbous[]/config[]`）、递增代际、唤醒推送客户端；磁盘文件按"状态变化立即写 / 否则 ≥30 s 写一次"落 `/mnt/data2|data3/emcu_status.json`；
- `emcu-push` 监听 `/tmp/emcu_status.sock`（流式 socket），每个客户端先收一份当前快照，之后每次 publish 收一行 JSON；发送超时 5 s，死客户端直接踢掉；
- `getStatusList` 命令直接返回同一份快照（`emcu_status_ipc_cmd`）。

## 5.3 `emcu-test`：地面功能测试

（非本人负责）

- 触发：启动脚本 `start-functions-test.sh` 触碰 `/run/test_start_EMCU`，任务确认脚本在跑后执行一次，结果写 `/run/test_result_EMCU`；
- 只在 `GROUND` 状态执行，否则直接写 FAIL；
- 两项：① 20 s 观察窗内每台 EMCU 必须有新 0x3900（以状态表的报告时间为准，记录文件大小仅作参考，因为地面裁剪会重写文件）；② 在 `/run` 造一个 `TEST_<tail>_<ts>.enc`，走 `emcu_upload_one_file()` 的正式上传事务，完成后删除。

## 5.4 `emcu-disc`：离散量接收

`emcu_disc_task()`：

```c
unlink("/tmp/emcu_disc.sock");
fd = socket(AF_UNIX, SOCK_DGRAM, 0);
bind(); chmod(0666);
while (1) {
    n = recvfrom(fd, buf, ...);
    if (sscanf(buf, "DISC %u %u %u", &wow, &gate, &en5g) != 3) continue;
    disc_vals_store(wow, gate, en5g);      // 归一化为 0/1，加锁写 + disc_recv=1
}
```

- 发送端 `emcu_disc_notify()`（链接进 start 进程）1 Hz 调用，socket 首次使用时创建，发送失败即关闭重建（容忍 daemon 重启）；
- 本线程只做"存值"，**不做去抖**——去抖在状态机里（见 2.2），这样状态机可以独立决定采样节拍；
- **当前仍是 3 路**；新硬件的第 4 路改造见 [2.9](#29-待改造离散量由-3-路扩为-4-路)。

## 5.5 运行期注意事项与已知约束

| 关注点 | 说明 |
| --- | --- |
| 第 4 路离散量 | 代码仍是 3 路，新硬件取消硬件与，必须按 [2.9](#29-待改造离散量由-3-路扩为-4-路) 改造 |
| 发现不再随起飞重跑 | 后续航段可能没有新的 CONFIG 记录；换件/复位靠 EMCU 重连或进程重启触发 |
| 状态轮询与发现独立 | 起飞不会重启发现，但会置 `sync_done=0` 重新对时 |
| `state` 跨线程写 | 主线程与 upload 线程都会写，`volatile` 无原子性；靠"单侧条件 + 幂等赋值"收敛，非严格同步 |
| `spu_addrs/spu_cnt` | ctrl 写、landing 读，**无锁**；落地瞬间若正好重新发现，存在理论竞争 |
| 事务槽共享 | ctrl / stts / landing / ipc 共 8 槽/EMCU，高峰会出现 `EMCU_TX_NO_SLOT` |
| `EMCU_REC_USBOU` | 记录文件创建但不写入（USBOU 随 0x1502 返回） |
| `dir_enc_empty()` | 目录不存在按"空"处理，data3 未挂载时可能提前判定"上传完成" |
| 日志账本 | `/mnt/software/emcu_log_idx.cfg` 掉电可能"重拉一整环"，不会丢日志 |
| 航段积压 | ≥8 个待打包航段拒绝新封存，记录继续写活动树（并入下一航段） |
| 磁盘水位 | 使用率 ≥ `emcu_disk_used_max` 拒绝封存 |
| 上传口令 | curl `-u` 使口令在传输期间对 `ps` 可见 |
| 校验服务 | `emcu_commu_port=0` 关闭校验消息；`emcu_remote_ip` 为空关闭上传 |
| IPC 客户端协议 | 必须 `shutdown(SHUT_WR)`，否则服务端要等 30 s 读超时才处理请求 |
| 状态快照落盘 | 状态不变时最多 30 s 写一次，避免磨损 flash |

## 5.6 排障关键词（syslog）

| 日志片段 | 含义 |
| --- | --- |
| `first EMCU report received, time sync + discovery in 60 s` | 首报/重连，60 s 后开始发现 |
| `EMCU time sync ok` / `EMCU time sync exec failed` | 对时成功 / 执行失败 |
| `EMCU status query failed: ...` / `SPU status query failed, addr=0x..` | 事务失败（带原因） |
| `wrongPortReports=... unmatchedResp=...` | 端口/匹配异常汇总（每分钟） |
| `wall clock jumped ... force EMCU re-sync` | 系统对时发生阶跃 |
| `post landing window over, seal the flight records` | post 窗口结束，开始封存 |
| `flight records sealed: <seg>` | 封存成功 |
| `no live record to seal` | 无数据可封存（正常） |
| `data2 used ..% >= ..%, seal skipped` | 磁盘水位拒绝封存 |
| `segment backlog full (8), seal skipped` | 积压拒绝封存 |
| `bsp.log not found, package without it` / `package without bsp.log` | 附件缺失 |
| `package ok: ...enc (bsp.log included, factory.data included)` | 打包成功 |
| `empty segment ... dropped` | 崩溃残留空航段被清理 |
| `flight packaged, waiting for the ground upload` | 进入 PACKAGED |
| `upload begin, ground server ...` / `uplink wwan0_1 not ready, upload waiting` | 上传门控 |
| `upload ok: <file>` / `upload failed: <file>, retry next tick` | 单文件结果 |
| `flight data uploaded, back to GROUND` | 上传完成闭环 |
| `landing sequence gen=.. superseded` | 旧落地线程被取代（正常保护） |
| `log pull incomplete, addr=0x.... got=.. need=..` | 本轮日志不完整，下次重拉 |
| `device swapped at addr=0x...., log idx reset` | 换件，账本清 0 |
| `no free transaction slot` | 8 个事务槽全忙 |

---

## 附：模块—职责速查

| 文件 | 核心函数 | 职责 |
| --- | --- | --- |
| `emcu_daemon.c` | `emcu_daemon_main` | 配置装载、client 创建、9 线程派生、交给状态机 |
| `emcu_state.c` | `emcu_state_monitor` / `run_package_scheduler` | 飞行状态机 + 封存打包调度 |
| `emcu_collect.c` | `emcu_collect_poll_task` | 严格 1 Hz 报告 drain、快照发布、墙钟跳变 |
| `emcu_sched.c` | `emcu_collect_control_task` / `emcu_collect_status_task` | 对时 + 配置发现；2 s/设备状态轮询 |
| `emcu_landing.c` | `landing_sequence_thread` / `log_data_pull` | 落地日志增量拉取与账本 |
| `emcu_store.c` | `emcu_store_*` | 记录双写、滚动裁剪、封存（含 bsp.log/factory.data）、打包 |
| `emcu_upload.c` | `emcu_upload_task` / `emcu_upload_one_file` | curl/SFTP 回传、校验消息与状态回归 |
| `emcu_disc.c` | `emcu_disc_task` | 离散量推送接收（待扩 4 路） |
| `emcu_notify.c` | `emcu_disc_notify` | 推送发送端（start 进程侧） |
| `emcu_status.c` / `emcu_status_json.c` | `emcu_status_*` | 状态聚合、快照 JSON（非本人负责） |
| `emcu_push.c` | `emcu_push_task` | WEB 状态推送（非本人负责） |
| `emcu_ipc.c` | `emcu_ipc_task` / `conn_handle` | WEB unix socket 命令服务（非本人负责） |
| `emcu_ipc_upgrade.c` | `emcu_ipc_cmd_upgrade*` | 升级命令（0x150A/0x150B，非本人负责） |
| `emcu_test.c` | `emcu_test_task` | 地面功能测试（非本人负责） |
| `emcu_icd/emcu_client.c` | `emcu_client_*` | UDP 双 socket、事务槽、报告环（16 + 到达时间戳） |
| `emcu_icd/emcu_frame.c` / `emcu_codec.c` | `emcu_req_*` / `emcu_parse_*` | 组帧与解析 |
| `emcu_icd/emcu_ipc_client.c` | `emcu_ipc_request` | sys-api 工具侧客户端 |
| `tools/emcu_run/emcu_run.c` | `main` | 进程入口 |
