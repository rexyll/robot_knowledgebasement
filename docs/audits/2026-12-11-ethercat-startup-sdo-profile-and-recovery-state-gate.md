# EtherCAT Startup SDO Profile 与恢复状态门禁实现审计

日期：2026-12-11

## 1. 范围

在 rexyll/MotionControlAlgorithms 的 dev 分支继续实现 EtherCAT servo bring-up 测试，不触碰 main。重点是把 startup SDO 配置从运行期异步 SDO pool 中分离，并处理上一轮 CI 揭示的 recovery lifecycle bypass。

## 2. IgH API 核验

IgH 1.6 Application Interface 文档定义：

```cpp
int ecrt_slave_config_sdo(
    ec_slave_config_t* sc,
    uint16_t index,
    uint8_t subindex,
    const uint8_t* data,
    size_t size);
```

API 语义是将 SDO configuration 存入 slave configuration，在 master configure slave 时下载；通常在 master activation 阶段发生，从站电源故障后的重新配置也可能再次发生。API 要求在 non-realtime/process context 且在 ecrt_master_activate() 前调用。原始字节接口没有数据端序校正。

官方文档禁止使用该函数写入 PDO assignment 的 0x1C10–0x1C2F 和 PDO mapping 的 0x1600–0x17FF / 0x1A00–0x1BFF 对象；这些应通过 PDO 配置接口处理。

来源：
- https://docs.etherlab.org/ethercat/1.6/doxygen/group__ApplicationInterface.html
- https://docs.etherlab.org/ethercat/1.6/doxygen/apiusage.html
- https://docs.etherlab.org/ethercat/1.6/doxygen/ecrt_8h_source.html

## 3. 代码实现

### 3.1 startup SDO profile

新增 EthercatStartupSdoProfile<MaxEntries, MaxBytes>，对每个设置保存 ring position、index、subindex、数据长度和固定容量 payload。当前 IgH adapter 最大 payload 为 256 bytes。

profile 校验：
- entry_count 必须在固定容量内且非零；
- index 非零、data_size 非零且不超过固定容量；
- 拒绝上述 PDO assignment/mapping 索引空间；
- 同一从站相同 index/subindex 不允许重复。

新增 EthercatIghAdapter::configure_startup_sdo_profile()：
- 只允许在 master configured、not activated 状态调用；
- 根据 ring position 找到发现时的拓扑项，并要求已经创建相应 slave config；
- 逐项调用 ecrt_slave_config_sdo()；
- 任一项失败，执行整体 shutdown/release，回到 Offline，拒绝部分配置复用；
- 仅当所有项都成功加入 master configuration 后置位 startup profile guard。

特别说明：配置函数返回成功仅代表 IgH API 接受参数，并非 CoE mailbox 下载完成、从站成功写入或读回一致。需要通过 AL transition、IgH diagnostic/AL status、设备侧状态和读回验证。

### 3.2 与运行期 SDO 分离

现有 configure_sdo_profile() 仍调用 ecrt_slave_config_create_sdo_request() 创建运行期异步 SDO request 对象；激活后通过 ecrt_sdo_request_read/write() 提交操作。该通道与新增 startup configuration API 不复用 profile 类型或语义。

### 3.3 Fake-IgH 回归测试

新增：
- RegistersStartupSdoValuesBeforeMasterActivation
- RejectsStartupSdoForPdoAssignmentAndMappingObjects
- RollsBackMasterWhenStartupSdoRegistrationFails

fake API 捕获调用的从站位置、对象索引、子索引、数据长度和字节，并支持按调用序号注入失败。该 fake 只验证适配器调用及本地回滚，不执行真正 mailbox SDO 传输。

## 4. Recovering 状态机 bug 修正

旧 HEAD 532e5eab 的 CI #2836 Linux CTest 共 889 项中 888 项通过，唯一失败为 EthercatAdapterState.FaultCanOnlyReturnThroughRecovery。失败行显示 Recovering 状态下 on_deactivated() 返回成功，测试原本要求拒绝。

修正：
- on_deactivated() 只接受 Active 状态并转到 Configured；
- Recovering 只能通过 accept_recovered_topology() 完成 identity revalidation 后进入 Configured；
- on_shutdown() 允许 Recovering 状态直接终止到 Offline，仍拒绝 Active backend 未停用时 shutdown；
- lifecycle test 增加 Recovering → Offline terminal shutdown 断言。

该变更的目的是避免故障恢复时通过 deactivation 回调绕开 identity revalidation；显式 shutdown 是终止而不是恢复，不会重新授予操作权限。

## 5. Git 提交与 CI

### 代码提交
- 3338d974eff3f9b6ac629b091a2491d4b52f00b9 — startup SDO profile。
- 6278036c4105133c80d9f03a3f3c36e006c23ff4 — recovery state gate fix。
- 分支：dev。没有修改 main。

### Actions 状态快照（2026-12-11）
- CI run #2836 / ID 48792571383：Linux CTest 出现 1 个上述 lifecycle failure；新提交触发后被 concurrency 取消。不能记为 PASS。
- IgH compile #1279 / ID 48792571427：旧 HEAD 532e5eab 的 workflow success，但不含之后 startup SDO 变更。
- startup SDO 中间 HEAD 3338d974：
  - CI ID 48793782531
  - IgH compile ID 48793782697
- 最终 HEAD 6278036c：
  - CI ID 48794088704
  - IgH compile ID 48794088733
- 最终 HEAD 两条工作流在审计时仍 pending；不能宣称 startup SDO 或 lifecycle fix 已通过 CI。

## 6. 未覆盖和禁止性结论

当前没有 Delta A3-E 硬件、原始 ESI 和物理总线。fake tests 不证明实际 SDO mailbox 数据下载、从站接受对象值、abort code、设备重启后自动重放、INIT/PRE-OP/SAFE-OP/OP 时序、DC/PDO 通信、Servo On、运动、安全功能或 HIL 实机行为。

启动参数必须从设备原始手册/ESI/经审核 object dictionary 导入，明确数据宽度、端序、单位、合法范围、幂等性及恢复重放风险。不得将示例对象 0x2000/0x2001 测试值作为 Delta ASDA-A3-E 实际配置值。
