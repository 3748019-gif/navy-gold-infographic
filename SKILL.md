---
name: navy-gold-infographic
description: >-
  高质感一眼图/一图看懂信息图设计系统与制作流程（起源于深海藏青×香槟金，现内置 12 套研报/报刊/学术/静奢/宋韵/暗黑级配色主题与 5 种信息图版式骨架）。
  当用户要求制作"一眼图""一图看懂""信息图""知识速览卡片""政策解读图""对比图""流程图""数据看板图"，
  或提到"深蓝香槟金质感配色""这种质感配色的一眼图""高质感排版"时使用本技能。
---

# 高质感一眼图设计系统（Editorial & Consulting Infographic Kit）

本技能沉淀了一套克制、权威、具有国际大报/顶级咨询/学术期刊/静奢杂志/东方宋韵及暗黑高管大屏质感的一眼图视觉库，支持「12 套配色主题 × 5 种版式骨架」自由组合，默认通过 HTML/CSS + 内联 SVG 本地渲染为 2x 高清 PNG（便于精确控制中文文字与排版），亦支持图像生成提示词输出。

参考文件（按需读取，不必一次全读）：
- 12 套配色完整色值与 CSS 变量：[themes.md](./references/themes.md)
- 5 种版式结构规范与网格代码：[layouts.md](./references/layouts.md)
- 12 主题一键切换 HTML 基准模板：[template.html](./references/template.html)
- 12 套配色全景实景色卡：[palette_showcase.png](./references/palette_showcase.png)
- 新增 07–12 套放大实景色卡：[palette_showcase_new6.png](./references/palette_showcase_new6.png)
- 5 种版式实景骨架总览图：[layout_showcase.png](./references/layout_showcase.png)

---

## 一、12 套高质感配色主题速选

> 默认抽选规则：当用户未点名具体配色时，从以下 12 套配色中随机抽取一套出图（优先避开与内容明显违和的组合，并在同次多张或跨次任务中主动轮换，不固定锁死在 `navy-gold`）；用户点名具体配色时严格按指定执行。交付成品时简要注明本次采用的配色名与版式名，方便用户随时换一套重渲。

所有浅色主题共享同一底线：无纯黑 `#000000`、无荧光高饱和色、无生硬粗边框，坚持 60% 纸感中性底 + 30% 低饱和结构墨色 + 10% 克制强调色；第 11 套 `obsidian-gold` 为专用全暗黑模式。

### 第一组：经典研报、国际报刊与学术咨询（01–06）

| 主题代号 (`data-theme`) | 中文名与风格来源 | 核心色锚点 | 最适用场景 |
| :--- | :--- | :--- | :--- |
| `navy-gold` | 01 深海藏青 × 香槟金（私行研报 / 合规速递） | `#0F1F39` / `#C5A66B` / `#EEF2F5` | 政策解读、合规风控、管理制度、金融财经、官方通告 |
| `emerald-brass` | 02 墨绿松林 × 古铜金（BCG 深绿 / 典藏白皮书） | `#12312B` / `#B9975B` / `#F1F4F0` | 高校学科建设、医院管理、化学生医科研、ESG、年度总结 |
| `ft-editorial` | 03 FT 鲑鱼纸 × 孔雀青酒红（《金融时报》纸媒风） | `#FFF1E0` / `#0D7680` / `#990F3D` | 行业深度复盘、经济商业洞察、长文精要、书评与专题 |
| `economist-swiss` | 04 宣纸白 × 极简朱红（《经济学人》× 瑞士网格） | `#F5F4F0` / `#18181B` / `#C81E1E` | 核心数据结论、硬核观点拆解、关键指标、方法论框架 |
| `crimson-parchment` | 05 哈佛绛红 × 象牙羊皮纸（HBR × NEJM 学术风） | `#6F1A26` / `#C8A878` / `#F7F4EE` | 培养方案/教改论文一图看懂、医院与制度规范解读 |
| `glacier-cobalt` | 06 冰川灰白 × 麦肯锡钴蓝（现代券商 / 科技咨询） | `#F3F6FA` / `#0E2A47` / `#005EB8` | 技术架构/AI 工作流、数据对比看板、工具全景、招生分析 |

