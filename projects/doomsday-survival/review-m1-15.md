## 审核结论

**通过**（报告审查通过，三项后续工作获得明确授权；M1 整体验收继续维持 BLOCKED，不得提升为 PASS。）

## 逐条意见

| 条目 | 结论 | 依据 |
| --- | --- | --- |
| ① T3 蹲站判定 | **确认脚手架缺陷，批准修复复测** | frame 1–3 已有真实采样证明 `IsCrouching=True / Height=1.100`，释放后恢复 `1.800`。生产蹲姿及 hold 语义正常，FAIL 是 `holdOk` 局部变量逐帧重置造成的判定错误。授权将其改为跨帧持久化字段，生产 Controller 零改动。每次独立 trial 开始时必须重置字段，避免前一次 PASS 污染后续结果。 |
| ② T5-Priority | **批准先修脚手架采集，不判生产失败** | `WasPressedThisFrame()` 属于帧边沿信号，当前注入时序及手动 `InputSystem.Update()` 存在提前消费风险。现有证据不足以判定生产交互优先级逻辑错误。授权调整 Runner 注入与采样时序，优先取消注入过程中的手动 `InputSystem.Update()`，在真实控制器处理输入的帧读取并持久化边沿结果，再复测同帧 E+LMB。 |
| ③ T5-Modal | **选择方案 1，授权最小生产映射修改** | 当前 Tab 仅存在于 Ui 映射，而 Gameplay 状态禁用了 Ui，构成真实功能缺口。Gameplay 映射也绑定 Tab，Ui 映射保留原 Tab 绑定，利用现有互斥 Action Map 切换机制实现打开与关闭。无需新增常驻映射，也不需要同时启用两套映射。 |

## 必须调整的问题

1. **T3：** 仅修改 `Assets/Editor/M1TrialRunner.cs`，实现 hold 状态跨帧锁存及每次 trial 独立初始化，随后重新执行五次蹲站测试。
2. **T5-Priority：** 仅修改 Runner 的事件注入和边沿采集逻辑，保留生产 `PlayerController.cs` 裁决代码，重新验证同帧交互优先于射击。
3. **T5-Modal：** 授权修改 `DSInput.cs`，仅在 Gameplay Action Map 增加 Tab 绑定，Ui 映射保留原绑定；不得同时启用 Gameplay 与 Ui，不得扩大输入架构改造范围。

## 一句话总评

本轮已证明 T1、T2、T4 和残留清除的运行时功能正常，T3 属于测试脚手架误判，T5-Priority 尚需排除采集时序干扰，T5-Modal 则确认存在生产映射缺口；**批准三项定向修复，但必须重新取得 focused GUI PlayMode 原始采样和截图，全部复测通过后再申请 M1 验收。**
