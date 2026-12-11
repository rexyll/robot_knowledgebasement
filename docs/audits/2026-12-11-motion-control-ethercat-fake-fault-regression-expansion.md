# MotionControlAlgorithms EtherCAT fake IgH 故障回归测试扩展

- 日期：2026-12-11
- 关联知识页：《电机与驱动器》§18.9
- 代码仓库：rexyll/MotionControlAlgorithms
- 分支：dev
- Commit：`532e5eab47963ef898fc0ec8301e6afc973c9a54`
- 类型：既有真实 IgH adapter 的 fake C API 故障注入及回归测试

## 1. 本次变更

| 场景 | 新增/扩展测试 | 验证要点 |
| --- | --- | --- |
| ST-01 缺失从站绑定 | `RejectsBindingForMissingSlaveBeforePdoRegistration` | 拓扑仅发现 ring position 0，binding 指向 position 1；返回 ConstraintViolation，PDO 注册/激活不发生，生命周期留在 Discovered |
| ST-03 SDO 提交错误 | `FailedImmediateSdoSubmissionLeavesBackendSlotReusable` | fake 一次性注入读/写 request 提交返回错误；失败不占 slot，后续读写可复用 backend slot |
| ST-05 SAFE-OP 持续 | 扩展 `DoesNotConsumeDriveCommandWhenLinkScanOrSlaveStateIsUnhealthy` | 连续三次 reset 请求均成功但反馈仍为 SAFEOP 时不消费命令；只有 OP/operational 反馈出现后才接收 |

## 2. Fake API 修改

`tests/hardware/fake_igh_api.hpp` 新增 `fail_sdo_submission_at(request_index)`。
`tests/hardware/fake_igh_api.cpp` 增加一次性故障标志，并在 `ecrt_sdo_request_read/write` 返回前触发；故障消费一次后自动解除，不污染下一次请求。

本次没有改动生产 adapter 源码；验证的是现有 adapter 对错误和不完整状态的 fail-closed 行为。

## 3. 重要 API 语义边界

当前 `configure_sdo_profile()` 建立预分配的异步 SDO request 对象并设定超时；随后 `enqueue_sdo()/poll_sdo()` 在运行期提交/轮询请求。它不是 IgH 的 activation 前 startup SDO 配置登记接口。因此测试覆盖的是异步 Mailbox/SDO request 运行时通道，**不是** INIT/PRE-OP startup SDO 下载。

`retry_slave_configuration()` 调用 `ecrt_master_reset()`，请求 IgH master FSM 重试从站配置；其返回成功不等于从站已经进入 OP。adapter 通过后续 `ecrt_slave_config_state()` 状态读取报告 operational/AL 状态，命令消费仍受反馈门控。

当前 adapter 没有独立 ESM transition timeout API。上层 supervisor 应用时钟和项目级 timeout 策略尚未落地；本轮 SAFE-OP 三轮循环不是时间阈值，也不宣称测得从站状态转换超时。

## 4. CI

最终代码 commit 对应：
- CI #2836 / run ID `48792571383`
- EtherCAT IgH #1279 / run ID `48792571427`

最近一次查询两个 run 均为 in_progress，未显示失败结论。后续必须以 completed/conclusion 为准；当前不标记测试 PASS。

## 5. 限制

没有实际 Delta ASDA-A3-E 设备或 ESI 原件。没有真实 CoE Mailbox/SDO、AL 转换、DC 同步、PDO Servo On、HIL、实机或安全验证。ST-01 只验证配置引用不存在的 ring position；“发现清单缺一台未配置期望数量的设备”仍须应用提供期望拓扑。ST-03 是运行期异步 SDO，而不是 startup SDO。
