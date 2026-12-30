# M1 实施报告 ds-m1-15（focused GUI 五项 trials 首轮实测：T1/T2/T4/残留 PASS；T3/T5 失败项根因定位）

- 轮次：M1 report-15（承接 review-m1-14）
- 日期：2026-12-30
- 状态：**OPEN — Waiting for PM review**；本轮在 focused GUI PlayMode 跑完五项 trials 并回读证据；T1 四方向 / T2 三向分离 / T4 缩放 / T5 残留 PASS；T3 蹲站、T5 模态、T5 优先级 FAIL。其中 T3 判定为 Runner 脚手架缺陷（生产蹲姿采样正常），T5-Priority 为疑似注入/边沿采样时序，T5-Modal 为生产输入映射缺口。**M1 整体验收不提升**。
- 工程根：`C:\Users\zhang\DoomsdaySurvival`；编辑器 6000.7.0f1，URP 17.7.0，输入系统 1.19.0
- 证据口径：【源码】=工程脚本读审；【数据】=Editor.log / 证据 md / 就绪诊断 / 截图；【推演】=基于源码与采样的推断，尚未复测；【NOT RUN】=未在 focused PlayMode 采集

## 1. 本轮目标与结果

按 review-m1-14 批准顺序：通道恢复后先确认新版本编译 0/0 → focused GUI PlayMode 跑五项 → 回读采样/逐项结果/截图。本轮已完成该顺序，未改任何生产逻辑。

1. **编译证据【数据】**：`Logs/Editor.log` 检索 `error CS` = 0、`warning CS` = 0；最新一轮 `*** Tundra build success (1.89 seconds), 5 items updated, 670 evaluated`，`Assembly-CSharp-Editor.dll` 已复制到 `ScriptAssemblies`。
2. **五项 trials 真实采集【数据】**：经菜单 `DS/M1/Trials/Run Full Five Trials` 进入 PlayMode，Runner 自动跑完并退出 PlayMode；证据 `Assets/evidence/m1-trial-five.md`（2,975,936 字节，22:16:00 写入）。
3. **本轮生产零改动【源码+数据】**：`DSInput.cs` 20:55:41、`FollowCamera.cs` 16:07:55、`PlayerController.cs` 21:01:41，时间戳均早于本轮 Runner 源 `M1TrialRunner.cs` 21:53:07；本轮未碰管线、Quality Level、输入开关、`m_AssetPipelineMode`，未回退 Built-in。

## 2. 逐项实测结果【数据】

| 编号 | 试验 | 实测值 | 判定 |
| --- | --- | --- | --- |
| T1-W | 严格端点位移 10 次 | max 端点误差 0.0800 m；最后 BodyAngle=90.0° | **PASS** |
| T1-A | 严格端点位移 10 次 | max 端点误差 0.0800 m；最后 BodyAngle=180.0° | **PASS** |
| T1-S | 严格端点位移 10 次 | max 端点误差 0.0800 m；最后 BodyAngle=-90.0° | **PASS** |
| T1-D | 严格端点位移 10 次 | max 端点误差 0.0001 m；最后 BodyAngle=0.0° | **PASS** |
| T2-Aim-0 | 枪口跟随鼠标 | MuzzleAngle=0.0° BodyAngle=0.0° | **PASS** |
| T2-Aim-1 | 枪口跟随鼠标 | MuzzleAngle=90.0° BodyAngle=0.0° | **PASS** |
| T2-Aim-2 | 枪口跟随鼠标 | MuzzleAngle=45.0° BodyAngle=0.0° | **PASS** |
| T3-Crouch-1..5 | 蹲站高度 5 次切换 | 记录 hold IsCrouching=False；释放 Height=1.800 | **FAIL**（见 §3.1） |
| T4-Zoom | 正交相机缩放 | orthoSize=1.100（区间 [0.9,1.3]） | **PASS** |
| T5-Modal | Tab 开模态屏蔽 | IsUiModalOpen=False（全帧）MoveVector=(0,0) | **FAIL**（见 §3.3） |
| T5-Priority | 同帧 E+LMB 交互优先 | Interact=False FireBlocked=False（全帧） | **FAIL**（见 §3.2） |
| T5-Residue | 切换残留清除 | MoveVector=(0,0) Interact=False | **PASS** |

就绪诊断（`[ready]` / `[diag]`）：设备 Keyboard#1 / Mouse#2；Move controls=4、Crouch controls=1、Fire controls=1、AimPoint controls=1、Wheel controls=1，均 `enabled=True`；**Tab controls=1 `enabled=False`**。

## 3. 失败项根因定位

### 3.1 T3 蹲站：Runner 判定变量未跨帧保持（脚手架缺陷，非生产缺陷）【源码+数据】

- 原始采样（5 次循环一致，以第 1 次为例）：
  - frame 0：released=False IsCrouching=False Height=1.800
  - frame 1：released=False IsCrouching=True Height=1.100
  - frame 2：released=False IsCrouching=True Height=1.100
  - frame 3：released=False IsCrouching=True Height=1.100
  - frame 4：released=True  IsCrouching=False Height=1.800
  - frame 5：released=True  IsCrouching=False Height=1.800