### 第二组：静奢杂志、东方宋韵、建筑极简与暗黑大屏（07–12）

| 主题代号 (`data-theme`) | 中文名与风格来源 | 核心色锚点 | 最适用场景 |
| :--- | :--- | :--- | :--- |
| `espresso-linen` | 07 意式深棕 × 亚麻焦糖（Monocle × Kinfolk 老钱静奢） | `#261C14` / `#C29B58` / `#F7F3EE` | 人物专访、书单/思维模型、管理哲学、品牌与活动纪实 |
| `song-celadon` | 08 宋韵天青 × 松烟宣纸（汝窑青瓷 / 东方典藏） | `#253735` / `#8A3C3E` / `#F3EFE6` | 人文通识、院史与文化建设、临床人文、致辞与讲堂精要 |
| `nordic-fjord` | 09 北欧峡湾蓝灰 × 暖砂岩（斯堪的纳维亚建筑风） | `#2C3E4C` / `#658A8B` / `#F4F2EE` | 空间与体系规划、产品设计指南、教学结构图、工具手册 |
| `velvet-plum` | 10 丝绒绛紫 × 雾银香槟（Velvet Noir 典藏洞察） | `#2D192E` / `#C8A86B` / `#F1EFF4` | 前沿趋势洞察、人文艺术/科普专题、高端论坛演讲精要 |
| `obsidian-gold` | 11 黑曜极夜 × 铂金青光（全暗黑高管大屏 / Keynote） | `#0B0F14` / `#C9A85C` / `#14B8A6` | AI/算力/技术复盘、夜间大屏汇报、量化金融、高冲击力总结 |
| `slate-ochre` | 12 普鲁士蓝灰 × 复古赭金（欧洲精密工业设计风） | `#1B2838` / `#C47B34` / `#EFF1F3` | 工程/系统架构、精密工作流复盘、硬核商业拆解、实验规范 |

> 全部 12 套主题的完整色值、对比度配对与 CSS 变量定义见 [themes.md](./references/themes.md)。

---

## 二、5 种高质感版式骨架速选

先按信息逻辑选骨架，再叠加任意配色主题：

| 版式代号 | 中文名 | 视觉骨架特点 | 最适用内容类型 |
| :--- | :--- | :--- | :--- |
| `policy-5band`（默认） | 五段式金边研报 | 深色头图+细金线 → 背景 3 要点卡 → 三列图文要点卡 → 双栏分流应对卡 → 深色页脚 | 政策/通知解读、新规避坑指南、规则要点速览 |
| `bento-grid` | 便当盒模块化网格 | 精炼顶栏 → 大小错落的模块化圆角卡片网格（主角大卡 + 指标/要点小卡） → 收束页脚 | 成果盘点、数据看板、多维特征/工具能力全景 |
| `editorial-swiss` | 报刊 × 瑞士网格 | 顶边细色条 + 眉题 → 大标题与超大核心数字/金句 → `1px` 精密细线多栏 + 超大序号 `01/02/03` | 深度洞察、论文精要、观点复盘、演讲提炼 |
| `vertical-timeline` | 纵向流程 / 决策轴 | 精炼头图 → 左侧连续节点竖轴 + 右侧步骤卡（动作 + 周期 + 避坑提示） → 底部兜底建议 | 办事流程、审批路线、项目里程碑、实验/申报步骤 |
| `comparison-matrix` | 多维对比矩阵 | 头图定题 → 顶部对象身份卡（含推荐标记） → 逐行对齐的维度对照表 → 底部一句话选型结论 | 方案选型、新旧制度对照、多校/多工具横向对比 |

