# EtherCAT AL 转换 deadline 监督器实现审计

日期：2026-12-11

## 1. 目标

为 EtherCAT 启动状态机的每条明确 AL transition 增加应用层单调时钟 deadline 观察能力，避免将 ecrt_master_reset() 返回成功误读为从站已经到达目标 AL state。该模块独立于真实 IgH adapter 和 StartupCoordinator。

## 2. 设计

新增 include/mca/hardware/ethercat_al_transition_monitor.hpp：EthercatAlTransitionMonitor<MaxSlaves>。固定容量、无动态分配；调用者提供开始和采样时间戳，统一使用同一个 monotonic clock domain。

每个 ring position 一次跟踪一个显式合法状态边，典型分段为 INIT→PRE-OP、PRE-OP→SAFE-OP、SAFE-OP→OP。上层负责在上一边 Reached 后 begin 下一边。begin() 通过 ethercat_al_transition_allowed() 验证合法边，并检查 timeout、时间戳与 deadline 加法溢出。

## 3. 结果语义

- Reached：只在 online、diagnostics_valid 且观察到目标 AL state 时返回；deadline 边界按 inclusive 规则处理。
- TimedOut：deadline 到达时仍在 from_state，或目标状态在 deadline 之后才观察到；诊断失效时也不能延长 deadline。
- SlaveOffline：有效诊断确认目标从站 offline。
- UnexpectedState：观察到的状态既非 from 也非 target，防止跳过/倒退状态被误认作成功。
- ClockRegression：观测时间小于 start 或先前采样时间。
- diagnostics_valid=false 时不把未知状态视为成功或离线，但持续记录当前时间并在 deadline 到达后超时。
终态 sticky，显式 reset 后才允许开启下一段；每个从站状态独立。该类只观察状态，不执行 IgH 调用，不负责安全策略或运动许可。

## 4. 单元测试

tests/hardware/ethercat_health_monitor_test.cpp 新增七组测试：Reached at inclusive deadline；源状态持续到 deadline；诊断 invalid 时不放行但期限照常；offline/unexpected state；非法边/时间加法溢出/并发重复 begin；单调时间回退与终态粘滞；多从站独立采样与阶段续接。

此测试源已在根 CMake 的 mca_core_tests source list 中，不需要新增 CMake target。

## 5. 提交和 CI

- 代码提交 8355e824fb96cfaedbaa8a2376e02c4283239f42，分支 MotionControlAlgorithms/dev。
- 前一提交 32908dfc2962b23109b18219aa8eaa5282ec0abf 的 IgH compile run 48795159380 已成功。
- 最终 HEAD 8355e824 的通用 CI run ID 48795798687 与 IgH compile run ID 48795798709：本报告生成时分别 pending / in_progress，尚不能标 PASS。

## 6. 未覆盖

未在真实 IgH 从站或 A3-E 驱动上执行 AL 转换。监视器尚未连接生产 StartupCoordinator、没有建立对 ecrt_slave_config_state_timeout 等 IgH API 的依赖，也不替代厂商/主站本身的 timeout。没有实际 SDO mailbox、Abort、DC、PDO、Servo On、运动、STO、HIL 或安全认证测试。

## 7. 后续边界测试与 CI 状态补记（2026-12-11）

### 新增测试

在 `tests/hardware/ethercat_health_monitor_test.cpp` 增加 `LateTargetStateCannotSatisfyExpiredTransition`，将 AL transition 测试从七项扩展为八项。测试时序为：begin 时间戳 100 ns、timeout 20 ns；119 ns 仍观测到源状态 INIT，121 ns 首次观测到目标 PRE-OP。断言结果必须是 `TimedOut`，但保留最后观测的目标状态和有效诊断标志。它与“目标恰好在 deadline 到达可接受”的测试组成边界两侧断言。

代码提交：`a8dce83f1df55259c6cb9233a23944193eaea565`，分支 `MotionControlAlgorithms/dev`。本次只修改测试文件，没有改变监视器生产逻辑。

### 最新工作流状态

- HEAD `8355e824` 的 IgH compile run `48795798709`：**success**，已完成 IgH 1.6.13 adapter、KickCAT SIL harness 及维护的 KickCAT tests。
- HEAD `8355e824` 的通用 CI run `48795798687`：最终 **cancelled**。benchmark job 成功，但 Linux 和 Windows jobs 被后续提交触发的并发策略取消，不能将这条 run 计为完整 CI 通过。
- 新 HEAD `a8dce83f` 的 IgH compile run `48796501143`：最近查询为 **in_progress**；当时处于依赖安装阶段。
- 新 HEAD `a8dce83f` 的通用 CI run `48796501175`：最近查询为 **in_progress**；Linux、Windows、benchmarks jobs 均已启动，尚无失败步骤。

工作流链接：
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48795798709
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48795798687
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48796501143
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48796501175

## 8. 未变更的架构边界

本次未在 MotionControlAlgorithms 中找到可直接挂接的统一 EtherCAT startup coordinator，因此没有创建臆测的协调器，也没有把 observer 改造成 AL transition command executor。后续集成前必须先确定真实的 startup orchestration owner、IgH diagnostics 读取入口、单调时钟来源、错误/复位传播路径和 permit sink；monitor 的 `Reached` 只能是下一阶段 gate 的必要输入之一，不等同于运动许可。

