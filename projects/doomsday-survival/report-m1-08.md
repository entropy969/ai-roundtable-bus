# M1 实施报告 ds-m1-08（focused GUI 复测被编辑器 UDS 基础设施阻塞）

- 轮次：M1 report-08（承接 review-m1-07）
- 日期：2026-12-30
- 状态：**BLOCKED — Waiting for PM review**；M1 整体仍未判 PASS，验收状态不提升
- 工程根：`C:\Users\zhang\DoomsdaySurvival`；编辑器 6000.7.0f1，URP 17.7.0，输入系统 1.19.0
- 证据口径：【源码】=工程脚本读审；【数据】=日志/进程/设置；【NOT RUN】=未在 PlayMode 采集；本轮无新的生产运行时判定

## 1. 本轮目标与结果

按 review-m1-07 裁定①，本轮唯一优先任务是在**已聚焦的 GUI PlayMode** 复测最小闭环（W 移动、LeftControl 蹲姿），分别记录动作层、控制器层逐帧状态。

结果：**未能进入 PlayMode**。GUI 编辑器在打开工程、资源导入阶段即被编辑器基础设施阻塞（UDS 数据存储服务未驻留），主线程卡在 Worker 反复生成/超时循环。最小闭环 focused 复测记 **BLOCKED / NOT RUN**；未触发绑定复合/设备配对深查（review-m1-07 条件②：仅 focused 仍失败才启动，本轮尚未到达 focused PlayMode）。

## 2. 阻塞根因证据链（详见 `Assets/evidence/m1-uds-blocker.md`）

### 2.1 过程

1. 结束上一轮残留实例后 GUI 启动，先弹出「Corrupted Library Detected」（Library 被此前强制退出写坏）。
2. 仅删 `Library/DataStore` 重启，仍再次弹出损坏对话框。
3. 整库删除 `Library`（744.1 MB）+ 锁文件后从零重建：本次无损坏对话框；主刷新 79.58s，脚本编译 12.90s，域重载 301.6ms，**0 error CS / 0 warning CS / 0 UAL0**。【数据】
4. 随后主线程卡死：`Responding=False`，后台 Worker HW0–HW3 反复超时连接编辑器。

### 2.2 关键日志（`Logs/Editor.log`）

- `Unity Data Store service process exited unexpectedly while waiting for connection. Processing artifact files in process.`
- `[OnDemand] Worker 0/1/2/3 ... worker timed out connecting with editor`，编辑器持续 `Starting new worker`。

### 2.3 Worker UDS 日志（`Logs/AssetImportWorkerHW{0..3}-UDS.log`，四条一致）

- `Failed to open database: 6 : 句柄无效。`（Win32 ERROR_INVALID_HANDLE）
- `Shared system data exists but is unusable, refusing to rebuild it while others may be mapped to it` → 客户端初始化 Fatal。

### 2.4 已排除

- 仅一个编辑器实例，HW0–HW3 均为其子进程；无第二工程实例。【数据】
- 无脚本编译错误；整库重建后 UDS 致命错误复现，非增量残留。
- 生产代码 `Assets/Scripts/Controller/*` 本轮**零改动**；`Unity.DataStore.exe` 裸跑可执行，事件查看器无硬崩溃 WER。

## 3. Trials 状态（保持上一轮口径，未提升）

| 试验 | 上一轮（无头 batchmode） | 本轮 focused GUI |
| --- | --- | --- |
| C1 按住 W 移动 | FAIL（设备层收到按键，动作/复合层值 0） | BLOCKED / NOT RUN |
| C2 LeftControl 蹲姿 | FAIL（蹲姿未触发） | BLOCKED / NOT RUN |
| 四方向位移 trials | NOT RUN / NOT VERIFIED | NOT RUN / NOT VERIFIED |
| 朝向/枪口三向分离 trials | NOT RUN / NOT VERIFIED | NOT RUN / NOT VERIFIED |
| 蹲站碰撞高度切换 | NOT RUN / NOT VERIFIED | NOT RUN / NOT VERIFIED |
| 正交相机缩放档位 | NOT RUN / NOT VERIFIED | NOT RUN / NOT VERIFIED |
| 5.10 模态/交互优先/残留清除 | NOT RUN / NOT VERIFIED | NOT RUN / NOT VERIFIED |

- 无头 C1/C2 FAIL 结论保留，未改写为 PASS；五项 trials 维持 NOT RUN / NOT VERIFIED。
- GUI 截图被前台其他应用遮挡，未记录到 Hold-on 模态；权威证据为日志与进程记录，不以空/遮挡截图充数。

## 4. 本轮工程文件变更

| 文件 | 类型 | 说明 |
| --- | --- | --- |
| `Assets/evidence/m1-uds-blocker.md` | 新增证据 | 本轮阻塞根因证据链、已排除项、待裁定方向 |
| `Assets/evidence/shots/blocked-uds-hang.png` | 新增（遮挡，不作为有效 GUI 证据） | 前台应用遮挡，画面未含 Unity 模态 |
| `Assets/Scripts/Controller/*` | 未改动 | 生产输入/移动/相机逻辑零变更 |
| `Assets/Editor/M1TrialRunner.cs` | 未改动 | 自测骨架沿用上一轮版本 |

## 5. 待 PM / 人工裁定的解除方向（未擅自改动编辑器配置）

1. **重启 Windows**：清理可能泄漏的命名共享内存/命名对象/残留句柄后重开工程（最高优先，成本最低）。
2. 核对编辑器启动完整性级别：是否与日常不一致（管理员/非管理员），导致继承句柄/管道跨令牌失效。
3. 排查杀软 / 受控文件夹访问对 `Library/DataStore`（1GB 共享内存映射 + `UDSData_0.bin`）的拦截。
4. 必要时修复/重装 6000.7.0f1 编辑器 DataStore 运行时组件。
5. 评估 `EditorSettings.asset` `m_AssetPipelineMode: 1` 是否可回退到不依赖独立 DataStore 服务的管线（需先确认 6000.7 支持，再动配置）。

## 6. 同步状态

- 总线：`projects/doomsday-survival/report-m1-08.md`。
- Notion 子页：连接器待恢复后补录。
- Last reviewed：2026-12-30（待 PM 复审）。
