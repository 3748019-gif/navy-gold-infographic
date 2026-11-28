# 高质感信息图版式骨架库（5 种经典布局规范）

原则：先定信息结构，再选版式骨架，最后套配色主题。 所有版式均基于 `768 × 1024`（3:4 竖版，2x 导出 `1536 × 2048`）逻辑画布设计，外边距 `36–40px`，严格遵守接近性原则（区块间距 > 标题到卡片间距）。

---

## 01. `policy-5band` — 五段式金边研报（原版标杆）

适用：政策解读、合规风控、规则速览、避坑指南。
阅读动线：自上而下「问题背景 → 核心拆解 → 分类应对 → 一句话建议」。

### 比例分配
1. 深色头图区（~26%–28%）：左上描边小标签 + 2 行大号双色主标题 + 实心副标题条 + 通栏 `4px` 强调细线。
2. 背景总览区（~18%）：区块标题 + 单张通栏白卡，放 3 条 `• 加粗词：一句话说明`。
3. 三列核心要点区（~26%）：区块标题 + 3 列等宽卡片（顶部双色 SVG 图标 → 圆形编号+短标题 → 35–50 字正文）。
4. 双栏分流对照区（~17%）：区块标题 + 单张白卡中间 `1px` 竖线拆分左右两种情形（`--status-a` vs `--status-b`）。
5. 深色页脚区（~8.5%）：顶部 `4px` 强调细线 + 左栏主建议与依据小字 + 右栏盾牌胶囊徽章。

现成模板：直接复用 [template.html](./template.html) 并切换 `data-theme`。

---

## 02. `bento-grid` — 便当盒模块化网格（现代高密度速览）

适用：年度成果/核心数据看板、工具/产品能力全景、院系或项目概况、多维度要点汇总。
质感核心：用卡片面积直接表达信息权重，严丝合缝的圆角网格让高密度内容显得极具秩序感。

### 典型网格结构（12 列 CSS Grid，间距 `14px`）
- 顶栏（Header，~16%–18%）：比五段式更轻盈——既可用深色薄头图，也可直接用画布色浅顶栏 + 左侧 `4px` 竖强调条 + 右上角期号/标签，把更多版面留给 Bento 卡片。
- 第一行（主角行）：
  - 左侧 `span 7`：深色主角大卡（背景 `--header-bg`、强调色超大数字/核心结论、一句话解读），一眼锁死核心指标。
  - 右侧 `span 5`：纵向堆叠 2 张浅色数据/要点小卡（大字号指标 + 简短说明）。
- 第二行（并列特性行）：3 张 `span 4` 卡片，或 `span 6 + span 6` 双卡，配微型线性图标与短列表。
- 第三行（收束横向条）：1 张 `span 12` 通栏行动提示卡或进度条/对比微图表。
- 页脚（~6%）：极简细线 + 左出典右落款。

```css
.bento-grid {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: 14px;
}
.span-12 { grid-column: span 12; }
.span-7  { grid-column: span 7; }
.span-6  { grid-column: span 6; }
.span-5  { grid-column: span 5; }
.span-4  { grid-column: span 4; }
.bento-hero {
  background: var(--header-bg);
  color: var(--header-ink);
  border-radius: 16px;
  padding: 22px;
}
.bento-kpi {
  font-size: 48px;
  font-weight: 800;
  line-height: 1.05;
  color: var(--header-accent);
  font-variant-numeric: tabular-nums;
}
```

---

## 03. `editorial-swiss` — 报刊 × 瑞士网格分栏（深度洞察 / 论文精要）

适用：行业深度复盘、长文或演讲核心观点、顶刊论文一图读懂、书评与专题分析。
绝配主题：`ft-editorial`（FT 鲑鱼纸报刊感）、`economist-swiss`（宣纸白极简朱红）、`crimson-parchment`（哈佛评论感）。
质感核心：放弃厚重深色头图和阴影卡片，改用极细 `1px` 印刷分割线、超大衬线/无衬线标题反差、醒目顶边色条与大号序号 `01 / 02 / 03`。

### 典型骨架
1. 报刊眉题区（Masthead）：顶部通栏 `6px` 强调色条（如酒红 `#990F3D` 或朱红 `#C81E1E`）→ 单行小字眉题（左栏栏目名 · 右栏日期/期号）→ `1px` 细横线。
2. 大标题与导语区：2 行大号粗衬线/黑体标题（`42–46px`）+ 左侧带 `3px` 强调竖线的精炼导语（Pull Quote，40–60 字）。
3. 关键数字带（可选，3 列极简统计栏）：上下 `1px` 细横线夹住 3 组核心数据（大数字 `36px` + 一行短标注），中间用细竖线隔开。
4. 核心论点多栏网格（2×2 或 3 行非对称）：每条以超大浅色或强调色序号 `01` `02` `03` 引导，配小标题与 40–65 字精炼阐述，单元间仅用 `1px` 细线或微弱纸色衬底区隔，无厚阴影。
5. 报刊底栏：`1px` 细横线 + 左侧「编者按 / 核心结论」+ 右侧来源注释。

