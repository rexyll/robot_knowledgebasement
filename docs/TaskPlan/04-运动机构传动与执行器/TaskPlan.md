# 04｜运动机构、传动与执行器 — 章节任务计划

> 本文件是第 04 章的执行清单。**统一继承仓库根目录 `TaskPlan.md` 的全部 Guide、Limit、任务状态和验收制度；本文件不另设、不复制、不覆盖 Guide/Limit。** 章节特殊约束目前无已批准例外。
>
> 目标知识目录：`knowledge/actuators/、knowledge/mechanics/`  
> 依赖章节：01–03；向 05、09、12、14、19、20 章提供执行机构约束  
> 现有基础：已有电机与驱动器、减速器、底盘与运动机构及底盘/运动参数文章  
> 初始状态：本计划新建；所有节点尚待按根计划标准执行和验收。

## 1. 本章目标与覆盖范围

梳理机器人如何产生运动和力，覆盖运动机构构型、传动链、执行器、驱动控制、运动学参数和选型计算。

**必须覆盖的知识面：** 差速/阿克曼/麦克纳姆/全向/舵轮、履带、腿足、机械臂关节、飞行推进、水下推进、齿轮/谐波/RV/行星/摆线/丝杠/同步带、轴承、BLDC/PMSM/伺服/步进/有刷电机、液压/气动/压电、制动器、夹爪和工具快换。

**明确边界：** 电路拓扑和供电保护归 05 章；底层驱动代码归 09 章；运动控制算法归 14 章。

## 2. 交付物

- 运动机构分类与选型矩阵
- 传动和执行器型号/参数卡
- 力矩、速度、功率、惯量和热计算模板
- 驱动接口、反馈与制动安全说明

## 3. 任务节点

### 04-01｜运动机构与自由度体系

- **任务范围：** 比较轮式、履带、足式、机械臂、飞行和水下运动构型。
- **必做：** 定义自由度、约束、接地/推进方式、运动范围、载荷、效率和典型环境。
- **严格禁止：** 不得仅以底盘名称推断实际运动能力；不得忽略轮胎/地面、足端/地形和推进介质影响。
- **依赖：** 本章盘点节点完成后执行；具体交叉依赖按根计划第 6 章。
- **交付物与验收：** 构型图和选型矩阵明确适用范围与限制。
- **状态：** 未开始（已有内容仅作为盘点输入，未验收不算完成）

### 04-02｜传动链与机械部件

- **任务范围：** 覆盖减速器、齿轮、丝杠、皮带、链传动、联轴器、轴承和直线执行机构。
- **必做：** 比较传动比、效率、回差、刚度、寿命、噪声、润滑、承载、热和维护。
- **严格禁止：** 不得混用峰值扭矩、额定扭矩和瞬时冲击能力；不得凭宣传参数判断寿命。
- **依赖：** 本章盘点节点完成后执行；具体交叉依赖按根计划第 6 章。
- **交付物与验收：** 代表产品参数表和计算/选型案例有原始手册证据。
- **状态：** 进行中（已对减速器专题定向修订，移除缺乏统一工况依据的寿命/回差/效率/价格通用区间，补充载荷谱、刚度、热和传动误差选型方法；型号级数据核验及耐久实测未完成）

### 04-03｜电机及非电执行器

- **任务范围：** 覆盖有刷/无刷、同步/异步、伺服/步进、直驱、音圈、压电、液压和气动。
- **必做：** 统一速度-扭矩曲线、功率、效率、连续/峰值工况、惯量、热阻、制动和反馈选项。
- **严格禁止：** 不得只按额定功率进行选型；不得将不同冷却和工作制条件的数据直接比较。
- **依赖：** 本章盘点节点完成后执行；具体交叉依赖按根计划第 6 章。
- **交付物与验收：** 执行器技术路线比较与应用决策树齐备。
- **状态：** 进行中（已对电机/驱动器专题定向修订，明确连续/峰值工况、速度-扭矩曲线、工作制和热约束；准确型号匹配、完整执行器路线和台架验证待完成）

### 04-04｜驱动器、反馈与安全机制

- **任务范围：** 梳理驱动器拓扑、位置/速度/电流环、编码器、Resolver、制动和安全停机接口。
- **必做：** 说明电机与驱动器配对、反馈协议、控制模式、保护、再生能量和故障状态。
- **严格禁止：** 不得将驱动器支持某协议等同于整个机器人系统已通过安全认证。
- **依赖：** 本章盘点节点完成后执行；具体交叉依赖按根计划第 6 章。
- **交付物与验收：** 接口矩阵和配套关系可供电子、电气和驱动软件章节复用。
- **状态：** 进行中（已补充驱动器与反馈/总线/安全功能的边界约束，纠正协议能力不能推导系统安全结论；接口矩阵、准确型号兼容与安全验证待完成）

### 04-05｜负载与运动性能计算

- **任务范围：** 建立载荷、速度、加速度、坡度、轮径、减速比、转动惯量、功率和热预算计算。
- **必做：** 列出方程、变量单位、效率、摩擦、冲击工况、占空比和不确定性。
- **严格禁止：** 不得无依据选取摩擦系数、效率或安全系数；不得将计算结果冒充实测性能。
- **依赖：** 本章盘点节点完成后执行；具体交叉依赖按根计划第 6 章。
- **交付物与验收：** 计算模板可复算，并有测量数据对比的验证案例。
- **状态：** 未开始（已有内容仅作为盘点输入，未验收不算完成）

### 04-06｜末端执行器与工具生态

- **任务范围：** 覆盖夹爪、吸盘、灵巧手、焊接/喷涂工具、快换、末端传感和工具标定。
- **必做：** 定义载荷、抓持力、行程、接口、工具中心点、工艺和人机安全边界。
- **严格禁止：** 不得假设同一末端工具适用于所有物体/工艺；不得忽略掉落风险。
- **依赖：** 本章盘点节点完成后执行；具体交叉依赖按根计划第 6 章。
- **交付物与验收：** 建立末端执行器分类、接口标准和工艺选型卡。
- **状态：** 未开始（已有内容仅作为盘点输入，未验收不算完成）



