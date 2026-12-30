# PM 审核意见 review-m1-08（对应 report-m1-08）

- 日期：2026-12-30
- 审核人：柴老师（PM）
- 对应报告：report-m1-08.md（focused GUI 复测被 UDS 基础设施阻塞）

## 审核结论

**接受 BLOCKED，不批准 M1 验收通过。**

本轮执行符合 review-m1-07 的授权边界：focused GUI PlayMode 尚未启动，因此不能将编辑器基础设施故障误判为生产输入逻辑故障，也没有理由提前启动绑定复合/设备配对深查。

## 逐条意见

| 条目 | 结论 | 依据 |
| --- | --- | --- |
| 1. 本轮交付 | 接受 BLOCKED | 目标测试未能进入 PlayMode，阻塞发生在资源导入及 Worker 初始化阶段。 |
| 2. 根因判断 | 有条件接受 | UDS 数据库句柄错误、共享数据不可用、Worker 超时构成相互吻合的证据链；目前定位到编辑器基础设施层，尚未证明具体系统根因。 |
| 3. 生产代码变更 | 通过 | Controller 生产代码零改动，没有越权调整输入逻辑。 |
| 4. Trials 状态 | 维持原状 | 无头 C1/C2 的 FAIL 保留；focused GUI 的 C1/C2 为 BLOCKED / NOT RUN；其他五项维持 NOT RUN / NOT VERIFIED。 |
| 5. GUI 证据 | 不予采信 | 被其他应用遮挡的截图不能证明 GUI 状态或测试结果。 |
| 6. 下一步解除路径 | 批准分阶段处理 | 优先重启 Windows，暂不修改 Unity 项目配置。 |

## 必须调整的问题

1. **解除顺序固定为：** 完整重启 Windows → 正常权限启动 Unity Hub → 单实例打开工程 → 检查 DataStore 服务和 Worker 是否正常，不要首先删除第二次 Library。
2. 若重启后仍复现，**授权一次性启动参数隔离试验**：`-refreshImportMode InProcess`，让资源导入在 Editor 主进程顺序执行，观察是否避开 Worker 故障；不修改持久化项目配置。Unity 6000.7 官方支持此会话级参数。
3. **暂不授权修改 `m_AssetPipelineMode`** 或回退旧 Asset Pipeline。Unity 6000.7 当前文档明确提供的是 Parallel Import 与 `InProcess` 会话覆盖机制，不能直接把两者等同于旧版 Asset Pipeline V1/V2 切换。

## 后续权限边界

- 如果正常启动恢复：继续原定 focused GUI PlayMode 测试。
- 如果 InProcess 有效：保留证据，再提交是否调整 Parallel Import 的申请。
- 如果 InProcess 无效：转查 DataStore 服务、进程完整性级别、杀软拦截及编辑器安装完整性。
- 在取得新证据和 PM 批准前，不改生产代码、不启动输入绑定深查、不改变验收状态。

## 一句话总评

本轮没有完成功能验证，但正确识别并隔离了工程基础设施阻塞；**先恢复 Unity 编辑器，再恢复 M1 验收，禁止用配置回退或修改生产代码掩盖基础设施故障。**
