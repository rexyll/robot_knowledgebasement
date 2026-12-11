# 台达 ASDA-A3-E EtherCAT / CoE / CiA 402 接口配置审查

- 审查日期：2026-12-11
- 关联知识页：`knowledge/actuators/电机与驱动器.md` §11–§12
- 关联章节计划：04-03 / 04-04
- 风险类别：P1（型号接口、实时通信、驱动使能与安全功能）
- 审查类型：制造商用户手册与产品目录的文档级核对
- 当前结论：**已形成系列手册级 EtherCAT 接口画像和主站适配检查表；ESI 文件本体、准确 SKU/固件组合和设备实测仍未闭环。STO 认证状态不得视为已完成。**

## 1. 证据来源与使用限制

本轮以 Delta《ASDA-A3 Series Servo Drive User Manual》，文件标识 `DELTA_IA-ASD_ASDA-A3_UM_EN_20240124`（2024-01-24）第 13 章为主要技术依据。官方文件入口为来源台账 #1821；可检索文本副本登记为 #1824。文本副本由第三方 EM Group 托管，不是制造商签发渠道；对官方 PDF 与副本 PDF 的页面截图提取均未成功，因此本次只使用可检索的文字表格/正文，没有把不可见图像细节当成已核验证据。

另使用 Delta 官方《ASDA-A3 Series》产品目录，文件日期 2025-02-24，登记为来源台账 #1825。它对 STO 有重要限定：目录列出内置 STO，并注明适用于 -M/-E 型号，但同时标注“to be certified”。因此不能据此声称该产品已取得某一 SIL/PL 认证，亦不能把“手册列有 STO”解释为目标机器安全链已合格。

## 2. EtherCAT 通信架构

用户手册 §13.2.1 对 A3-E 系列给出的配置摘要如下：

| 项目 | 手册描述 | 工程解释/限制 |
| --- | --- | --- |
| 物理层 | 100BASE-TX | 是产品接口规格，不代表整条网络的实时性能。 |
| 通信连接器 | 2 × RJ45 | 接口/端口的 IN/OUT 方向仍须按设备标识和手册图核对。 |
| 网络拓扑 | Line connection | 不能因此假设所有主站支持的环网冗余能力均可用。 |
| 链路 | 2 × 100 Mbps full duplex | 不能直接换算为可用 PDO 带宽或确定性周期。 |
| 最大帧长 | 1,484 bytes | 配置规划应考虑帧内多从站数据和协议开销。 |
| SyncManager | SM0 mailbox output；SM1 mailbox input；SM2 process data output；SM3 process data input | 邮箱与实时过程数据分区，必须与 ESI、主站配置和设备状态匹配。 |
| FMMU | FMMU0 process data output；FMMU1 process data input；FMMU2 mailbox status | 不应把 FMMU 逻辑区与应用层对象索引混为一谈。 |
| 应用协议 | CoE（CANopen over EtherCAT） | SDO 用于对象访问/参数配置，PDO 用于周期数据，EMCY 用于紧急事件通知。 |
| 同步方式 | DC-Synchronous（SYNC0）或 asynchronous Free Run | 同步方式必须与主站任务周期、设备配置和测量结果共同确认。 |
| 设备配置文件 | IEC 61800-7 CiA DS402 | 需继续区分 EtherCAT ESM 与 CiA 402 驱动状态机。 |

## 3. ESI 文件身份与缺口

手册 §13.1.2 表明：
- Delta 控制器的特定配置流程无需用户另行导入 ESI；
- 使用非 Delta 控制器时，需要导入从站 ESI；
- 手册给出的 XML 名称为 `Delta ASDA-x3-E rev0.04.xml`；
- 手册说明 A3-E 与 B3-E 共用该 ESI 文件，并在文件中列出多组默认 PDO 配置。

**本轮未取得 ESI XML 实际文件**，所以没有核对：
- Vendor ID、Product Code、Revision Number 和产品变体条目；
- ESI 文件的修订日期、校验和及与目标驱动器固件的兼容范围；
- SyncManager、FMMU、Mailbox、DC 参数和 PDO map 的 XML 原始定义；
- ESI 声明与实物上传的 1018h Identity Object 是否一致。

