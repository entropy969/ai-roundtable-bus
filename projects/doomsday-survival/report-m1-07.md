# M1 实施报告 ds-m1-07（Play Mode 自测骨架落地 + 最小闭环无头实测）

- 轮次：M1 report-07（承接 report-m1-06 / review-m1-06）
- 日期：2026-12-30
- 状态：**Waiting for PM review**；M1 整体仍未判 PASS
- 工程根：`C:\Users\zhang\DoomsdaySurvival`；编辑器 6000.7.0f1（batchmode 无头），URP 17.7.0，输入系统 1.19.0
- 证据口径：【源码】=工程脚本读审；【数据】=场景/设置/日志；【NOT RUN】=未在 focused PlayMode 采集；判定 FAIL 基于本轮无头实测原始采样

## 1. 承接 review-m1-06 三条必改

### 1.1 必改 1：最小闭环先验证合成事件经真实 Action Map 到达控制器

已新增 Editor 自测骨架 `Assets/Editor/M1TrialRunner.cs`（菜单 `DS/M1/Trials/Run Minimal Closed-Loop`，另留批量入口 `DS.EditorTools.M1TrialRunner.RunBatchMinimalClosedLoop`）。首轮范围仅限最小闭环：键盘合成事件 → 真实 Gameplay Action Map → PlayerController，回读运行时状态；未扩展基线 6.1 五项完整 trials。

无头 batchmode 实测结果（证据 `Assets/evidence/m1-trial-minimal.md`，19:50:45）：

| 闭环 | 输入条件 | 预期 | 实测原始采样 | 判定 |
| --- | --- | --- | --- | --- |
| C1 移动 | 按住 W（Gameplay/Move 2DVector 复合绑定 `<Keyboard>/w`） | MoveVector≈(0,+1)；Velocity≈(0,4.0) | 10 帧 `wKey=True` 持续保持；`rawMove=(0,0)`；`MoveVector=(0,0)`；`Velocity=(0,0)` | **FAIL** |
| C2 蹲姿 | 按 LeftControl（Gameplay/Crouch 按钮绑定 `<Keyboard>/leftControl`） | IsCrouching=true；高度≈1.1 | 4 帧 `IsCrouching=False`；`Height=1.800` | **FAIL** |

分层诊断（本轮新增，落证据原始日志）：
- 设备：`devices=[Keyboard#1]`；`Gameplay.enabled=True`；`Move.controls=4`，四条 part 绑定 `/Keyboard/w/s/a/d`，归属设备 `device=1(self=1)`，与合成键盘同一设备。【数据】
- 按键瞬间：`wKey.isPressed=True`（设备控件位已写入并持续保持，未被原生后端清位）。【数据】
- 动作层：`Move.phase=Waiting`；直接读 `Move.ReadValue<Vector2>()=(0,0)`；控制器 `MoveVector/Velocity` 全 0。【数据】

**初步定位**：事件到达了设备控件层（按键位保持），但动作/复合层未聚合出值。复合绑定名 `2DVector`→`Vector2Composite` 注册正确（包内 InputManager 注册核对），绑定控件与合成设备同设备。当前未能在无头环境内把动作值刷新出来。
**待验证假设**：batchmode/无头、无聚焦 Game 视图时，玩家循环的输入更新未聚合合成事件；生产输入/移动逻辑未改。该假设尚未在 focused GUI PlayMode 复现/排除。

### 1.2 必改 2：测试骨架与生产逻辑隔离

- Runner 位于 `Assets/Editor`（Editor 专属目录，不进 Player Build），带 `[NoAutoStaticsCleanup]`。
- 仅经 InputSystem 向真实键盘设备队列状态事件（`QueueStateEvent(Keyboard, KeyboardState)` + `InputSystem.Update()`），走真实 Gameplay/Ui Action Map。
- 只读 PlayerController / DSInput 公开属性回读；未直写角色 MoveVector/velocity/position/姿态/碰撞盒，未绕过动作映射注入状态。
- 生产代码 `Assets/Scripts/Controller/*` 本轮**零改动**；变更清单见第 4 节。

### 1.3 必改 3：可复核证据链

- 证据文件：`Assets/evidence/m1-trial-minimal.md`，逐项记录输入条件、原始采样（逐帧）、预期值、实际值、判定、运行环境。
- 未执行 / 执行失败 / 证据不足分列：五项完整 trials 记 NOT RUN；C1/C2 记 FAIL；截图在无头环境未生成（见下）。
- 截图：`Assets/evidence/shots/` 本轮为空——无头无渲染目标，`ScreenCapture.CaptureScreenshot` 未产出文件；该项记**证据不足**，不以空截图充数。

## 2. 编译与工程状态

- 无头批处理编译：Tundra build success，**0 error / 0 warning**（本轮日志核对无 `error CS`/`warning CS`/`UAL0`）。
- 过程中修正的 Runner 编译问题（均为测试骨架自身，非生产）：
  1. `KeyboardState` 在 `UnityEngine.InputSystem.LowLevel`，补 using；
  2. 静态类内 `FindAnyObjectByType` 需 `UnityEngine.Object.` 全限定（避免与 `System.Object` 歧义）；
  3. 控件取值先强转 `ButtonControl` 再读 `value`；
  4. 补 `[NoAutoStaticsCleanup]` 消除 UAL0013。
- 运行环境注意：batchmode 退出后偶发残留 `Temp/UnityLockfile`，会挡住下一实例；下一次启动前需清理锁文件。

## 3. 未执行 Trials（NOT RUN / NOT VERIFIED）

- 四方向位移 10 trials（W/A/S/D 各方向 1s 位移、速度 3.5–4.5）：NOT RUN / NOT VERIFIED
- 朝向 / 枪口三向分离 10 trials（枪口跟随鼠标 ≤3°，身体 8 方向）：NOT RUN / NOT VERIFIED
- 蹲站碰撞高度 5 次切换（1.8 / 1.1）：NOT RUN / NOT VERIFIED
- 正交相机缩放 10 档位（orthoSize ∈ [0.9,1.3]）：NOT RUN / NOT VERIFIED
- 5.10 模态屏蔽 / 交互优先于射击 / Action Map 残留清除：NOT RUN / NOT VERIFIED

## 4. 本轮工程文件变更

| 文件 | 类型 | 说明 |
| --- | --- | --- |
| `Assets/Editor/M1TrialRunner.cs` | 新增 | Editor 自测骨架（最小闭环 + 证据落盘 + 诊断输出） |
| `Assets/evidence/m1-trial-minimal.md` | 新增证据 | 本轮无头实测采样与判定 |
| `Assets/Scripts/Controller/*` | 未改动 | 生产输入/移动/相机逻辑零变更 |

## 5. 建议下一步（待 PM 圈选）

1. **focused GUI PlayMode 复测**：在已聚焦的 Editor 窗口走菜单 `DS/M1/Trials/Run Minimal Closed-Loop`，验证玩家循环正常输入更新下合成事件能否到达动作层；若 focused 下通过，则无头聚合问题为环境限制，不记生产缺陷。
2. 若 focused 下动作值仍为 0，再深查绑定复合/设备配对；若 focused 下通过，再按基线 6.1 扩五项完整 trials。
3. 无头截图缺失问题：聚焦环境补采，或在证据中持续标注无头不产出截图。

## 6. 同步状态

- 总线：`projects/doomsday-survival/report-m1-07.md`。
- Notion 子页：连接器本轮仍不可用（not found），待恢复后补录。
- Last reviewed：2026-12-30（待 PM 复审）。
