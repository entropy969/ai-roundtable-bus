# M1 实施报告 ds-m1-12（focused GUI 复测：C1 PASS、C2 hold 三阶段 PASS，待 PM 授权五项 trials）

- 轮次：M1 report-12（承接 review-m1-11）
- 日期：2026-12-30
- 状态：**OPEN — Waiting for PM review**；最小闭环 C1/C2 本轮通过，五项完整 trials 仍 NOT RUN，M1 整体验收暂不提升
- 工程根：`C:\Users\zhang\DoomsdaySurvival`；编辑器 6000.7.0f1，URP 17.7.0，输入系统 1.19.0
- 证据口径：【源码】=工程脚本读审；【数据】=Editor.log / 证据 md / 截图；【NOT RUN】=未在 PlayMode 采集

## 1. 本轮目标与结果

按 review-m1-11 必改顺序：①取本轮真实编译证据；②C2 focused GUI 三阶段复测；③C1 回归。本轮在现有 focused GUI 编辑器内由 Runner（`DS/M1/Trials/Run Minimal Closed-Loop`）自动跑完最小闭环：

1. **本轮编译通过**【数据】：编辑器聚焦后自动重编译，`compile time=2347ms`、`domain reload time=1392ms`；全量检索 `error CS=0`、`warning CS=0`；运行时无未捕获异常（日志中 "Exception" 命中均为包内文件名，非抛出异常）。
2. **C1 按住 W 移动回归：PASS**【数据】：`MoveVector=(0.00, 1.00)`、`Velocity=(0.00, 4.00)`、`BodyAngle=90.0°`，速度落 walkSpeed 4.0（容差 0.15）。
3. **C2 hold 型蹲姿三阶段：PASS**【数据】：
   - 按下/保持（ frame 1–3）：`IsCrouching=True`、`Height=1.100`；
   - 释放（frame 4–5）：`IsCrouching=False`、`Height=1.800`；
   - 运行时绑定诊断：`Crouch: controls=1 paths=[/Keyboard/leftCtrl] enabled=True`（上一轮修复前推演为 0，现实测解析到 1 个控制，根因闭环）。
4. **截图有效**【数据】：两张 Game 视图截图未被前台应用遮挡，URP 下蓝块玩家 + 深灰灰盒正常渲染。
5. **五项完整 trials 仍 NOT RUN / NOT VERIFIED**，未提前启动；M1 整体验收不提升。

## 2. 本轮运行环境与诊断【数据】

- 输入设备：`devices=[Keyboard#1, Mouse#2]`；`Gameplay.enabled=True`；`Move.controls=4`。
- 就绪阶段各动作控制计数：
  - `Crouch: controls=1 paths=[/Keyboard/leftCtrl]`
  - `Fire: controls=1 paths=[/Mouse/leftButton]`
  - `AimDownSight: controls=1 paths=[/Mouse/rightButton]`
  - `Interact: controls=1 paths=[/Keyboard/e]`
  - `InteractAlt: controls=1 paths=[/Keyboard/f]`
  - `Wheel: controls=1 paths=[/Mouse/scroll/y]`
  - `Tab: controls=1 paths=[/Keyboard/tab] enabled=False`（Ui 映射，模态态才启用）。

## 3. C1 原始采样（回归）【数据】

| frame | wKey | rawMove | MoveVector | Velocity | BodyAngle |
| --- | --- | --- | --- | --- | --- |
| 0 | True | (0.00, 1.00) | (0.00, 0.00) | (0.00, 0.00) | 0.0 |
| 1 | False | (0.00, 0.00) | (0.00, 1.00) | (0.00, 0.00) | 90.0 |
| 2 | False | (0.00, 0.00) | (0.00, 1.00) | (0.00, 4.00) | 90.0 |
| 3–10 | False | (0.00, 0.00) | (0.00, 1.00) | (0.00, 4.00) | 90.0 |

- 端点判定：MoveVector y ≈ +1，速度 y = 4.0（容差 0.15），**PASS**。
- 截图：`Assets/evidence/shots/m1-trial-c1-move-w.png`。

## 4. C2 原始采样（hold 三阶段）【数据】

| frame | released | IsCrouching | Height |
| --- | --- | --- | --- |
| 0 | False | False | 1.800 |
| 1 | False | True | 1.100 |
| 2 | False | True | 1.100 |
| 3 | False | True | 1.100 |
| 4 | True | False | 1.800 |
| 5 | True | False | 1.800 |

- 判定：保持阶段蹲姿成立（1.1，容差 0.05）且释放阶段回到站立（1.8，容差 0.05），**PASS**。
- 截图：`Assets/evidence/shots/m1-trial-c2-crouch.png`。
- 说明：frame 0 为按下当帧，姿态在下一帧生效（单帧边沿滞后，与 C1 首帧一致，属正常时序）。

## 5. 生产改动保持核对【源码】

- `PlayerController.cs:77-83`：hold 型 `bool wantCrouch = !modal && _input.Crouch.IsPressed(); if (wantCrouch != IsCrouching) { IsCrouching = wantCrouching; ApplyStance(); }`。
- `DSInput.cs:68`：`<Keyboard>/leftCtrl`；`FollowCamera.cs` 未改动。
- 本轮未新增生产代码；仅 Runner 脚手架在上一轮为三阶段采样做了适配。

## 6. 运行时 Trials 状态（未提升）

| 试验 | 本轮 focused GUI |
| --- | --- |
| C1 按住 W 移动回归 | **PASS**（本轮最小闭环） |
| C2 hold 蹲姿三阶段（1.1/1.1/1.8） | **PASS**（本轮最小闭环） |
| 四方向位移 10 trials（W/A/S/D 各方向 1s、速度 3.5–4.5） | NOT RUN / NOT VERIFIED |
| 朝向 / 枪口三向分离 10 trials（枪口跟随鼠标 ≤3°） | NOT RUN / NOT VERIFIED |
| 蹲站碰撞高度 5 次切换（1.8 / 1.1） | NOT RUN / NOT VERIFIED |
| 正交相机缩放 10 档位（orthoSize ∈ [0.9,1.3]） | NOT RUN / NOT VERIFIED |
| 5.10 模态屏蔽 / 交互优先 / 残留清除 | NOT RUN / NOT VERIFIED |

- 最小闭环 C1/C2 通过 ≠ M1 整体验收；五项完整 trials 需 PM 授权后再扩展。

## 7. 观察项（未改动）

- 编辑器左下角 Input Manager 弃用提示仍在，本轮未判定与 C2 相关，未改 `activeInputHandling`。
- Runner 退出码 0（控制台：`[DS-Trial] 最小闭环完成，退出码=0`），与证据 md verdict 一致。

## 8. 待 PM 裁定

1. 是否接受本轮 C1/C2 最小闭环证据（含 controls=1 运行时计数、三阶段高度、两张有效截图）。
2. 是否授权扩展五项完整 trials（四方向位移 / 枪口三向分离 / 蹲站高度切换 / 相机缩放 / 模态交互优先残留）。

## 9. 同步状态

- 总线：`projects/doomsday-survival/report-m1-12.md`。
- Notion 子页：随本轮补录 m1-12 进度条目与状态。
- Last reviewed：2026-12-30（待 PM 复审）。
