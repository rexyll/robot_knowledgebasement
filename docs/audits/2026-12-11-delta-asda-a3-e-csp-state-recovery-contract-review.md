# 台达 ASDA-A3-E CiA 402 / CSP 状态门控与通信恢复契约审查

- 审查日期：2026-12-11
- 关联知识页：《电机与驱动器》§12–§14
- 关联章节任务：04-03 / 04-04
- 风险类别：P1（驱动使能、周期位置控制、通信故障与恢复）
- 审查类型：Delta ASDA-A3 EtherCAT 手册级接口语义审查 + IgH 1.6 Application Interface 状态 API 核对
- 当前结论：**已形成主站分层状态模型与 CSP/恢复状态契约；具体设备硬件/固件、ESI、 PDO 和真实故障响应尚未验证。**

## 1. 审查目的

前两轮建立了 A3-E 的 EtherCAT/CoE/ESM/CiA 402 接口画像、对象单位/电子齿轮和 IgH PDO 映像注册约束。本轮聚焦主站状态逻辑：

- EtherCAT OP 与 CiA 402 Operation enabled 的差别；
- CSP 目标位置、内部插补需求和实际位置的语义；
- 跟随误差和通信超时的产品诊断行为；
- IgH master/slave/domain API 提供的状态观测维度；
- link/ESM/PDO/drive 恢复后为什么仍需单独 re-arm。

本报告是控制软件架构/测试设计文件，不是操作指引、状态机自动调试脚本或机器安全需求规格。

## 2. 驱动器状态机与总线状态分离

Delta 手册将 ESM EtherCAT INIT/PRE-OP/SAFE-OP/OP 和 CiA 402 驱动器状态机分别描述。ESM OP 仅意味着从站进入 EtherCAT Operational；它不等于 6041h 已显示 Operation enabled，也不意味着轴已取得机器人应用的运动许可。

Delta 手册 CSP 示例的状态转换命令为：
- Shutdown：Controlword 0x0006；
- Switch on：Controlword 0x0007；
- Enable operation：Controlword 0x000F。

该顺序仅为制造商示例的状态机命令，不是可以在启动流程中不看状态字而连续盲写的命令脚本。应根据 6041h 当前状态和允许转换来控制，并把 fault/quick stop/switch on disabled 分别处理。Fault reset 使用 Controlword bit 7 的上升沿；只有确认故障起因已经消除后才可进入经过审批的复位流程。

6041h 的 bit 0–6 描述驱动状态机；bit 12/13 的定义会随 PP/PV/PT/Homing/CSP/CSV/CST 模式改变，不可在不同 mode 间套用同一通用位语义。6060h 是模式命令，6061h 是模式显示，二者需要分别读取和校验。

## 3. CSP 命令与反馈链

Delta 手册 13.3.5 对 CSP 的描述：控制器规划运动路径，并周期性发送 PDO；每个 PDO 周期同时发送目标位置 607Ah 与 Controlword 6040h。速度偏置 60B1h 与转矩偏置 60B2h 可作前馈使用。

主要对象链：
- 6060h 请求 CSP = 8；6061h 应显示实际模式。
- 607Ah 是 PUU 目标位置。
- 6062h 是伺服内部插补器计算的位置需求，6064h 是实际位置反馈。
- 60F4h 跟随误差为 6062h 与 6064h 之间的差值。
- 6065h Following error window 超限会触发 AL009；手册列出的默认值 50,331,648 PUU 只是产品参数表默认值，不是机器人轴工程验收阈值。

驱动器 AL009 和上层轨迹 tracking error 属于两个不同层次的监视量。上层仍需检测轨迹计算时基、PDO 更新时延、目标跳变、实际反馈新鲜度和轴机械侧误差。

## 4. Quick Stop / Shutdown 的边界

手册列出 6085h Quick stop deceleration 和 605Bh Shutdown option code。手册对 605Bh 的说明：值为 0 时 Servo Off 下动态制动器不动作，电机自由运行，机器仅依靠摩擦停止；值为 -1 时动态制动器参与。该说明是产品行为语义，不构成功能安全认证或机器级停止性能保证。

Quick Stop 请求、驱动 Servo Off、动态制动、机械保持、STO 和机器急停必须分别建模。通信报警 AL180/AL3E3 不会自动证明其中任何一个功能按项目要求动作。

## 5. IgH Master 1.6 状态观测模型

EtherLab IgH Application Interface 文档提供不同层级的状态 API：

| API / 结构 | 主要观测 | 重要限制 |
| --- | --- | --- |
| ecrt_master_state / ec_master_state_t | slaves_responding、al_states、link_up | 全局聚合；link_up 只表明至少一个 Ethernet link up |
| ecrt_slave_config_state / ec_slave_config_state_t | online、operational、al_state | 针对指定 slave configuration；al_state 取 1/2/4/8 表示 INIT/PREOP/SAFEOP/OP |
| ecrt_domain_state / ec_domain_state_t | working_counter、wc_state | domain 过程数据交换状态 |
| ecrt_domain_process | 评估收到 datagram 的 WKC | 必须在 master_receive 处理后调用，domain_state 才反映最近一次过程数据交换 |

