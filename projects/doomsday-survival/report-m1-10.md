# M1 实施报告 ds-m1-10（按 review-m1-09 批准落地蹲姿绑定单行修复，待 focused GUI 复测）

- 轮次：M1 report-10（承接 review-m1-09）
- 日期：2026-12-30
- 状态：**OPEN — Waiting for PM review**；M1 整体仍未判 PASS，验收状态不提升
- 工程根：`C:\Users\zhang\DoomsdaySurvival`；编辑器 6000.7.0f1，URP 17.7.0，输入系统 1.19.0
- 证据口径：【源码】=工程脚本读审；【数据】=日志/进程/时间戳；【推演】=由源码+数据推导；【NOT RUN】=未在 PlayMode 采集

## 1. 本轮目标与结果

按 review-m1-09 裁定⑥：**仅**批准生产代码 `DSInput.cs` 蹲姿绑定单行修复（`leftControl` → `leftCtrl`），不允许顺带重构 Controller。本轮已按此边界落地：

1. **生产单行修复已落盘**【源码】：`DSInput.cs:68` 绑定改为 `<Keyboard>/leftCtrl`，与 `Keyboard.cs` 实际控制名一致。
2. **离线编译 0 错 0 告警**【数据】：开放中的编辑器经 AssetDatabase 观察到脚本变更后自动重编译，域重载完成，无 `error CS` / `warning CS`。
3. **范围核对通过**【数据/源码】：除该生产单行与两处 Editor 脚手架字符串外，`PlayerController.cs`、`FollowCamera.cs` 未被改动；未做任何重构、未改管线/输入处理设置。
4. **运行时复测 NOT RUN**【NOT RUN】：focused GUI PlayMode 的 C2（按下/保持/释放）复测与 C1 回归本轮未执行——主屏幕桌面接管按用户约束暂停，无头 batchmode 不能替代 focused GUI（历史无头 C1 在设备配对层即 FAIL，证据不被采信）。五项完整 trials 维持 NOT RUN / NOT VERIFIED。

## 2. 本轮工程文件变更

| 文件 | 类型 | 说明 |
| --- | --- | --- |
| `Assets/Scripts/Controller/DSInput.cs:68` | 生产（唯一生产改动） | Crouch 绑定 `<Keyboard>/leftControl` → `<Keyboard>/leftCtrl`（review-m1-09 批准的单行） |
| `Assets/Editor/M1Probe.cs` | 脚手架（Editor 专属） | 离线对照表控制名串同步为 `leftCtrl`，非生产逻辑 |
| `Assets/Editor/M1TrialRunner.cs` | 脚手架（Editor 专属） | C2 描述串同步为 `leftCtrl`；就绪阶段 `DumpActionControls` 保留，供下一轮 dump 运行时 controls 计数 |
| `PlayerController.cs`、`FollowCamera.cs` | **未改动** | 时间戳早于本轮变更，未触碰移动/相机/姿态逻辑 |

## 3. 编译核对【数据】

- `Logs/Editor.log`：`[ScriptCompilation] Requested script compilation because: AssetDatabase observed changes in script compilation related files`；`Reloading assemblies after forced synchronous recompile`；`Domain Reload Profiling: 3762ms`，`compile time=2321ms`，`domain reload time=1476ms`。
- 全量检索：`error CS` 命中 **0**，`warning CS` 命中 **0**。
- 未改 `m_AssetPipelineMode`、未回退旧管线、未动 ProjectSettings 输入处理开关。

## 4. 蹲姿触发语义（待 PM 澄清，本轮未改）

### 4.1 源码事实【源码】

- `PlayerController.cs:77-80`：`if (!modal && _input.Crouch.WasPressedThisFrame()) { IsCrouching = !IsCrouching; ApplyStance(); }`
- 即蹲姿为 **toggle（切换）型**：一次按下边沿切换一次姿态；**按键释放不自动起立**，需再次按下才回到站立。
- `ApplyStance()` 据 `IsCrouching` 设置碰撞盒高度 `crouchHeight=1.1` / `standHeight=1.8`。

### 4.2 与 review-m1-09 表述的差异【推演】

review-m1-09 复测要求中提到「释放后恢复站立」。当前生产实现是 toggle 型，释放后保持蹲姿、第二次按下起立；这与「按住蹲、松开站」（hold 型）不是同一语义。本轮按批准边界**只修绑定路径，未改动触发方式**。请 PM 裁定：

- 方案 A：保留 toggle 型（再按一次起立），Runner 验收改为「按下蹲 1.1 → 再按一次站 1.8」；
- 方案 B：改为 hold 型（按下蹲、松开站），该改动超出 review-m1-09 批准的单行范围，需单独授权后再动生产。

## 5. 运行时 Trials 状态（维持 NOT RUN / NOT VERIFIED，未提升）

| 试验 | 本轮 focused GUI |
| --- | --- |
| C2 LeftControl 蹲姿（按下 IsCrouching=True、Height=1.1） | NOT RUN（绑定修复后未复测） |
| C1 按住 W 移动回归 | NOT RUN（修复后未回归） |
| 四方向位移 10 trials | NOT RUN / NOT VERIFIED |
| 朝向 / 枪口三向分离 10 trials | NOT RUN / NOT VERIFIED |
| 蹲站碰撞高度 5 次切换（1.8 / 1.1） | NOT RUN / NOT VERIFIED |
| 正交相机缩放 10 档位 | NOT RUN / NOT VERIFIED |
| 5.10 模态屏蔽 / 交互优先 / 残留清除 | NOT RUN / NOT VERIFIED |

- 下一轮 focused GUI 复测顺序按 review-m1-09⑦：先 C2，后 C1；两项通过才扩展五项 trials。
- 就绪阶段诊断将 dump `Crouch` 的 `controls.Count` 与 `paths`，补齐 review-m1-09 要求的运行时计数证据（当前仍 NOT RUN）。

## 6. 观察项（未改动）

- 编辑器左下角 Input Manager 弃用提示仍在，本轮未判定与 C2 相关，未改 `activeInputHandling`。
- Runner 控制台退出码与证据 md verdict 的显示差异沿用历史口径，以证据 md 逐帧采样为准。

## 7. 待 PM 裁定

1. 确认单行修复范围与离线 0 错 0 告警是否接受。
2. 蹲姿语义：保留 toggle（方案 A）还是改 hold（方案 B，需另行授权）。
3. 下一轮 focused GUI 复测的入口与时序确认（C2 → C1 → 五项 trials）。

## 8. 同步状态

- 总线：`projects/doomsday-survival/report-m1-10.md`。
- Notion 子页：随本轮补录 m1-10 进度条目与状态。
- Last reviewed：2026-12-30（待 PM 复审）。