## 4. 本章完成条件

1. 机构、传动、执行器和驱动器边界清晰且可跨章追踪。
2. 关键执行器选型有完整工况计算，而不只是功率/扭矩比较。
3. 反馈、制动、失效和安全停机接口明确。

## 5. 缺口与待确认事项

- 盘点后新增的知识缺口追加到本文件末尾的“补充节点”区，使用不重复的新 ID。
- 遇到数据不可得、标准适用性不明确、厂商资料受限或需要真实设备测试时，记录阻塞原因、影响范围和解除条件，不得猜测补齐。
- 若判断本章确实无法遵守根目录 Guide/Limit，暂停相关节点并先向用户说明冲突及例外建议；未经用户确认不得写入新的章节级 Guide/Limit。

## 6. 本章执行记录（只追加）

| 日期 | 节点 | 记录与证据 |
| --- | --- | --- |
| 2026-11-03 | 04-02/03/04 | 对电机/驱动器与减速器知识页完成定向修订：删除无统一工况依据的峰值倍数、扭矩密度、总线能力、寿命/回差/效率等数值；补充任务负载谱、连续/间歇工作制、热、刚度、传动误差和验证要求。节点整体验收仍未完成。 |
| 2026-11-15 | 04-03/04 | 对《电机与驱动器》新增驱动安全子功能与机器级停止边界：区分 STO/SS1/SS2/SOS/SBC/SLS/SDI，明确 STO 不等于受控停止、机械制动、电气隔离或机器级急停；核验 IEC 61800-5-1、IEC 60204-1、ISO 13850 生命周期及 Siemens S120、ABB ACS880 产品选件/参数边界。对应报告见 `docs/audits/2026-11-15-motor-drive-safety-subfunctions-and-standard-lifecycle-addendum.md`。04-03/04 继续进行中，准确 SKU、证书、参数、完整 claim-level 与台架验证未完成。 |
| 2026-11-15 | 04-02 | 对《减速器》新增制造商目录参数边界审查：拆分 Harmonic Drive 扭矩/寿命定义与专属平均负载计算，复核 Nabtesco RV 型号级额定/加减速/瞬时扭矩条目，补充蜗轮蜗杆自锁不能替代制动器的边界。专项报告 `docs/audits/2026-11-15-reducer-rating-life-and-worm-self-lock-audit.md`。节点继续进行中，项目型号、负载谱、计算和耐久证据未完成。 |
| 2026-12-11 | 04-03/04 | 新增台达 ASDA-A3-E 200 W（ASD-A3-0221-E）型号与接口边界审查 `docs/audits/2026-12-11-delta-asda-a3-e-0221-e-model-interface-review.md`；依据 Delta 2024-01-24 用户手册、2023-11-06 Rev.13 符合性声明副本及 ETG 系列产品入口，登记来源台账 #1821–#1823。确认型号编码/220V E 型系列功能边界，识别 CN6 EtherCAT、CN10 STO 等端口，并记录 200W ECM-A3L/H 仅为系列级配套初筛；完整电机 SKU、编码器/抱闸组合、供电额定细节、ESI/CoE/CiA402/PDO/DC、STO 证书及台架/HIL/实机证据仍未关闭。仅进行公开文件审查，未接线、上电或发送运动命令；04-03/04 维持进行中，不升级验收状态。 |
| 2026-12-11 | 04-03/04 | 深化台达 ASDA-A3-E EtherCAT/CoE/CiA 402 接口审查，报告 `docs/audits/2026-12-11-delta-asda-a3-e-ethercat-profile-review.md`，知识页《电机与驱动器》§12，来源台账 #1821、#1824、#1825。按 Delta 2024-01-24 用户手册整理 100BASE-TX/SM/FMMU/CoE、ESI 名称与版本边界、ESM INIT/PRE-OP/SAFE-OP/OP、CiA 402 运行模式、1600h–1603h/1A00h–1A03h PDO 组、SYNC0 125 μs 周期单位和 P3.022 的 AL180/AL3E3 监控语义；确认 ESI XML 本体未取得、设备身份/固件和实际 PDO/DC 未验证。另依据 Delta 2025-02-24 产品目录纠正 STO 状态：内置功能适用于 -M/-E，但目录脚注明确 `to be certified`，不能宣称已取得特定 SIL/PL 认证。仅完成公开文件审查，未连接驱动器、下载参数、使能运动或进行 HIL/实机/安全验证；04-03/04 继续进行中。 |
| 2026-12-11 | 04-03/04 | 新增 A3-E 对象缩放与 IgH 过程映像专项审查 docs/audits/2026-12-11-delta-asda-a3-e-object-scaling-igh-process-image-review.md，知识页《电机与驱动器》§13，来源台账 #1826–#1827。依据 Delta 手册明确 6063h Pulse 与 6064h/607Ah PUU 的区别、内部 16,777,216 pulse/电机转、6093h/P1.044/P1.045 E-Gear 比例、60FFh/606Ch 的 0.1 rpm、6071h/6077h 的 0.1% 转矩单位；按手册 PDO 位宽推导 Group 1 Rx/Tx 为 12/20 byte、Group 2 为 14/22 byte，并记录 IgH 注册 API 的 offset/bit-position/domain size 使用边界。Delta 官方下载中心入口已定位但 ESI XML 原件未取得，Vendor/Product/Revision、设备固件、实际 PDO assignment/offset、运动与安全功能均未验证。仅更新文档和来源台账，无设备连接、参数写入、Servo On、运动指令或 HIL/实机测试；04-03/04 继续进行中。 |
| 2026-12-11 | 04-03/04 | 新增台达 ASDA-A3-E CiA 402/CSP 状态门控与通信恢复契约审查报告 docs/audits/2026-12-11-delta-asda-a3-e-csp-state-recovery-contract-review.md，知识页《电机与驱动器》§14，依据来源台账 #1821、#1824、#1827。将 EtherCAT master/slave/domain 状态、CiA 402 6040h/6041h、6060h/6061h 和机器人上层运动许可分层；整理 CSP 周期目标发送、6062h/6064h/60F4h/6065h 跟随误差语义、6085h/605Bh 停止配置边界，以及 link/ESM/WKC 恢复后的 drive reconciliation/re-arm 门槛。Delta ESI、准确硬件固件、真实状态转换/Quick Stop/AL 超时与机械响应均未验证。仅文档审查，无驱动连接、Controlword 写入、CSP PDO、Fault Reset、Quick Stop、抱闸/STO 或 HIL/实机测试；04-03/04 继续进行中。 |
| 2026-12-11 | 04-03/04 | 新增台达 ASDA-A3-E 报警与 IgH 主站诊断映射审查报告 docs/audits/2026-12-11-delta-asda-a3-e-alarm-igh-diagnostic-mapping-review.md，知识页《电机与驱动器》§14.7/§15，更新来源台账 #1821/#1824/#1827。核对 A3 报警表将 AL009/AL180/AL185 列为 ALM/Servo OFF、AL3E3 列为 WARN/Servo ON；整理 P2.035↔6065h 位置偏差门槛、P3.022.UZ/YX 超时参数、P3.018.Z 的 AL185 检测策略、P4.000–P4.004 历史及监视变量 111/119/120，并对 IgH CoE emergency ring API 和 EC_HAVE_EMERGENCY 特性进行文档核对。特别保留 P2.035 pulse 与 6065h PUU 的单位口径待实机确认，且区分 A3 AL185 Bus hardware error 与旧 A2-E 报警描述。目标设备参数、ESI、CoE emergency 实际报文、IgH 1.6.13 构建特性和故障响应均未验证；仅文档审查，无报警触发、参数写入、Fault Reset、运动或 HIL/实机测试，04-03/04 继续进行中。 |
| 2026-12-11 | 04-03/04 | 新增台达 ASDA-A3-E EtherCAT 启动状态机与 IgH 主站生命周期审查报告 docs/audits/2026-12-11-delta-asda-a3-e-ethercat-startup-igh-lifecycle-review.md，知识页《电机与驱动器》§16，更新来源台账 #1821/#1824/#1827/#1828。按 A3 手册梳理 INIT→PRE-OP→SAFE-OP→OP 的身份校验、DC校准、SM0/SM1 Mailbox、PRE-OP SDO、PDO mapping、FMMU/SM2/SM3、SAFE-OP TxPDO、OP RxPDO 与 DC 同步阶段；将 ecrt_master_get_slave identity读取、ecrt_master_slave_config身份绑定、ecrt_slave_config_pdos/PDO注册、startup SDO、ecrt_slave_config_dc、master activate 和 cyclic receive/process/queue/send 对应起来。明确 IgH slave_config API 不含 Revision Number 参数，必须应用层显式核验；AssignActivate 必须来自目标 ESI Device/Dc，不能猜测。ESI 原件仍未取得，A3-E/B3-E rev0.04 ESI 的实际 identity、SM/FMMU/PDO/DC 内容、固件适配和真实启动状态均未验证。新增第三方检索副本 #1828 并标明其 2023-03-23 文档代码与 2024 官方文件版本不同，只作定位辅助。仅文档/API审查，无设备连接、startup SDO写入、ESM切换、PDO输出、Servo On、运动或HIL/实机测试；04-03/04继续进行中。 |