无 A3-E 实物、原始 ESI 或真实 EtherCAT 网络。没有真实 AL transition、CoE mailbox/SDO Abort、DC、PDO、DS402 Servo On、运动、STO、HIL 或机器级安全验证。


## 9. 终态槽位可被 begin 覆盖的问题及修复（2026-12-11）

### 问题

代码复核发现，原 `begin()` 对同一 ring position 的槽位仅拒绝 Pending 状态，却允许 Reached/TimedOut/SlaveOffline/UnexpectedState/ClockRegression 等终态被新 transition 直接覆盖。这与 monitor 约定“终态 sticky，显式 reset 后才能开启下一段”冲突；原阶段续接测试也直接 begin，没有覆盖 reset 门槛。

### 修复

提交 `345a7fe15dd8ee24f79cb9c58f2764623cf7bc9c`（`fix: require explicit reset between AL transition stages`），修改：
- `begin()` 发现同 ring position 已有占用槽位时统一返回 RuntimeError，不再区分 Pending 与终态，也不覆盖旧 snapshot。
- `TracksIndependentSlavesAndAllowsNextStage` 现先调用 `reset(0U)`，再开始下一阶段。
- 新增 `RequiresExplicitResetBeforeNextTransition`：验证 Reached 后直接 begin 被拒绝，显式 reset 后才允许 begin。
- 加上上一个补记中的 `LateTargetStateCannotSatisfyExpiredTransition`，AL monitor 测试从初始七项扩展为九项。未新增 CMake target。

### 当前 HEAD 与工作流状态

- 当前代码 HEAD：`345a7fe15dd8ee24f79cb9c58f2764623cf7bc9c`，分支 `MotionControlAlgorithms/dev`。
- 新 HEAD 通用 CI run `48796921579`、IgH compile run `48796921582`：最近查询为 **pending**，尚无 job 结果。
- 前一 HEAD `a8dce83f` 的 CI run `48796501175` 与 IgH compile run `48796501143`：最近查询仍为 **in_progress**，没有失败步骤；它们不是当前 HEAD 的最终验收。
- HEAD `8355e824` 的 IgH compile run `48795798709` 已 **success**；同 HEAD 通用 CI run `48795798687` 已 **cancelled**（benchmark job success，Linux/Windows jobs cancelled），不构成完整通用 CI 通过。

新 HEAD 工作流链接：
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48796921579
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48796921582

### 限制

没有在本环境执行本地编译。工作流 pending 不等于测试通过。没有真实从站或 A3-E 驱动器验证 AL 转换；monitor 仍未接入统一启动协调器、IgH FSM 控制或运动许可发布器；没有 SDO mailbox、DC、PDO、Servo On、运动、STO、HIL 或整机安全验证。


## 10. 多从站 AL 启动阶段聚合监督器（2026-12-11）

### 设计与实现

新增 `include/mca/hardware/ethercat_al_transition_stage_monitor.hpp`，类型 `EthercatAlTransitionStageMonitor<MaxSlaves>`。该层组合既有 per-slave 单调时钟 monitor，对一个固定参与者集合监督同一条合法 AL 状态边。

- `begin()` 固定参与 ring positions、from/target state、统一开始时间和 timeout；参与列表去重后才创建各从站 monitor。部分启动失败时回滚已创建槽位。
- `observe()` 每轮接收统一单调时间戳和按 ring position 标识的诊断样本。未知或重复 ring position 导致整批拒绝；缺失从站样本按 diagnostics invalid 处理，并仍推进 deadline。
- 阶段仅在所有参与者都 Reached 时 Reached；任何参与者出现 TimedOut/SlaveOffline/UnexpectedState/ClockRegression，整阶段 Failed，并锁存首个失败 ring/state。
- Reached/Failed 后显式 reset 才能开启下一阶段；Pending 不允许 reset。

### Adapter 桥接规则

当前 `EthercatIghAdapter::RuntimeHealth` 已提供 master_state_valid、scan_state_valid/progress、slave configured/state_valid/online/al_state 等诊断。外部协调器映射时应将 master/scan read 成功、扫描结束且从站数匹配、目标 slave 已配置且状态读取成功作为 diagnostics_valid 的前提；按 ring position 关联样本，并用 `decode_ethercat_al_state()` 解析 IgH AL 位掩码。不得使用 CiA 402 statusword、WKC 或 DC state 替代 AL state。

该聚合器仍未直接耦合 IgH adapter。外层负责周期调用、monotonic clock、每阶段 from/target 选择、Failed 恢复策略和是否进入下一阶段。它不是 AL command executor，也不生成 motion permit。

### 测试

新增五项测试：全从站到达才成功；缺失诊断不能完成并会超时；重复/未知样本整批拒绝；失败阶段须显式 reset；重复参与者在 begin 前拒绝。与单从站 monitor 测试共用既有 CMake test source。

提交：
- `d5ef25dcd7ddac424c46cb571289389965d49410` — 新增 stage monitor 与聚合测试。
- `e5e6b27846e48426ffceaadb6baf9eef1892efec` — 测试文件直接 include 新头文件和 `<array>`。

