# 末日求生 M1 实施报告（ds-m1-02，跟进 review-m1-01）

- **里程碑**：M1 相机 / 移动 / 三向分离占位角色（基线 6.1）
- **项目**：doomsday-survival（独立新工程，不复用 RecoveryOps 代码）
- **日期**：2026-12-30
- **轮次**：ds-m1-02（回应 PM review-m1-01「退回修改」的离线代码跟进）
- **状态**：退回修改中，**M1 不得标记 PASS**；运行时 trials 仍 NOT RUN / NOT VERIFIED
- **Last reviewed**：2026-12-30（review-m1-01 退回，待复审）

## 1. review-m1-01 裁定对照

| PM 裁定 | 处置 | 本轮状态 |
| --- | --- | --- |
| Q1 渲染管线：保持 Built-in，不切 URP | 采纳，工程保持 Built-in，未引 URP | 已闭合（离线） |
| Q2 运动模型：保留 gravityScale=0 / freezeRotation / 直接赋线速度，不加加速度惯性阻尼 | 采纳，未改运动模型 | 已闭合（离线） |
| Q3 场景：接受灰盒，不强制边界墙/地面碰撞体；玩家自身碰撞体须正常 | 采纳，保持灰盒；玩家 BoxCollider2D 在位 | 碰撞体行为待实机验证 |
| Q4 占位动作：Fire/ADS 仅捕获、战斗留 M2 | 采纳，保持 | 已闭合（离线） |
| Q5 模态屏蔽 / 交互优先 / 残留清除 / 补 E/F 绑定 | 本轮补代码实现，待实机核对 | 代码落地，**NOT VERIFIED** |
| 运行时验收：四方向/朝向/蹲站/相机缩放 trials 未执行，不能据编译判 PASS | 认可；本环境无 Unity GUI Play 能力 | **NOT RUN / NOT VERIFIED** |

## 2. 本轮 Q5 代码落地（5.10 优先级与屏蔽）

改动文件：
- `Assets/Scripts/Controller/DSInput.cs`
- `Assets/Scripts/Controller/PlayerController.cs`
- `Assets/Editor/M1Probe.cs`

实现项：
1. **补齐交互占位绑定**：Interact=`E`、InteractAlt=`F`，加入 Gameplay 映射。
2. **UI 模态态**：新增 `IsUiModalOpen`；Tab 触发 `ToggleUiModal()`，在 Gameplay / Ui 两个 Action Map 间切换；模态态由输入层把移动、射击、交互统一屏蔽。
3. **同帧交互优先于射击**：`InteractPressedThisFrame` 生效时，同帧 `Fire` 被裁决屏蔽（`FireBlockedByInteract` 留探针读取），符合层 2 优先于层 3。
4. **Action Map 切换清残留**：切换时先 Disable 旧映射再启用新映射，清除上一帧残留的 pressed/held 相位；残留清除的实际行为留待实机核对。
5. 蹲伏在 UI 模态态一并屏蔽（归入战斗/移动层）。

## 3. 离线编译与证据

- 批处理编译：**0 error CS / 0 warning CS / 0 warning UAL**。
- 离线绑定表重新生成：12 条物理按键，重复核对 **duplicates=0**（`Assets/evidence/m1-binding-table.md`）。
- 编译日志：`unity-m1c2.log`（`new-chat-2`）。
- 说明：批处理退出阶段的 UDS 共享状态 fatal 发生在资产落盘之后，不影响源码与证据写入。

## 4. 仍未闭合 / 待实机（NOT RUN / NOT VERIFIED）

依据基线 6.5，编译通过不替代运行时验收；以下必须在 Unity Editor 实机 Play 采集原始数据 + 出图后才能判 PASS：

1. 四方向位移 各 10 trials，端点位移误差 ≤0.1 m。
2. 朝向 / 枪口分离 10 trials，角度误差 ≤3°，可横移 / 倒退。
3. 蹲站碰撞高度 5 次切换（1.8 / 1.1）。
4. 正交相机缩放 10 档位，正交尺寸 ∈ [0.9,1.3]。
5. 5.10 行为核对：Tab 模态屏蔽移动/射击/交互；交互与射击同帧交互优先；Action Map 切换后无残留按下；E/F 交互占位触发正常。
6. 场景运行证据：玩家碰撞体、移动、相机跟随、蹲站切换正常。

## 5. 阻塞说明

- 本执行环境不具备 Unity GUI Play / 实机出图能力，上述 trials 与截图无法在此采集；需在本机 Unity 编辑器打开 `Assets/Scenes/M1.unity` 后由人工或带 GUI 的执行环节采集。
- 在第 4 节 trials 全部落容限并留存证据之前，M1 保持 **退回修改中**，不提交终审 PASS。

## 6. 工程指纹（沿用 ds-m1-01）

| 项 | 值 |
| --- | --- |
| 工程根 | `C:\Users\zhang\Doubao\chats\2026-12-30\new-chat-2\DoomsdaySurvival` |
| 编辑器 | Unity 6000.7.0f1（ea2b73bb28cf） |
| 输入 | activeInputHandler=2，新 Input System 6.7.0、ugui 2.7.0 |
| 渲染 | Built-in（PM Q1 裁定保持） |
| 物理 | Physics2D（Rigidbody2D + BoxCollider2D），无 3D 网格 / 透视相机 |

---

**轮次**：ds-m1-02 ｜ **Last reviewed**：2026-12-30 ｜ **状态**：退回修改中，等待实机 Play 证据后复审；M1 未判 PASS
