# 台达 ASDA-A3-E 对象缩放与 IgH 过程映像接口审查

- 审查日期：2026-12-11
- 关联知识页：knowledge/actuators/电机与驱动器.md §12–§13
- 关联章节计划：04-03 / 04-04
- 风险类别：P1（位置单位、实时过程映像、驱动器参数和运动控制）
- 审查类型：Delta 用户手册对象字典/ PDO 表及 IgH Application Interface 文档级核对
- 当前结论：**已把 A3 系列手册中的 PUU/E-Gear/速度/转矩单位与手册 PDO 位宽转成主站适配约束；Delta ESI 原件、目标驱动身份/固件、真实 PDO assignment 和 IgH 实机过程映像均未取得或验证。**

## 1. 审查问题与证据等级

前一轮已整理 A3-E EtherCAT、CoE、ESM、CiA 402、PDO 组、DC 和通信超时边界。本轮进一步回答三个落地问题：

1. 驱动器的内部 Pulse、应用位置 PUU、目标位置与反馈位置之间是什么关系？
2. 速度和转矩 PDO 原始值应按什么单位解释？
3. 手册 PDO 组能推导出多大的过程数据载荷，以及 IgH 应如何取得实际映像偏移？

证据分为制造商手册定义、基于手册位宽的算术推导、IgH API 文档约束三类。所有手册参数示例均不视作本项目驱动器已读回值。

## 2. ESI 获取路径：入口已确认，文件原件仍未取得

Delta 官方 ASDA-A3 产品页提供产品资料/下载中心入口：

- 产品页：<https://www.deltaww.com/en-US/products/Servo-Systems-AC-Servo-Motors-and-Drives/4102>
- 下载中心入口：<https://downloadcenter.deltaww.com/en-US/DownloadCenter?CID=06&itemID=060201&sort_dir=DESC&sort_expr=cdate&v=1>

Delta 用户手册给出的 ESI 文件名为 Delta ASDA-x3-E rev0.04.xml，并说明 A3-E 与 B3-E 使用同一 ESI 文件。该描述只能说明手册列出的文件名/系列关系，不能证明该 XML 当前版本适用于某一台目标设备的硬件和固件。

本轮可以确认 Delta 产品页和下载中心入口，但下载中心的动态内容未能通过当前访问方式解析；没有取得 XML 二进制原件。因此以下字段均保持未知，不从型号代码猜测：

- XML 的实际版本、发布日期和 SHA-256；
- Vendor ID、Product Code、Revision Number；
- SyncManager、FMMU、DC 支持数据和 PDO 映射项；
- ESI 声明的兼容固件范围及与目标设备 1018h Identity Object 的一致性。

**关闭门槛：** 取得 Delta 原始 XML，保存原始文件及 SHA-256；解析 identity、SM/FMMU、PDO、DC 项；再与实物 1018h Identity Object 读回和制造商固件兼容声明核对。不得用第三方 ESI 镜像或猜测的 identity 常量替代原始文件。

## 3. 位置对象和内部位置分辨率

Delta 用户手册给出的关键对象定义：

| 对象 | 含义 | 类型/方向 | 单位 |
| --- | --- | --- | --- |
| 6062h | Position demand value | INTEGER32 / RO | PUU |
| 6063h | Position actual internal value | INTEGER32 / RO | Pulse |
| 6064h | Position actual value | INTEGER32 / RO | PUU |
| 607Ah | Target position | INTEGER32 / RW | PUU |
| 6093h | Position factor | UNSIGNED32 ARRAY / RW | Numerator / Feed_constant |

手册说明 ASDA-A3/A3-B3 驱动器内部位置分辨率为每电机转 16,777,216 pulse。这个值属于驱动器内部位置表示/换算，不应解释成物理编码器位数、机械精度或输出轴分辨率。

因此：
- 6063h 读回的是内部 Pulse 域；
- 6064h 和 607Ah 使用 PUU；
- 控制器不能把 6063h 原始值直接写入 607Ah；
- PUU 的物理意义由项目约定和 E-Gear/机械传动标定决定。

