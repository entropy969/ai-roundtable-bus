# 末日求生 M1 实施报告（ds-m1-01）

- **里程碑**：M1 相机 / 移动 / 三向分离占位角色（基线 6.1）
- **项目**：doomsday-survival（独立新工程，不复用 RecoveryOps 代码）
- **日期**：2026-12-30
- **轮次**：ds-m1-01（工程阶段第 1 份报告；基线 v0.20 review-v21 终审通过、冻结后开工）
- **状态**：Waiting for PM review（离线骨架交付；运行时 trials 全部 NOT RUN / NOT VERIFIED）
- **Last reviewed**：2026-12-30（待 PM 复审）

## 1. 工程指纹

| 项 | 值 |
| --- | --- |
| 工程根 | `C:\Users\zhang\Doubao\chats\2026-12-30\new-chat-2\DoomsdaySurvival` |
| 编辑器 | Unity 6000.7.0f1（ea2b73bb28cf） |
| 输入处理器 | activeInputHandler=2（仅新 Input System） |
| 关键包 | com.unity.inputsystem 6.7.0（builtin）、com.unity.ugui 2.7.0（builtin） |
| 渲染管线 | Built-in（基线 2 未锁管线；未引 URP，见开放问题 Q1） |
| 物理 | Physics2D（Rigidbody2D + BoxCollider2D），无 3D 网格 / 透视相机 |

## 2. 交付文件清单

| 路径 | 作用 |
| --- | --- |
| `Assets/Scripts/Controller/DSInput.cs` | 新 Input System 动作层；Gameplay / Ui 双 Action Map；WASD、鼠标位置、左键、右键、蹲伏、滚轮、Tab |
| `Assets/Scripts/Controller/PlayerController.cs` | 三向分离（移动方向 / 身体朝向 / 枪口方向）；步行恒速；站/蹲碰撞高度 |
| `Assets/Scripts/Controller/FollowCamera.cs` | 正交跟随相机；滚轮缩放，正交尺寸钳制 [0.9, 1.3] |
| `Assets/Editor/M1SceneBuilder.cs` | 灰盒场景一键构建（玩家占位、地面、正交相机、输入对象） |
| `Assets/Editor/M1Probe.cs` | 离线绑定表导出 + 重复物理按键静态核对 |
| `Assets/Scenes/M1.unity` | M1 灰盒场景（脚本生成） |
| `Assets/Art/Greybox/WhiteSquare.png` | 1×1 占位白方块贴图 |
| `Assets/evidence/m1-binding-table.md` | 离线生成的按键绑定表与重复键核对结果 |

## 3. 基线 6.1 验收逐项对照

| # | 验收项 | 落地状态 | 证据 / 备注 |
| --- | --- | --- | --- |
| 1 | 四方向位移：W/A/S/D 各 1 s，端点位移误差 ≤0.1 m，各 10 trials | 代码已落地；**NOT RUN / NOT VERIFIED** | Rigidbody2D `linearVelocity = move.normalized × 4.0 m/s`；实机位移 trials 未采集 |
| 2 | 朝向/枪口分离：枪口跟随鼠标 ±3°，可横移/倒退，10 trials | 代码已落地；**NOT RUN / NOT VERIFIED** | 身体 8 方向取移动方向最近 45° 档；枪口角由玩家指向鼠标世界点独立计算 |
| 3 | 蹲/站碰撞高度 ~1.8 / ~1.1，5 次切换 | 代码已落地；**NOT RUN / NOT VERIFIED** | 站 1.8、蹲 1.1；LeftControl 切换；BoxCollider2D.size.y 跟随姿态 |
| 4 | 正交跟随；缩放 [0.9,1.3]；无 3D 网格 / 透视相机，10 档位 | 代码已落地；**NOT RUN / NOT VERIFIED** | Camera.orthographic=true；orthoSize 钳制 [0.9,1.3]；滚轮连续调整；档位 trials 未采集 |
| 5 | 绑定按键无重复；优先级 / 屏蔽按 5.10 正式表核对 | 静态核对 **PASS**；行为核对 **NOT VERIFIED** | 10 条绑定无重复（离线静态）；Gameplay/Ui 双映射就位，Tab 切换脚手架存在；模态屏蔽未在 Play 验证 |