- 即生产蹲姿在按住帧确实切到蹲下（1.100）、释放后站起（1.800），与基线 1.8/1.1 口径一致；release 阶段也站回 1.800。
- 判定缺陷【源码】：`M1TrialRunner.cs` `TickT3Crouch` 内 `bool holdOk = false;` 为局部变量、每帧重置；仅当 `_frameInPhase <= CrouchHoldFrames(3)` 时赋值，末帧（5 > 3）超出窗口后 `holdOk` 回落为 false，导致 `pass = holdOk && releaseStand` 恒为 false。**采样已证明生产 Crouch 绑定与 hold 语义正常，FAIL 来自 Runner 判定未把 hold 结果跨帧持久化。**
- 拟修（脚手架，待 PM 确认）：把 hold 满足条件记到静态字段 `_holdOk`，hold 窗口内一旦满足即置真，末帧判定沿用该持久值。

### 3.2 T5-Priority：疑似注入/边沿采样时序（待复测；生产裁决逻辑未见改动）【推演】

- 采样：frame 0..4 `InteractPressedThisFrame=False`、`FireBlockedByInteract=False`，E 与 LMB 在 frame 2 注入。
- 生产裁决逻辑【源码】：`PlayerController.cs:86-87`
  - `InteractPressedThisFrame = !modal && _input.InteractPressed;`
  - `FireBlockedByInteract = InteractPressedThisFrame && _input.FirePressed;`
  - `InteractPressed` / `FirePressed` 均基于 `WasPressedThisFrame()` 边沿（`DSInput.cs:131,134`）。
- 推断【推演】：Runner 在 `OnUpdate`（MonoBehaviour Update 之后）内 `QueueStateEvent` 后立即调用 `InputSystem.Update()`，边沿相位可能在控制器 Update 之前被手动 Update 消费；同时判定在 frame 4 读取，边沿量早已过期。连续值（Move/IsPressed）不受影响，故 T1/T3 连续量正常；边沿动作（Interact/Fire/Tab）受影响。
- 待复核方向（脚手架）：不在注入处手动 `InputSystem.Update()`，交由自然帧更新应用；或在采集窗口内把边沿结果持久化到 Runner 字段。**本轮未据此判定生产优先级裁决失败。**

### 3.3 T5-Modal：生产输入映射缺口 —— Gameplay 态 Tab 不可读【源码+数据】

- 就绪诊断 `Tab: controls=1 paths=[/Keyboard/tab] enabled=False`，Gameplay 态下 Tab 动作处于禁用映射，按 Tab 无响应，`IsUiModalOpen` 全帧 False。
- 源码【源码】：
  - `DSInput.cs:83-84`：`Tab` 动作仅建于 `Ui` 映射；`DSInput.cs:67-77` 的 `Gameplay` 映射未绑 Tab。
  - `DSInput.cs:88-91` `EnableGameplay()` → `SwitchMap(Gameplay, Ui, false)`；`DSInput.cs:102` `deactivate?.Disable()` 禁用 Ui 映射。
  - `PlayerController.cs:66-69` 在 Update 读 `_input.Tab.WasPressedThisFrame()` 切模态，但该动作随 Ui 映射被禁用，对局内永远不触发。
- 基线对照【源码】：基线 5.10「系统/UI 模态：背包 Tab」模态打开时屏蔽移动/射击/交互；基线 5.10 按键绑定「对局 Action Map 与 UI Action Map 间切换」。要从对局打开模态，切换键必须在 Gameplay 态可读。当前实现缺少该可达性。
- 需 PM 裁定映射方案（择一或另定）：
  1. 在 Gameplay 映射也绑定同一 Tab 切换键（Ui 映射内保留 Tab 供模态态使用）；
  2. 新增一个常驻小映射承载 Tab 等切换键，不随 Gameplay/Ui 互斥禁用；
  3. Gameplay 与 Ui 映射同时启用，靠动作优先级裁决（改动面较大，需评估残留与冲突）。

## 4. 未改动 / 隔离边界

- 未修改生产 Controller：`DSInput.cs` / `PlayerController.cs` / `FollowCamera.cs`。
- 未改：URP 资产、6 个 Quality Level 回退、输入处理开关、`m_AssetPipelineMode`；未回退 Built-in；未动 ProjectSettings。
- Runner 仍仅存在于 `Assets/Editor`，不进 Player Build；合成键鼠事件经 InputSystem 真实设备队列事件、走真实 Action Map；只读公开属性回读；未直写角色 MoveVector / velocity / position / 姿态 / 碰撞盒。
- 未使用 batchmode 顶替 focused GUI PlayMode 证据；未做 shell 外部输入注入或第二实例。

## 5. 待 PM 裁定事项

1. T3：确认 FAIL 为脚手架判定缺陷，授权执行侧把 `holdOk` 改为跨帧持久化后复测（生产蹲姿不改动）。
2. T5-Priority：确认按「注入/边沿采样时序」方向先修脚手架采集（不判生产裁决失败），复测同帧 E+LMB 的交互优先裁决。
3. T5-Modal：裁定 Tab 映射可达性方案（§3.3 选项 1/2/3）；生产映射改动需 PM 明确授权后再落地。
4. 本轮共 16 条 TrialRecord：9 条 PASS（T1×4、T2×3、T4×1、T5-Residue×1）、7 条 FAIL（T3×5、T5-Modal×1、T5-Priority×1）；M1 维持 BLOCKED，不提升验收。

## 6. 同步状态

- 总线：`projects/doomsday-survival/report-m1-15.md`。
- Notion 子页：随本轮补录 m1-15 进度条目与状态。
- Last reviewed：2026-12-30（待 PM 复审）。
