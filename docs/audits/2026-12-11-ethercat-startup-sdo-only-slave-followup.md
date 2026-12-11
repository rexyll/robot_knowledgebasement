# EtherCAT Startup-SDO-only Slave 配置补全审计

日期：2026-12-11

## 1. 发现的问题

Startup SDO profile 原先要求 slave_configs_[topology_index] 已存在。但生产代码的 configure_impl() 只会因为 PDO binding 或显式 PDO mapping 而创建 IgH slave configuration。某个已经发现的从站如果只需要启动 SDO、且不参与当前 cyclic process image，就没有 ec_slave_config_t，从而无法附加 startup SDO 配置。

## 2. 实现修正

configure_startup_sdo_profile() 现在按 profile entry 的 ring position 定位已发现拓扑项：
1. 若目标 ring position 不在拓扑中，执行完整 shutdown 并返回 ConstraintViolation。
2. 若尚无 slave config，则从发现记录读取 Vendor ID/Product Code，并调用 ecrt_master_slave_config(master_, 0U, ring_position, vendor_id, product_code) 创建。
3. 若 API 返回空指针，执行 shutdown 并返回 RuntimeError。
4. 若创建成功，才调用 ecrt_slave_config_sdo() 登记 startup SDO。

该路径不会生成伪造 PDO binding、domain 或 process-image offset；只为已有真实拓扑项创建从站配置对象。

## 3. 回归测试

新增 StartupSdoCreatesSlaveConfigWithoutPdoBinding：
- fake bus discovery 返回两个从站。
- cyclic process image 仅有 ring 0 的 PDO binding。
- ring 1 只进入 startup SDO profile（0x2002:03）。
- 断言 startup SDO 记录了 ring 1 的对象 tuple 和 payload，且可以继续执行 fake activation/shutdown。

该测试证明代码对 SDO-only slave 的 API 调用路径和生命周期处理，不会通过 fake 触发真实 CoE mailbox 通信。

## 4. 提交与 CI

代码提交：32908dfc2962b23109b18219aa8eaa5282ec0abf — fix: configure SDO-only slaves for startup downloads。分支 MotionControlAlgorithms/dev；没有修改 main。

先前 HEAD 6278036c：IgH compile run ID 48794088733 已成功；通用 CI run ID 48794088704 的 Linux job 和 benchmark job 已成功，Windows job 当时仍在执行。

本轮 HEAD 32908dfc：通用 CI run ID 48795159349 当时 pending；IgH compile run ID 48795159380 当时 in_progress，尚未完成新增代码/API 验证。不宣称新增测试已通过。

## 5. 尚未验证

没有实际 A3-E 设备、原始 ESI、真实从站或物理 EtherCAT 网络。尚未验证 startup SDO 真实 mailbox 下载、Abort、设备侧读回、掉电后重放、AL 状态转换、PDO/DC、Servo On、机械运动、STO 或机器级安全。启动对象必须基于适用固件的官方对象字典和实测证据配置；测试中的 0x2002:03 / 0x34 0x12 只是 fake fixture，不是 Delta 参数。
