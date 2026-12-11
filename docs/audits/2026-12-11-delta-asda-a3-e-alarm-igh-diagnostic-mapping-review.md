# 台达 ASDA-A3-E 报警与 IgH 主站诊断映射审查

- 审查日期：2026-12-11
- 关联知识页：《电机与驱动器》§11–§15
- 关联章节任务：04-03 / 04-04
- 审查类型：Delta ASDA-A3 用户手册报警/参数/监视变量与 IgH EtherCAT Master 1.6 API 文档交叉审查
- 当前结论：**已建立 AL009、AL180、AL3E3、AL185 与主站诊断数据映射；目标设备参数、CoE emergency 实际上报和实机故障行为仍未验证。**

## 1. 型号差异

ASDA-A3 用户手册将 AL185 定义为 Bus hardware error（错误码 8120h），AL180 定义为 Bus communication timeout（错误码 8130h）。P3.018.Z 字段描述为 AL185 communication disconnection detection setting。不得把旧版 ASDA-A2-E 手册中 AL185 的 EtherCAT connection error 或 AL180 的 Node guarding/Heartbeat error 描述直接套用到 A3-E。

## 2. 报警表的 Servo 状态分类

| 报警 | A3 手册描述 | Error type | Servo state |
| --- | --- | --- | --- |
| AL009 | Excessive deviation of Position command | ALM | OFF |
| AL180 | Bus communication timeout | ALM | OFF |
| AL3E3 | Communication synchronization signal timeout | WARN | ON |
| AL185 | Bus hardware error | ALM | OFF |

AL3E3 的 WARN/Servo ON 不意味着机器可以安全继续运行；主站仍须按 PDO 目标新鲜度、周期完整性和机器风险策略门控运动。ALM/Servo OFF 也不代表机械静止、制动器已锁定或 STO/机器安全链已经满足。

## 3. 报警触发和参数

### AL009

命令位置与反馈位置之差超过 P2.035 时触发。手册列出的原因包括偏差阈值过低、增益不足、速度/转矩限幅、外部负载过大、E-Gear 设置错误、动力线松动及最大速度限制过低。手册列出的清除方式为 DI.ARST。

CoE 6065h 为 Following error window，数据类型 UNSIGNED32，可 PDO mapping，单位标注 PUU，默认 50,331,648；60F4h 为 Following error actual value。手册把 P2.035 与 6065h 映射关联且默认值相同，但 P2.035 参数表的单位是 pulse，6065h 对象单位是 PUU。目标固件确认前，不自行把两单位视为普适等价。

### AL180

P3.022.UZ 设置允许没有收到 PDO 的时间，单位 ms，适用所有运行模式。范围 0x00（禁用）至 0xFF；示例 UZ=0x01 为 1ms，0x02 为 2ms，0xFF 为 255ms。P3.022 默认值为 0xFF04。手册报警表分类为 ALM/Servo OFF。清除方式包括 NMT reset node、6040h bit 7 Fault reset 或 DI.ARST。

### AL3E3

P3.022.YX 设置 CSP/CSV/CST 模式可允许连续丢失的 PDO 周期数，范围 0x02–0x14。手册示例：周期 4ms、YX=0x02 时，连续 8ms 未收到 PDO 后触发。故障排查还要求核对 OD 1006h 周期与控制器一致，以及控制器发包顺序。对 A3-E 应核对 P3.022.YX，不把 A3-M/A3-F 的 P3.009.U 建议套用到 E 型。A3 报警表把 AL3E3 列为 WARN/Servo ON，因此主站必须自行处理 stale target / feedback，不能等待驱动一定 Servo Off。

### AL185

手册定义通信被切断，原因是通信硬件异常。建议检查通信线缆、连接质量、共地和屏蔽，并观察监视变量 120 是否持续增加。P3.018.Z：
- 0：EtherCAT 进入 OP 后开始断线检测；
- 1：EtherCAT 进入 INIT 后开始断线检测；
- 2：禁用该断线检测。
手册针对 ring topology 建议将其设为 2。这只改变驱动器侧 AL185 检测策略，不代表主站可停止链路、从站、WKC 或 PDO 新鲜度监控。

## 4. 驱动器诊断数据

- P0.002 monitor variable 119：EtherCAT state machine，1/2/4/8 分别为 INIT/PREOP/SAFEOP/OP。
- P0.002 monitor variable 120：Communication error rate；持续增加是通信干扰线索，手册说明除 A3-L 外可用。
- monitor variable 111：驱动器内部 error code，不包含 motion controller 自身错误。
- P4.000–P4.004：最近五条故障记录；低字为 alarm number，高字为 CANopen/DMCNET/EtherCAT 对应 error code。

