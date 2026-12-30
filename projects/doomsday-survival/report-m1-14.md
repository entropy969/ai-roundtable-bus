# M1 实施报告 ds-m1-14（review-m1-13 必改：T1 严格端点位移落地；编译证据待刷新；五项 trials 仍 NOT RUN）

- 轮次：M1 report-14（承接 review-m1-13）
- 日期：2026-12-30
- 状态：**OPEN — Waiting for PM review**；T1 端点位移必改已在 Editor 脚手架落地；本轮活编辑器尚未刷新，未取得 0/0 编译证据；五项 trials 真实 PlayMode 采集仍 NOT RUN / NOT VERIFIED，M1 整体验收不提升
- 工程根：`C:\Users\zhang\DoomsdaySurvival`；编辑器 6000.7.0f1，URP 17.7.0，输入系统 1.19.0
- 证据口径：【源码】=工程脚本读审；【数据】=Editor.log / 程序集时间戳 / 证据 md / 截图；【NOT RUN】=未在 focused PlayMode 采集；【待核】=改动已落盘但未在活编辑器编译/运行回读

## 1. 本轮目标与结果

按 review-m1-13 唯一必改，把 T1 从「稳态速度幅值 + 轴向」判定改为**严格端点位移对比**；其余 T2/T3/T4/T5 脚手架维持 review-m1-13 已接受状态。本轮仅改动 Editor 脚手架 `Assets/Editor/M1TrialRunner.cs`，生产 Controller（DSInput / PlayerController / FollowCamera）零改动。

1. **T1 端点口径改造落地**【源码】：每方向连续 10 trials；Settle（ReleaseAll 清输入 + 等待物理帧稳定）→ 只读起点 `Rigidbody2D.position` → 真实键盘按住 1.000s → 释放 → 只读终点；计算实际位移与理论位移的误差幅值，容差 0.1m。不写入任何角色位置、速度、姿态或碰撞盒；每次以当前位置为下次起点，不做位置重置。
2. **本轮编译证据【待核】**：活编辑器处于后台空闲、尚未触发重新刷新；当前 Editor 程序集 `Assembly-CSharp-Editor.dll` 时间戳 21:36:42，早于 Runner 源文件 21:53:07。**本轮改动尚未在活编辑器编译通过，不能宣称离线编译 0/0**。上一轮 report-m1-13 的 0/0 证据仅覆盖改动前版本。
3. **真实 PlayMode 实测 NOT RUN**【NOT RUN】：未在 focused GUI PlayMode 触发 Runner 跑完五项 trials；`Assets/evidence/m1-trial-five.md` 未生成，无新原始采样与有效截图。五项 trials 一律 NOT RUN / NOT VERIFIED。
4. **M1 整体验收不提升**：最小闭环 C1/C2 已通过 ≠ M1 PASS；五项 trials 仍待 focused GUI 取证。

## 2. 本轮改动边界【源码】

- 仅修改：`Assets/Editor/M1TrialRunner.cs`（Editor 专属目录，不进 Player Build）。
- 生产文件未改动（时间戳均早于本轮 Runner 改动）：
  - `DSInput.cs` 20:55:41
  - `FollowCamera.cs` 16:07:55
  - `PlayerController.cs` 21:01:41
- 未改：管线资产、Quality Level、输入处理开关、`m_AssetPipelineMode`；未回退 Built-in；未动 ProjectSettings。
- Runner 隔离约束保持：仅经 InputSystem 真实键盘/鼠标设备队列状态事件，走真实 Gameplay/Ui Action Map；只读公开属性回读；未直写角色 MoveVector / velocity / position / 姿态 / 碰撞盒。

## 3. T1 严格端点位移实现（对应 review-m1-13 必改）【源码】

- 状态机：`T1State { Settle, Hold, Release }`（Release 阶段在 Hold 达到 1.000s 后随即取终点，并入 Settle 进入下一次）。
- 每方向重复 `T1Tries = 10`；清输入后稳定 `T1SettleFrames = 10` 帧；按住时长 `HoldSeconds = 1.000s`（按 `Time.deltaTime` 累计）；端点容差 `EndpointTol = 0.1m`。
- 读数与计算：
  - 起点 `_t1StartPos = _rb.position`；终点 `end = _rb.position`；位移 `disp = end - start`。
  - 理论位移 `expected = dir.move * walkSpeed`；误差 `error = (disp - expected).magnitude`。
  - 方向顺序 W → A → S → D；每方向 10 次误差取 max，`maxErr ≤ 0.1m` 判 PASS。
