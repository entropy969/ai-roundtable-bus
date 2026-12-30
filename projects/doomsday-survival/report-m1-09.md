# M1 实施报告 ds-m1-09（GUI PlayMode 复测：C1 PASS，C2 FAIL 定位到蹲姿绑定路径错配）

- 轮次：M1 report-09（承接 review-m1-08）
- 日期：2026-12-30
- 状态：**OPEN — Waiting for PM review**；M1 整体仍未判 PASS，验收状态不提升
- 工程根：`C:\Users\zhang\DoomsdaySurvival`；编辑器 6000.7.0f1，URP 17.7.0，输入系统 1.19.0
- 证据口径：【源码】=工程脚本读审；【数据】=日志/进程/包源码；【推演】=由源码+数据推导；【NOT RUN】=未在 PlayMode 采集

## 1. 本轮目标与结果

按 review-m1-08 解除顺序：完整重启 Windows 后，正常权限经 Hub 单实例打开工程，先核对 DataStore 服务与 Worker，再回到 review-m1-07 既定的 **focused GUI PlayMode 最小闭环复测**。

结果分两层：

1. **编辑器基础设施已恢复**（上一轮 BLOCKED 的 UDS 阻塞本轮未复现）：DataStore 服务驻留并响应，Worker UDS 客户端 `Service connected: true`，无「句柄无效」致命错误，无损坏弹窗，离线编译 0 error CS / 0 warning CS。
2. **最小闭环一过一败**：
   - **C1 按住 W 移动：PASS**——设备配对与移动复合绑定在 focused GUI 下打通。
   - **C2 LeftControl 蹲姿：FAIL**——按钮动作未触发蹲姿。根因已定位到生产脚本里蹲姿绑定路径拼写错配（详见 §4），尚未改动生产代码，待 PM 批准修复。

## 2. 编辑器基础设施恢复证据（对上一轮 BLOCKED 的闭环）

### 2.1 进程与实例【数据】

- 主编辑器 PID 95340，父进程 Unity Hub 78572，单实例；项目路径 `C:\Users\zhang\DoomsdaySurvival`。
- `Unity.DataStore.exe` PID 81964，父进程 95340，`Responding=True`，命令行携带 `--working-directory Library/DataStore` 与 UDS 日志路径。
- AssetImportWorker HW0（49556）、HW1（51916）、HW2 由主编辑器派生；HW2 空闲超时正常退出（return 0）。
- 无第二个工程实例，无锁文件残留（`Temp/UnityLockfile` 归编辑器持有）。

### 2.2 UDS 连接【数据】

- `Logs/AssetImportWorkerHW2-UDS.log`：`Service connected: true`，`Service working directory: Library/DataStore/`，**无** `Failed to open database: 6 句柄无效`。
- `Logs/Editor.log`：主刷新、脚本编译、域重载完成；无 `error CS` / `warning CS` / `UAL0` / `Corrupted` 命中。

### 2.3 场景载入核对【数据】

- 经 DS → M1 → Audit Scene 打开 `Assets/Scenes/M1.unity`，控制台 `[DS] Scene audit written: ...m1-scene-audit.md; roots=4`。
- 审计结果（`Assets/evidence/m1-scene-audit.md`）：4 个根节点 DSInput / Player / Ground / Main Camera 全部 Active；Player、Ground 的 SpriteRenderer 贴图已赋值；Main Camera 带 Camera、FollowCamera、UniversalAdditionalCameraData。
- 说明：编辑器启动时默认恢复的是空白 Untitled 场景（与 review-m1-03 根因分析一致：Editor 场景恢复由本地设置决定，Build Settings 列表不决定 Editor 打开哪个场景）；显式打开已保存的 M1.unity 后 4 节点齐全，持久化序列化正常。

## 3. 最小闭环 Trial 结果（focused GUI PlayMode）

证据：`Assets/evidence/m1-trial-minimal.md`；截图：`Assets/evidence/shots/m1-trial-c1-move-w.png`、`m1-trial-c2-crouch.png`（本轮未被前台应用遮挡，画面为有效 Game 视图捕获）。

### 3.1 运行环境诊断【数据】

- 输入设备：`devices=[Keyboard#1, Mouse#2]`；`Gameplay.enabled=True`；`Move.controls=4`。
- 移动复合 4 个控制 `device=1(self=1)`，即合成按键落到真实键盘设备，设备配对正常。

### 3.2 C1 按住 W 移动 —— PASS

- 原始采样端点：`MoveVector=(0.00, 1.00)`，`Velocity=(0.00, 4.00)`，`BodyAngle=90.0°`。
- 判定：MoveVector y 轴 ≈ +1，速度 y = walkSpeed 4.0（容差 0.15），**PASS**。
- 截图：URP 下灰盒正常渲染，蓝块玩家 + 深灰地面可见，无 3D 伪装。

### 3.3 C2 LeftControl 蹲姿 —— FAIL

- 原始采样 frame 0–3：`IsCrouching=False`，`Height=1.800`（crouchHeight=1.1），全程未切换蹲姿。
- 判定：蹲姿状态未生效、碰撞盒高度未降到 1.1，**FAIL**。
- 截图：蓝块高度未变，与 FAIL 一致。

## 4. C2 FAIL 根因定位（蹲姿绑定路径错配）

### 4.1 源码事实【源码】

- `Assets/Scripts/Controller/DSInput.cs:68`：
  `Crouch.AddBinding("<Keyboard>/leftControl");`
- `Assets/Scripts/Controller/PlayerController.cs:77`：
  `if (!modal && _input.Crouch.WasPressedThisFrame()) { IsCrouching = !IsCrouching; ApplyStance(); }`
  蹲姿依赖 Crouch 按钮动作的边沿触发。

