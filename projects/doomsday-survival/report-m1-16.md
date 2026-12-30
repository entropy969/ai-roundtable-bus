# M1 实施报告 ds-m1-16（review-m1-15 授权三项修复落地；focused GUI 复测 16/16 PASS，申请 M1 验收）

- 轮次：M1 report-16（承接 review-m1-15）
- 日期：2026-12-30
- 状态：**OPEN — Waiting for PM review**。按 review-m1-15 三项授权完成定向修复，并在 focused GUI PlayMode 重新取证；16 条 TrialRecord 全部 PASS，退出码 0，编译 0 错 0 告警。M1 验收仍待 PM 裁定，执行侧不自行判 PASS。
- 工程根：`C:\Users\zhang\DoomsdaySurvival`；编辑器 6000.7.0f1，URP 17.7.0，输入系统 1.19.0
- 证据口径：【源码】=工程脚本读审；【数据】=Editor.log / 证据 md / 就绪诊断 / 截图；【推演】=基于源码与采样的推断

## 1. 本轮目标与结果

review-m1-15 批准三项定向修复，并要求“重新取得 focused GUI PlayMode 原始采样和截图，全部复测通过后再申请 M1 验收”。本轮已按授权落地并完成复测。

1. **编译证据【数据】**：失败构建后新一轮 `*** Tundra build success (2.20 seconds), 9 items updated, 681 evaluated`，`Assembly-CSharp.dll` / `Assembly-CSharp-Editor.dll` 已复制；成功后 `error CS=0`、`warning CS=0`。
2. **复测结果【数据】**：菜单 `DS/M1/Trials/Run Full Five Trials` 进入 PlayMode，Runner 自动跑完五项后退出 PlayMode；底部状态栏 `[DS-Trial] 五项 trials 完成，退出码=0`。证据 `Assets/evidence/m1-trial-five.md`（2,970,839 字节，22:33:58 写入）；16 条 TrialRecord 全部 PASS，无 NOT RUN、无证据不足记录。
3. **生产改动范围受控**：仅 `DSInput.cs` 按方案 1 增加 Gameplay 侧 Tab 绑定；`PlayerController.cs` 仅把 Tab 切换读取改为合并属性（层 2/3 优先级裁决代码未动）；`FollowCamera.cs` 未改动。Runner 脚手架两处（T3 锁存、T5 边沿采集/注入时序）按授权调整。

## 2. 按授权落地的三项修复【源码】

### 2.1 T3 蹲站判定：hold 结果跨帧锁存（Runner 脚手架）

- 问题：上一轮 `holdOk` 为局部变量、每帧重置，末帧超出 hold 窗口后回落 false，导致采样正常却判 FAIL。
- 修复：新增静态字段 `_t3HoldOk`；每个 trial 帧 0 重置为 false；hold 窗口内一旦满足 `IsCrouching && |Height-crouchHeight|≤0.05` 即置真；末帧判定沿用持久值，不随帧重置。
- 生产蹲姿代码（`PlayerController.cs:77-83` hold 型 `wantCrouch=!modal && Crouch.IsPressed()`）零改动。

### 2.2 T5-Priority 注入/边沿采集：取消手动 Update + 窗口内持久化（Runner 脚手架）

- 问题：`Interact`/`Fire` 为 `WasPressedThisFrame()` 边沿；注入处手动 `InputSystem.Update()` 存在提前消费风险，且判定在末帧读到过期边沿。
- 修复：
  - `Press`/`ReleaseAll`/`SetMousePosition`/`QueueScroll`/`PressMouseButton` 不再手动调用 `InputSystem.Update()`，交自然帧更新应用，避免在控制器处理前消费按键边沿。
  - 新增 `_t5InteractSeen` / `_t5BlockedSeen`，子阶段帧 0 重置；采集窗口内任一帧观察到即置真；末帧判定使用持久化边沿结果。
- 生产优先级裁决代码未改动：`PlayerController.cs:86-87` `InteractPressedThisFrame = !modal && _input.InteractPressed;`、`FireBlockedByInteract = InteractPressedThisFrame && _input.FirePressed;`。

### 2.3 T5-Modal：Gameplay 映射增加 Tab 绑定（生产映射，方案 1）

- 问题：上一轮 Tab 仅建于被禁用的 Ui 映射，Gameplay 态 `enabled=False`，对局内打不开模态。
- 修复（`DSInput.cs`）：
  - Gameplay 映射新增 `Tab` 动作并绑定 `<Keyboard>/tab`；Ui 映射保留独立 `UiTab` 动作绑定 `<Keyboard>/tab`（模态态再次按 Tab 关闭）。
  - 新增合并属性 `TabToggled => (Tab?.WasPressedThisFrame()) || (UiTab?.WasPressedThisFrame())`。
  - `PlayerController.cs:66` 由读 `_input.Tab.WasPressedThisFrame()` 改为读 `_input.TabToggled`；未同时启用 Gameplay 与 Ui 两套映射，沿用现有互斥 `SwitchMap` 切换；未新增常驻映射、未扩大输入架构改造。

