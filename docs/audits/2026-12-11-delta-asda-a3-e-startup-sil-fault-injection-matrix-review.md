# 台达 ASDA-A3-E 启动超时、DC 同步监测与恢复 SIL 故障注入审查

- 审查日期：2026-12-11
- 关联知识页：《电机与驱动器》§16–§17
- 关联章节任务：04-03 / 04-04
- 风险类别：P1（EtherCAT 状态转换、DC 同步、过程数据有效性及通信恢复）
- 审查类型：IgH 1.6 API 语义核对 + A3-E 启动故障注入规格设计
- 当前结论：**已建立 ST-01–ST-15 待执行测试矩阵；未执行协议级 A3-E SIL、HIL 或实机测试。**

## 1. 范围和非目标

本轮承接 A3-E 启动 ESM/API 生命周期审查，增加三个可验证主题：

1. INIT/PRE-OP/SAFE-OP/OP 各转换的 IgH AL timeout 与应用 gate deadline；
2. Distributed Clocks synchrony monitor 的调用、返回语义、无效样本和阈值管理；
3. 上电失败、单从站断链、反复 flap、OP 后掉电/恢复和 startup SDO 再应用的故障注入及 fail-closed 行为。

本报告不提供未知 A3-E 的身份常量、AssignActivate、PDO/SM/FMMU 配置、Controlword 值或自动 Servo On 流程。矩阵是测试设计，不是测试结果。

## 2. AL state timeout

IgH 1.6 的 ecrt_slave_config_state_timeout(sc, from_state, to_state, timeout_ms) 可以设置指定 AL state transition 的最大允许时间，例如 PREOP→SAFEOP。API 文档说明默认值来自 ETG.2000，timeout 为 0 时恢复默认值；该接口须在非实时上下文、ecrt_master_activate() 前调用。1.6.13 的 slave_config.c API 文档列出该函数；Application Interface 文档还列出 EC_HAVE_STATE_TIMEOUT feature flag。目标主机的准确 header、宏和 link symbol 仍需本地编译探测，不能仅以版本号推定。

应用层仍应为 G0–G7 启动 gate 设置独立的 monotonic deadline，以发现 ESM 已到达但 mailbox、DC、WKC、PDO age 或 DS402 等业务条件没有通过的情况。IgH AL timeout 和应用 gate deadline 不可互相替代。默认 ETG timeout 和项目自定义预算应分别记录，不应随意设置为 0 或填写未经测量的固定值。

## 3. DC 同步监测

IgH ecrt_master_sync_monitor_queue() 将 DC 同步监测 datagram 排队发送；对应的 ecrt_master_sync_monitor_process() 处理结果并返回最大时间差上界估计，单位 ns。返回 (uint32_t)-1 表示错误。接口的测量结果是监测范围的上界估计，不是逐从站相位误差数组。调用侧必须将 queue 失败、process 错误、样本过期和有效数值分开保存。

建议采集字段：
- application time 与周期相位；
- reference clock 选择、查询状态和同步 datagram 返回结果；
- monitor queue/process 返回值、最大差值上界（ns）、采样时间和 sample age；
- 实际 cycle jitter、master/slave/domain state、expected/actual WKC、PDO age；
- 发生 DC 超限时关联的 gate generation、permit 和 recovery 状态。

同步误差门槛与监测频率应由目标 SYNC0 cycle、设备时序要求、运动带宽、网络拓扑、实测 jitter 和风险分析推导。本报告不设通用 ns 门槛。DC 配置存在不等于 DC 已达到运行要求；旧监测样本也不能代表当前同步状态。

## 4. 启动/恢复故障注入矩阵

| ID | 注入条件 | 核心观测 | 预期结果 |
| --- | --- | --- | --- |
| ST-01 | 冷启动缺失目标从站 | scan、ring position、link、绑定失败阶段 | G0 fail-closed |
| ST-02 | Vendor/Product/Revision 不匹配 | 实际 identity 与冻结清单差异 | G0 fail-closed；Revision 必须应用层检查 |
| ST-03 | PRE-OP Mailbox timeout / SDO Abort | index/subindex、abort、AL 状态、请求时限 | G1 失败，不继续 PDO/DC 放行 |
| ST-04 | PDO assignment/mapping、位宽、方向、SM/FMMU 不匹配 | API return、映射、offset/bit position/domain size | G2 失败，不使用猜测 offset |
| ST-05 | 分别阻断 INIT→PREOP、PREOP→SAFEOP、SAFEOP→OP | from/to、AL state/status、IgH timeout、应用 deadline | 只在对应转换失败，不越级 |
| ST-06 | AssignActivate 未知/非法或 SYNC cycle/shift 不一致 | ESI 来源、配置参数、返回值 | G3 失败 |
| ST-07 | reference clock 缺失或 monitor queue/process 错误 | -ENXIO/-EIO、queue/process 错误、sample age | DC 状态 unknown/error |
| ST-08 | DC 同步估计超限或样本丢失/过期 | 最大时间差上界、jitter、样本连续性 | 撤销 DC 轴 permit |
| ST-09 | domain WKC ZERO/INCOMPLETE、PDO age 超限 | expected/actual WC、domain state、数据 age | G5/运行 permit 失败 |
| ST-10 | 仅一个目标从站断链，peer 保持在线 | 每个 slave/domain/PDO 状态独立记录 | 仅失效轴撤销 permit，peer 独立评估 |
| ST-11 | OP 后单从站掉电再上电 | offline/online、identity 重读、配置重应用、gate 重走 | 目标轴 inhibit；不得重放旧 CSP 目标 |
| ST-12 | 电源恢复触发 startup SDO 再应用 | 白名单、下载顺序/次数、abort、读回值 | 仅允许审核过且幂等的配置项 |
| ST-13 | 网络反复 flap | 故障世代、重试/backoff、恢复 deadline | 禁止无界重试和自动 Servo On |
| ST-14 | ESM OP/WKC 正常但 DS402 fault/not-ready | 6041h、6061h、报警、permit | G6 失败 |
| ST-15 | slave 恢复时出现旧 PDO/状态竞态 | 数据代次、时间戳、PDO age、WKC | 新数据验收前保持 invalid/inhibit |