## 4. E-Gear 数学关系

手册 §6.2.5 将 P1.044 定义为 E-Gear Numerator（记为 N），P1.045 定义为 Feed constant / Denominator（记为 M）。按手册内部 Pulse 与 User Unit 的换算：

\[
\text{PUU per motor rev}=16{,}777{,}216\times\frac{M}{N}
\]

\[
\text{motor rev}=\text{PUU}\times\frac{N}{16{,}777{,}216\times M}
\]

手册示例 P1.044=16,777,216、P1.045=100,000，可推导为每电机转 100,000 PUU。此为手册算例，不代表目标驱动器的默认值、当前值或本项目最终单位配置。

若外部传动比 R 定义为电机转数/输出轴转数，丝杠导程为 L，则理想换算为：

\[
\text{output rev}=\frac{\text{PUU}\times N}{16{,}777{,}216\times M\times R}
\]

\[
\text{linear travel}=\frac{\text{PUU}\times N\times L}{16{,}777{,}216\times M\times R}
\]

该换算未覆盖机械零点、方向、背隙、弹性、热漂移和实际传动误差；它不是绝对定位精度或重复定位精度计算。位置因子 6093h 的对象字典描述映射到 P1.044/P1.045，但切换通信模式、掉电保持和具体固件下的实际值仍需设备只读核验。

## 5. 速度与转矩对象单位

| 对象 | 数据类型 | 手册单位 | 工程解释 |
| --- | --- | --- | --- |
| 60FFh Target velocity | INTEGER32 | 0.1 rpm | raw × 0.1 = rpm |
| 606Ch Velocity actual value | INTEGER32 | 0.1 rpm | raw × 0.1 = rpm |
| 6071h Target torque | INTEGER16 | 0.1% | raw 1000 = 100.0% rated motor torque |
| 6074h Torque demand value | INTEGER16 | 0.1% | 转矩需求百分比 |
| 6077h Torque actual value | INTEGER16 | 0.1% | 转矩反馈百分比 |
| 6076h Motor rated torque | UNSIGNED32 | 0.001 N·m | raw × 0.001 = N·m |

在 6076h 的值正确对应已配置电机额定转矩这一前提下，可将 6077h 的额定转矩百分比换算为估计的电机轴转矩：

\[
T_{estimated}=\frac{6077_{raw}}{1000}\times(6076_{raw}\times0.001\;\text{N\cdot m})
\]

该值是基于驱动器内部电流/转矩模型和对象语义的反馈估计，不是外置扭矩传感器测量值。不能用它跳过电机型号、参数、负载惯量和机械传动链的检查。

## 6. PDO 示例映像长度推导

按手册所列 Group 1/Group 2 PDO 条目和对象位宽，可得到以下 payload 长度：

| 组别 | 方向 | 对象及位宽 | 总长度 |
| --- | --- | --- | ---: |
| Group 1 Rx / 1600h | 主站 → 驱动器 | 6040h 16 + 607Ah 32 + 60FFh 32 + 60B8h 16 | 96 bit / 12 byte |
| Group 1 Tx / 1A00h | 驱动器 → 主站 | 6041h 16 + 6064h 32 + 606Ch 32 + 60B9h 16 + 60BAh 32 + 60FDh 32 | 160 bit / 20 byte |
| Group 2 Rx / 1601h | 主站 → 驱动器 | Group 1 Rx + 6071h 16 | 112 bit / 14 byte |
| Group 2 Tx / 1A01h | 驱动器 → 主站 | Group 1 Tx + 6077h 16 | 176 bit / 22 byte |

长度是所列 PDO 条目 bit length 的求和；不包含上层 C/C++ 应用结构体的 padding，也不是 domain 中固定绝对 offset。Group 3 还包括运行模式字段 6060h/6061h；若要使用该组，应以实际 ESI 和设备 PDO assignment 为准，不从其他组推测。

## 7. IgH Application Interface 映射关系