| 2026-12-11 | 04-03/04 | 新增台达 ASDA-A3-E 启动超时、DC 同步监测与恢复 SIL 故障注入审查报告 docs/audits/2026-12-11-delta-asda-a3-e-startup-sil-fault-injection-matrix-review.md，知识页《电机与驱动器》§17，更新来源台账 #1827/#1829。新增 ST-01–ST-15 待执行矩阵，覆盖 identity/从站缺失、Mailbox/SDO、PDO/SM/FMMU、三段 ESM 转换超时、DC 配置/参考时钟/monitor 错误与劣化、WKC/PDO age、单从站断链、掉电恢复、startup SDO 重应用、链路 flap、DS402 未就绪和旧 PDO 竞态；区分 IgH AL state timeout 与应用 gate deadline，并记录 ecrt_master_sync_monitor_queue/process 最大同步时间差上界估计及错误值语义。IgH 1.6.13 文档列出 ecrt_slave_config_state_timeout，但目标安装头文件/宏/链接符号仍待核验；无 A3-E ESI 原件、协议级虚拟从站，ST-01–ST-15 尚未执行。仅文档/API审查与测试规格设计，无 SDO 写入、真实 ESM 切换、PDO运动输出、Servo On、HIL/实机或安全验证；04-03/04 继续进行中。 |

| 2026-12-11 | 04-03/04 | 新增 A3-E fake-adapter 单元测试架构与用例设计审查报告 docs/audits/2026-12-11-delta-asda-a3-e-fake-adapter-unit-test-design.md，知识页《电机与驱动器》§18，沿用来源台账 #1827/#1829。审查 robot_knowledgebasement 当前目录树、README、pyproject、CI 与测试样例，确认仓库目前没有 Delta/IgH C++ runtime/adapter/StartupCoordinator；已有 Python pytest 和 Stäubli/参考机械臂测试不可替代 A3-E 驱动测试。定义生产 StartupCoordinator 不替换、fake backend/manual monotonic clock/recording permit sink/event sink 的依赖注入边界，给出接口草图、输入模型、ST-01–ST-15 建议测试名与断言、横切不变量，以及 Tier A fake unit / Tier A2 真实 IgH adapter 编译链接 / Tier B virtual slave protocol SIL / Tier C HIL 分层。未在本知识库仓库添加假驱动测试或标记测试通过；需先定位实际 C++ 驱动仓库和被测对象。仅完成仓库审查及文档规格，无驱动连接、SDO、PDO、Servo On、HIL/实机或安全验证；04-03/04 继续进行中。 |