### CI 状态

- 最终 HEAD `e5e6b278` 普通 CI run `48798215225`：最近查询 **pending**。
- 最终 HEAD `e5e6b278` IgH compile run `48798215230`：最近查询 **in_progress**，当时位于依赖安装阶段，尚无失败步骤。
- 中间 HEAD `d5ef25dc` 的 run `48798076461` / `48798076436` 已被后续 commit 的 concurrency 策略取消，不能计为通过。

工作流：
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48798215225
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48798215230

### 验证限制

尚无本地编译记录，最终 HEAD CI 尚未通过。没有把 stage monitor 直接接入 adapter 或运行时启动协调器。无 A3-E 实物、ESI 原件、真实 AL 状态转换、CoE mailbox/SDO abort、DC、PDO、Servo On、运动、STO、HIL 或机器级安全验证。

## 11. RuntimeHealth 到 AL 阶段样本的桥接构造器（2026-12-11）

### 设计

新增 `include/mca/hardware/ethercat_al_stage_sample_builder.hpp`，提供模板 `build_ethercat_al_transition_stage_samples<MaxSlaves>()`。该纯函数式桥接器接收 RuntimeHealth 兼容结构、参与 ring position 数组和调用者的单调时间戳，生成 stage monitor 输入。头文件不直接依赖 IgH C API，因此可用普通核心测试编译。

全局快照可用条件：master 状态读取有效、scan 状态读取有效、scan 未进行中、scan_slave_count 与 runtime slave_count 匹配、scan_index 到达末尾、sequence 非零。全局条件不满足时给全部参与者输出 invalid sample，但保留调用者的 timestamp，允许 monitor deadline 继续推进。局部从站还必须 configured 且 state_valid；否则只将该从站样本设为 invalid。有效 offline 样本保留 `diagnostics_valid=true, online=false`，使 monitor 能区别“确知离线”与“诊断不可用”。AL raw 位掩码经 `decode_ethercat_al_state()` 解码；未知 AL 编码仍属有效读取，但由 transition monitor 以 UnexpectedState 处理。

participant 或 runtime slave ring 重复、计数越界、timestamp=0 等结构错误返回 InvalidArgument，输出保持不变。成功输出按参与 ring 列表排序，不依赖 RuntimeHealth slaves 顺序。

### 测试

新增五项桥接测试：
- 乱序 RuntimeHealth 仍按 ring position 正确映射；
- master 无效、scan 未完成或 sequence=0 时全体样本 invalid；
- 未配置/读取失败只影响对应从站；
- offline 与 Unknown AL 状态显式保留；
- participant/runtime ring 重复时整批拒绝且输出不变。

代码提交：
- `b6d05d03830143bf1263e01965ecb6798d32e417` — 新增桥接头和测试。
- `dc251d4f3dd260dad9fed3a6be3eee07b807e442` — 测试源直接包含桥接头。
- `1b53a40bfa1df8e7fcb898d9e88deddbcbab721d` — sequence=0 生成 invalid samples，继续推动 deadline 而非返回输入错误。

均位于 `MotionControlAlgorithms/dev`。桥接尚未在生产循环中调用；没有依赖真实 adapter 实例的端到端测试或真实 EtherCAT 数据。

### CI 状态

- HEAD `e5e6b278` 的 IgH compile run `48798215230` 已 **success**；普通 CI run `48798215225` 最终 **cancelled**，其中 Linux 与 benchmark job success，Windows job cancelled。
- 中间 HEAD `dc251d4f` 的 CI `48799710335` 与 IgH compile `48799710351` 因后续提交触发 concurrency 策略取消，不能标为通过。
- 最新 HEAD `1b53a40b` 的普通 CI run `48799849685` 和 IgH compile run `48799849627` 最近查询均为 **in_progress**，没有失败步骤；这两条工作流尚未完成最终验收。

当前 workflow：
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48799849685
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48799849627

### 未覆盖与下一步

没有本地构建记录。桥接单测使用结构等价 fixture，并非真实 EthercatIghAdapter RuntimeHealth 实例。后续应为真实 adapter RuntimeHealth 类型增加 compile-time/adapter fake 集成测试，再由 startup owner 调用 builder + stage monitor，并验证跨周期 snapshot 一致性、clock domain、reset/failure recovery 和启动 gate 消费语义。仍无 A3-E 原件 ESI、实物、真实 AL transition、CoE mailbox/SDO Abort、DC/PDO、Servo On、运动、STO、HIL 或机器级安全验证。

## 12. 真实 Adapter RuntimeHealth 类型编译契约测试（2026-12-11）

为避免只以测试 fixture 证明字段形状兼容，在 `tests/hardware/ethercat_igh_fake_api_test.cpp` 中增加 `MapsAdapterRuntimeHealthTypeToAlStageSamples`，直接实例化 `Adapter::RuntimeHealth`（来自 `EthercatIghAdapter<16U,4U,128U>`），填入 master/scan、sequence、两个 `SlaveRuntimeHealth` 记录，然后调用 `build_ethercat_al_transition_stage_samples()`。测试验证 ring 顺序映射而不是数组序映射，并验证 offline 与 AL 位掩码解码。