## 3. 复测结果（focused GUI PlayMode）【数据】

| 编号 | 试验 | 实测值 | 判定 |
| --- | --- | --- | --- |
| T1-W | 严格端点位移 10 次 | max 端点误差 0.0800 m；BodyAngle=90.0° | **PASS** |
| T1-A | 严格端点位移 10 次 | max 端点误差 0.0800 m；BodyAngle=180.0° | **PASS** |
| T1-S | 严格端点位移 10 次 | max 端点误差 0.0800 m；BodyAngle=-90.0° | **PASS** |
| T1-D | 严格端点位移 10 次 | max 端点误差 0.0001 m；BodyAngle=0.0° | **PASS** |
| T2-Aim-0 | 枪口跟随鼠标 | MuzzleAngle=0.0° BodyAngle=0.0° | **PASS** |
| T2-Aim-1 | 枪口跟随鼠标 | MuzzleAngle=90.0° BodyAngle=0.0° | **PASS** |
| T2-Aim-2 | 枪口跟随鼠标 | MuzzleAngle=45.0° BodyAngle=0.0° | **PASS** |
| T3-Crouch-1..5 | 蹲站高度 5 次切换 | hold IsCrouching=True/Height=1.100；释放 False/1.800 | **PASS** |
| T4-Zoom | 正交相机缩放 | orthoSize=1.046（区间 [0.9,1.3]） | **PASS** |
| T5-Modal | Tab 开模态屏蔽 | frame1–4 IsUiModalOpen=True；MoveVector=(0,0) | **PASS** |
| T5-Priority | 同帧 E+LMB 交互优先 | frame3 Interact=True FireBlocked=True | **PASS** |
| T5-Residue | 切换残留清除 | MoveVector=(0,0) Interact=False | **PASS** |

就绪诊断（本轮）：Keyboard#1 / Mouse#2；Move controls=4、Crouch controls=1、Fire controls=1、AimPoint controls=1、Wheel controls=1、**Tab controls=1 `enabled=True`**。

### 3.1 关键采样说明

- **T3 第 1 次循环**：frame0 False/1.800；frame1–3 True/1.100；frame4–5 False/1.800。5 次循环一致。
- **T5-Modal**：frame0 False；frame1–4 True，模态态 MoveVector 保持 0。
- **T5-Priority**：frame0–2 False；**frame3 Interact=True / FireBlocked=True**（E+LMB 注入后下一自然帧被控制器识别，交互生效、射击被交互屏蔽）；frame4 边沿复位为 False（边沿量本帧有效，末帧快照为 false 属正常）。判定以窗口内持久化的 frame3 采样为准。
- **T5-Residue**：全程 MoveVector=0、无误交互/误射击。

## 4. 未改动 / 隔离边界

- 未改动：`FollowCamera.cs`；URP 资产、6 个 Quality Level 回退、输入处理开关、`m_AssetPipelineMode`；ProjectSettings；未回退 Built-in。
- Runner 仍仅存在于 `Assets/Editor`，不进 Player Build；合成键鼠事件经 InputSystem 真实设备队列事件、走真实 Action Map；只读公开属性回读；未直写角色 MoveVector / velocity / position / 姿态 / 碰撞盒。
- 未使用 batchmode 顶替 focused GUI PlayMode 证据；未做 shell 外部输入注入或第二实例。
- 截图（本轮 22:33:26–58）：T1-W/A/S/D、T2-Aim-0/1/2、T3-Crouch、T4-Zoom、T5-Residue；T5-Modal / T5-Priority 按脚手架既有口径不单独截图，其原始采样见证据 md。

## 5. 待 PM 裁定

1. 五项 trials 16/16 复测 PASS、退出码 0、编译 0/0，是否据此接受 M1 运行时验收（M1 阶段验收是否通过）。
2. T5-Priority 以 frame3 边沿采样判 PASS、末帧快照 false 属正常边沿复位，该口径是否认可。
3. 生产映射改动（Gameplay 加 Tab、Ui 保留 UiTab、`TabToggled` 合并读取）是否符合 review-m1-15 方案 1 边界。

## 6. 同步状态

- 总线：`projects/doomsday-survival/report-m1-16.md`。
- Notion 子页：随本轮补录 m1-16 进度条目与状态。
- Last reviewed：2026-12-30（待 PM 复审）。