| 2026-12-11 | 04-03/04 | 对接实际 C++ 项目 `rexyll/MotionControlAlgorithms` 的 `dev` 分支，新增审查报告 `docs/audits/2026-12-11-motion-control-ethercat-identity-recovery-test-integration.md` 并在《电机与驱动器》§18.8 记录。确认已有 EthercatAdapterState/EthercatIghAdapter/Fake IgH API 与 `mca_ethercat_igh_fake_tests`；发现 `tests/hardware/ethercat_adapter_state_test.cpp` 未加入根 CMake `mca_core_tests` source list。新增恢复时五个 identity 字段（ring position/Vendor ID/Product Code/Revision/Serial）任一变化均 ConstraintViolation 并进入 Fault 的回归测试，且将该文件加入 CMake。提交仅在 MotionControlAlgorithms `dev`：`ec91159d3de8ffc83eeac261647b8d3ecd204581`、`bf6707dfe6394fe6d8d6b977b6750c19d0a58eae`；未改 main。中间提交触发的 CI run #2833 / EtherCAT compile #1276 后被 Actions concurrency 取消；最终 dev HEAD 7d781c5b311b3eac5cfba5f4a069d06894796fa7 已触发新 run：CI #2835（ID 48791404195）与 EtherCAT compile #1278（ID 48791404337）。最近一次状态查询显示二者仍在执行、尚无失败步骤；IgH 1.6.13 adapter 与单/多从站 SIL harness 已编译，正在运行 KickCAT LRW datagram routing tests。当前结论为 pending，未标测试通过。无 Delta A3-E 实物/ESI、无真实 ESM/DC/SDO/PDO/Servo On/HIL 或安全验证。 |

| 2026-12-11 | 04-03/04 | 在 `rexyll/MotionControlAlgorithms` 的 `dev` 分支扩展既有 fake IgH 回归：新增 ST-01 缺失 ring position binding fail-closed 测试；新增 ST-03 运行期异步 SDO read/write 即时提交失败注入及 slot 重用测试（明确不等同 startup SDO 下载）；扩展 ST-05 在 `ecrt_master_reset()` 成功但从站持续 SAFEOP 时仍拒绝消费运动命令，直到收到 OP/operational 反馈。单一代码 commit `532e5eab47963ef898fc0ec8301e6afc973c9a54`，只改 `tests/hardware/ethercat_igh_fake_api_test.cpp`、`tests/hardware/fake_igh_api.cpp`、`tests/hardware/fake_igh_api.hpp`；未改生产 adapter/CMake。CI #2836（run ID 48792571383）与 ethercat-igh-compile #1279（run ID 48792571427）最近查询均仍为 in_progress、无失败结论；最终结果待工作流完成后回填。 ESM 实际转换超时 API 尚不存在，本轮没有伪造 timeout 实现；无 Delta 实物、ESI、真实 Mailbox/ESM/DC/PDO/Servo On/HIL/实机验证。 |

## 7. 补充节点（只追加）

> 新发现的范围在这里追加，不删除或复用已有节点 ID。新增节点仍必须包含任务范围、必做、严格禁止、依赖、交付物与验收、状态。
| 2026-12-11 | 04-03/04 | 在 rexyll/MotionControlAlgorithms/dev 新增独立 startup SDO profile 与 ecrt_slave_config_sdo() 注册通路；与 runtime async SDO request pool 分离，固定容量 payload/对象白名单/重复项校验，PDO assignment/mapping 索引拒绝，部分登记失败整体释放 master；新增 3 项 fake-IgH 回归测试。另修正 Recovering 状态机：仅 accept_recovered_topology() 可经 identity revalidation 回到 Configured，shutdown 可终止到 Offline。代码提交 3338d974、6278036c；审计报告 docs/audits/2026-12-11-ethercat-startup-sdo-profile-and-recovery-state-gate.md，知识页 §18.10。必做：核对 IgH 1.6 API、profile 校验/调用先后/回滚测试、追踪最终 HEAD CI。严格禁止：将 API 接受误称为 mailbox 下载成功、将 fake 测试误称为设备测试、把测试对象当作 Delta 参数。依赖：A3-E 原厂 ESI/对象清单、真实 IgH 1.6.13 环境及设备验证。交付/验收：代码提交和审计入库，最终 HEAD CI 尚待执行。状态：代码已提交，CI run 48794088704 与 IgH compile run 48794088733 pending；无实物/HIL/Servo On/运动或安全验证。 |
| 2026-12-11 | 04-03/04 | 进一步补全 startup-SDO-only 从站：发现 startup SDO 目标从站即使没有 PDO binding/mapping，也可能没有预建 ec_slave_config_t。现已在 configure_startup_sdo_profile() 中基于发现拓扑的 Vendor ID/Product Code 按需创建 slave config，不创建虚构 PDO/domain/offset；失败仍整体 shutdown。新增 StartupSdoCreatesSlaveConfigWithoutPdoBinding，验证 ring 0 参与 cyclic PDO、ring 1 仅登记启动 SDO 的场景。代码提交 MotionControlAlgorithms/dev: 32908dfc2962b23109b18219aa8eaa5282ec0abf；知识页 §18.11；审计报告 docs/audits/2026-12-11-ethercat-startup-sdo-only-slave-followup.md。必做：等待 run 48795159349 与 48795159380；检查最终 HEAD 构建和 fake 测试。严格禁止：把 fake API 捕获当作真实 SDO mailbox 已下载，或将测试对象值当作 Delta 参数。依赖：IgH 1.6.13 最终 HEAD CI、A3-E 原厂 ESI/对象字典和真实设备。交付/验收：代码与文档已提交，新增测试 CI 待验证。状态：pending；无实物/HIL/Servo On/运动/安全验证。 |
| 2026-12-11 | 04-03/04 | 新增 EthercatAlTransitionMonitor 固定容量单调时钟监督器，按 ring position 独立监控一条合法 AL 状态边，支持 Pending/Reached/TimedOut/SlaveOffline/UnexpectedState/ClockRegression；诊断失效不作为成功证据但 deadline 仍生效，目标态在 deadline 边界到达可成功，源态持续至 deadline 则超时，终态 sticky 且显式 reset 后开启下一阶段。新增 7 项单测并复用已有 mca_core_tests；未对接 IgH 控制调用/StartupCoordinator/permit。代码提交 MotionControlAlgorithms/dev: 8355e824fb96cfaedbaa8a2376e02c4283239f42；知识页 §18.12；审计 docs/audits/2026-12-11-ethercat-al-transition-deadline-supervisor.md。必做：CI run 48795798687 和 IgH run 48795798709 最终 HEAD 验证；再评估 supervisor 与真实 startup coordinator 集成。严格禁止：把状态监视器等同 IgH FSM、真实 ESM 转换或运动许可。依赖：最终 CI、真实 IgH API 验证、A3-E ESI/设备验证。交付/验收：代码与文档已提交，测试待最终 HEAD CI。状态：pending；无实物/HIL/Servo On/运动/安全验证。 |

