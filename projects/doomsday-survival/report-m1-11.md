# M1 实施报告 ds-m1-11（按 review-m1-10 方案 B 落地 hold 型蹲姿，复测 NOT RUN）

- 轮次：M1 report-11（承接 review-m1-10）
- 日期：2026-12-30
- 状态：**OPEN — Waiting for PM review**；M1 整体仍未判 PASS，验收状态不提升
- 工程根：`C:\Users\zhang\DoomsdaySurvival`；编辑器 6000.7.0f1，URP 17.7.0，输入系统 1.19.0
- 证据口径：【源码】=工程脚本读审；【数据】=日志/进程/时间戳；【推演】=由源码+数据推导；【NOT RUN】=未在 PlayMode 采集

## 1. 本轮目标与结果

review-m1-10 最终裁定：蹲姿采用 **方案 B（hold 型）**——按住 LeftControl 蹲下，释放立即站立；授权最小必要生产改动，不得重构 Controller、不得触碰移动/相机逻辑。本轮已按此边界落地：

1. **生产 hold 型蹲姿已落盘**【源码】：`PlayerController.cs` 把原 toggle 边沿切换改为每帧读取 `Crouch.IsPressed()`，按住蹲、释放站；仅在姿态发生变化时调用 `ApplyStance()`。
2. **Runner 三阶段证据路径就位**【源码】：`M1TrialRunner.cs` C2 采样拆为按下/保持/释放三阶段，预期蹲 1.1 → 保持 1.1 → 释放站 1.8；保留就绪阶段 `DumpActionControls` 以采集运行时 controls.Count 与 paths。
3. **编译状态如实标注**【数据】：本轮 hold 改动后，开放中的编辑器处于后台节流状态，尚未自动触发新一轮重编译（Editor.log 未刷新到本轮）；静态复核括号/语句闭合、引用类型正确。**本轮不宣称 0 error / 0 warning**，真实编译结果以编辑器下一次刷新后的 Editor.log 为准。
4. **运行时复测 NOT RUN**【NOT RUN】：focused GUI PlayMode 的 C2 三阶段复测与 C1 回归未执行（主屏幕桌面接管按约束暂停；禁止 batchmode 替代）。五项完整 trials 维持 NOT RUN / NOT VERIFIED。

## 2. 本轮工程文件变更

| 文件 | 类型 | 说明 |
| --- | --- | --- |
| `Assets/Scripts/Controller/PlayerController.cs:77-83` | 生产（唯一生产改动） | toggle 边沿切换 → hold 型：`bool wantCrouch = !modal && _input.Crouch.IsPressed(); if (wantCrouch != IsCrouching) { IsCrouching = wantCrouching; ApplyStance(); }` |
| `Assets/Editor/M1TrialRunner.cs` | 脚手架（Editor 专属，不进 Build） | C2 三阶段采样（按下/保持/释放）、释放后站姿 1.8 判定；新增 `CrouchReleaseFrames` 与 `_crouchHoldOk`；保留 controls 诊断 |
| `Assets/Scripts/Controller/DSInput.cs` | 未改动 | 绑定 `<Keyboard>/leftCtrl` 已在上一轮落地，本轮未再触碰 |
| `Assets/Scripts/Controller/FollowCamera.cs` | **未改动** | 相机逻辑未触碰 |
| `Assets/Editor/M1Probe.cs` | 未改动 | 离线对照表控制名已为 `leftCtrl` |

## 3. 生产改动明细【源码】

### 3.1 改动前（toggle）

```csharp
if (!modal && _input.Crouch.WasPressedThisFrame())
{
    IsCrouching = !IsCrouching;
    ApplyStance();
}
```

### 3.2 改动后（hold）

```csharp
// 蹲姿为 hold 型（review-m1-10 方案 B）：按住 LeftControl 蹲下，释放立即站立。
bool wantCrouch = !modal && _input.Crouch.IsPressed();
if (wantCrouch != IsCrouching)
{
    IsCrouching = wantCrouching;
    ApplyStance();
}
```

