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