提交：
- `a29d31d33a9772dbab54f664b0e2e3844e92dc8d` — 增加真实 adapter 嵌套类型的 builder 测试。
- `bb91b52629e10de0d0f0362b59a271f69198a1d7` — 直接限定 bridge 函数和 AL 类型命名空间。

这属于 IgH fake test target 的类型/编译集成覆盖，但 RuntimeHealth 是人工构造的值，不是从适配器周期方法得到的真实 snapshot；没有自动调用 adapter 或真实设备。

### CI 状态

HEAD `bb91b526`：
- 通用 CI run `48800367550`：**in_progress**，Linux、Windows、benchmarks jobs 均已启动；最近查询无失败步骤。
- IgH 1.6.13 compile run `48800367530`：**in_progress**，依赖安装阶段；最近查询无失败步骤。

链接：
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48800367550
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48800367530

前一 HEAD `a29d31d3` 的 run `48800302304` / `48800302092` 因后续命名空间修正提交触发 concurrency 后被取消，不记作通过。更早的 e5e6b278 IgH compile run 48798215230 已成功，但不能替代当前 HEAD 的 builder 与 adapter 类型测试。

### 未覆盖与下一步

没有本地 build/test 记录。桥接单测使用结构等价 fixture，并非真实 EthercatIghAdapter RuntimeHealth 实例。后续应为真实 adapter RuntimeHealth 类型增加 compile-time/adapter fake 集成测试，再由 startup owner 调用 builder + stage monitor，并验证跨周期 snapshot 一致性、clock domain、reset/failure recovery 和启动 gate 消费语义。仍无 A3-E 原件 ESI、实物、真实 AL transition、CoE mailbox/SDO Abort、DC/PDO、Servo On、运动、STO、HIL 或机器级安全验证。

## 13. 由 fake adapter receive_process() 生成 RuntimeHealth 的桥接测试（2026-12-11）

将 §12 的人工构造 `Adapter::RuntimeHealth` 类型测试强化为 adapter fake 运行路径：

- 测试 `BuildsAlSamplesFromRuntimeHealthAfterReceiveProcess` 使用既有 `activate_with_two_slaves()` 建立双从站 fake IgH adapter。
- fake 从站状态分别设为 ring 0 online/SAFE-OP、ring 1 offline/PRE-OP。
- 调用 `adapter.receive_process()` 并读取其 `adapter.runtime_health()`，先确认快照 valid。
- 将参与者顺序设成 ring 1、ring 0，调用 `build_ethercat_al_transition_stage_samples()`，验证输出按参与者 ring 排序而非 runtime slaves 数组顺序。
- offline 从站仍必须是 diagnostics_valid=true、online=false；有效状态解码保持 PRE-OP。另一个从站输出 online=true、SAFE-OP。
- 最后调用 `queue_send()` 完成当前 adapter cycle 并 shutdown。

代码提交：`474b6b89e9989515f238625b4220b515eee7134c`，分支 `MotionControlAlgorithms/dev`。

该测试实际覆盖 fake API 返回的 master state、scan progress、slave config state 到 RuntimeHealth 再到 AL stage samples 的数据通路。它没有真实适配器设备、物理总线或真实 EtherCAT 从站参与，不验证协议状态变化、DC、SDO mailbox、PDO 运动或驱动安全功能。

### 最终 HEAD CI 快照

HEAD `474b6b89`：
- 通用 CI run `48800742042`：最近查询 **pending**。
- IgH compile run `48800741979`：最近查询 **queued**。
- 没有最终 HEAD job 结果，不能将这条测试计为 PASS。

链接：
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48800742042
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48800741979

后续需等待最终 HEAD 的 Linux/Windows/core tests 和 IgH fake target 均完成，再回填验收状态。

## 14. RuntimeHealth 桥接与阶段聚合器端到端 fake 测试（2026-12-11）

在 `BuildsAlSamplesFromRuntimeHealthAfterReceiveProcess` 中，把 adapter RuntimeHealth 读取结果继续输入 `EthercatAlTransitionStageMonitor<16U>`，增加 stage 级断言。设置 ring 0 为 online/SAFE-OP、ring 1 为 offline/PRE-OP，阶段目标为 PRE-OP→SAFE-OP：
- ring 0 必须贡献一个 Reached；
- ring 1 必须贡献一个 SlaveOffline；
- 阶段结果必须为 Failed；
- reached_count=1、failed_count=1，first_failure_ring_position=1，first_failure_state=SlaveOffline。

代码提交：`c5503a8c609e3681683319009b51493b921d96cc`，分支 MotionControlAlgorithms/dev。

这一项测试覆盖 fake API → adapter receive_process() → RuntimeHealth → AL stage sample builder → stage monitor 的完整软件路径。它只验证上层对诊断数据的聚合语义，不执行 AL 状态变更命令；fake 状态值是测试注入，不是实际从站响应。

### 最终 HEAD CI

HEAD `c5503a8c`：
- 普通 CI run `48801025644`：最近查询 **pending**。
- IgH 1.6.13 compile run `48801025598`：最近查询 **pending**。
- 两条工作流尚无 job 结果；不能把新端到端用例标为 PASS。

