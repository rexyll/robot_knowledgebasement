# 台达 ASDA-A3-E EtherCAT 启动状态机与 IgH 主站生命周期审查

- 审查日期：2026-12-11
- 关联知识页：《电机与驱动器》§12–§16
- 关联章节任务：04-03 / 04-04
- 风险类别：P1（从站身份识别、Mailbox/CoE 配置、PDO/FMMU、DC 同步和驱动启动）
- 审查类型：Delta ASDA-A3 手册状态机与 EtherLab IgH Master 1.6 Application Interface 文档级映射
- 当前结论：**已形成 INIT→PRE-OP→SAFE-OP→OP 的启动门槛与 IgH API 对应关系；ESI 原件、目标从站身份、固件和真实启动日志仍未取得。**

## 1. 本轮范围

在已有的 A3-E EtherCAT/CoE/PDO/DC、对象单位、CSP 状态机和报警诊断审查基础上，本轮把从站启动阶段映射到 IgH Application Interface 的调用时机，解决以下问题：

1. 手册 ESM 每个转换阶段主站要配置什么；
2. CoE Mailbox/SDO、PDO assignment/mapping、SM/FMMU 和 DC 分别在哪个阶段发生；
3. IgH 哪些配置接口必须在 master activation 前调用；
4. 哪些状态可在 activation 后监视；
5. 为什么 master activation 返回、ESM OP、domain WKC complete 和 DS402 Operation Enabled 是不同放行门槛。

本审查为公开文档/API 对照，不是现场调试步骤或实际设备启动验收。

## 2. ESI 与 identity gate

Delta A3 手册列出的 ESI 文件名为 `Delta ASDA-x3-E rev0.04.xml`，手册描述 A3-E 与 B3-E 共用此系列 ESI。由于尚未取得 ESI XML 原件，本轮不能确认其实际 Vendor ID、Product Code、Revision Number、SM/FMMU、PDO、DC 和固件兼容字段。

IgH 1.6 API 区分两个能力：
- `ecrt_master_slave_config()` 以 alias、position、Vendor ID、Product Code 创建/复用配置；若相同 alias/position 已配置，则检查 Vendor ID/Product Code 是否一致。
- `ecrt_master_get_slave()` 返回 `ec_slave_info_t`，其中包含实际 `vendor_id`、`product_code`、`revision_number`、`serial_number`、`al_state`、端口和 SDO/SM 数量等信息。

前者 API 签名没有 Revision Number 参数；所以应用仍必须显式比较实际 Revision Number 与冻结 ESI/设备清单。不能把 master slave-config 创建成功当作完整 identity 校验。

## 3. Delta 手册 ESM 转换序列

| 状态转换 | 主站动作 | 数据通道结果 |
| --- | --- | --- |
| INIT → PRE-OP | 核对 Vendor ID/Product Code/Revision；DC 模式下校准 DC；配置站地址、SM0/SM1；建立 Mailbox | 可通过 SDO 交换参数；从站可以发送 EMCY |
| PRE-OP → SAFE-OP | 通过 SDO 设置 PDO mapping/DC 相关参数；配置 FMMU 与 SM2/SM3 | 从站向主站发送 TxPDO；可进行 SDO 与 TxPDO 交换 |
| SAFE-OP → OP | 开始主站→从站 RxPDO；启动 master/slave DC 同步 | 双向 PDO + SDO 交换 |

手册对 SM 的方向定义：SM0 mailbox output、SM1 mailbox input、SM2 process data output、SM3 process data input。FMMU 分别用于 process data output/input 和 mailbox status。

反向转换应按状态变化记录：OP→SAFEOP 时停止 RxPDO；SAFEOP→PREOP 关闭 PDO；PREOP→INIT 关闭包括 SDO/PDO 在内的通信。状态转换异常时必须记录源状态、目标状态、AL status/error 和具体超时阶段。

本轮手册文字证据来自 Delta 官方用户手册链接（台账 #1821）及第三方可检索副本（#1824）。另一个可打开的 device.report 文本副本显示文档代码为 2023-03-23（新台账 #1828）；由于它不是 Delta 官方托管文件且版本代码与 2024-01-24 官方文件不同，本轮仅用于定位 ESM 章节文本，不将它作为 2024 修订版图片/图表已核验的证据。PDF 页面截图在当前 web 工具中不可访问，故不对未实际查看的流程图/ESI 内容作图像层面判断。

## 4. IgH 配置期与激活期

### 4.1 Identity / slave config

`ecrt_master_get_slave()` 读取实际扫描到的 identity；`ecrt_master_slave_config()` 建立配置句柄。应用应先比对 Vendor/Product/Revision，再使用已批准的 alias/position 与 identity 建立配置对象。对目标型号不要猜测或复用未知从站 identity 常量。

### 4.2 PDO / SM / FMMU

`ecrt_slave_config_pdos()` 用 `ec_sync_info_t` 指定完整 SyncManager/PDO 配置，是 PDO assignments/mappings 和 SM 配置的便捷封装。随后通过 `ecrt_slave_config_reg_pdo_entry()` 或 `ecrt_domain_reg_pdo_entry_list()` 注册要放入 domain 的 PDO entry。IgH API 文档指出，entry 注册会检查它是否已经映射，并为相关 SyncManager/FMMU 提供从站配置；offset 与 bit-position 由 API 计算，不由应用猜测。以上配置应在 `ecrt_master_activate()` 前完成。

### 4.3 SDO startup 配置

`ecrt_slave_config_sdo()` 是预先登记的启动 SDO 配置，主站配置从站时下载，通常在 master activation 时发生，并可能在从站掉电恢复后重复执行。API 明确要求 PDO assignment/mapping 用 PDO 专用接口，不应以通用 SDO 再写一份相同配置。任何 startup SDO 必须有设备版本/参数来源/审批记录；当前没有针对目标 A3-E 的写入列表。