```css
.masthead-bar { height: 6px; background: var(--accent-line); }
.masthead-meta {
  display: flex; justify-content: space-between;
  font-size: 13px; letter-spacing: 1px; color: var(--ink-body);
  padding: 10px 0; border-bottom: 1px solid var(--divider);
}
.editorial-lead {
  border-left: 3.5px solid var(--badge-bg);
  padding: 4px 0 4px 16px;
  font-size: 16px; line-height: 1.55; color: var(--ink-body);
}
.swiss-row {
  display: grid; grid-template-columns: 58px 1fr; gap: 14px;
  padding: 14px 0; border-top: 1px solid var(--divider);
}
.swiss-num {
  font-size: 32px; font-weight: 800; line-height: 1;
  color: var(--badge-bg); font-variant-numeric: tabular-nums;
}
```

---

## 04. `vertical-timeline` — 纵向流程 / 决策路径轴（步骤与路线图）

适用：业务办理流程、申报审批时间线、科研/实验操作 SOP、项目里程碑、学生修读路径。
质感核心：用一根贯穿始终的清晰主轴（`2px` 竖线 + 圆形编号节点）串起 4–5 个阶段，右侧浮雕卡片内嵌「周期/前置条件胶囊标签 + 关键动作 + 避坑提示」，让读者一眼明确先后顺序。

### 典型骨架
1. 紧凑头图（~20%–22%）：点明全流程目标、总耗时或关键红线（如「切勿颠倒顺序」）。
2. 流程主轴区（~68%，4–5 步）：
   - 左侧固定宽 `56px` 轨道区：垂直连续细线（`--divider`）+ 圆形实心节点（`32×32px`，当前/关键卡点可用 `--alert-accent`，常规步骤用 `--header-bg` 或 `--badge-bg`）。
   - 右侧白色浮雕卡片：首行左为步骤标题、右为浅底胶囊标签（如 `约 3–5 工作日` / `必办前置`）；次行为 1–2 行具体动作说明；关键步骤底边可加一条极淡警示提示条。
3. 底部收束区（~9%）：总时限提醒、常见驳回原因或兜底建议 + 依据标注。

```css
.timeline { display: flex; flex-direction: column; gap: 14px; position: relative; }
.timeline::before {
  content: ""; position: absolute; left: 17px; top: 18px; bottom: 18px;
  width: 2px; background: var(--divider);
}
.step-row { display: grid; grid-template-columns: 36px 1fr; gap: 16px; align-items: start; }
.step-node {
  width: 36px; height: 36px; border-radius: 50%; z-index: 1;
  background: var(--header-bg); color: var(--header-accent);
  border: 3px solid var(--canvas);
  display: flex; align-items: center; justify-content: center;
  font-size: 15px; font-weight: 800;
}
.step-node.critical { background: var(--alert-accent); color: #FFFFFF; }
```

---

## 05. `comparison-matrix` — 多维对比矩阵（方案选型 / 新旧对照）

适用：A/B 或 A/B/C 方案选型、新旧政策逐条对比、工具/数据库对比、多校培养方案比较。
质感核心：把杂乱的优缺点压缩成「顶部身份锚定 + 中部逐维度对齐行 + 底部一句话选型结论」，对比维度一眼可横向扫读。

### 典型骨架
1. 头图区（~21%）：点明对比双方与核心决策问题（如「方案 A vs 方案 B：一图看懂怎么选」）。
2. 对象身份抬头行：左列留给「对比维度」（`18%–22%` 宽），右侧 2 列（或 3 列）各放一张顶部带 `4px` 语义色顶条的抬头卡（用 `--status-a` 与 `--status-b` 区分，推荐项可带微金/微蓝底色与「推荐」小标）。
3. 逐维对齐矩阵卡（5–6 行）：
   - 单张整洁白卡，内部用 `1px` 细横线分行，偶数行可极淡着色（`rgba(15, 31, 57, 0.025)`）提升横向视线引导。
   - 每行包含：维度短标签（2–4 字加粗） + 各列精炼对比值（每格 ≤ 22 字，善用 `✓ / ✕ / 高 / 中 / 低` 微徽章减少阅读负担）。
4. 底部决策建议卡 + 页脚：用一句话给出清晰分流规则（「若属于 X 场景选 A；若属于 Y 场景选 B」）。

```css
.matrix-head, .matrix-row {
  display: grid;
  grid-template-columns: 112px 1fr 1fr;
  gap: 0;
}
.matrix-card {
  background: var(--card-bg);
  border: 1px solid var(--card-border);
  border-radius: 14px;
  overflow: hidden;
  box-shadow: var(--card-shadow);
}
.matrix-row { border-top: 1px solid var(--divider); }
.matrix-row:nth-child(even) { background: rgba(15, 31, 57, 0.025); }
.matrix-cell { padding: 12px 16px; font-size: 14.5px; line-height: 1.48; }
.matrix-dim  { font-weight: 700; color: var(--ink-heading); border-right: 1px solid var(--divider); }
```