不得根据名称 `ASD-A3-0221-E` 或手册里的示例型号猜写 EtherCAT 身份字段。非 Delta 主站项目必须保存实际使用的 ESI 原文件、下载来源、版本、SHA-256 和设备身份读回记录。

## 4. 两套不同的状态机

### 4.1 EtherCAT State Machine（ESM）

手册用 P0.002 监视变量 119 显示 EtherCAT 状态：

| 显示值 | EtherCAT 状态 | 手册说明 |
| --- | --- | --- |
| 1 | INIT | 上电初始化完成；尚不能进行报文数据交换。 |
| 2 | PRE-OP | 可进行 SDO 邮箱数据交换；有报警时可通过紧急消息通知主站。 |
| 4 | SAFE-OP | 可使用 SDO 和 TxPDO 从站到主站的数据交换。 |
| 8 | OP | SDO、TxPDO、RxPDO 数据交换均允许。 |

手册描述的主要迁移职责：
- INIT → PRE-OP：主站核对从站 Vendor ID、Product Code、Revision Number；进行 DC 校准（选择 DC 模式时）；配置 SM0/SM1 并建立邮箱通信。
- PRE-OP → SAFE-OP：主站通过 SDO 配置 PDO map 和 DC 参数，配置 FMMU、SM2/SM3，并验证从站进入 SAFE-OP。
- SAFE-OP → OP：主站开始发送 RxPDO，并启动主从 DC 同步。

### 4.2 CiA 402 Drive State Machine

CiA 402 管的是驱动器本身的运行/使能状态，不是 EtherCAT 总线状态。典型诊断对象为：
- `6040h` Controlword：主站写入，包含 Switch on、Enable voltage、Quick stop、Enable operation、Fault reset 以及与运行模式有关的命令位。
- `6041h` Statusword：驱动器只读反馈状态。
- `603Fh` Error code：驱动器错误代码，手册列为只读且 PDO 可映射。

因此，EtherCAT 到 OP 不能等同于 CiA 402 已进入 Operation Enabled；同样，CiA 402 的使能状态也不能替代主站链路健康、PDO 新鲜度和机器安全许可判定。驱动器使能必须受独立安全链和上层状态机约束。

## 5. CiA 402 运行模式与对象

手册列出的 A3-E EtherCAT 运行模式包括：

| 6060h 值 | 模式 | 说明 |
| ---: | --- | --- |
| 1 | PP — Profile Position | 驱动器内部按轮廓参数执行位置运动。 |
| 3 | PV — Profile Velocity | 驱动器根据目标速度及加减速参数形成速度轨迹。 |
| 4 | PT — Profile Torque | 驱动器内部按目标转矩/转矩斜坡执行。 |
| 6 | HM — Homing | 按回零方法、回零速度/加速度等参数建立位置参考。 |
| 8 | CSP — Cyclic Synchronous Position | 主站周期发送目标位置，驱动器按同步周期接收。 |
| 9 | CSV — Cyclic Synchronous Velocity | 主站周期发送目标速度。 |
| 10 | CST — Cyclic Synchronous Torque | 主站周期发送目标转矩。 |

关键对象应按其数据类型、访问权限、单位和当前 PDO 映射逐项核验，至少包括：
- `6060h/6061h`：运行模式命令/实际显示；
- `6040h/6041h`：Controlword / Statusword；
- `607Ah/6064h`：目标位置 / 实际位置（PUU）；
- `60FFh/606Ch`：目标速度 / 实际速度；
- `6071h/6077h`：目标转矩 / 实际转矩；
- `603Fh`：错误代码；
- `6093h`：Position factor，位置单位换算要结合该对象和电子齿轮等参数一起核验。

**位置、速度、转矩缩放不得凭 CiA 402 通用习惯推断。** 手册同时列出内部位置值 6063h（Pulse）和应用位置值 6064h（PUU）；速度对象的单位、转矩对象的百分比基准、位置因子、电子齿轮以及实际电机编码器配置都必须结合准确固件与电机参数核对。不得把编码器位数直接当成机器人输出端的实际位置分辨率。

## 6. PDO 映射结构

