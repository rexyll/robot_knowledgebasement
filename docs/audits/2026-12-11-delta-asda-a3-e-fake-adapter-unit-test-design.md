# 台达 ASDA-A3-E fake-adapter 单元测试架构与用例设计审查

- 审查日期：2026-12-11
- 关联知识页：《电机与驱动器》§17–§18
- 关联章节任务：04-03 / 04-04
- 风险类别：P1（启动状态机、故障门控、数据新鲜度和恢复）
- 审查类型：仓库结构检查 + C++ adapter seam / fake fixture / 单元测试规格设计
- 当前结论：**已形成 ST-01–ST-15 到 fake-adapter 单元测试的可移植设计；当前知识库仓库没有 A3-E/IgH C++ 被测对象，因此没有创建或执行伪装的运行时测试。**

## 1. 仓库边界核查

审查了 main 当前目录树、README、pyproject、CI 工作流和已有测试样例：

- src/robot_knowledgebase/ 是 Python 知识导入/检索工具包。
- pyproject.toml 声明 pytest 测试目录为 tests/ 与 knowledge/projects/reference-desktop-manipulator/software/tests/。
- 根测试当前覆盖 Markdown/chunker、Stäubli CMake/ROS 构建、fake harness target graph、生命周期清单和运行时证据 bundle 等。
- knowledge/projects/reference-desktop-manipulator/software/tests/ 中的测试是参考桌面机械臂项目内容（例如 STS3215 寄存器只读采集和单位转换），不属于 Delta ASDA-A3-E。
- 没有发现 A3-E/IgH C++ runtime、EtherCAT adapter、StartupCoordinator 或关联 CMake test target。

因此，直接在此仓库新增一个名为 test_a3e_fake_adapter.py 的空测试、mock 文件或仅测试知识文档表格的脚本，会制造“测试存在”但不能证明驱动运行时行为的假象。本轮选择将接口/断言规格写入知识库，等真实 C++ 仓库和被测代码定位后再实现测试。

## 2. 核心测试设计

被测对象必须是生产 StartupCoordinator/AxisStartupLifecycle；只替换外部端口：

- IEthercatBackend / ScriptedFakeEthercatBackend：注入扫描身份、AL 状态迁移、Mailbox/SDO、PDO mapping、DC monitor、domain WKC、PDO 时间戳和链路/电源事件；
- IMonotonicClock / ManualClock：无需 sleep，确定性推进 deadline；
- IAxisPermitSink / RecordingPermitSink：记录轴级 permit 变化；
- IEventSink / RecordingEventSink：保留 gate、故障原因与调用顺序；
- 被测 StartupCoordinator 本身不替换，不用 fake coordinator 测 fake coordinator。

startup SDO 在 fake seam 中应建模为配置登记（例如在 activation 前登记配置、由主站配置阶段负责下载），而不是让协调器任意时刻直接发送一次阻塞 SDO；断电恢复时模拟主站重配置阶段是否再次下载，并检查配置白名单/幂等策略。接口结果应区分 success、timeout、SDO abort、unsupported、transport error、invalid state。DC sentinel (uint32_t)-1 的错误应在 IgH adapter 边界规范化为显式 error status；domain observation 必须携带 expected/actual WKC、wc_state、采样时间与 connection generation；PDO observation 必须携带时间戳和 generation。

## 3. ST-01–ST-15 单元测试映射

测试规格和建议断言列在知识页 §18.4，分组为：

- **身份与配置：** ST-01/02/04，缺失从站、Vendor/Product/Revision 不匹配、PDO/SM/FMMU mapping 错误；
- **启动阶段：** ST-03/05/06，Mailbox/SDO 失败、三段 ESM transition 超时、DC 配置拒绝；
- **运行数据健康：** ST-07/08/09，DC monitor queue/process 错误、同步误差超限/样本过期、WKC/PDO age 异常；
- **恢复/轴隔离：** ST-10/11/12/13/15，单轴断链、掉电后重新走 gate、startup SDO 幂等白名单、link flap、旧 generation PDO；
- **驱动层门控：** ST-14，EtherCAT OP/WKC 正常但 CiA 402 statusword 或 mode display 未准备好。

另将顺序、fail-closed 单调性、单轴隔离、实时线程 API、无 Servo-On/CSP 旧目标副作用、配置来源完整性列为横切不变量。WKC 期望值、timeout、DC 阈值、PDO age 和 retry/backoff 不预设通用数值；测试 fixture 的例值不得回填为 A3-E 产品规格。

## 4. IgH API 约束在测试架构中的映射

- IgH API Usage 说明 ecrt_slave_config_* 配置应在 Linux process context 执行；master activation 后应用不得再修改 slave configuration。配置接口可阻塞，不能放入不允许睡眠的实时路径。来源台账 #1827。
- IgH Application Interface 标示 EC_HAVE_STATE_TIMEOUT 用于判断 ecrt_slave_config_state_timeout() 是否可用；目标项目应以其真实头文件/链接库探测，不能只根据版本字符串推断。来源 #1827。
- ecrt_master_sync_monitor_queue() 排队读取 System time difference；ecrt_master_sync_monitor_process() 返回最大同步时间差的上界估计（ns），(uint32_t)-1 表示错误。fake model 必须分别模拟 queue error、process error、有效值与过期样本。来源 #1827。
- 上述 API 约束用于划分生产 IgH adapter 的测试 seam；fake adapter 不证明这些 API 在目标机器实际可用。

## 5. 分层验证与本轮边界

| 层级 | 下一步产物 | 结论边界 |
| --- | --- | --- |
| Tier A | 在真实 C++ runtime 仓库实现 fake ports + manual clock + production coordinator tests | 验证纯策略/状态机/门控，不证明总线协议 |
| Tier A2 | 目标 IgH 1.6.13 headers/library 的宏、符号编译/链接探测 | 验证 API 适配，不证明 A3-E 从站行为 |
| Tier B | IgH master + 与批准 ESI/对象字典相匹配的行为可信 virtual slave | 验证协议集成、ESM、Mailbox、PDO/WKC、DC monitor 部分路径 |
| Tier C | 实际驱动器受控台架/HIL | 验证真实固件、DC 分布、掉电恢复和物理响应 |

本轮只完成文档规格设计。未创建任何 C++/Python fake 驱动测试文件；未运行测试；没有 A3-E ESI 原件、驱动器或协议虚拟从站；未执行 SDO、真实 ESM 切换、PDO 输出、Servo On、HIL/实机或安全测试。

## 6. 下一步实施入口

首先在实际 MotionControlAlgorithms/伺服驱动 C++ 仓库定位现有 EtherCAT adapter、启动协调器、每轴 permit 与测试框架。只有找到真实被测对象后，才能把 §18.2–§18.5 的 port contract/fake model/tests 转换为该仓库中的代码。知识库仓库的 Python pytest 只承担知识文档、来源和证据元数据校验，不作为 A3-E runtime test harness。

**审查结论：** 形成了可移植、明确分层的 fake-adapter 测试设计，并保留当前未执行状态。