IgH Master 1.6 Application Interface 提供以 PDO entry 的 index/subindex 注册过程映像字段的接口。主站注册时返回/填充应用访问所需的 domain offset；可通过 bit-position 输出处理非字节对齐字段。ecrt_domain_reg_pdo_entry_list() 使用注册表中每个 entry 的 offset 输出指针。domain size 在主站激活后才可作为映像范围检查依据。

适配层应遵循：

1. 配置阶段固定 slave config 和 PDO mapping，逐字段注册 index/subindex；
2. 保存 IgH API 返回的 offset 和 bit position，避免人工推算/硬编码；
3. master activate 后检查 domain size，确保每个字段位于有效区间；
4. 对有符号 INTEGER16/INTEGER32 使用相应有符号类型和明确 endian 解码；
5. 把 raw value、设备单位、工程单位、机械轴单位分层，不把 PUU 直接当作 rad/mm；
6. ESM、CiA 402 驱动状态、上层运动许可和机器安全链分层管理。

这属于适配设计检查框架，不是能直接写入设备或使能运动的运行脚本。本轮没有执行真实主站连接，也没有得到 Delta 实际 ESI/过程映像。

## 8. 本轮结果和未关闭项

| 项目 | 结果 | 后续证据 |
| --- | --- | --- |
| 6063h / 6064h / 607Ah 单位区分 | 手册级确认 | 目标固件对象读回 |
| 内部 16,777,216 pulse/rev | 手册级确认 | 不得误标为物理定位精度 |
| 6093h 与 P1.044/P1.045 | 手册级关系已整理 | 准确通信模式下读取当前值及掉电/模式切换行为 |
| 60FFh/606Ch、6071h/6077h/6076h | 手册单位已整理 | 实物只读基线和制造商确认 |
| Group 1/2 payload 字节数 | 按手册位宽推导 | ESI、当前 PDO assignment 及 IgH domain 核验 |
| Delta ESI 原始 XML | 未取得 | 下载原件、hash、解析和身份匹配 |
| IgH 实际 offset/domain size | 未测试 | 接入目标从站后的注册日志与 domain 快照 |
| CSP 目标精度、跟随误差和停止行为 | 未测试 | 经批准的受控 HIL/台架验证 |
| STO/安全回路 | 未测试 | 当前安全手册、证书和完整机器安全验证 |

**结论：** 本轮完成公开文档级单位/映像结构化；不表示 ESI 下载、型号固件匹配、PDO/DC 性能、CSP 运动或安全功能通过。没有连接真实伺服驱动器，没有执行参数写入、Servo On、点动或目标位置下发。

## 9. 来源

1. Delta Electronics, *ASDA-A3 Series Servo Drive User Manual*, 文件标识 DELTA_IA-ASD_ASDA-A3_UM_EN_20240124，2024-01-24，官方 PDF：<https://filecenter.deltaww.com/Products/download/06/060201/Manual/DELTA_IA-ASD_ASDA-A3_UM_EN_20240124.pdf>（来源台账 #1821）。因官方 PDF 页面截图提取不可用，本轮对象表格/正文核对辅以同文第三方文本副本。
2. 同一手册可检索文本副本：<https://www.em.co.za/core/media/media.nl?c=4501092&h=CqpmC8TFWgOvbECqrvf0LQWM-OACL0PQxiDurN5jcsXLP01_&id=60691616>（来源台账 #1824）。非 Delta 官方托管源，仅作文本检索辅助。
3. Delta 官方 ASDA-A3 产品页：<https://www.deltaww.com/en-US/products/Servo-Systems-AC-Servo-Motors-and-Drives/4102>；链接至 Delta Download Center（来源台账 #1826）。本轮未获得 ESI 原始 XML。
4. EtherLab IgH EtherCAT Master 1.6 Application Interface 文档：<https://docs.etherlab.org/ethercat/1.6/doxygen/group__ApplicationInterface.html>（来源台账 #1827）。用于核对 PDO entry 注册、offset/bit-position 和 domain size API。

**审查边界：** 公开资料和 API 文档审查；无真实设备参数上传、总线连接、运动输出、HIL 或安全测试。