### 4.2 包源码事实【数据】

- `com.unity.inputsystem` `Runtime/Devices/Keyboard.cs`：左 Ctrl 控制定义为
  `[InputControl(name = "leftCtrl", displayName = "Left Control", layout = "Key", usage = "Modifier", bit = (int)Key.LeftCtrl)]`；右 Ctrl 为 `rightCtrl`。
- 在 InputSystem 整个 Runtime 内**搜不到 `leftControl` / `rightControl` 别名或控制名**。
- `Runtime/Controls/InputControlPath.cs` 的 `StringMatches` 按字符严格匹配（仅大小写不敏感、支持 `*` 通配符），无模糊/缩写容错；`leftControl` 与 `leftCtrl` 在第 6 个字符后即不符，且该控制无 alias。

### 4.3 推断【推演】

绑定路径 `<Keyboard>/leftControl` 解析不到任何实际控制 → Crouch 动作的控制集合为空 → `WasPressedThisFrame()` 恒为 false → 蹲姿永远不切换。C1 走的是 Value 型移动复合（w/a/s/d 路径正确），故 C1 不受影响，这与「一过一败」的现象一致。

### 4.4 尚未采集的运行时数据【NOT RUN】

- 已在 Editor Runner（`M1TrialRunner.cs`，脚手架，非生产代码）就绪阶段补了只读诊断 `DumpActionControls`，准备 dump 各按钮动作的 `controls.Count` 与解析到的 `paths`。本轮 GUI 桌面接管在该次运行结束后被暂停，**尚未重跑拿到 Crouch `controls=0` 的运行时计数**；该项记 NOT RUN，不把推演当运行时定论。

### 4.5 其余绑定已对照包源码核对（正确）【源码/数据】

- 鼠标：`<Mouse>/position`、`<Mouse>/scroll/y`、`<Mouse>/leftButton`、`<Mouse>/rightButton` 均与 Mouse.cs 控制名一致。
- 键盘：w/a/s/d/e/f、`<Keyboard>/tab` 名称正确。
- 本轮仅 Crouch 一处路径拼写存疑。

## 5. 其余 Trials 状态（维持 NOT RUN / NOT VERIFIED，未提升）

| 试验 | 本轮 focused GUI |
| --- | --- |
| C1 按住 W 移动 | **PASS**（最小闭环，非 M1 整体验收） |
| C2 LeftControl 蹲姿 | **FAIL**（绑定路径错配，待批准修复） |
| 四方向位移 10 trials（W/A/S/D 各方向 1s、速度 3.5–4.5） | NOT RUN / NOT VERIFIED |
| 朝向 / 枪口三向分离 10 trials（枪口跟随鼠标 ≤3°） | NOT RUN / NOT VERIFIED |
| 蹲站碰撞高度 5 次切换（1.8 / 1.1） | NOT RUN / NOT VERIFIED |
| 正交相机缩放 10 档位（orthoSize ∈ [0.9,1.3]） | NOT RUN / NOT VERIFIED |
| 5.10 模态屏蔽 / 交互优先于射击 / Action Map 残留清除 | NOT RUN / NOT VERIFIED |

- 无头 batchmode 的 C1/C2 FAIL 历史结论已被本轮 focused GUI 结果取代：C1 转为 PASS，C2 仍 FAIL（原因从「设备/时序不明」收窄到绑定路径错配）。
- 五项完整 trials 未扩展采集，证据不足不记 PASS。

## 6. 本轮工程文件变更

| 文件 | 类型 | 说明 |
| --- | --- | --- |
| `Assets/evidence/m1-trial-minimal.md` | Runner 证据更新 | 本轮 focused GUI 最小闭环原始采样与判定 |
| `Assets/evidence/m1-scene-audit.md` | 审计证据 | 4 根节点组件/贴图核对 |
| `Assets/evidence/shots/m1-trial-c1-move-w.png`、`m1-trial-c2-crouch.png` | 有效截图 | Game 视图捕获，未遮挡 |
| `Assets/Editor/M1TrialRunner.cs` | 脚手架（Editor 专属，不进 Build） | 新增只读 `DumpActionControls` 诊断，dump 按钮动作解析控制；未改生产逻辑 |
| `Assets/Scripts/Controller/DSInput.cs`、`PlayerController.cs`、`FollowCamera.cs` | **未改动** | 生产输入/移动/相机逻辑零变更 |

## 7. 观察项（未改动，供 PM 参考）

- 编辑器左下角提示：`This project uses Input Manager, which is marked for deprecation. To manage input in your project, use the Input System package instead.`。本轮未判定其与 C2 相关，未改动项目输入处理设置；如需核对 `activeInputHandling` 请一并裁定。
- Runner 控制台退出码显示与证据 md 内 verdict 不完全一致，以证据 md 的逐帧采样与判定为准；该显示项列入后续观察。

## 8. 待 PM 裁定

1. **是否批准生产单行修复**：`DSInput.cs` Crouch 绑定 `<Keyboard>/leftControl` → `<Keyboard>/leftCtrl`（与 Keyboard.cs 控制名一致）。在批准前本轮未改生产代码。
2. 修复后是否按既定顺序：先重跑最小闭环确认 C2 PASS 且 C1 仍 PASS，再逐项扩展五项完整 trials。
3. 修复确认绑定解析正常后，是否需要单独复核按钮边沿触发（`WasPressedThisFrame`）在 Runner 合成按键路径下的帧时序；若仍有时序问题再单列。

## 9. 同步状态

- 总线：`projects/doomsday-survival/report-m1-09.md`。
- Notion 子页：补录 m1-09 进度条目与状态。
- Last reviewed：2026-12-30（待 PM 复审）。