链接：
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48801025644
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48801025598

依然没有真实从站、Delta A3-E 驱动器、物理 EtherCAT 总线、ESI 原件、实际 ESM 变化、PDO 运动输出、Servo On、STO、HIL 或机器安全验证。

## 15. 多从站阶段诊断门槛与组合边界测试（2026-12-11）

### Builder 的全局链路完整性门槛

在 `build_ethercat_al_transition_stage_samples()` 中增加：
- `runtime.link_up == true`；
- `runtime.slaves_responding == runtime.slave_count`。

之前只验证 master state read 成功，可能在 master 已报告 link down 或响应从站不足时仍使用缓存/残留的 slave AL state。现在这两种情况均让所有参与者样本 invalid，而不是把 stale SAFE-OP / OP 数据当作 transition 成功。无效样本仍带调用者的统一单调时间戳，stage monitor 继续 deadline 监督，最终超时失败。局部 confirmed-offline 仍需要在全局快照可信的前提下由对应 slave diagnostics 显式标出。

### 新增组合测试

- `RecoversFromTransientInvalidDiagnosticsBeforeDeadline`：参与者诊断短暂失效但在 deadline 前恢复，验证阶段可从 Pending 恢复为 Reached，已完成的单站状态保持 sticky。
- `ClockRegressionFailsEveryParticipantClosed`：统一 monotonic timestamp 回退，让全部参与从站记录 ClockRegression，整阶段 Failed。
- Builder 原有全局 invalid 测试增补 link_down 和 slaves_responding mismatch。
- `CompletesAlStageOnlyWhenEverySlaveReachesTarget`：双 fake 从站均达到 SAFE-OP，验证全体到达才 Reached。
- `IncompleteScanCannotSatisfyAlStageAndEventuallyTimesOut`：fake scan 持续 in progress，AL 位掩码即使显示 SAFE-OP 也不接受，deadline 后整阶段 TimedOut/Failed。

### 提交与 CI

代码 commit：`879702e21621310b899ac2515d0aaf466b860175`，分支 `MotionControlAlgorithms/dev`。

此前 HEAD `c5503a8c` 的 IgH compile run `48801025598` 已 success；同 HEAD 通用 CI `48801025644` 最终 cancelled（benchmarks success，Linux/Windows jobs cancelled）。

当前 HEAD `879702e2`：
- CI run `48801588507`：最近查询 in_progress，Linux/Windows/benchmarks 已启动；
- IgH compile run `48801588478`：最近查询 in_progress，KickCAT core build 中；
- 最近查询无失败步骤，最终结果待结束。

链接：
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48801588507
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48801588478

### 限制

没有本地编译记录；最终 HEAD CI 未结束。Fake adapter 的 link/scanning/slave AL 都是模拟数据；没有真实 EtherCAT 物理链路、真实状态变更、A3-E、ESI、mailbox/SDO、DC/PDO、Servo On、CSP 运动、STO 或 HIL 安全证据。

## 16. 修正 responder-count 门槛，保留单站 offline 证据（2026-12-11）

### 发现的问题

§15 曾将 `runtime.slaves_responding == runtime.slave_count` 加入全局 diagnostics valid 条件。复核后发现，这会在一台从站掉线时同时使所有参与站的诊断无效，抹掉 `ecrt_slave_config_state()` 已明确读取到的单站 `online=false`，使本应定位为 SlaveOffline 的情况被退化成多个站同时 TimedOut。

### 修正

提交 `9a5656e8516e7246507c23c2dfa494f58faead8e`：
- 删除 responder-count 全等式 gate；
- 保留 master_state_valid、link_up、scan_state_valid、scan 完整、sequence 和拓扑 count 等全局可信条件；
- master link up 且全局扫描完成时，按每站 configured/state_valid 独立判断；response count 减少仅作为全局总线健康信号，不抹掉成功读取的单站 online/AL 状态；
- 新增 `RetainsPerSlaveOfflineEvidenceWhenResponderCountDrops` builder 测试；
- 修改 fake adapter 端到端 offline 测试：master 只报告 1 个 responding slave，仍由 ring 1 的有效 slave state read 精确识别 offline，阶段归因为 SlaveOffline。

§18.18 中“响应从站数不一致时所有样本 invalid”的规则由本节 supersede。Master link down 仍使所有样本 invalid，避免利用 link-down 时的旧 AL 状态。

### CI 状态

最终 HEAD `9a5656e8`：
- 普通 CI run `48802091842`：最近查询 **queued**，Linux 与 benchmark jobs 已进入 setup，Windows queued。
- IgH compile run `48802091597`：最近查询 **in_progress**，已完成 pinned KickCAT 前置编译步骤，正在编译多从站 SIL harness。
- 尚无失败步骤，但最新提交没有最终验证结果。

链接：
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48802091842
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48802091597

前一 HEAD `879702e2` 的 IgH compile run `48801588478` 已 success；普通 CI run `48801588507` 被后续提交触发并发策略取消，各 job 已有部分成功步骤但不构成整体验收。

无本地 build 记录；fake data 不等同真实 EtherCAT；无 A3-E、原厂 ESI、真实 AL/SDO/PDO/DC/Servo On/运动/STO/HIL 或安全验证。