| 2026-12-11 | 04-03/04 | 为 EtherCAT AL deadline monitor 补充迟到目标态边界测试 `LateTargetStateCannotSatisfyExpiredTransition`：119 ns 仍处 INIT，121 ns 才采到 PRE-OP，必须返回 TimedOut 并保留有效观测状态；monitor 单测累计 8 项。代码提交 MotionControlAlgorithms/dev `a8dce83f1df55259c6cb9233a23944193eaea565`；同步审计 `docs/audits/2026-12-11-ethercat-al-transition-deadline-supervisor.md` 与知识页 §18.12。必做：验证新 HEAD 通用 CI run `48796501175` 与 IgH compile run `48796501143`；工作流完成后回填状态；再明确 startup coordinator、AL diagnostics、clock 和 permit 发布接口后评估集成。严格禁止：将 unit test/IgH compile/SIL 等同真实 A3-E AL 转换、SDO mailbox、运动或安全验证；不得把 Reached 当作 permit。依赖：新 HEAD CI、真实启动协调器与诊断入口、A3-E 原厂 ESI/设备。交付/验收：迟到目标态边界断言已提交，文档审计已同步；新 HEAD CI 最近查询仍 in_progress，待最终结果。状态：代码已提交、CI pending/in_progress；无实物/HIL/Servo On/运动或安全验证。 |

| 2026-12-11 | 04-03/04 | 修正 EthercatAlTransitionMonitor 终态槽位被 begin() 覆盖的契约缺陷：同 ring position 只要槽位仍占用（Pending/终态），新 begin() 必须 RuntimeError；显式 reset(ring) 后才允许下一段。阶段续接测试改为 reset 后 begin，新增 RequiresExplicitResetBeforeNextTransition；并计入迟到目标态用例后，AL monitor 单测共 9 项。代码提交 MotionControlAlgorithms/dev `345a7fe15dd8ee24f79cb9c58f2764623cf7bc9c`；更新知识页 §18.12 和审计报告。必做：检查当前 HEAD CI run `48796921579`、IgH compile run `48796921582` 最终结果；通过后再继续 startup 集成设计。严格禁止：终态未经显式 reset 被覆盖；不得把 Reached 视为 motion permit，也不得把 fake/CI/SIL 等同实机验证。依赖：最终 HEAD CI、真实启动协调器、IgH diagnostics/clock/permit 接口、A3-E ESI/设备。交付/验收：生产逻辑修复与回归测试已提交，工作流最近查询 pending。状态：代码已提交，CI pending；无本地构建记录、无实物/HIL/Servo On/运动或安全验证。 |