### 经典组合示例（用于理解风格，不覆盖默认抽选规则）
- 政策/合规/通知解读：`navy-gold` + `policy-5band`
- 学术论文/培养方案/医疗制度：`crimson-parchment` 或 `emerald-brass` + `comparison-matrix` / `vertical-timeline`
- 商业深度复盘/书摘长文：`ft-editorial` 或 `espresso-linen` + `editorial-swiss`
- 数据汇报/年度成果/AI 工具盘点：`glacier-cobalt` 或 `obsidian-gold` + `bento-grid`
- 人文讲堂/院史文化/致辞提炼：`song-celadon` 或 `velvet-plum` + `editorial-swiss` / `policy-5band`
- 精密流程/工程架构/系统规范：`slate-ochre` 或 `nordic-fjord` + `vertical-timeline` / `bento-grid`
- 硬核观点/关键数据对比：`economist-swiss` + `editorial-swiss` / `comparison-matrix`

> 各版式详细网格代码、字数上限与排布规则见 [layouts.md](./references/layouts.md)。

---

## 三、视觉质感红线（所有主题与版式通用）

1. 留白与呼吸感：3:4 竖版逻辑画布默认 `768 × 1024`（导出 2x 高清 `1536 × 2048`），左右外边距不低于 `36–40px`；模块间留白必须大于模块标题与自身卡片的间距（格式塔接近性原则）。
2. 克制字体与字号差：中文无衬线为主（`"PingFang SC", "Hiragino Sans GB", "Noto Sans CJK SC", sans-serif`）；报刊风、静奢风与宋韵风可在主标题或超大数字处混排衬线体（`"Songti SC", "STSong", "Noto Serif CJK SC", Georgia, serif`）。同一张图字族不超过 2 种。
3. 统一图标语言：使用简洁双色线性 SVG 图标（`--icon-stroke` 描边 + `--icon-fill` 辅色填充 + `--icon-surface` 底面以兼容暗黑主题），禁止混用彩色 Emoji 或 3D 卡通贴图。
4. 控制文字密度：一眼图重在「3 秒看懂主题、15 秒看清骨架」。主标题不超过 2 行；三列卡正文控制在 35–50 字；正文左对齐避免孤字换行。
5. 事实与口径严谨：页脚依据、数据与政策口径必须源自用户提供或核实过的资料，不编造文号、统计数字或出处。

---

## 四、制作与视觉验收流程

### 路径 A：HTML/CSS + SVG 本地渲染 2x 高清 PNG（默认首选）

1. 选型与提炼：用户未指定配色时，从 12 套配色中随机抽取一套（兼顾气质并尽量轮换，不固定只用第 01 套）；版式骨架按素材逻辑从 5 种中择优匹配。提炼短标题、结构化要点、核心对比或步骤。
2. 编写 HTML：
   - 使用 `policy-5band` 时，直接复制 [template.html](./references/template.html) 并修改 `<html data-theme="主题代号">` 与正文/SVG；
   - 使用其他 4 种版式时，引入 [themes.md](./references/themes.md) 对应主题的 CSS 变量，并按 [layouts.md](./references/layouts.md) 搭建骨架。
3. 无头渲染为 2x 高清 PNG：以下为 macOS Microsoft Edge 的命令示例；其他系统应按实际安装位置调整浏览器路径，并确认中文字体可用。
   ```bash
   "/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge" \
     --headless=new --disable-gpu --hide-scrollbars \
     --force-device-scale-factor=2 \
     --window-size=768,1024 \
     --screenshot="/输出路径/infographic.png" \
     "file:///临时路径/infographic.html"
   ```
4. 强制视觉验收与署名：渲染后必须用所在环境可用的图像查看工具打开最终 PNG，逐项核查标题断行、卡片高度对齐、间距呼吸感、字号对比度与页脚完整度，有问题立刻修正重渲；交付时顺手说明本次抽中的配色与版式名称，便于用户决定是否换色。

### 路径 B：AI 图像生成（仅当用户明确要手绘插画感或非网格海报时）

调用所在环境可用的图像生成工具时，必须把对应主题在 [themes.md](./references/themes.md) 中的精确 HEX 色值、纸张/头尾材质、版式结构与无霓虹/大留白约束写入提示词，生成后打开图片逐字核查中文字形，如有错乱改回路径 A。