## 17. 三阶段 EtherCAT AL startup sequence monitor（2026-12-11）

### 生命周期策略

新增 EthercatAlStartupSequenceMonitor<MaxSlaves>，固定管理三个独立 AL 边：
- INIT→PRE-OP；
- PRE-OP→SAFE-OP；
- SAFE-OP→OP。

状态为 Idle、Pending、StageReached、Complete、Failed。每阶段仍由已有 multi-slave stage monitor 聚合，只有全部参与站 Reached 才能达到 StageReached；最终 OP 阶段全部 Reached 才 Complete。不得从 Pending 直接跳到下一阶段，也不得在 Failed 后继续推进。中间阶段需要外部 owner 显式调用 begin_next_stage()；该方法仅开启下一段观察 deadline，不发 IgH 命令。外部 owner 负责发起协议动作并与统一 monotonic clock 对齐。

### 跨阶段时钟与恢复闭锁

记录上阶段最后有效观测时间；下一阶段开始时间早于该值时整序列 Failed，first failure 为 ClockRegression。

恢复接口由无参数 reset 收紧为 reset_after_external_recovery(samples, sample_count, timestamp_ns)。仅接受精确覆盖参与站集合的样本：无重复/未知 ring、diagnostics_valid、online、AL=INIT，并且时间戳不回退。建议样本来自 RuntimeHealth builder，以确保 link/scan 快照有效。这个接口只验证外部恢复后的观测证据并清除 monitor 记账；不会发出恢复动作，也不能替代安全许可。

### 测试

- AdvancesOnlyThroughExplicitOrderedStages：按 INIT→PREOP→SAFEOP→OP 到 Complete。
- RejectsSkipWhilePendingAndAfterFailure：禁止 Pending 越级；Failed 后仅在全部从站有效在线且处于 INIT 时复位。
- RejectsClockRegressionBetweenStages：跨 stage 时间回退时锁存失败。

代码变更已进入 MotionControlAlgorithms/dev：
- e1975294 初始顺序监督；
- 6c6ddf3e 使用类型化 deadline overflow 检查；
- ee3d488f 校验恢复后的全体 INIT 样本；
- 39e6bec5 更新恢复契约说明；
- 98207945 为当前整合 HEAD，并包含 telemetry 测试启动握手修复。

## 18. 普通 CI telemetry 测试竞态修复

Linux job 的历史失败已从日志确认：
1. HEAD 6c6ddf3e：固定 sleep 60ms 后发 SIGTERM，Python collector 偶尔尚未安装 handler，退出码为 -15；95 项中仅该项失败。
2. HEAD 150920bf：第一次就绪握手补丁引用未定义的 host_path/process_path，造成 NameError。
3. HEAD 98207945：改为等待临时目录中 host.csv 与 process.csv 出现。collector 在创建文件前已安装 SIGTERM handler。当前修复已提交，等待 CI 复验。

当前 HEAD 98207945 的 Actions：
- 普通 CI 48804447031：最近查询 in_progress；
- IgH compile 48804447101：最近查询 in_progress；
- 尚无最终 PASS 结论。

链接：
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48804447031
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48804447101

之前 HEAD 9a5656e8 的 IgH compile run 48802091597 为 success；该 HEAD 普通 CI 48802091842 被后续提交取消。普通 CI Linux 的历史失败是测试信号时序/变量名问题，目前等待最新 run 验证，不能将未完成运行标绿。

无本地 build 结果，无真实 EtherCAT/A3-E/HIL/运动/安全证据。

## 19. RuntimeHealth 到三阶段 AL sequence 的 fake adapter 端到端集成（2026-12-11）

### 端到端数据路径

新增 `EthercatIghFakeApi.ObservesOrderedAlStartupSequenceFromRuntimeHealth`：
- 对两个 fake slave 先注入 PRE-OP，执行 adapter.receive_process()；
- 读取实际 Adapter::RuntimeHealth 类型，使用 builder 映射到 startup sequence participants；
- observe 后应为 INIT→PRE-OP StageReached；
- 再注入两站 SAFE-OP，执行 receive_process/builder/observe，期望 PRE-OP→SAFE-OP StageReached；
- 再注入两站 OP，执行第三次接收与监督，期望 SAFE-OP→OP 后整体 Complete，reached_count=2；
- 各周期 queue_send 并正常 shutdown。

这里的外部协议请求只由 fake 测试直接注入预期 AL 值来模拟；序列 monitor 不调用 ecrt master/slave state request API，也不授予 Servo On/运动许可。

### Fake adapter fixture 失败与修正

HEAD `98207945` 的普通 CI Linux CTest 执行 921 项时，有 3 项 fake adapter 集成测试失败。日志显示失败均在 `activate_with_two_slaves(adapter)`，根因是这些新增用例使用 Adapter 默认构造配置，而共享 fixture 要求显式有效周期。既有通过用例均配置 `cycle_time_ns=1'000'000U`。提交 `3cf366f755d64f5e1dacec3117fbe21994ea49d9` 已为四个端到端用例统一补上周期配置。