手册没有承诺 P4 历史记录带绝对时间戳。应用层应在首次观察到报警时同步保存单调时间、轴 ID、slave identity、master/slave/domain 状态、PDO 年龄、6041h/603Fh（若已映射或可读）、监视变量和 P4 原始值。

## 5. IgH CoE Emergency ring

IgH 1.6 Application Interface 提供 CoE emergency ring：
- ecrt_slave_config_emerg_size(sc, elements)：配置缓冲区容量，必须在 master activate 前调用；初始容量为 0，若不配置则消息会被丢弃。
- ecrt_slave_config_emerg_pop(sc, target)：读取一条 8-byte record；byte 0–1 是 little-endian Error Code，byte 2 是 Error Register，byte 3–7 是 Data。
- ecrt_slave_config_emerg_overruns(sc)：读取因 ring 满而丢弃的 emergency 数量。
- EC_HAVE_EMERGENCY：用于检查头文件是否提供该 API。

公开 Doxygen 当前显示 IgH 1.6.14；项目既有环境记录为 1.6.13。必须针对实际安装头文件/库做编译特性检查。CoE emergency 原始 8-byte 记录也不等同于 A3 面板 ALxxx 文本码，不能假设每个 AL 都逐项发出相同 emergency。

## 6. IgH 与驱动器诊断交叉定位

建议分四层记录：
1. 链路/拓扑：master link state、冗余 link state；
2. 目标从站：online、operational、al_state；
3. 过程数据：domain working_counter、wc_state、预期 WKC、PDO 年龄；
4. 驱动器：AL code、6041h/603Fh、P4 历史、P0.002-119/120 和 CoE emergency。

常见组合：
- AL009 + link/WKC 正常 + 60F4h 高：优先排查负载、限幅、增益、E-Gear、单位/标定。
- AL180/AL3E3 + link/ESM/WKC 异常：交叉检查主站发包、周期时序、PDO 接收与 P3.022。
- AL185 + P0.002-120 连续递增：检查物理连接、屏蔽接地和端口；link_up 为真不能排除目标轴路径异常。
- P3.018.Z=2 环形拓扑：即使驱动不发出 AL185，仍须用 IgH 和轴级 PDO age 检测断线/失效。

WKC complete 不能证明驱动应用层接受了每个目标命令；AL180/AL3E3 的实际产生原因也不能只凭 WKC 一项决定。

## 7. 故障清除与重新授权

先保存证据，再清除报警；先排除通信/参数/机械根因，再按手册指定方式请求复位。报警清除、ESM 回 OP、WKC complete、CiA 402 状态恢复和机器人轴 re-arm 必须分别记录。恢复后不自动重放旧 CSP 目标。ALM/Servo OFF 不等于机械静止或机器安全；WARN/Servo ON 也不意味着继续给目标命令是安全的。

## 8. 未关闭事项

- 目标 ASD-A3-0221-E 硬件/固件与 ESI 原件尚未取得；
- P3.018.Z、P3.022.UZ/YX、P2.035、6065h、60F4h、P0.002-119/120 的实际值未知；
- P2.035 的 Pulse 与 6065h 的 PUU 单位口径需目标固件确认；
- CoE emergency 实际内容、AL 编号映射与目标固件支持能力未知；
- IgH 1.6.13 是否启用 EC_HAVE_EMERGENCY 尚未构建验证；
- 未进行真实断链、PDO timeout、干扰、AL009、Fault Reset、环网或机械停止测试。

**结论：** 本轮完成文档级报警与主站诊断映射；没有连接驱动器、修改参数、制造报警、写入 Fault reset、发送 CSP 目标或验证机器安全反应。

## 9. 来源

1. Delta Electronics, ASDA-A3 Series Servo Drive User Manual，文档标识 DELTA_IA-ASD_ASDA-A3_UM_EN_20240124（2024-01-24），官方 PDF：<https://filecenter.deltaww.com/Products/download/06/060201/Manual/DELTA_IA-ASD_ASDA-A3_UM_EN_20240124.pdf>，来源台账 #1821。
2. 同一手册第三方可检索文本副本：<https://www.em.co.za/core/media/media.nl?c=4501092&h=CqpmC8TFWgOvbECqrvf0LQWM-OACL0PQxiDurN5jcsXLP01_&id=60691616>，来源台账 #1824，仅作文本定位辅助。
3. EtherLab IgH EtherCAT Master 1.6 Application Interface：<https://docs.etherlab.org/ethercat/1.6/doxygen/group__ApplicationInterface.html>，来源台账 #1827。网页当前显示 1.6.14；目标环境既有记录为 1.6.13，API 特性须按本机 headers/libraries 检查。

**审查边界：** 手册与 API 文档审查；未连接或操作实际驱动器，未进行 HIL/实机/安全验证。