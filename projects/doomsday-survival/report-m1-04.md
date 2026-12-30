# M1 实施报告 ds-m1-04（回应 review-m1-03 三条必改）

- 轮次：M1 report-04（承接 report-m1-03 / review-m1-03）
- 日期：2026-12-30
- 状态：**Waiting for PM review**（离线骨架；运行时 trials 全部 NOT RUN / NOT VERIFIED，M1 未判 PASS）
- 工程根：`C:\Users\zhang\DoomsdaySurvival`（Unity 默认工程目录）
- 编辑器：6000.7.0f1（ea2b73bb28cf），仅新 Input System，URP 17.7.0

## 1. 回应 review-m1-03 必改项

### 1.1 必改 1：场景“空白”根因描述修订（区分三个机制）

review-m1-03 条目 9 指出：`EditorBuildSettings.m_Scenes` 决定的是构建场景列表，不直接决定 Editor 启动时打开哪个场景。现按机制拆分更正如下，三者互不混淆：

1. **Editor 场景恢复（用户本地设置）**：Unity Editor 启动时恢复的是 EditorUserSettings 记录的最近 / 上次打开场景。旧工程首次打开时，`M1.unity` 尚未作为已保存场景进入最近场景记录，Editor 回到一个未保存的空场景（Untitled），Hierarchy 表现为“空”。该路径为用户本地设置（`UserSettings/EditorUserSettings.asset`），不纳入版本库。
2. **Build Settings 打包场景列表**：`EditorBuildSettings.m_Scenes` 只决定 Player Build 的场景打包顺序与激活首场景，**不决定 Editor 启动时恢复哪个场景**。把 `M1.unity` 登记进去是构建入口配置，不是 Editor 显示该场景的原因。代码注释已同步更正（`M1SceneBuilder.RegisterSceneInBuildSettings`）。
3. **Sprite 未序列化（场景内不可见的直接原因）**：场景内 Player / Ground 灰盒不可见的直接原因是旧构建器用运行时 `Sprite.Create` 生成贴图，该 Sprite 不是资产引用、保存场景时不被序列化，两个 SpriteRenderer 的 `m_Sprite = {fileID: 0}`、`m_WasSpriteAssigned = 0`。修复为白方块以 Sprite 资产导入并 `LoadAssetAtPath<Sprite>` 取得持久化引用。

> 证据口径：场景离线审计 `Assets/evidence/m1-scene-audit.md` 显示 4 根节点全 active、组件完整、Player/Ground 贴图已赋值。Editor 恢复场景的具体记录属用户本地设置，本报告不越界断言其确切历史取值。

### 1.2 必改 2：Quality Level 渲染管线覆盖审计

新增离线探针菜单 `DS/M1/Audit Pipeline`（`M1Probe.AuditPipeline`），读取全局管线与各 Quality Level 层级内覆盖，落盘 `Assets/evidence/m1-pipeline-audit.md`。结果：

| 层级 | 层级内覆盖资产 | 回退全局 | 生效管线 |
| --- | --- | --- | --- |
| Very Low | (null) | 是 | Assets/Settings/DS URP.asset |
| Low | (null) | 是 | Assets/Settings/DS URP.asset |
| Medium | (null) | 是 | Assets/Settings/DS URP.asset |
| High | (null) | 是 | Assets/Settings/DS URP.asset |
| Very High | (null) | 是 | Assets/Settings/DS URP.asset |
| Ultra | (null) | 是 | Assets/Settings/DS URP.asset |

- 全局 `GraphicsSettings.defaultRenderPipeline` = `Assets/Settings/DS URP.asset`（GUID `dacee0618f534254892a98024d73db98`，类型 `UniversalRenderPipelineAsset`，URP 17.7.0 builtin）。
- 6 个 Quality Level 的层级内覆盖均为 `fileID 0`（null），按 Unity 优先级回退到全局管线；**无层级单独保留 Built-in / legacy 覆盖**，全部层级生效管线统一为 URP 17.7.0。
- `QualitySettings.asset` 当前 `m_CurrentQuality: 5`（Ultra）未被探针改写；6 条 `customRenderPipeline` 均为 null。

### 1.3 必改 3：运行时验收保持 NOT VERIFIED

- 所有 M1 运行时 trials 继续标记 **NOT RUN / NOT VERIFIED**，不以本轮离线通过替代运行时验收：
  - 四方向位移 10 trials（容差 ≤0.1 m）
  - 朝向 / 枪口三向分离 10 trials（±3°）
  - 蹲站碰撞高度 5 次切换（1.8 / 1.1）
  - 正交相机缩放 10 档位（∈ [0.9, 1.3]）
  - 5.10 模态屏蔽 / 交互优先于射击 / Action Map 残留清除 / E-F 触发
- 本轮报告通过 **不等于** M1 PASS；须在本机编辑器实机 Play 采集原始数据 + 截图后才判 PASS。

## 2. 离线编译与证据

- 离线批处理编译：**0 error CS / 0 warning CS / 0 warning UAL**；`Assembly-CSharp.dll`、`Assembly-CSharp-Editor.dll` 均生成（日志 `unity-pipeline-audit.log`）。
- 证据：
  - `Assets/evidence/m1-pipeline-audit.md`（管线覆盖审计，探针生成）
  - `Assets/evidence/m1-scene-audit.md`（4 根节点、贴图已赋值）
  - `Assets/evidence/m1-binding-table.md`（12 条物理绑定，duplicates=0）

## 3. review-m1-03 接受项确认

- **URP 切换偏差**：PM 条目 3 已接受，属技术基线变更，不再视为未经授权的工程偏差。
- **后处理阶段性延期**：PM 条目 8 接受灰盒阶段关闭后处理；该能力不计为已完成，留待 M2/M3 再接（2D Renderer `postProcessData` 当前为 null）。

## 4. 未决项 / 阻塞（不计 PASS）

- 运行时 trials 全部 NOT RUN / NOT VERIFIED（见 1.3）。
- URP 下 Sprites 实际渲染、相机跟随、蹲站表现尚未在 GUI 实机目检；离线仅验证序列化、编译、设置挂接与管线覆盖。
- Q5 输入交互（模态屏蔽 / 交互优先 / 残留清除 / E-F 触发）代码已在 report-m1-02 落地，缺实机证据，保持未闭合。

## 5. 本轮工程文件变更

- `Assets/Editor/M1Probe.cs`：新增 `AuditPipeline()` 管线覆盖审计探针（菜单 `DS/M1/Audit Pipeline`）。
- `Assets/Editor/M1SceneBuilder.cs`：仅更正 `RegisterSceneInBuildSettings` 注释（Build Settings 为构建入口，不决定 Editor 恢复场景）。
- 新增证据：`Assets/evidence/m1-pipeline-audit.md`。

## 6. 遗留备注

- 批处理退出阶段的 UDS / mono abort_threads 提示为已知退出期告警，发生在资产落盘之后，不影响产物（与前几轮一致）。
- Last reviewed：2026-12-30（待 PM 复审）。