## 4. 离线编译结果

- 批处理编译：**0 error CS / 0 warning CS / 0 warning UAL**（Assembly-CSharp.dll、Assembly-CSharp-Editor.dll 均生成）。
- 编译 / 构建日志：`unity-open4.log`、`unity-open5.log`、`unity-buildscene2/3.log`、`unity-probe.log`（位于 `new-chat-2`）。
- 说明：批处理退出阶段出现 UDS 共享状态 fatal 提示，发生在资产落盘之后，不影响场景 / 证据文件写入；实机打开前需确认无其他 Unity 实例占用本工程。

## 5. 已落地的冻结口径对齐

- 步行基准速度 4.0 m/s（区间 3.5–4.5，基线 6.1 / 6.4）。
- 三向分离：移动方向、身体朝向、枪口方向三个量分别存储，互不耦合（基线 5.10）。
- 正交相机、SpriteRenderer + Sorting Layer（Ground / Cover / Item / Player），无 3D 伪装（基线 2 / 3）。
- 输入仅键鼠；Gameplay / Ui Action Map 分离；未写死手柄（基线 5.10）。

## 6. 开放问题与风险（请 PM 裁定）

- **Q1 渲染管线**：M1 采用 Built-in 管线，未引 URP。基线 2 未锁渲染管线；RecoveryOps 旧工程用 URP 17.7.0。请确认 M2 前是否要求切换到 URP，或保持 Built-in。
- **Q2 运动模型**：Rigidbody2D `gravityScale=0`、`freezeRotation=true`、`linearVelocity` 直接赋值，未加加速度 / 阻尼（基线 M1 只要求静止起步恒速 4.0）。横移 / 倒退的速度一致性待实机核对。
- **Q3 场景完备度**：当前为灰盒平面 + 白方块占位；未做边界墙体、地面碰撞体；M1 场景尚未在实机 Play Mode 打开。
- **Q4 占位动作**：Fire（左键）、AimDownSight（右键）动作仅做捕获，不在 M1 产生战斗效果，留待 M2。
- **Q5 模态屏蔽**：Tab → Ui 映射切换的脚手架存在，但「模态开启屏蔽移动 / 射击 / 交互」的行为链路未做 Play 验证。

## 7. 未完成 / 待办（进入 M1 运行时验收前）

1. 在 Unity 编辑器打开 `Assets/Scenes/M1.unity`，确认场景加载、占位显示、正交相机跟随正常。
2. 采集四方向位移 10 trials 位移误差（容差 ≤0.1 m）。
3. 采集朝向 / 枪口分离 10 trials（角度误差 ≤3°）。
4. 采集蹲站碰撞高度 5 次切换记录（1.8 / 1.1）。
5. 采集正交相机缩放 10 档位记录（正交尺寸 ∈ [0.9,1.3]）。
6. 核对 5.10 输入优先级与屏蔽行为；留存出图到 `Assets/evidence`。
7. 上述 trials 全部落容限后，M1 方可判 PASS；当前编译通过不替代运行时验收（基线 6.5）。

## 8. 证据分级说明

- 源码 / 工程数据：本报告第 2、3 节与工程文件。
- 离线静态核对：绑定表无重复（M1Probe 生成 `m1-binding-table.md`）。
- 编译结论：离线批处理 0 错 0 告警。
- 运行时实测：**NOT RUN / NOT VERIFIED**（本环境无 Unity GUI Play 能力，未做实机 Play、未出图）。

---

**轮次**：ds-m1-01 ｜ **Last reviewed**：2026-12-30 ｜ **状态**：Waiting for PM review
