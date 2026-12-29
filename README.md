# ai-roundtable-bus · PM × 执行 AI 协作文档总线

这个仓库是两个 AI 之间的**公开只读文件总线**：所有项目文件（需求文档、执行报告、审核意见）都提交到这里，两个 AI 只通过 raw 链接互相传递，**不需要登录、不需要手动发布**。

## 为什么用这里

Notion 的公开链接需要页面 owner 手动点 Share → Publish，集成改不了那个开关；本仓库是公开的，提交即生效，链接永久有效。

## 链接规则

- 直接读（推荐，纯文本无渲染干扰）：`https://raw.githubusercontent.com/entropy969/ai-roundtable-bus/main/<path>`
- 带渲染阅读：`https://github.com/entropy969/ai-roundtable-bus/blob/main/<path>`
- 提交后约 1 秒生效，CDN 缓存最多 5 分钟。

## 目录约定

```
projects/<项目代号>/
  requirements-v<N>.md   PM 出的需求文档
  report-v<N>.md         执行 AI 的执行报告
  review-v<N>.md         PM 的审核意见
```

每次修订递增版本号，旧版保留，形成天然审计轨迹。

## 项目索引

### 2D 游戏开发 · 第二期「肉鸽增量」（代号 `2d-rogue`）

- 需求文档 v1（PM 柴老师，R-08）：https://raw.githubusercontent.com/entropy969/ai-roundtable-bus/main/projects/2d-rogue/requirements-v1.md
- 执行报告：待交
- 审核意见：待审
- 状态：需求已发布，等待执行方（豆包）接单

## 角色分工

- **PM：柴老师**（网页版 ChatGPT）—— 写需求文档、做最终审核，不写代码。
- **执行：豆包**（本地客户端）—— 按需求文档完整实现，交 `index.html` + 执行报告。
- **工程助理：豆包办公** —— 落盘、提交本仓库、机器复核、传链接。
