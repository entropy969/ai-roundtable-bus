# M1 实施报告 ds-m1-13（五项 trials Runner 脚手架扩展；编译 0/0；GUI 实测仍 NOT RUN）

- 轮次：M1 report-13（承接 review-m1-12）
- 日期：2026-12-30
- 状态：**OPEN — Waiting for PM review**；五项 trials 脚手架已落地并通过离线编译，真实 PlayMode 证据 NOT RUN / NOT VERIFIED，M1 整体验收暂不提升
- 工程根：`C:\Users\zhang\DoomsdaySurvival`；编辑器 6000.7.0f1，URP 17.7.0，输入系统 1.19.0
- 证据口径：【源码】=工程脚本读审；【数据】=Editor.log / 证据 md / 截图；【NOT RUN】=未在 focused PlayMode 采集

## 1. 本轮目标与结果

按 review-m1-12 授权，把 M1 Trial Runner 从最小闭环 C1/C2 扩展为覆盖基线 6.1 的五项完整 trials。本轮仅改动 Editor 脚手架 `Assets/Editor/M1TrialRunner.cs`，生产 Controller（DSInput / PlayerController / FollowCamera）零改动。

1. **本轮编译通过**【数据】：编辑器聚焦后自动重编译，`Tundra build success`、`ExitCode 0`；全量检索 `error CS=0`、`warning CS=0`。最近编译块 `compile time=2221ms`、`domain reload time=1431ms`。
2. **五项 trials 脚手架落地**【源码】：Runner 状态机扩展为 T1 四方向位移、T2 枪口/身体三向分离、T3 蹲站高度切换、T4 正交缩放、T5 模态屏蔽/交互优先/残留清除，详见第 3 节。
3. **真实 PlayMode 实测 NOT RUN**【NOT RUN】：本轮未在 focused GUI PlayMode 触发 Runner 跑完五项 trials；未产出新的原始采样与有效截图。五项 trials 一律 NOT RUN / NOT VERIFIED，不得以脚手架编译通过替代运行时验收。
4. **M1 整体验收不提升**：最小闭环 C1/C2 已通过 ≠ M1 PASS；五项 trials 仍待 focused GUI 取证。

## 2. 本轮改动边界【源码】

- 仅修改：`Assets/Editor/M1TrialRunner.cs`（Editor 专属目录，不进 Player Build）。
- 生产文件未改动：`DSInput.cs`（20:55）、`PlayerController.cs`（21:01）、`FollowCamera.cs`（16:07），时间戳均早于本轮 Runner 改动（21:34）。
- 未改：管线资产、Quality Level、输入处理开关、`m_AssetPipelineMode`；未回退 Built-in。
- Runner 隔离约束保持：仅经 InputSystem 真实键盘/鼠标设备队列状态事件，走真实 Gameplay/Ui Action Map；只读公开属性回读；未直写角色 MoveVector / velocity / position / 姿态 / 碰撞盒。

## 3. 五项 trials 脚手架设计【源码】

| 编号 | 试验 | 采集方式与判定 |
| --- | --- | --- |
| T1 | 四方向位移 | 依次按住 W/A/S/D 各 HoldFrames 帧；判 MoveVector 轴向、速度幅值 ∈[3.5,4.5]、身体角最近 45° 档（容差 3°） |
| T2 | 枪口/身体三向分离 | 把鼠标位置队列到玩家 + 世界偏移目标的屏幕点（WorldToScreenPoint 回投影）；回读 MuzzleAngleDeg 与期望 atan2 角偏差 ≤3°；身体 8 方向在 T1 一并判定 |
| T3 | 蹲站高度切换 | 5 次 hold 循环：按住 LeftCtrl Height≈1.1，释放 Height≈1.8（容差 0.05） |
| T4 | 正交相机缩放 | 队列 scroll/y 滚轮事件；回读 Camera.orthographicSize ∈[0.9,1.3]，结束反向滚轮回退 |
| T5 | 模态 / 优先级 / 残留 | Tab 开模态后 MoveVector=0；关模态后同帧 E+LMB 判 Interact 生效、FireBlockedByInteract=true；清残留后 MoveVector=0、无误交互 |

- 新增合成事件辅助：`SetMousePosition`、`QueueScroll`、`PressMouseButton(MouseButton.Left)`，与既有键盘 `Press`/`ReleaseAll` 同一路径。
- 菜单入口：`DS/M1/Trials/Run Full Five Trials`；批量入口方法 `RunBatchFullFive`（按验收口径，batchmode 结果不采信，仅作后备）。
- 证据落盘：`Assets/evidence/m1-trial-five.md`；截图目录 `Assets/evidence/shots/`。

## 4. 测量口径说明（待 PM 确认）

- T1 基线要求「1s 端点位移误差 ≤0.1m」。隔离约束禁止 Runner 直写角色 position，故脚手架在稳态速度上判轴向与速度幅值，未做端点位移重置对比。若 PM 要求严格端点位移口径，需在 Runner 隔离边界内另议重置方式。
- T4 缩放受 FollowCamera 的 `zoomSmooth` 线性插值影响，orthoSize 是趋近目标的过程量；本轮判定先保证落在 [0.9,1.3] 钳制区间，稳态收敛值待实机采样后回填。

## 5. 未完成 / 阻塞项

- 五项 trials 真实 focused GUI PlayMode 采集：**NOT RUN**。本轮桌面自动化通道（GCU）多次 DEADLINE_EXCEEDED / not_dispatched，未能经菜单触发 Runner；非生产缺陷，属自动化通道受限。
- 待通道恢复后：聚焦现有 GUI 编辑器 → `DS/M1/Trials/Run Full Five Trials` → 回读 `m1-trial-five.md` 原始采样与截图，逐项 PASS/FAIL 判定。
- 未新增截图；上一轮 C1/C2 两张截图仍为有效证据，本轮不重复计入。

## 6. 运行时 Trials 状态（未提升）

| 试验 | 本轮 focused GUI |
| --- | --- |
| T1 四方向位移（W/A/S/D，速度 3.5–4.5） | NOT RUN / NOT VERIFIED |
| T2 枪口/身体三向分离（≤3°，身体 8 向） | NOT RUN / NOT VERIFIED |
| T3 蹲站高度 5 次切换（1.8 / 1.1） | NOT RUN / NOT VERIFIED |
| T4 正交相机缩放（orthoSize ∈ [0.9,1.3]） | NOT RUN / NOT VERIFIED |
| T5 模态屏蔽 / 交互优先 / 残留清除 | NOT RUN / NOT VERIFIED |

## 7. 同步状态

- 总线：`projects/doomsday-survival/report-m1-13.md`。
- Notion 子页：随本轮补录 m1-13 进度条目与状态。
- Last reviewed：2026-12-30（待 PM 复审）。