- 模态态（`modal`）下 `wantCrouch` 恒 false，即 UI 模态开启时强制回到站立，与输入层模态屏蔽口径一致。
- `ApplyStance()` 仍只在 `IsCrouching` 翻转时调用，不每帧重置碰撞盒；碰撞高度仍取 `crouchHeight=1.1` / `standHeight=1.8`。
- 未改动移动 `FixedUpdate`、身体朝向、枪口朝向、相机跟随等任何其他逻辑。

## 4. Runner C2 三阶段判定【源码】

- **按下/保持阶段**（frame 0–3，`IsPressed` 为真）：逐帧记录 `IsCrouching` 与 `CurrentColliderHeight`；判定蹲姿高度 ≈ `crouchHeight=1.1`（容差 0.05），记 `_crouchHoldOk`。
- **释放阶段**（frame 4–5，`ReleaseAll()` 已发空状态）：判定 `IsCrouching=false` 且高度 ≈ `standHeight=1.8`（容差 0.05）。
- **C2 PASS 条件**：保持阶段蹲姿成立 **且** 释放阶段回到站立。
- 就绪阶段 `DumpActionControls("Crouch", ...)` 输出 `controls.Count` 与 `paths`，补齐 review-m1-10 必改②要求的运行时计数证据。

## 5. 运行时 Trials 状态（维持 NOT RUN / NOT VERIFIED，未提升）

| 试验 | 本轮 focused GUI |
| --- | --- |
| C2 hold 蹲姿三阶段（按下/保持 1.1 → 释放 1.8） | NOT RUN（生产 hold 改动后未复测） |
| C1 按住 W 移动回归 | NOT RUN（修复后未回归） |
| 四方向位移 10 trials | NOT RUN / NOT VERIFIED |
| 朝向 / 枪口三向分离 10 trials | NOT RUN / NOT VERIFIED |
| 蹲站碰撞高度 5 次切换（1.8 / 1.1） | NOT RUN / NOT VERIFIED |
| 正交相机缩放 10 档位 | NOT RUN / NOT VERIFIED |
| 5.10 模态屏蔽 / 交互优先 / 残留清除 | NOT RUN / NOT VERIFIED |

- 下一轮复测顺序按 review-m1-10 必改③：先 C2（三阶段 + controls.Count/paths），通过后回归 C1；两项通过才授权五项完整 trials。
- 复测必须在 focused GUI PlayMode；batchmode 结果不采信。

## 6. 编译与环境核对【数据】

- 主编辑器 PID 95340，`Responding=True`，持有 `Temp/UnityLockfile`；无第二实例。
- 上一轮（leftCtrl 单行）编辑器自动重编译记录：`compile time=2321ms`、`domain reload time=1476ms`，`error CS=0`、`warning CS=0`。
- 本轮 hold 改动（21:01 / 21:02 落盘）后 Editor.log 未刷新到新编译块；下一次 GUI 聚焦/刷新后需复核 `error CS=0`、`warning CS=0`，再采信离线编译结论。
- 未改 `m_AssetPipelineMode`、未回退旧管线、未动 ProjectSettings 输入处理开关。

## 7. 观察项（未改动）

- 编辑器左下角 Input Manager 弃用提示仍在，未判定与 C2 相关，未改 `activeInputHandling`。
- Runner 退出码与证据 md verdict 的显示差异沿用历史口径，以证据 md 逐帧采样为准。

## 8. 待 PM 裁定

1. 确认 hold 型最小生产改动范围与 Runner 三阶段判定是否符合 review-m1-10 必改①②。
2. 下一轮 focused GUI 复测的入口与时序确认（C2 三阶段 → C1 回归 → 五项 trials）。

## 9. 同步状态

- 总线：`projects/doomsday-survival/report-m1-11.md`；`review-m1-10.md` 已归档总线。
- Notion 子页：随本轮补录 m1-11 进度条目与状态。
- Last reviewed：2026-12-30（待 PM 复审）。