- 理论位移（walkSpeed=4.0）：

| 方向 | 理论位移 |
| --- | --- |
| W | (0, +4.0) m |
| S | (0, -4.0) m |
| A | (-4.0, 0) m |
| D | (+4.0, 0) m |

- 隔离边界：未使用 `transform.position` / `Rigidbody2D.position` / `MovePosition` 人工重置角色；跨 trials 位置自然累积；身体角偏离作为补充采样记入证据不足清单，不替代端点误差主判定。

## 4. 其余 Trials 脚手架状态（维持 review-m1-13 已接受，待实测）【源码】

| 编号 | 试验 | 采集方式与判定 | 状态 |
| --- | --- | --- | --- |
| T2 | 枪口/身体三向分离 | 鼠标位置队列到玩家+世界偏移目标屏幕点；回读 MuzzleAngleDeg 偏差 ≤3° | 脚手架接受，待实测 |
| T3 | 蹲站高度切换 | 5 次 hold 循环：按住 LeftCtrl Height≈1.1，释放 Height≈1.8（容差 0.05） | 脚手架接受，待实测 |
| T4 | 正交相机缩放 | 队列 scroll/y；orthoSize ∈[0.9,1.3]，结束反向滚轮回退 | 脚手架接受，待实测 |
| T5 | 模态 / 优先级 / 残留 | Tab 开模态 MoveVector=0；关模态后同帧 E+LMB 判 Interact 生效、FireBlockedByInteract=true；清残留后 MoveVector=0 | 脚手架接受，待实测 |

- 菜单入口：`DS/M1/Trials/Run Full Five Trials`；批量入口 `RunBatchFullFive`（按验收口径，batchmode 结果不采信，仅后备）。

## 5. 阻塞项

- **桌面自动化通道暂停**【数据】：GCU（CU 桌面自动化）后端本轮多次 `DEADLINE_EXCEEDED` / `not_dispatched` / `paused for user interaction on the main desktop`，无法聚焦现有编辑器窗口、触发资产刷新，也无法在 focused GUI PlayMode 触发 Runner。该阻塞属自动化通道受限，非生产逻辑缺陷。
- **编译证据未取得**【待核】：活编辑器未刷新，当前程序集为改动前版本；T1 新代码的 CS 错误/告警尚未经活编辑器回读确认。
- 按约束：不使用 batchmode 顶替 focused GUI PlayMode 证据；不通过 shell 外部脚本注入输入或启动第二实例（工程锁已被主编辑器持有）。

## 6. 运行时 Trials 状态（未提升）

| 试验 | 本轮 focused GUI |
| --- | --- |
| T1 四方向严格端点位移（10 次/方向，误差 ≤0.1m） | NOT RUN / NOT VERIFIED |
| T2 枪口/身体三向分离（≤3°，身体 8 向） | NOT RUN / NOT VERIFIED |
| T3 蹲站高度 5 次切换（1.8 / 1.1） | NOT RUN / NOT VERIFIED |
| T4 正交相机缩放（orthoSize ∈ [0.9,1.3]） | NOT RUN / NOT VERIFIED |
| T5 模态屏蔽 / 交互优先 / 残留清除 | NOT RUN / NOT VERIFIED |

## 7. 通道恢复后的执行顺序（待授权后沿用）

1. 桌面通道恢复 → 置前现有主编辑器窗口，触发资产刷新/重编译，从 `Logs/Editor.log` 确认 `Tundra build success`、`ExitCode 0`、`error CS=0`、`warning CS=0`。
2. 菜单 `DS/M1/Trials/Run Full Five Trials` 进入 focused GUI PlayMode，Runner 自动跑五项。
3. 回读 `Assets/evidence/m1-trial-five.md` 原始采样、逐项 PASS/FAIL 与 `shots/` 截图，回填本报告；不扩大生产代码修改范围。

## 8. 同步状态

- 总线：`projects/doomsday-survival/report-m1-14.md`。
- Notion 子页：随本轮补录 m1-14 进度条目与状态。
- Last reviewed：2026-12-30（待 PM 复审）。