手册定义：
- RxPDO 映射对象：`1600h–1603h`；
- TxPDO 映射对象：`1A00h–1A03h`；
- RxPDO/TxPDO assignment 对象：`1C12h/1C13h`；
- 每组可配置的映射对象数量受手册所述映射组容量限制；
- 第四组 PDO 是手册建议给 Omron 控制器的配置，不应默认作为所有控制器的首选。

方向以伺服驱动器为基准：
- **RxPDO**：主站写到驱动器的数据；
- **TxPDO**：驱动器发回主站的数据。

代表性字段：
- Group 1 Rx：6040h Controlword、607Ah Target position、60FFh Target velocity、60B8h Touch probe function。
- Group 1 Tx：6041h Statusword、6064h Position actual、606Ch Velocity actual、60B9h Touch probe status、60BAh touch probe position、60FDh Digital inputs。
- Group 3 Rx：6040h、607Ah、60FFh、6071h Target torque、6060h Modes of operation、60B8h Touch probe function。
- Group 3 Tx：6041h、6064h、606Ch、6077h Torque actual、6061h Modes of operation display、60B9h、60BAh、60FDh。
- Group 4（Omron suggested）另含正/负转矩限制 60E0h/60E1h 和 603Fh Error code。

手册给出了动态映射的示例顺序：先禁用 PDO assignment，再禁用对应映射、设置映射条目、更新 RxPDO/TxPDO assignment，最后重新启用 assignment。此处只记录配置顺序和对象关系，不构成可直接写入设备的参数脚本；实际操作必须以准确版本 ESI、手册、设备状态及经审核的调试流程为准。

## 7. DC-Synchronous 与周期约束

手册 §13.2.2 说明：
- A3-E/B3-E 的 SYNC0 周期单位为 125 µs；
- 小于 1 ms 的手册列举周期为 125、250、500 µs；
- 1 ms 以上以 1 ms 为单位累加（示例范围 1–10 ms）；
- 若同一配置包含 A2-E，周期单位按 A2-E 的 1 ms 最小单位处理；
- 同步延迟参数按手册公式与周期共同计算。

这只是设备手册的可配置周期/同步要求，不代表任意主站、任意 CPU、PDO 长度、布线和从站数量下都能达到相同的实时抖动或同步精度。实际工程需要记录主站周期、DC 配置、参考时钟、从站延迟、WKC、丢帧、周期抖动和长时间运行结果。

## 8. 通信监控与故障处理边界

手册提供两个值得纳入诊断的监视量：
- P0.002 监视代码 119：EtherCAT 状态机当前状态；
- P0.002 监视代码 120：通信错误率/计数趋势；持续增加表示通信干扰线索（手册注明 A3-L 例外，不能把这个例外误套到 A3-E）。

P3.022 为 EtherCAT PDO timeout setting：
- UZ 子字段决定 AL180 的允许超时持续时间，单位 ms，适用全部运行模式；
- YX 子字段决定 AL3E3 的允许周期数，适用 CSP/CSV/CST；手册以通信周期 4 ms、允许 2 个周期后触发为例。

**AL180/AL3E3 是产品诊断/报警语义，不是安全停止功能定义。** 不得从报警名推断驱动器一定执行受控减速、STO、抱闸或进入某个安全状态。故障策略必须依据具体手册、参数、系统安全分析和现场验证确定。

## 9. 与 IgH Master / 机器人控制器集成的验证清单

本清单用于后续设计与测试计划，不表示本轮已连接驱动器或完成 HIL：

