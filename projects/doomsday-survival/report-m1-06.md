# M1 实施报告 ds-m1-06（承接 review-m1-05：Ground 目检 + 运行时 trials 证据矩阵）

- 轮次：M1 report-06（承接 report-m1-05 / review-m1-05）
- 日期：2026-12-30
- 状态：**Waiting for PM review**；M1 整体未判 PASS
- 工程根：`C:\Users\zhang\DoomsdaySurvival`；编辑器 6000.7.0f1（DX12），URP 17.7.0，输入系统 1.19.0
- 证据口径：【源码】=工程脚本/资产配置读审；【数据】=场景/设置文件解析；【推演】=由同类已观测项推断；【NOT RUN】=本轮未在 Play Mode 实机采集

## 1. 回应 review-m1-05 三条必改

### 1.1 必改 1：Ground 灰板填充目检

| 核对项 | 值 | 证据 |
| --- | --- | --- |
| 精灵引用 | `ab1437a2…`（WhiteSquare_0），与 Player 同一张 | 【数据】M1.unity L517 |
| 颜色 | r0.18 g0.18 b0.18 a1（深灰） | 【数据】M1.unity L518 |
| 排序层 / 顺序 | Ground(101) / 0 | 【数据】M1.unity L513、L515 |
| 材质 | 内置默认精灵材质 `{fileID:10754, guid:0…0000}`，与 Player 完全相同 | 【数据】M1.unity L494（Player L417） |
| 位置 / 缩放 | z=10；scale 30×20×1 | 【数据】M1.unity L537–L538 |
| 贴图本体 | 64×64 RGBA32，8×8 采样 64/64 不透明、角点纯白 | 【数据】本轮 PNG 解码 |

**判定（分四类，不混记）：**
- 正常渲染：**未取得像素级目检**。上一轮 Play/Game 截图背景为中性深灰、未见相机清色（0.192/0.302/0.475 板岩蓝）透出，倾向于灰板已盖住背景，属【推演】。
- 透明：未观察到透明迹象（颜色 a=1、贴图不透明），但**未像素确认**。
- 遮挡：Ground 排序层 101 低于 Player 104，处于玩家之后；无其他 3D 物体遮挡。【源码/数据】
- 材质异常：与已在 Game 视图实见渲染的 Player 共用同一默认精灵材质与同一贴图；未见粉色/缺失材质。【推演】

> 保留项：Ground 填充的最终确认需在 Game 视图取一帧像素样本（背景色 vs 灰板色 vs 相机清色）。本轮环境未能保留该帧像素记录，记 NOT VERIFIED，不记 PASS。

### 1.2 必改 2：M1 运行时 trials 证据矩阵（基线 6.1）

| # | trials | 基线指标 | 静态配置核对 | 运行时实测 | 状态 |
| --- | --- | --- | --- | --- | --- |
| 1 | 四方向位移（W/A/S/D 各 10 次） | 步行 4.0 m/s（3.5–4.5），1s 位移误差 ≤0.1 m | walkSpeed=4.0；FixedUpdate 直接赋线性速度、恒速无惯性 | 未按键采样 | **NOT RUN / NOT VERIFIED** |
| 2 | 朝向 / 枪口三向分离（10 次） | 枪口跟随鼠标 ≤3°；身体 8 方向；可横移/倒退 | BodyAngle 取移动方向最近 45°；MuzzleAngle 由鼠标世界坐标 Atan2；两者独立 | 未采鼠标角度样本 | **NOT RUN / NOT VERIFIED** |
| 3 | 蹲站碰撞高度（5 次切换） | ~1.8 / ~1.1 | standHeight=1.8、crouchHeight=1.1、bodyWidth=0.8；Ctrl 切换 | 未采碰撞盒高度样本 | **NOT RUN / NOT VERIFIED** |
| 4 | 正交相机缩放（10 档位） | 正交；缩放 ∈ [0.9,1.3]；无透视/3D 网格 | minOrtho=0.9、maxOrtho=1.3、step 0.08；Camera orthographic=true | 未采滚轮缩放样本 | **NOT RUN / NOT VERIFIED** |
| 5 | 输入冲突 / 优先级屏蔽（1 次核对） | 绑定无重复；层 1 模态 > 层 2 交互 > 层 3 战斗/移动 | 12 条绑定静态核对无重复；DSInput 两映射；模态置零 MoveVector；交互优先于射击（FireBlockedByInteract） | 未做同帧按键裁决实机核对 | **NOT RUN / NOT VERIFIED** |

**静态配置核对依据（【源码】）：**
- 位移：`PlayerController.cs` walkSpeed=4.0；`FixedUpdate` 归一化后 `linearVelocity = move*walkSpeed`。
- 三向分离：`UpdateBodyFacing`（45° 档）/ `UpdateMuzzle`（鼠标世界坐标）独立计算。
- 姿态：`ApplyStance` 按 IsCrouching 写 `BoxCollider2D.size` 高度。
- 缩放：`FollowCamera.cs` 钳制 [0.9,1.3]，`_cam.orthographic=true`。
- 优先级：`DSInput` Gameplay/Ui 两映射；`PlayerController.Update` 模态分支 + `FireBlockedByInteract` 裁决。

### 1.3 必改 3：2D 工作流固化暂缓

- 本轮未新增 2D 包、未改工程模板、未引入新渲染配置变更；与 review-m1-05 第 3 条一致。

## 2. 本轮阻塞与环境约束

- 工程当前被 GUI Editor 进程持有（Unity 进程 90212 等在线），批量模式第二实例无法同开工程，离线探针不能在本轮重跑生成证据。
- 本环境对 Unity 内 Play Mode 的可靠「按键/指针注入 + 运行时状态回读」通道尚未打通：GCU 桌面自动化在 Unity 内部控件上 AX 不可见、绑定易过期；批量模式又被工程占用挡住。故位移/角度/碰撞高度/缩放/模态裁决均未取得原始样本。
- 未伪造任何 trial 数值；未实测项一律保持 NOT VERIFIED。

## 3. 建议的下一步（待 PM 圈选）

1. **Play Mode 自测骨架**：在 `Assets/Editor` 增一个 M1 trial runner（Editor 菜单进入 PlayMode，经 InputSystem 合成键盘/指针事件驱动真实动作映射，逐帧回读 PlayerController/FollowCamera 公开状态，落 `evidence/m1-runtime-trials.md` 并出截图）；先在可关闭 GUI 的批量/无冲突实例里验证合成事件能否被动作映射读到，再扩成完整 trials。
2. **Ground 像素目检**：Game 视图取帧，比对背景/灰板/相机清色，归类正常/透明/遮挡/材质异常。
3. 上述骨架是否纳入 M1 证据范围，等 PM 裁定；本轮未擅自新增测试组件。

## 4. 本轮工程文件变更

- 无代码 / 资产 / 场景落盘变更；仅只读复核与证据矩阵整理。

## 5. 同步状态

- 总线：`projects/doomsday-survival/report-m1-06.md`。
- Notion 子页：连接器本轮不可用（not found），条目待恢复后补录。
- Last reviewed：2026-12-30（待 PM 复审）。
