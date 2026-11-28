# Navy Gold Infographic · 高质感一眼图

一个以 HTML/CSS 和内联 SVG 为基础的中文信息图设计 Skill，包含 12 套配色主题、5 种版式骨架、可编辑模板与高清示例。名称沿用最初的“深海藏青 × 香槟金”主题，现已扩展到报刊、学术、宋韵、静奢与暗黑风格。

![12 套配色总览](references/palette_showcase.png)

## 快速开始

1. 从 GitHub 的 Code → Download ZIP 下载并解压，保留全部相对目录。
2. 将包含 `SKILL.md` 的整个目录命名为 `navy-gold-infographic`，放入所用 AI 工具配置的技能目录；也可直接让 AI 读取本仓库的 `SKILL.md`。
3. 提供素材、用途与输出尺寸；可点名配色或版式。不指定配色时，Skill 默认在适合内容的主题中随机抽选并尽量轮换。
4. 只需编辑模板时，用文本编辑器修改 `references/template.html` 中的正文、SVG 和 `data-theme`，然后用浏览器打开预览。

示例请求：

```text
请使用 navy-gold-infographic，将以下内容制作成一张中文一眼图。
配色：song-celadon；版式：vertical-timeline。
输出可编辑 HTML 和 1536 × 2048 PNG，并检查文字、对齐与页脚。
素材：……
```

## 文件导航

| 入口 | 内容 |
| --- | --- |
| [SKILL.md](SKILL.md) | 选型、配色与制作流程 |
| [配色规范](references/themes.md) | 12 套主题的完整 CSS 变量 |
| [版式规范](references/layouts.md) | 5 种布局骨架与网格代码 |
| [基准模板](references/template.html) | 支持 12 主题切换的五段式 HTML |
| [视觉手册](docs/catalog.md) | 色卡、版式图和总览源码入口 |
| [示例画廊](docs/examples.md) | 5 组可编辑 HTML 与高清 PNG |
| [整理说明](docs/packaging-notes.md) | 文件来源、整理范围和核验边界 |

## 五种版式

| 版式 | 适用内容 |
| --- | --- |
| `policy-5band` | 政策、通知、规则要点 |
| `bento-grid` | 成果、指标、工具能力全景 |
| `editorial-swiss` | 观点、论文、演讲和长文精要 |
| `vertical-timeline` | 流程、步骤与项目里程碑 |
| `comparison-matrix` | 多方案、新旧规则与多维对照 |

![五种版式总览](references/layout_showcase.png)

版式总览来自最初 6 色阶段；当前 12 套主题均可与这 5 种骨架组合。

## 本地预览与导出

HTML 文件可直接在浏览器打开。文件使用系统字体，不依赖在线字体、CDN、后端或构建工具。`gallery/palette-all.html` 使用内联 JavaScript 绘制色卡，需启用 JavaScript。GitHub 文件页展示源码，下载后在本地打开即可查看页面。

单张信息图以 768 × 1024 为默认逻辑画布，可按 2 倍导出 1536 × 2048 PNG。macOS Edge 命令示例：

```bash
"/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge" \
  --headless=new --disable-gpu --hide-scrollbars \
  --force-device-scale-factor=2 \
  --window-size=768,1024 \
  --screenshot="/absolute/output/infographic.png" \
  "file:///absolute/project/references/template.html"
```

替换为真实的输入、输出绝对路径，并确保输出目录存在。其他系统需调整浏览器路径和中文字体。画廊总览为横向或多列大画布，不能直接沿用单图导出尺寸。导出后应打开 PNG 核查断行、溢出、对齐和页脚。

## 示例范围

五个示例涵盖公文写作、文献检索、培养方案工具、课程审核与化学教育论文。业务内容按原资料的历史状态保留，具体限制见[示例画廊](docs/examples.md)。使用到实际业务前应换成已核实素材。主题名称中的刊物、机构和品牌只用于描述视觉灵感，不表示官方合作或认证。

本次发布未新增开源许可证。
