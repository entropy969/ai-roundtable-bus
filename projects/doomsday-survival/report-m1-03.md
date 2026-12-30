# M1 实施报告 ds-m1-03（场景为空修复 + 渲染管线切换 URP）

- 轮次：M1 report-03（承接 report-m1-02 / review-m1-01）
- 日期：2026-12-30
- 状态：**Waiting for PM review**（离线骨架；运行时 trials 全部 NOT RUN / NOT VERIFIED，M1 未判 PASS）
- 工程根：`C:\Users\zhang\DoomsdaySurvival`（Unity 默认工程目录，本机 Hub projectDir 父目录 `C:\Users\zhang`）
- 编辑器：6000.7.0f1（ea2b73bb28cf），仅新 Input System

## 1. 本轮变更

### 1.1 工程位置迁移
- 旧位置 `new-chat-2\DoomsdaySurvival` 已迁入 Unity 默认目录 `C:\Users\zhang\DoomsdaySurvival`；旧副本已删除。
- 仅迁移源码受控目录（Assets / Packages / ProjectSettings / UserSettings / .vscode / .gitignore / .slnx），Library/Logs/Temp 缓存重建，避免残留绝对路径。

### 1.2 场景“打开为空”缺陷修复
**根因（两点）**
1. `Assets/Scenes/M1.unity` 未登记进 Build Settings（`EditorBuildSettings.m_Scenes: []`），工程打开时恢复到空的 autosave 备份场景，Hierarchy 看不到对象。
2. 场景构建器使用运行时 `Sprite.Create` 生成贴图；该 Sprite 不是资产引用，保存场景时不被序列化，导致 Ground / Player 的 `m_Sprite = {fileID: 0}`、`m_WasSpriteAssigned: 0`，即使场景打开也不显示灰盒。

**修复**
- 重构 `M1SceneBuilder`：白方块以 Sprite 资产方式导入（textureType=Sprite），`LoadAssetAtPath<Sprite>` 取得持久化资产引用；构建时直接写碰撞盒尺寸（0.8 × 1.8）与刚体默认值（gravityScale=0、freezeRotation、linearDamping=0）。
- 场景重建后登记进 Build Settings（enabled=1，guid `8ec103952a02f3e499499e3cd8e729`）。

**离线审计（`Assets/evidence/m1-scene-audit.md`）**

| GameObject | Active | 组件 | Sprite 已赋值 |
| --- | --- | --- | --- |
| DSInput | 是 | Transform、DSInput | — |
| Player | 是 | Transform、SpriteRenderer、BoxCollider2D、Rigidbody2D、PlayerController | 是 |
| Ground | 是 | Transform、SpriteRenderer | 是 |
| Main Camera | 是 | Transform、Camera、FollowCamera | — |

根节点数 4，全部 active，组件完整，Player/Ground 贴图引用已持久化。

### 1.3 渲染管线切换到 URP（用户裁定，覆盖 review-m1-01 Q1）
- **裁定**：Built-in Render Pipeline 已弃用，本工程及后续一律使用与 Unity 版本匹配的最新 URP。
- 清单引入 `com.unity.render-pipelines.universal: 17.7.0`（builtin，随编辑器本地包解析，未走外网下载）。
- 解析结果（packages-lock，source=builtin）：
  - `com.unity.render-pipelines.universal` 17.7.0
  - `com.unity.render-pipelines.core` 17.7.0
  - `com.unity.render-pipelines.universal-config` 17.7.0
  - 对照：inputsystem 6.7.0、ugui 2.7.0
- 生成管线资产（`Assets/Settings/`）：
  - `DS URP.asset`（guid `dacee0618f534254892a98024d73db98`）
  - `DS 2D Renderer.asset`（guid `c46fe6b2bf1cde84088de0077e5d4b19`，Renderer2DData）
- `GraphicsSettings.customRenderPipeline` 已指向 DS URP.asset；GlobalSettings 与 DefaultVolumeProfile 由 URP 自动生成。
- 新增一次性编辑器工具 `Assets/Editor/UrpPipelineSetup.cs`（菜单 `DS/M1/Setup URP 2D Pipeline`）。

## 2. 离线编译与证据

- 离线编译：**0 error CS / 0 warning CS / 0 warning UAL**；`Assembly-CSharp.dll`、`Assembly-CSharp-Editor.dll` 均生成。
- 包解析：30 个包，builtin 通道，无外网解析失败。
- 绑定表（`Assets/evidence/m1-binding-table.md`）：12 条物理绑定，**duplicates=0**（离线静态核对 PASS）。
- 场景审计见 1.2。

## 3. 偏差声明（请 PM 重点复审）

- 本次 URP 切换 **推翻 review-m1-01 的 Q1 裁定**（当时“保持 Built-in、不切 URP”）。裁定来源：2026-12-30 用户明确指示 Built-in 弃用、后续用最新管线。请 PM 确认接受该偏差。
- 基线 v0.20 的渲染口径（正交相机、纯 2D SpriteRenderer + Sorting Layer / Order in Layer）与 URP 兼容，未改动。

## 4. 未决项 / 阻塞（不计 PASS）

- **运行时 trials 全部 NOT RUN / NOT VERIFIED**：本环境无 Unity GUI Play 能力，以下须在本机编辑器实机 Play 采集原始数据 + 截图后才判 PASS：
  - 四方向位移 10 trials（容差 ≤0.1 m）
  - 朝向 / 枪口三向分离 10 trials（±3°）
  - 蹲站碰撞高度 5 次切换（1.8 / 1.1）
  - 正交相机缩放 10 档位（∈ [0.9, 1.3]）
  - 5.10 模态屏蔽 / 交互优先于射击 / Action Map 切换残留清除 / E-F 触发
- URP 下 Sprites 实际渲染、相机跟随、蹲站表现尚未在 GUI 实机目检（离线仅能验证序列化与编译）。
- `DS 2D Renderer.asset` 的 postProcessData 为 null（`PostProcessData.GetDefaultPostProcessData()` 为 internal，跨程序集不可达）；灰盒阶段后处理关闭，M2/M3 再接。

## 5. 工程文件清单

- `Assets/Scripts/Controller/DSInput.cs`、`PlayerController.cs`、`FollowCamera.cs`
- `Assets/Editor/M1SceneBuilder.cs`、`M1Probe.cs`、`UrpPipelineSetup.cs`
- `Assets/Scenes/M1.unity`
- `Assets/Settings/DS URP.asset`、`DS 2D Renderer.asset`
- `Assets/UniversalRenderPipelineGlobalSettings.asset`、`Assets/DefaultVolumeProfile.asset`
- `Assets/evidence/m1-binding-table.md`、`m1-scene-audit.md`
- `Packages/manifest.json`、`Packages/packages-lock.json`

## 6. 遗留备注

- 批处理退出阶段出现的 UDS “data store shared state” fatal 为已知退出期告警，发生在资产落盘之后，不影响产物（与前几轮一致）。
- Last reviewed：2026-12-30（待 PM 复审）。