1. **身份匹配**：读回 1018h Identity Object，对照 ESI 的 Vendor ID / Product Code / Revision；保留 XML 及 SHA-256。
2. **主站配置**：确认 ESI 版本、PDO assignment、SyncManager/FMMU、Mailbox 与 DC 配置是否与准确固件相符。
3. **状态机分层**：独立记录 ESM INIT/PRE-OP/SAFE-OP/OP 和 CiA 402 Statusword 状态；不能将 OP 当成轴可运动许可。
4. **只读基线**：先检查设备身份、状态、报警、模式显示、实际位置/速度/转矩和通信计数；记录单位及缩放配置。
5. **PDO 核验**：导出 RxPDO/TxPDO 实际映射，逐项比较 index/subindex、bit length、方向、单位、PDO validity 和应用结构体布局。
6. **实时同步**：测量主站实际周期、release jitter、DC 参考时钟、SYNC0、PDO 更新偏差与 WKC；按目标负载进行持续回归。
7. **故障注入**：在受控实验条件下测试断链、从站掉电、PDO 超时、EMCY、AL 状态降级、重新上线和恢复许可；区分报警、驱动状态和机器安全链的响应。
8. **运动验证门**：任何真正使能、点动、CSP/CSV/CST 目标下发、抱闸动作或 STO 测试，均需准确电机/驱动 SKU、风险评估、机械约束、独立停止链、现场防护和专业审核。不得用本知识页代替设备操作手册或安全作业许可。

### 与现有软件在环证据的边界

现有 IgH Master + KickCAT SIL 工作可以验证主站状态管理、PDO 结构、WKC、DC 配置和通信故障状态机的一部分；它不能代替实际 ASDA-A3-E 从站固件、CoE 对象语义、PDO 默认配置、STO 回路、真实编码器、制动器、热行为和电机运动验证。未经真实设备测试，不得把 KickCAT 仿真通过标注成 Delta 伺服兼容性验收。

## 10. 本轮未关闭项

| 项目 | 状态 | 关闭证据 |
| --- | --- | --- |
| Delta ESI XML 实际文件 | 未取得 | 官方下载文件、文件版本、SHA-256、XML 解析结果 |
| ESI ↔ 设备身份/固件匹配 | 未核验 | 1018h 实际读回和制造商兼容说明 |
| 准确 PDO map 与固件关系 | 未验证 | 实物上传的 PDO 配置、ESI 对照和主站映射日志 |
| 对象缩放/单位 | 未完成完整核验 | 6063h/6064h/606Ch/6077h/6093h 与电子齿轮/电机配置的逐对象校核 |
| DC 实际同步精度 | 未测试 | 主站周期日志、DC 误差测量、长时间运行记录 |
| AL180/AL3E3 故障响应 | 未测试 | 经批准的 PDO timeout 故障注入与响应记录 |
| STO 认证 | 未取得 | Delta 当前有效安全证书/评估报告、适用型号和固件范围 |
| HIL/实机运动/安全回路 | 未执行 | 受控台架、风险评估、故障注入、停止测试和验收报告 |

**最终结论：** 本轮完成 A3-E EtherCAT/CoE/DS402 手册接口结构化审查，形成可供后续 IgH 主站适配工作的对象与状态机检查框架；没有获取 ESI 原件、接入真实驱动器、发送 PDO 运动目标、测量 DC 精度、测试 STO 或完成安全认证。04-03/04 继续进行中。

## 11. 来源

1. Delta Electronics, *ASDA-A3 Series Servo Drive User Manual*, 文件标识 `DELTA_IA-ASD_ASDA-A3_UM_EN_20240124`，2024-01-24，官方文件入口：<https://filecenter.deltaww.com/Products/download/06/060201/Manual/DELTA_IA-ASD_ASDA-A3_UM_EN_20240124.pdf>。用户手册第 13 章；来源台账 #1821。
2. 同一用户手册的可检索文本副本：<https://www.em.co.za/core/media/media.nl?c=4501092&h=CqpmC8TFWgOvbECqrvf0LQWM-OACL0PQxiDurN5jcsXLP01_&id=60691616>。仅作文字检索辅助，非制造商托管副本；来源台账 #1824。
3. Delta Electronics, *Digitized Automation for a Changing World — ASDA-A3 Series*, 文件日期 2025-02-24：<https://filecenter.deltaww.com/Products/download/06/060201/Catalogue/DELTA_IA-ASDA_ASDA-A3_C_EN_20250224.pdf>。产品目录 p.5（PDF page 6）显示 STO 功能脚注“to be certified”；来源台账 #1825。

**审查边界：** 本轮是公开资料的文档级核对，不是产品兼容性认证、总线性能测试、驱动参数配置审查或安全功能验证；未连接真实伺服驱动器，未执行任何运动或使能动作。