### 4.4 Distributed Clocks

`ecrt_slave_config_dc()` 设置 AssignActivate、SYNC0/1 cycle 和 shift，且必须在 master activation 前调用。AssignActivate 为 vendor-specific，必须读取 ESI 的 `Device -> Dc -> AssignActivate`。cycle API 参数使用绝对 ns；若 ESI 只提供 CycleTimeSync0Factor，需要按应用周期 T 计算。SYNC0 shift 应来自 ESI ShiftTimeSync0 或经验证配置，不能任意填入。A3 手册给出 A3-E/B3-E 125µs 周期单位和可选周期序列，但不提供本轮缺失 ESI 的 AssignActivate 数值和准确 shift 值。

### 4.5 Activation 与 cyclic runtime

`ecrt_master_activate()` 完成应用配置阶段、分配 domain 内部资源、计算逻辑 FMMU 地址，并通知 master state machine 将配置应用到网络。它不是等待全部从站 OP 或驱动已使能的同步屏障。返回后，实时应用应周期调用 `ecrt_master_receive()` 和 `ecrt_master_send()`；用户态应用在 activation 后获取 `ecrt_domain_data()`。

对每轮数据：
- `ecrt_master_application_time()` 应在固定的实时周期相位调用；
- `ecrt_master_receive()` 接收并分发 datagram；
- `ecrt_domain_process()` 处理本轮 domain datagram/WKC；
- `ecrt_domain_state()` 读取最近一轮过程数据交换状态；
- 更新应用过程映像后 `ecrt_domain_queue()`；
- 根据 DC 架构排队 reference/slave clock synchronization datagrams；
- `ecrt_master_send()` 发送排队数据。

`ecrt_slave_config_state()` 可读取目标 slave config 的 online/operational/al_state，但状态由 master state machine 异步更新，可能需要若干周期；实时 domain 交换状态应单独读取 `ecrt_domain_state()`。不能以全局 master link_up 代替目标从站状态。

## 5. 启动验收门槛

本报告建议将启动过程划分为独立门槛：

| Gate | 门槛 | 未通过时处理 |
| --- | --- | --- |
| G0 Identity | 实际 Vendor/Product/Revision 与冻结 ESI/设备清单一致 | 直接 fail-closed |
| G1 PRE-OP Mailbox | 目标从站 PRE-OP，CoE SDO 通信可用 | 不进行 PDO/DC 进一步配置 |
| G2 PDO/SM/FMMU | 映射、方向、位宽、SM/FMMU 和 domain 注册定义一致 | 不激活带错位风险的过程映像 |
| G3 DC | AssignActivate/cycle/shift 来源和配置一致，具备同步监测 | 不授予 DC 轴运行许可 |
| G4 SAFE-OP | 从站 SAFE-OP，TxPDO 可用；主站清楚此时不是完整 RxPDO 通道 | 仅保留输入监视，不使能轴 |
| G5 OP + domain | 从站 OP、domain WC 和 PDO age 满足项目门槛 | 标记数据无效 |
| G6 CiA 402 | 6041h 状态、6061h 实际模式和报警满足需求 | 不授予 drive permit |
| G7 机器许可 | homing/零点、限位、抱闸、安全链和应用 permit 均通过 | 不授予 motion permit |

Gate 数量和表述属于本知识库架构建议，不是制造商/IgH 规范规定的认证流程。连续多少周期 WKC 完整、DC 误差允许范围、PDO age 允许阈值均应由项目周期、从站数量、实时性和风险分析确定，本轮不指定未经验证的固定数字。

## 6. 当前未关闭项

- 目标 ESI XML 原件、版本、SHA-256 未取得；
- Vendor ID/Product Code/Revision 与目标实物 identity 未核验；
- ESI 中 SM/FMMU/PDO/DC/AssignActivate 未解析；
- PRE-OP Mailbox/SDO 访问未连接真实驱动器；
- IgH 1.6.13 的实际启动配置、PDO/FMMU 与 DC 行为未在目标设备测试；
- INIT→PRE-OP→SAFE-OP→OP 真实转换/超时日志未取得；
- DC 同步监测和长期时序数据未取得；
- 未执行任何 startup SDO 写入、RxPDO 输出、Servo On 或运动控制。

**结论：** 本轮完成文档/API 级启动时序和 IgH lifecycle 映射；没有连接真实伺服驱动器、写入 SDO、切换 ESM、发送 PDO、使能电机或完成 HIL/实机测试。

## 7. 来源

1. Delta Electronics, *ASDA-A3 Series Servo Drive User Manual*, 文件标识 DELTA_IA-ASD_ASDA-A3_UM_EN_20240124，2024-01-24，官方 PDF 入口（台账 #1821）。本轮未能通过当前 PDF 页面截图接口查看页面图像。
2. 同一手册的 EM Group 可检索文本副本（台账 #1824），作为文字检索辅助，非 Delta 官方托管文件。
3. Device.report 的 *DELTA ASDA-A3 Series Servo Drive User Manual* 可检索文本页（台账 #1828），其展示的手册标识为 DELTA_IA-ASD_ASDA-A3_UM_EN_20230323；版本与 2024-01-24 官方文件标识不同，只用于定位 ESM 段落，不推断两版图表完全一致。
4. EtherLab IgH EtherCAT Master 1.6 Application Interface（台账 #1827），当前公开 Doxygen 显示版本 1.6.14；项目历史环境为 1.6.13，目标接口是否存在必须按实际头文件/库核对。

**审查边界：** 仅为公开文档/API 对照。没有设备身份、参数、PDO、DC 或启动实测；没有任何运动/安全测试。