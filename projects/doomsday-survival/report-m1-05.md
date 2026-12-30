# M1 实机诊断报告 ds-m1-05（回应"场景还是空的"）

- 轮次：M1 report-05（承接 report-m1-04 / review-m1-04）
- 日期：2026-12-30
- 状态：**Waiting for PM review**（实机目检一轮；运行时功能 trials 仍 NOT RUN / NOT VERIFIED，M1 未判 PASS）
- 工程根：`C:\Users\zhang\DoomsdaySurvival`
- 编辑器：6000.7.0f1（DX12），输入处理 `activeInputHandler=2`（新旧并存，新 Input System 可用），URP 17.7.0 builtin

## 1. 本轮触发

用户在本机 Editor 手动打开 `Assets/Scenes/M1.unity` 后反馈"场景还是空的"，要求实机查看。本轮在已打开的 Unity Editor 上做 GUI 实机目检 + 离线文件/日志复核。

## 2. 实机观察（GUI 目检）

### 2.1 Play 模式（Game 视图）

| 观察项 | 结果 | 证据 |
| --- | --- | --- |
| 进入 Play 模式 | 正常进入，无启动即崩 | 标题栏 Play 态；Hierarchy 出现 `DontDestroyOnLoad` 节点 |
| Player 灰盒渲染 | **PASS（目检）** | Game 视图中央显示蓝色方块（颜色 0.2/0.6/0.9，对应 Player SpriteRenderer），尺寸与正交尺寸 1.1 / 精灵 0.64 一致 |
| 跟随相机 | **PASS（目检）** | 方块居中，FollowCamera 目标 = Player(Transform)；Camera 正交、大小 1.1、近 0.3 / 远 1000、挂 Universal Additional Camera Data |
| DSInput 初始化 | **PASS（目检）** | 节点随 `DontDestroyOnLoad` 出现，`Awake` 未抛异常 |
| Ground 灰板渲染 | **NOT VERIFIED** | 场景视图中 Ground 精灵边界（虚线大矩形）存在；与 Player 共用同一 `Sprites-Default` 材质。本轮未对 Game 视图背景做像素采样，未能逐像素确认地面灰板填充；未见遮挡/粉色/缺失材质迹象 |

### 2.2 编辑态 Scene 视图（用户打开场景时看到的视图）

- Scene 视图当前为 **Perspective（3D 透视）** 取景（右上角标识 `Persp`），非 2D 正交俯视。
- 两张 2D 精灵位于 XY 平面，在透视 + 远景距下被压缩/缩放到很小，地面灰板与玩家方块在网格上几乎不可辨——这是"打开场景看起来空"的直接观感来源。
- 离线序列化层此前已核实：4 个根对象全部 `m_IsActive: 1`，Player/Ground `m_Sprite` 持久引用（guid `ab1437…`）、`m_WasSpriteAssigned: 1`，排序层 Player 104 / Ground 101 与 `TagManager.asset` 一致。

## 3. 离线复核（本轮新增核对）

| 项 | 结果 |
| --- | --- |
| 白方块贴图 | `WhiteSquare.png` 64×64 RGBA32；8×8 采样 64/64 不透明、minAlpha=255、角点纯白，非局部透明贴图 |
| 全局渲染管线 | `GraphicsSettings.m_CustomRenderPipeline` = `DS URP.asset`（guid `dacee0618f534254892a98024d73db98`），类型 URP；无 Built-in/legacy 覆盖 |
| 输入处理 | `activeInputHandler: 2`（Both）；底部旧 Input Manager 弃用告警为提示性，不阻断新 Input System |
| 编辑器日志 | 尾部未检出 Exception / NullReference / CSxxxx / Missing Shader 类错误 |
| 源码 | `FollowCamera`（正交跟随、缩放钳制 0.9–1.3）、`PlayerController`（恒速线性速度、站/蹲碰撞 1.8/1.1）、`DSInput`（Gameplay/Ui 两映射、三层优先级）读审无异常 |

## 4. 结论与判定口径

1. **保存的场景对象、贴图引用、排序层、管线与输入配置序列化正常；实机 Play 下 Player 灰盒与跟随相机可见。** 未发现"对象缺失 / 贴图丢失 / 管线未挂 / 启动抛异常"类阻断性缺陷。
2. 编辑器 Scene 视图的空观感来自 **Perspective 3D 取景 + 远景距**，使 2D 灰盒被压扁缩小；这是视图模式/取景问题，不是场景内对象被清空。
3. **M1 仍不判 PASS**：以下功能 trials 本轮未实际按键测量，保持 NOT RUN / NOT VERIFIED：
   - 四方向位移 10 trials（≤0.1 m）
   - 朝向 / 枪口三向分离 10 trials（±3°）
   - 蹲站碰撞高度 5 次切换（1.8 / 1.1）
   - 正交相机缩放 10 档位（∈ [0.9, 1.3]）
   - 5.10 模态屏蔽 / 交互优先于射击 / Action Map 残留清除 / E-F 触发
4. Ground 灰板填充渲染待下一轮在 Game 视图（或临时高亮对比）补像素级目检。

## 5. 本轮工程文件变更

- 无代码 / 资产 / 场景落盘变更；仅 GUI 目检与离线只读复核。

## 6. 遗留备注

- 场景视图 2D/正交模式与取景缩放属编辑器本地视图偏好（EditorUserSettings），不落盘进场景文件；是否在工程模板层面固化 2D 工作流（2D 包 / 默认俯视取景）留待 PM 裁定。
- Last reviewed：2026-12-30（待 PM 复审）。