## 5. 恢复安全契约

- 链路掉线、WKC 不完整、DC monitor 错误/超限或 PDO 超龄时，立即撤销对应轴 permit 并锁存根因。
- link_up、online、OP 或 WKC 恢复任意单一事实都不等于可运行；必须重新核验 identity、ESM、PDO/DC、domain/WKC、PDO age、DS402 和 machine permit。
- 不使用保持的旧 PDO 伪装有效反馈，不补发链路中断期间缓存的 CSP 命令，不因网络恢复自动 Servo On。
- 新的 SDO startup 配置必须有来源、版本、目标、幂等性、重试规则和读回验收；未知或非幂等写入不得放入自动恢复。
- activation 后不在运行期随意改变 slave configuration；拓扑/身份变化要走受控配置生命周期。
- 输出映像失效时应采取什么驱动停止动作，需由机器级风险分析和台架试验确定；不能宣称把目标位置写零就安全。

## 6. 测试分层和通过条件

**Tier A — Unit/Fake adapter：** 验证 gate 状态机、timeout bookkeeping、单轴故障隔离、旧数据拒绝、permit 撤销和重新布防。此层不证明 EtherCAT 协议、Mailbox、从站 ESM 或 DC 行为。

**Tier B — Protocol SIL：** 使用行为可信的 EtherCAT 虚拟从站、已冻结 ESI/对象字典和故障注入控制器，验证帧、Mailbox/SDO、PDO、AL 状态、WKC 和 DC monitor 集成。当前 A3-E ESI 原件未取得，尚不具备型号级可信配置。

**Tier C/D — HIL/实机：** 验证真实驱动器断电恢复、AL 状态时间、SYNC0 抖动、驱动报警响应、机械停止及制动/安全链。当前没有连接设备，未执行。

最低通过条件为：每个故障可归因到具体 gate；任一 gate 失败时 permit 始终关闭；无自动 Servo On、无旧目标重放、无无效 PDO 使用；单轴失效不被 peer 的正常状态掩盖；恢复必须重走验收并经批准的 re-arm。具体 timeout、DC error、sample age、连续周期与 retry/backoff 数值必须有规范、厂商资料、测量或风险分析支撑。

## 7. 未关闭事项

- 目标 ESI XML、准确硬件/固件、Vendor/Product/Revision 与实际 PDO/DC 配置未取得。
- 目标 IgH 1.6.13 build 的 EC_HAVE_STATE_TIMEOUT、函数符号和 DC monitor 运行集成未验证。
- ST-01–ST-15 仅列入测试规格，尚未执行 fake adapter / protocol SIL / HIL。
- AL timeout、应用 deadline、DC synchrony、PDO age、retry/backoff 的项目阈值未批准。
- 真实从站掉电恢复、SDO startup 再应用、停止响应和机械结果未验证。

## 8. 来源

1. EtherLab IgH EtherCAT Master 1.6 slave_config.c API 页面（页面标示 1.6.13）：https://docs.etherlab.org/ethercat/1.6/doxygen/slave__config_8c.html，见来源台账 #1829。用于确认 ecrt_slave_config_state_timeout() 的签名、默认 ETG.2000 timeout、0 恢复默认值以及 activation 前调用要求。
2. EtherLab IgH EtherCAT Master 1.6 Application Interface：https://docs.etherlab.org/ethercat/1.6/doxygen/group__ApplicationInterface.html，页面当前显示 1.6.14，见来源台账 #1827。用于 DC reference/synchrony monitor、master/application-time、state timeout feature flag 等 API 语义；项目已记录运行环境为 1.6.13，须以目标头文件/库实测。
3. IgH API Usage：https://docs.etherlab.org/ethercat/1.6/doxygen/apiusage.html，说明配置接口须在 activation 前执行、activation 后不能修改 slave configuration。与来源台账 #1827 同属 EtherLab 1.6 官方 API 文档体系。

**审查边界：** 本轮仅完成公开 API 核对与测试规格设计；没有 A3-E 设备、ESI 原件、协议级虚拟从站或 HIL。没有 startup SDO 写入、真实 ESM 转换、PDO 运动输出、Servo On、机械停止或安全验证。