HEAD `98207945` 的 IgH compile run `48804447101` success；普通 CI `48804447031` 的 Linux job 有 3 项失败，benchmark job success，Windows 被后续版本取消。三项失败的原因已从日志定位为 fixture 初始化，不是 AL stage 纯逻辑失败。

当前 HEAD `3cf366f7`：
- 普通 CI `48805959956`：最近查询 in_progress；
- IgH compile `48805959891`：最近查询 in_progress；
- 尚无最终结论，必须等待这一 HEAD 的完整 job 结果。

链接：
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48805959956
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48805959891

无本地编译证据、无真实 EtherCAT/A3-E/ESI/HIL/Servo On/运动/STO/安全验证。

## 20. AL startup 失败恢复的新鲜证据与端到端验证（2026-12-11）

### 恢复观测时间戳

将 `reset_after_external_recovery()` 的时间约束从“不得早于最后观测”收紧为“必须严格晚于最后观测”。同一个时间戳不能作为失败之后的新恢复证据。纯逻辑测试现在覆盖 timestamp 等于 last observed 时间时 InvalidArgument，严格较新的时间戳才可以继续复位。

### Fake-IgH 恢复路径

新增 `RequiresRuntimeHealthProofBeforeResettingFailedStartupSequence`：
- 两站 startup monitor 从 INIT→PRE-OP 启动；
- fake 设置 ring 0 online/PRE-OP，ring 1 offline/INIT；
- 由 adapter.receive_process() 得到 RuntimeHealth，经 builder 构建样本，sequence 必须 Failed，first failure ring=1；
- 失败样本不能用于 reset（ConstraintViolation）；
- fake 外部恢复后将所有参与站设 online/INIT，再调用 receive_process() 和 builder；
- 只有覆盖全部参与站、online、INIT、diagnostics_valid 的新样本且 timestamp 严格更新，才能 reset 并重新 begin。

这只是从 Adapter::RuntimeHealth 到监督器的 fake 软件验证，不是设备恢复或真实 AL 控制。

### 最新提交与 CI

最新代码 HEAD `544f85d2deccb8bf3bec94cc4acfc0601261e9a2`：
- 普通 CI run `48806517855`：最近查询 pending；
- IgH compile run `48806517754`：最近查询 in_progress。

此前 HEAD `3cf366f7` 的 IgH compile `48805959891` success；普通 CI `48805959956` 最近查询 in_progress。HEAD `98207945` 普通 CI 的 3 个 fake adapter 用例因为 adapter 默认周期配置非法而失败，已在 `3cf366f7` 为四个用例统一显式配置 `cycle_time_ns=1'000'000U`。

链接：
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48806517855
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48806517754

无本地构建记录；无真实 A3-E/ESI/EtherCAT 物理状态转换、Servo On、运动、STO、HIL 或安全验证。

## 21. 对齐 IgH 1.6 master FSM 并配置逐边 AL timeout（2026-12-11）

### API 语义修正

已核对 EtherLab IgH EtherCAT Application Interface 1.6 Doxygen：
- `ecrt_master_activate()` 将已配置的 master/slave configuration 交给 IgH master state machine 应用；
- `ecrt_master_state()` 和 `ecrt_slave_config_state()` 只读取 global/per-slave 状态；从站状态由 master FSM 更新，可能滞后数个周期；
- 该 API reference 没有列出由 app 逐边请求 AL state 的 `ecrt_master_state_request()` 方法。

因此 sequence monitor 不再宣称外部 owner 每段都必须向 IgH 发一条 AL request。它是只读阶段观察器；IgH master FSM 在 activation 后应用配置和推进状态。sequence monitor 只在观察到上一段目标后开启下一阶段观察窗口。

参考：
- https://docs.etherlab.org/ethercat/1.6/doxygen/group__ApplicationInterface.html
- https://docs.etherlab.org/ethercat/1.6/doxygen/ecrt_8h_source.html

### IgH 每边 AL timeout 配置

在 Adapter::Config 新增 `AlStateTransitionTimeouts`，字段为 INIT→PREOP、PREOP→SAFEOP、SAFEOP→OP 三段毫秒 timeout，零值保留 IgH 默认。实现使用 `EC_HAVE_STATE_TIMEOUT` 和 `ecrt_slave_config_state_timeout()`，该 API 要求在 non-RT、`ecrt_master_activate()` 前配置，且 timeout=0 会恢复默认值。

所有 adapter 新建的 slave config 路径都调用该 helper：PDO binding、mapping-only、startup-SDO-only。非零参数但能力宏缺失时返回 ConstraintViolation；注册任意 edge timeout 失败则回滚配置，不 activate master。

Fake API 现有调用记录和失败注入测试验证：
- 两个 PDO slave config 共注册 6 次逐边 timeout，AL state edge 与 ms 值逐一比对；
- 任意设置失败后不调用 activate 并释放 master；
- startup-SDO-only ring 1 也获得 timeout，确保没有 PDO binding 不会绕过设置。

提交：
- `c6de902271583cee6120d17adc1d9c0aa76e0f59`：adapter + fake interface + positive/failure cases。
- `cef2c3b2a0fa6b81a6b32472d4da50fc05285d4e`：startup-SDO-only coverage。

### CI 状态