wc_state:
- EC_WC_ZERO：没有注册过程数据交换；
- EC_WC_INCOMPLETE：只有部分注册的过程数据完成交换；
- EC_WC_COMPLETE：所有注册的过程数据完成交换。

注意：slave configuration operational 与 domain WC complete 不是相同量；master link up 也不意味着所有从站在线。应用应为每个目标轴同时记录这些信息，并基于配置的预期 WKC 和数据新鲜度判断是否可用。恢复稳定门槛（例如要求多少个连续周期 complete）应是项目参数并经过 SIL/HIL 验证，不能从 API 自身推断固定周期数。

## 6. 通信故障后的恢复策略

推荐的软件状态序列：

1. **DATA_INVALID**：link/ESM/slave/domain 数据中任一必需条件失败，反馈标记 stale，停止正常轨迹推进并进入项目定义的故障响应；不再使用旧的 PDO 快照作为新目标依据。
2. **BUS_RECOVERING**：物理链路/从站重新上线后，核对 identity、ESM、PDO assignment 和 domain WC；连续交换稳定性达到工程门槛后才进入下一阶段。
3. **DRIVE_RECONCILIATION**：读取 6041h、603Fh、6061h、位置反馈和实际报警，确认驱动器状态而非仅看 EtherCAT OP。
4. **REARM_REQUIRED**：明确故障原因已消除，协调实际位置、轴坐标、homing/reference、限位、机械抱闸、轨迹规划器和上层 permit。
5. **HEALTHY**：需要单独的上层授权后再接收新的 CSP 轨迹；不得自动重放链路中断前的旧目标。

这是一项控制软件设计契约；它没有决定通信丢失时电机的物理停止方式。实际动作取决于 P3.022、6085h、605Bh、制动器、机械负载、外力和机器安全系统，必须通过准确设备配置和受控测试验证。

## 7. 建议的 SIL 失效矩阵

| 场景 | 模拟输入 | 应验证的控制软件行为 |
| --- | --- | --- |
| Link down | master link_up=0 | axis feedback invalid，轨迹暂停/故障响应启动，不保持正常 permit |
| 从站离线 | slave online=0 | 目标轴数据不可用；不能被其他从站 OP 状态掩盖 |
| ESM 降级 | AL state != OP | 禁止驱动正常周期控制 |
| WC 不完整 | wc_state=INCOMPLETE | 标记 PDO 不完整，不消费旧值 |
| OP + DS402 Fault | ESM OP、6041h Fault | 不允许 Servo On 和运动授权 |
| CSP 请求但未生效 | 6060h=8、6061h!=8 | 不下发可运动目标/不授予 CSP permit |
| following error | 60F4h 超过 6065h | 驱动报警处理与上层跟随误差报警均被验证 |
| 故障清除后恢复 | bus healthy，但未 re-arm | 不自动进入 Operation enabled，不自动重放旧 setpoint |

SIL 的通过仅说明主站状态逻辑在仿真输入下符合测试断言，不能证明 Delta 固件真实响应、Quick Stop、动态制动器、PDO timeout 或机器安全响应。

## 8. 未关闭事项

| 项目 | 状态 | 所需证据 |
| --- | --- | --- |
| Delta ESI XML/identity | 未取得 | 官方原始 ESI、hash、解析与 1018h 读回 |
| 6040h/6041h 状态语义 | 手册级整理 | 实物固件状态读回和状态转换日志 |
| 6060h/6061h CSP 模式 | 手册级整理 | PDO/SDO 配置及实机显示值 |
| 6065h/60F4h 跟随误差 | 手册级整理 | 受控轨迹测量、驱动器报警和上层误差对照 |
| AL180/AL3E3 恢复 | 手册参数已知，实机未测 | 真实通信故障注入、故障复位、恢复许可记录 |
| 605Bh/6085h Quick Stop/Shutdown | 仅手册级语义 | 硬件/固件配置确认、机械停止测试与风险评审 |
| 实际 STO/抱闸/机器急停 | 未测试 | 当前安全手册/证书、完整安全链和现场验证 |

**结论：** 本轮完成状态门控和通信恢复的文档级契约；没有连接 ASDA-A3-E、写 Controlword、发送 CSP 目标、测试 Quick Stop、执行 Fault Reset 或测量制动距离。04-03/04 继续进行中。

## 9. 来源

1. Delta Electronics, *ASDA-A3 Series Servo Drive User Manual*, document code DELTA_IA-ASD_ASDA-A3_UM_EN_20240124，2024-01-24，官方 PDF 入口：<https://filecenter.deltaww.com/Products/download/06/060201/Manual/DELTA_IA-ASD_ASDA-A3_UM_EN_20240124.pdf>（来源台账 #1821）；完整文字核对辅助副本为 #1824。官方 PDF 截图提取在前序审查中未能正常呈现，因此本报告不依据未观察到的图形细节作结论。
2. EtherLab IgH EtherCAT Master 1.6 Application Interface：<https://docs.etherlab.org/ethercat/1.6/doxygen/group__ApplicationInterface.html>（来源台账 #1827）。核对 master/slave/domain state 及 WKC API 语义。

**审查边界：** 公开资料/API 级状态契约，不是控制算法验收、实时性能报告、驱动兼容性验证或安全认证。