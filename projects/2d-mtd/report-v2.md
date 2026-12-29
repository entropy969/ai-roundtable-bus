# 20 分钟到黎明 · 复刻版执行报告 v2（美术深化）

- 项目：`2d游戏开发-20分钟黎明`（单文件 HTML，0 外链，42.3 KB）
- 轮次：**MTD-R2**（机制版为 R1）
- Last reviewed：**2026-12-29**
- 状态：**机器验收 20/20 PASS，待用户人工验收**

---

## 1. 本轮做了什么

在 R1 已通过验收的机制版（20/20 PASS）基础上，只改**表现层**：补美术资产、加光影与打击感、改造菜单，不动玩法数值与规则。

产物：`index.html`（42.3 KB，单文件、无外链、`<script>` 段 `node --check` = 0）。

## 2. 美术资产（13 张，全部本地）

风格统一为「暗黑手绘卡通 + 粗黑描边 + 柔和水彩」，全部由 AI 生成后按 alpha 通道裁剪、等比缩放、居中留白（Pillow LANCZOS）。

| 用途 | 文件 | 尺寸 |
|---|---|---|
| 角色 珊娜 / 斯卡蕾特 / 黛舍 | sana / scarlett / dasher.png | 384×384 |
| 杂兵 walker、runner、shooter、tank、elite | 同名 png | 384×384 |
| Boss | boss.png | 384×384 |
| 经验宝石 / 魔法剑 | gem.png / sword.png | 192×192 |
| 地面 | floor.png | 512×512 可平铺 |
| 菜单背景 | menu-bg.jpg | 1400×788 |

成品合计约 2.0 MB；`assets/*-src.png`（13 张 1536 原图，约 28 MB）为生成原稿，可删，不影响运行。

## 3. 表现层改造点

1. 地面：floor 作 createPattern 平铺，48% 暗化 + 极淡网格。
2. 玩家：按角色取精灵、随鼠标左右翻转、倍率 `P.r × 5.8`（约 75 px）、脚下阴影 + 淡蓝柔光 + 蓝色轮廓光（shadowBlur 10）；枪口线改胸口高度短线。
3. 敌人：按 type 取精灵（`r × 3.75`，Boss `r × 4.3`），朝玩家翻转，地面阴影，受击白闪 / 冻结环 / 火毒罩，血条跟随精灵高度；Boss 加红色轮廓光。
4. 魔法剑：sword 旋转 + 轻微摆动，46 px。
5. 宝石：gem + 绿色外发光，`r × 6.4`。
6. 子弹：玩家 `lighter` 发光球（暴击金 / 普通青），敌方紫色径向光。
7. 粒子：新增 sparks 系统（命中溅火、击杀爆散、受伤红屑）。
8. 镜头震动：击杀 Boss / Boss 登场 / 玩家受伤分别触发。
9. 黑暗视野：光内提亮（0.55 处 α×0.20、0.85 处 α×0.66）+ 全屏暗角；黎明前 90 秒叠暖色。
10. 菜单：背景插画 + 半透明面板 + 背景模糊 + 角色卡 40 px 头像。
11. 菜单 / 升级 / 结算态统一隐藏 HUD（沿用 R1 规则）。

## 4. 验收证据（20/20 PASS）

| # | 验收项 | 结果 | 证据 |
|---|---|---|---|
| 1 | 13 个美术资源全部加载 | PASS | ART_READY 12/12 true、floorPat true |
| 2 | 菜单渲染 + 背景图 + 头像 | PASS | 截图-01 |
| 3 | Enter 开局 | PASS | state menu→playing，hp 4/4、mag 6 |
| 4 | 键盘移动 | PASS | 1 s 走 213 px（210 px/s） |
| 5 | 按住左键连发 | PASS | mag 6→4（0.6 s 2 发） |
| 6 | 打空自动装填 | PASS | mag 0 + reloading，装填后回 6 |
| 7 | 命中→伤害→击杀 | PASS | 目标 hp 1→≤0、kills 1 |
| 8 | 击杀掉落经验宝石 | PASS | orbs 1 |
| 9 | 磁吸拾取→经验增长 | PASS | xp 1、orbsLeft 0 |
| 10 | 升级四选一 | PASS | 4 张卡、buffs 0→1、阈值 5→9 |
| 11 | 元素 DoT 生效 | PASS | 目标 hp 4→−4 死亡、burn/poison 挂上 |
| 12 | 魔法剑 3 把 | PASS | swordsNow 3、面板「魔法剑 ×3」 |
| 13 | Boss 生成 + 顶部血条 | PASS | dbgBoss 1720/1720 |
| 14 | 20:00 胜利结算 | PASS | state win、remain ≤ 0 |
| 15 | 死亡结算 | PASS | state dead、「被黑暗吞没」 |
| 16 | 调试面板只读 | PASS | 0 个可交互控件、pointer-events:none |
| 17 | 面板不遮挡画布 | PASS | panel[969,127,300,507] 与 stage[12,86,941,588] 无重叠 |
| 18 | 无滚动条 | PASS | scroll 1280×760 = 视口 |
| 19 | 画布等比适配 1280×760 | PASS | 三张截图无裁切 |
| 20 | 玩法逻辑零改动 | PASS | 与 R1 备份逐函数比对：52 函数齐全，仅 4 处绘制/样式差异 |

第 20 项方法：抽出 `<script>` 段按 function 边界切块逐字节比对，`update / shoot / dealDamage / killEnemy / spawnEnemy / spawnBoss / applyElements / startRun / 存档` 全部完全一致；差异仅在 charRows（头像）、drawDarkness（亮度+暗角）、drawWorld（尺寸/阴影/血条/描边）、renderOverlay（菜单 class）。

## 5. 已知差距（与「完全复刻」的距离）

1. 角色 3 / 武器 3 / 符文 6 / 天赋 18，数量少于原作。
2. 缺宝箱实体、难度分级（普通/困难/噩梦）、多 Boss 轮换。
3. 无音效与 BGM。
4. 仅键鼠，无触屏/手柄。
5. 美术为 AI 生成统一风格，非原作素材（可按需替换）。

## 6. 复跑方式

```
node tools/clean-targets.mjs
node tools/verify-mtd.mjs
node tools/verify-mtd-extra.mjs
node tools/verify-mtd-ui.mjs
node tools/verify-mtd-r.mjs
node tools/art-shots.mjs
node tools/kill-test.mjs
python tools/compare_logic.py   # 需 PYTHONPATH=tools/pylibs
```

自动化 Chrome 对后台标签节流 rAF，脚本已改为「JS 保持按住 + 手动 update(1/60) 步进」。

## 7. 证据文件

截图 9 张（01 菜单 / 02 开局 / 03 射击中 / 03 局部放大 / 04 升级 / 05 Boss / 06 黎明前 / 06 黎明胜利 / 07 死亡）、日志 mtd-art14/16/17-log.txt 与 art7-log.txt、备份 backup-mtd-preart.html。

---

轮次：**MTD-R2** ｜ Last reviewed：**2026-12-29** ｜ 状态：**机器验收 20/20 PASS，待用户人工验收**