- HEAD `c6de9022` IgH 1.6.13 compile run `48808835711`：success；普通 CI `48808835759` 被后续 SDO-only test commit 取消。
- 当前 HEAD `cef2c3b2` 普通 CI `48809509479` 与 IgH compile `48809509416` 均最近查询 in_progress；尚无最终结果。

链接：
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48809509479
- https://github.com/rexyll/MotionControlAlgorithms/actions/runs/48809509416

编译成功不代表物理 AL transition 通过。无本地 build、A3-E 实机、原厂 ESI、物理 EtherCAT、AL/SDO/DC/PDO、Servo On、运动、STO、HIL 或安全测试证据。

## 22. 快速 AL 状态推进导致中间态漏采的处理（2026-12-11）

IgH master FSM 在 activation 后独立推进 AL 状态；应用只能周期性读取 master/slave 状态快照。如果采样间隔内状态从 INIT 快速推进到 SAFE-OP，或者从 PRE-OP 推进到 OP，单次快照无法还原 PRE-OP/SAFE-OP 的发生时刻，也不能证明被漏采的边在 deadline 内完成。

在 EthercatAlTransitionMonitor 中新增 IntermediateStateNotObserved：
- INIT→PRE-OP 阶段看到 SAFE-OP/OP；
- PRE-OP→SAFE-OP 阶段看到 OP；
以上均 fail-closed，不能自动推断中间边成功。
- 反向状态、AL Error 等仍为 UnexpectedState。
- 目标状态仍按原 deadline 规则判断；目标迟到仍为 TimedOut。

新增测试覆盖 INIT→PRE-OP 直接看到 SAFE-OP、PRE-OP→SAFE-OP 直接看到 OP，并保留 SAFE-OP→OP 看到 PRE-OP 的 UnexpectedState 回归断言。

提交：f3f276039a9907082fd77a145cf48bf7cd2d2408。

CI：新 HEAD f3f27603 普通 CI 48810810639 pending，IgH compile 48810810753 in_progress；尚无结论。旧 HEAD cef2c3b2 IgH compile 成功，普通 CI benchmarks 成功但 Linux 被新提交取消、Windows 尚在收尾，不能认定整体通过。

此方案是保守的诊断分类，不是对实际 AL transition 时间的恢复。要严格验证每条边的 deadline，需要更高频/事件化且有时间戳的状态证据；周期快照不能反推出未观察到的历史。没有本地构建、A3-E 实机、物理总线、HIL、Servo On、运动或安全证据。

## 23. 启动序列监督器注释与 IgH FSM 所有权一致性修正（2026-12-11）

代码复核发现 \`EthercatAlStartupSequenceMonitor\` 的类注释仍称 external startup owner 必须 initiate each AL transition。此说法已与 IgH 1.6 master FSM 所有权不一致。修正后明确：IgH 在 activation 后应用配置并推进 AL 状态；monitor 只在上一条边已观测 Reached 后由 \`begin_next_stage()\` 开启下一条观察窗口，不发送 AL request、不执行 recovery、不授予 CiA 402/motion permit。reset_after_external_recovery 仍需调用方提供所有参与者 online + INIT 的样本证据。

提交：\`fbb4aa5ace904784fb2a691914653413203be054\`，仅注释修正，无运行逻辑变化。

验证快照：AL 漏采实现 IgH 1.6.13 run \`48810810753\` success；普通 CI run \`48810810639\` benchmarks success，Linux/Windows 仍 in_progress，且此 run 不覆盖后续注释修正 HEAD。等待最新 HEAD CI。

## 24. AL 快照时间戳语义与内部 timeout 分层（2026-12-11）

基于 IgH 官方文档与 1.6 FSM 源码复核：
- \`ecrt_slave_config_state()\` 是 \`master_op,rt_safe\` API，但其状态由 master FSM 更新，可能滞后几个周期；没有返回 AL transition event timestamp。
- \`ecrt_domain_process()\` 后可调用 \`ecrt_domain_state()\` 监控实时 process-data exchange。域健康与 AL 状态应分别观察。
- \`ecrt_slave_config_state_timeout()\` 在 activation 前设置，属于 IgH 内部状态边 timeout；FSM 从配置查找 timeout，无配置时使用 ETG 默认值。应用层单调时钟 monitor 是观察快照的 deadline，不应冒充 IgH 真实 AL 转换计时。

代码契约建议：调用方在读取 runtime_health 快照后立即采样 monotonic time；begin/observe 使用同一 clock domain；记录 cycle sequence 与 sample timestamp；明确 Reached 是“此观察时刻快照报告目标状态”，TimedOut 是“deadline 后仍未观察到目标”，两者均不等于硬件转换事件时间。

官方资料：IgH EtherCAT Master 1.6.13 Application Interface 的 ecrt_slave_config_state/ecrt_domain_process/ecrt_domain_state 说明；1.6.14 fsm_change.c 的 timeout 选择实现。

最新代码 HEAD fbb4aa5a：IgH 1.6.13 run 48811770583 success；普通 CI 48811770539 benchmarks success，Linux/Windows in_progress。此节点为文档/契约澄清，无运行时代码变更，无真实 A3-E/物理总线/HIL 证据。