| 2026-12-11 | 04-03/04 | 新增固定容量多从站 EtherCAT AL 阶段聚合器 `EthercatAlTransitionStageMonitor<MaxSlaves>`，聚合同一阶段的参与 ring positions、统一单调时间戳与逐从站诊断；缺样本按 invalid 推进 deadline，未知/重复 ring 样本整批拒绝，所有从站 Reached 才阶段 Reached，任一从站异常/离线/超时则 Failed 并锁存首个失败。失败或成功阶段均须 reset 后再 begin。新增五项聚合测试；复用既有 mca_core_tests，无新增 CMake target。代码提交 MotionControlAlgorithms/dev `d5ef25dcd7ddac424c46cb571289389965d49410`，测试 include 修正 `e5e6b27846e48426ffceaadb6baf9eef1892efec`；文档 §18.13 与专项审计 §10。必做：验证最终 HEAD 通用 CI `48798215225` 和 IgH compile `48798215230`；构建 adapter RuntimeHealth → sample 的外部桥接并单测 map 规则；再接入真实启动协调器。严格禁止：将聚合器当作 IgH FSM/AL 命令执行器或 motion permit；不把 CI/SIL 当作 A3-E 实机验证。依赖：最终 HEAD CI、真实启动协调器与 monotonic clock/diagnostic owner、A3-E ESI/硬件。交付/验收：stage monitor 与五项测试已提交，CI 最近查询 pending/in_progress。状态：代码已提交，最终 CI 待完成；无实物/HIL/Servo On/运动或安全验证。 |
| 2026-12-11 | 04-03/04 | 新增 RuntimeHealth→AL stage 样本桥接构造器 `build_ethercat_al_transition_stage_samples()`，按参与 ring position 映射运行时诊断；master/scan 无效、扫描未完成或 sequence=0 时输出 invalid samples 但仍带统一 monotonic timestamp，确保 deadline 不停摆；从站 configured/state_valid 门控单独作用于对应从站；AL raw 位掩码统一 decode；重复 ring/非法参数整批拒绝且不修改输出。新增五项桥接单测，复用 mca_core_tests。代码提交 MotionControlAlgorithms/dev：`b6d05d03830143bf1263e01965ecb6798d32e417`、`dc251d4f3dd260dad9fed3a6be3eee07b807e442`、`1b53a40bfa1df8e7fcb898d9e88deddbcbab721d`；知识页 §18.14、审计 §11。必做：检查最终 HEAD 普通 CI `48799849685` 与 IgH compile `48799849627`；增加真实 adapter RuntimeHealth 类型的 compile/fake 集成测试；再连接启动协调器。严格禁止：混用不同周期快照/不同 clock domain；将有效 offline、invalid diagnostics、Unknown AL 混为同类；将桥接结果视作 IgH 状态命令或 motion permit。依赖：最终 HEAD CI、真实 adapter 诊断接口、startup owner 和 monotonic clock、A3-E ESI/硬件。交付/验收：桥接函数与五项 fixture 单测已提交，最新 HEAD CI 最近查询 in_progress。状态：代码已提交，CI 待完成；无本地构建、实物/HIL/Servo On/运动/安全验证。 |
| 2026-12-11 | 04-03/04 | 为 RuntimeHealth→AL stage 样本桥接增加真实类型编译契约测试 `MapsAdapterRuntimeHealthTypeToAlStageSamples`，在 IgH fake test target 中直接构造 `EthercatIghAdapter<16U,4U,128U>::RuntimeHealth` 并实例化桥接函数，验证嵌套字段、数组容量、ring 对齐、offline 与 AL 位掩码解码。代码提交 MotionControlAlgorithms/dev `a29d31d33a9772dbab54f664b0e2e3844e92dc8d`、`bb91b52629e10de0d0f0362b59a271f69198a1d7`；知识页 §18.15、审计 §12。必做：验证最终 HEAD 普通 CI `48800367550` 和 IgH compile `48800367530`；后续以 adapter fake receive_process() 结果做桥接用例，并由 startup owner 调度阶段。严格禁止：将人工 RuntimeHealth fixture 说成真实周期 snapshot；将类型可编译误称为功能运行/HIL/实机验证；将 Reached 当成 motion permit。依赖：最终 HEAD CI、adapter 周期诊断集成、startup coordinator、统一 monotonic clock、A3-E ESI/设备。交付/验收：真实 adapter RuntimeHealth 嵌套类型调用路径已进入 fake test target，工作流最近查询 in_progress。状态：代码已提交、CI 待完成；无本地 build、实物/HIL/Servo On/运动/安全验证。 |
| 2026-12-11 | 04-03/04 | 将 RuntimeHealth→AL sample bridge 测试从人工 fixture 升级为 fake adapter 数据路径：双从站 EthercatIghAdapter fake 实例启动后调用 receive_process()，读取真实 adapter.runtime_health()；fake 设置 ring 0 online/SAFE-OP、ring 1 offline/PRE-OP，按 ring 1、ring 0 逆序参与列表生成 stage samples，验证有效诊断、online 与 AL decode，最后 queue_send/shutdown。代码提交 MotionControlAlgorithms/dev `474b6b89e9989515f238625b4220b515eee7134c`；知识页 §18.16、审计 §13。必做：验证最终 HEAD 通用 CI `48800742042`、IgH compile `48800741979`；确认 fake adapter target 的新增测试实际运行；后续实现 stage monitor 与 builder 的组合运行用例及 coordinator gate。严格禁止：把 fake API 读数说成真实 EtherCAT 设备或 HIL；将 AL sample reached 直接当 motion permit。依赖：最终 HEAD CI、startup coordinator、统一 monotonic clock、A3-E 原厂 ESI/实物。交付/验收：实际 receive_process() RuntimeHealth 到 builder 的 fake integration test 已提交；最新 CI pending/queued。状态：代码已提交，测试待最终 HEAD CI；无真实硬件/HIL/Servo On/运动/安全验证。 |
| 2026-12-11 | 04-03/04 | 将 fake RuntimeHealth→AL stage bridge 回归升级为端到端多从站阶段故障用例：对 fake adapter 执行 receive_process()，取得 ring 0 online/SAFE-OP 与 ring 1 offline/PRE-OP 的 RuntimeHealth，构建 samples 后交给 EthercatAlTransitionStageMonitor；断言 ring 0 Reached、ring 1 SlaveOffline、阶段 Failed，reached_count=1、failed_count=1、首失败 ring=1。代码提交 MotionControlAlgorithms/dev `c5503a8c609e3681683319009b51493b921d96cc`；知识页 §18.17、审计 §14。必做：验证最终 HEAD 普通 CI `48801025644` 和 IgH compile `48801025598`；后续覆盖全从站成功、扫描未完成/诊断失效导致超时和 clock regression 的组合场景；由 startup owner 决定 Failed 恢复与下一阶段推进。严格禁止：fake 注入诊断等同真实总线；把阶段 Reached 直接视为 motion permit。依赖：最终 HEAD CI、真实 startup coordinator、clock domain、一致周期 RuntimeHealth、A3-E ESI/实物。交付/验收：fake adapter→RuntimeHealth→builder→stage monitor 端到端软件回归已提交，CI pending。状态：代码已提交，CI 待完成；无真实设备/HIL/Servo On/运动/安全验证。 |
| 2026-12-11 | 04-03/04 | 加强 AL stage sample builder 的全局快照有效性：除 master/scan read 成功、scan 完整、sequence 非零外，必须 link_up 且 slaves_responding==runtime.slave_count，否则全参与者输出 diagnostics invalid，沿统一 timestamp 推进 deadline，防止断链后使用残留 AL 状态误放行。新增阶段恢复短暂诊断失效测试、全参与者 clock regression 失败测试；builder fixture 加 link_down/响应数不足断言；fake adapter 增加全从站 SAFE-OP 成功及 scan_in_progress 导致 deadline TimedOut 的组合用例。代码提交 MotionControlAlgorithms/dev `879702e21621310b899ac2515d0aaf466b860175`；知识页 §18.18、审计 §15。必做：验证最终 HEAD CI `48801588507` 和 IgH compile `48801588478`；确认新增组合测试实际执行；后续设计 startup-stage reset/recovery owner 与 command side effect 分离。严格禁止：断链/响应从站不足时使用 stale AL 状态；将 Fake-IgH 诊断当真实 EtherCAT/HIL；将 stage Reached 当 motion permit。依赖：最终 HEAD CI、startup coordinator、clock domain、A3-E ESI/实物。交付/验收：builder fail-closed 门槛与组合测试已提交，CI 最近查询 in_progress。状态：代码已提交，CI 待完成；无本地 build、实物/HIL/Servo On/运动/安全验证。 |
| 2026-12-11 | 04-03/04 | 修正 §18.18 中过度严格的 responder-count gate：删除 `slaves_responding == slave_count` 全局 invalid 条件，因为它会抹掉已成功读取的单站 offline 状态。保留 master link down、master/scan 读取无效、scan 未完成、sequence/topology 不可信时全局 invalid；当 master link up 且 scan 完成时，按每站 configured/state_valid 独立信任 online/AL 诊断，响应数下降只作为总线健康指标，不覆盖单站 offline 证据。新增 `RetainsPerSlaveOfflineEvidenceWhenResponderCountDrops`，并将 fake adapter 集成测试设置为仅 1 responding slave 验证精确 SlaveOffline 归因。代码提交 MotionControlAlgorithms/dev `9a5656e8516e7246507c23c2dfa494f58faead8e`；知识页 §18.19、审计 §16。必做：验证最终 HEAD CI `48802091842`、IgH compile `48802091597`；后续测试 master link down 时不得使用 stale AL，而单站 state_valid 且 master link up 时仍可保留 offline 诊断。严格禁止：把总 responding count 不一致等同所有从站诊断失效；将 fake 数据当真实总线/HIL。依赖：最终 HEAD CI、startup coordinator、clock domain、A3-E 原厂 ESI/实物。交付/验收：builder 门槛和 fake integration 测试已修正，CI queued/in_progress。状态：代码已提交，最终 CI 待完成；无本地 build、实物/HIL/Servo On/运动/安全验证。 |
| 2026-12-11 | 04-03/04 | 新增 EthercatAlStartupSequenceMonitor<MaxSlaves>，将 INIT→PRE-OP→SAFE-OP→OP 固定为三个显式 AL stage；StageReached 后必须由外部 owner 调用 begin_next_stage，禁止 Pending 越级与 Failed 后继续推进；跨 stage 时间回退锁存 ClockRegression。恢复接口要求完整参与站样本无重复/未知 ring、diagnostics_valid=true、online=true、AL=INIT 且 timestamp 不回退，样本应经 RuntimeHealth builder 构造；监督器只观察与清理记账，不发 AL 命令/不授予运动许可。新增 ordered sequence、skip/fail、clock regression 测试。代码变更在 MotionControlAlgorithms/dev：e1975294、6c6ddf3e、ee3d488f、39e6bec5；当前整合 HEAD 982079456f79ab951f5d69ecf4daa794cb997821。同步修复 telemetry 测试固定 sleep/SIGTERM race 与后续变量名错误。当前 CI 48804447031、IgH compile 48804447101 均 in_progress。必做：等待并检查当前 HEAD 普通 CI/IgH compile；如失败先按 job logs 定位；下一步仍需明确真实 startup owner 对 AL request 的职责、失败后物理恢复/安全确认流程，及 AL OP 与 CiA 402 OperationEnabled 的隔离。严格禁止：自动调用 IgH AL 请求、将 AL OP 当作 Servo On/运动许可；仅清除软件监视状态就宣称设备恢复；把 fake 或 CI 通过等同真实 A3-E/HIL 验证。依赖：最终 HEAD CI、启动命令 owner、可信统一时钟与 RuntimeHealth、A3-E 原厂 ESI/实物。交付/验收：三阶段顺序监督与 INIT 样本恢复门禁已提交，CI 待完成；无本地 build、实物/HIL/Servo On/运动/安全验证。 |
| 2026-12-11 | 04-03/04 | 新增 fake adapter→Adapter::RuntimeHealth→AL stage sample builder→EthercatAlStartupSequenceMonitor 三阶段端到端集成测试：两站依次被 fake 注入 PRE-OP、SAFE-OP、OP，三次 receive_process/build samples/observe，最终断言 sequence Complete、reached_count=2。测试只模拟外部请求后的状态观测，不发送真实 AL 控制命令。CI HEAD 98207945 暴露 3 个新 fake adapter 测试在 activate_with_two_slaves 阶段失败，原因是默认 Adapter 配置未设置有效 cycle_time_ns；提交 3cf366f755d64f5e1dacec3117fbe21994ea49d9 为四个双从站集成测试统一设置 cycle_time_ns=1'000'000U。当前 HEAD 3cf366f7 的普通 CI 48805959956 和 IgH compile 48805959891 均 in_progress。必做：验证最新 HEAD 的四个端到端用例实际通过、普通 CI 全 job 与 IgH 专项最终结论；若失败，读取最新 job logs 定位而非假定前次失败已修复。后续明确真实 startup owner 发 AL request 的受控接口与生命周期，不把 AL OP 等同 CiA402 OperationEnabled/运动许可。严格禁止：fake 状态注入等同真实 ESM 请求/响应；监督器越权发命令；缺少安全许可即允许运动。依赖：最终 HEAD CI、外部 startup owner、真实 A3-E/ESI/物理 EtherCAT。交付/验收：三阶段 RuntimeHealth 桥接测试与有效 fake fixture 配置已提交，CI 待最终结果；无本地 build、实物/HIL/Servo On/运动/安全验证。 |
| 2026-12-11 | 04-03/04 | 收紧 startup sequence 恢复条件：恢复 timestamp 必须严格大于最后观测时间，等于 last timestamp 也拒绝，避免重复失败周期数据冒充恢复证据。新增纯逻辑 fresh timestamp 断言；新增 Fake-IgH RuntimeHealth 失败→恢复集成测试：PRE-OP 目标时 ring 1 offline 使序列 Failed，旧 offline 样本 reset 返回 ConstraintViolation；fake 外部恢复将两站都设置 online/INIT，重新 receive_process + builder 后仅凭完整有效 INIT 样本与新 timestamp 才能 reset 并重新 begin。代码提交 MotionControlAlgorithms/dev `544f85d2deccb8bf3bec94cc4acfc0601261e9a2`。当前普通 CI `48806517855` pending，IgH compile `48806517754` in_progress。必做：验证本提交的 CI 与恢复测试；先前 HEAD `98207945` 曾有 3 个 fake adapter tests 因缺少有效 cycle_time 配置失败，已于 `3cf366f7` 为 4 个相关用例设置 cycle_time_ns=1'000'000U；HEAD `3cf366f7` IgH compile success。后续需定义真实 startup owner 的 AL 请求动作与物理恢复确认，不要将监视状态 reset 等同设备恢复。严格禁止：非新鲜/不完整/离线/非 INIT 样本清除失败；监督器自动发 AL 请求或授予运动许可；将 Fake-IgH 成功等同 A3-E/HIL/安全验证。依赖：最新 HEAD CI、外部 startup owner、可信 RuntimeHealth/单调时钟、A3-E 实物与原厂 ESI。交付/验收：strict fresh recovery guard 与 fake end-to-end fail/recover/restart 测试已提交，CI 待验证；无本地 build、实物/HIL/Servo On/运动/安全证据。 |
| 2026-12-11 | 04-03/04 | 核对 IgH EtherCAT Application Interface 1.6 后修正启动职责：ecrt_master_activate() 将 slave/master config 交给 IgH internal master FSM 应用；ecrt_master_state/ecrt_slave_config_state 读取状态。sequence monitor 的 begin_next_stage 仅推进观察窗口，不承担逐边 AL request。为 Adapter::Config 新增 AlStateTransitionTimeouts：INIT→PREOP、PREOP→SAFEOP、SAFEOP→OP 毫秒参数，0 保留 IgH default；用 EC_HAVE_STATE_TIMEOUT 保护 ecrt_slave_config_state_timeout()，在 non-RT 且 activation 前设置。所有 PDO binding、mapping-only、startup-SDO-only 新创建的 slave config 都应用 timeout；不支持非零设置或任一调用失败则回滚并不 activate。Fake API 增调用记录、失败注入；新增双从站六次超时参数测试、失败不激活测试，并扩展 StartupSdoCreatesSlaveConfigWithoutPdoBinding 验证 ring 1 的 SDO-only config 也设置超时。代码提交 c6de902271583cee6120d17adc1d9c0aa76e0f59；测试提交 cef2c3b2a0fa6b81a6b32472d4da50fc05285d4e。CI：c6de9022 的 IgH compile 48808835711 success；当前 HEAD cef2c3b2 的普通 CI 48809509479 与 IgH compile 48809509416 最近查询 in_progress。必做：等待并审查当前 HEAD 两条工作流；后续评估 mapping-only slave config timeout 测试与实际 master FSM 观测周期/监视器 deadline 协调。严格禁止：声称 app 使用不存在的 ecrt_master_state_request；把 timeout config 当实时 AL request；把 CI compile 作为真实 ESM/HIL/安全证据。依赖：当前 HEAD CI、IgH 1.6.13 API、A3-E ESI/实物与真实 bus。交付/验收：可选 per-edge timeout 通过 fake 调用和失败回滚逻辑覆盖，IgH compile c6de9022 已通过，最新 HEAD CI 待完成；无本地 build、实物/HIL/Servo On/运动/安全验证。 |
| 2026-12-11 | 04-03/04 | 处理 IgH master FSM 快速推进导致 AL 中间态漏采：新增 EthercatAlTransitionState::IntermediateStateNotObserved。INIT→PREOP 阶段直接观察到 SAFEOP/OP、PREOP→SAFEOP 阶段直接观察到 OP 时，因单次快照无法证明中间边完成时刻与 deadline，采用 fail-closed 终态，不误判 Reached；反向状态/AL Error 仍 UnexpectedState。新增 INIT→PREOP 漏采 SAFEOP 测试，并更新 PREOP→SAFEOP 漏采 OP 测试与 SAFEOP→OP 回退状态断言。代码提交 f3f276039a9907082fd77a145cf48bf7cd2d2408。CI：普通 48810810639 pending，IgH 1.6.13 compile 48810810753 in_progress；旧 HEAD cef2c3b2 的 IgH compile success，普通 CI 未整体完成。后续验证新 HEAD 两条 CI，评估是否需要更高频/事件化状态时间戳以测量实际 AL 边 deadline。不得由慢速周期快照推断未观察到的中间状态发生时间；无本地 build、A3-E/物理 EtherCAT/HIL/Servo On/运动/安全验证。 |
| 2026-12-11 | 04-03/04 | 代码复核发现 EthercatAlStartupSequenceMonitor 类注释仍称 external startup owner 必须 initiate each AL transition，与 IgH internal master FSM 实际所有权矛盾。已修正为：IgH activation 后应用配置并推进 AL 状态；begin_next_stage() 只在上一边观测 Reached 后开启下一观察窗口，不发送 AL request、不执行 recovery、不授予 CiA 402/motion permit；recovery reset 仍需调用方提供 online+INIT 样本。代码提交 fbb4aa5ace904784fb2a691914653413203be054，仅注释修正。CI：AL 漏采实现的 IgH 1.6.13 run 48810810753 success；普通 CI 48810810639 benchmarks success，Linux/Windows 仍 in_progress，且不覆盖后续 HEAD。等待最新 HEAD CI。 |
| 2026-12-11 | 04-03/04 | 复核 IgH 1.6.13/1.6.14 官方 API 与 FSM 源码：ecrt_slave_config_state() 为 master_op/rt_safe 快照，状态由 master FSM 更新且可能滞后几个周期，不提供 AL 转换事件时间戳；ecrt_domain_state() 监控 process-data exchange，需在 ecrt_domain_process() 后读取。明确 EthercatAlTransitionSample::timestamp_ns 是应用观察时间，不是设备 AL 状态切换时刻；Reached/TimedOut 分别表示观察到目标/截止后仍未观察到目标，不代表硬件转换耗时。ecrt_slave_config_state_timeout() 属于 IgH 内部 AL 边 timeout，与应用层快照监督 deadline 分层。建议在读取 runtime_health 后立即取同域 monotonic timestamp，并记录 cycle sequence/诊断状态；过程数据健康另行监控 domain state/WKC。代码 HEAD fbb4aa5a：IgH run 48811770583 success；普通 CI 48811770539 benchmarks success，Linux/Windows in_progress。仅文档/契约澄清，无实机/物理 EtherCAT/HIL 验证。 |
