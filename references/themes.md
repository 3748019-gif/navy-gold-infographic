# 高质感信息图配色库（12 套完整色值与 CSS 变量）

除第 11 套 `obsidian-gold` 为专用全暗黑模式外，其余 11 套均遵循「60% 纸感中性底色 + 30% 低饱和深墨结构色 + 10% 克制强调色」，绝不使用死黑 `#000000`、荧光高饱和色或生硬粗边框。

---

## 01. `navy-gold` — 深海藏青 × 香槟金（基准主题｜私行研报 / 合规速递）

- 灵感与气质：源自用户提供的合规速递标杆图与私人银行报告；深海蓝压住首尾，细香槟金线切分层次，冷雾灰底衬托纯白浮雕卡。
- 典型场景：政策法规解读、合规风控、管理制度、金融财经、官方指南。

```css
:root,
:root[data-theme="navy-gold"] {
  --header-bg: #0F1F39;
  --footer-bg: #10203A;
  --accent-line: #C5A66B;
  --header-accent: #CAA96C;
  --pill-bg: #C8A463;
  --pill-ink: #1F1F1A;
  --tag-border: #B6A279;
  --tag-ink: #CAA96C;
  --header-ink: #EAECE6;
  --footer-muted: #8FA0B2;
  --canvas: #EEF2F5;
  --card-bg: #FDFDFF;
  --card-border: #E9EDEE;
  --card-shadow: 0 6px 14px rgba(15, 31, 57, 0.08);
  --ink-heading: #17202C;
  --ink-bold: #1D1D1F;
  --ink-body: #454648;
  --divider: #D8DAD9;
  --badge-bg: #C36A23;
  --badge-ink: #FFFFFF;
  --alert-accent: #CC6825;
  --status-a: #367A5D;
  --status-b: #CAA361;
  --icon-stroke: #263850;
  --icon-fill: #B3BDCB;
  --icon-surface: #FFFFFF;
  --shield-fill: #C8A463;
  --shield-check: #0F1F39;
}
```

---

## 02. `emerald-brass` — 墨绿松林 × 古铜金（BCG 经典绿 / 典藏白皮书）

- 灵感与气质：融合 BCG 深绿传统、典籍装帧与淡玉雾灰纸感；比深蓝更温润沉静，自带学院与专业机构底蕴。
- 典型场景：高校学科建设、医院/公共机构管理、化学生医科研、ESG 报告、年度总结。

```css
:root[data-theme="emerald-brass"] {
  --header-bg: #12312B;
  --footer-bg: #15352E;
  --accent-line: #B9975B;
  --header-accent: #D4B475;
  --pill-bg: #C4A265;
  --pill-ink: #162420;
  --tag-border: #A98F60;
  --tag-ink: #D4B475;
  --header-ink: #F1F2EC;
  --footer-muted: #93ABA3;
  --canvas: #F1F4F0;
  --card-bg: #FCFDFB;
  --card-border: #E3E8E2;
  --card-shadow: 0 6px 14px rgba(18, 49, 43, 0.08);
  --ink-heading: #152823;
  --ink-bold: #1C2623;
  --ink-body: #46524E;
  --divider: #D3DBD6;
  --badge-bg: #B86B35;
  --badge-ink: #FFFFFF;
  --alert-accent: #C45B2C;
  --status-a: #2A6F5B;
  --status-b: #B98D46;
  --icon-stroke: #1F443B;
  --icon-fill: #B7C9C2;
  --icon-surface: #FFFFFF;
  --shield-fill: #C4A265;
  --shield-check: #12312B;
}
```

---

## 03. `ft-editorial` — FT 鲑鱼纸 × 孔雀青酒红（《金融时报》深度报刊风）

- 灵感与气质：借鉴 *Financial Times* 经典鲑鱼暖纸 `#FFF1E0` 与亚麻色块 `#F2DFCE`，配勃艮第酒红 `#990F3D` 与孔雀青 `#0D7680`；纸张感极强、阅读柔和。
- 典型场景：行业深度复盘、经济商业洞察、长文提炼、历史脉络、书评（主标题建议混排衬线体）。

```css
:root[data-theme="ft-editorial"] {
  --header-bg: #262A33;
  --footer-bg: #262A33;
  --accent-line: #990F3D;
  --header-accent: #F0C9A0;
  --pill-bg: #F2DFCE;
  --pill-ink: #262A33;
  --tag-border: #C9A489;
  --tag-ink: #F0C9A0;
  --header-ink: #FFF7EE;
  --footer-muted: #A9A6A2;
  --canvas: #FFF1E0;
  --card-bg: #FFFAF3;
  --card-border: #EAD7C3;
  --card-shadow: 0 5px 14px rgba(74, 48, 28, 0.07);
  --ink-heading: #1D1C1A;
  --ink-bold: #262220;
  --ink-body: #524B45;
  --divider: #DECAB6;
  --badge-bg: #990F3D;
  --badge-ink: #FFFFFF;
  --alert-accent: #C45A28;
  --status-a: #0D7680;
  --status-b: #B06B2E;
  --icon-stroke: #262A33;
  --icon-fill: #D9C5B2;
  --icon-surface: #FFFFFF;
  --shield-fill: #F0C9A0;
  --shield-check: #262A33;
}
```

---

## 04. `economist-swiss` — 宣纸白 × 极简朱红（《经济学人》× 瑞士网格）

- 灵感与气质：借鉴 *The Economist* 与瑞士国际主义平面设计——微暖印刷白 `#F5F4F0` 和极深石墨炭 `#18181B` 压场，10% 朱红 `#C81E1E` 锁死视线。
- 典型场景：数据结论卡、硬核观点拆解、年度关键指标、评测对比、逻辑方法论。

```css
:root[data-theme="economist-swiss"] {
  --header-bg: #18181B;
  --footer-bg: #18181B;
  --accent-line: #C81E1E;
  --header-accent: #F2746B;
  --pill-bg: #C81E1E;
  --pill-ink: #FAFAFA;
  --tag-border: #8E8E93;
  --tag-ink: #E5E5E7;
  --header-ink: #F8F8F6;
  --footer-muted: #9E9EA4;
  --canvas: #F5F4F0;
  --card-bg: #FFFFFF;
  --card-border: #E2DFD7;
  --card-shadow: 0 5px 12px rgba(24, 24, 27, 0.06);
  --ink-heading: #141414;
  --ink-bold: #1C1C1E;
  --ink-body: #525256;
  --divider: #D8D5CC;
  --badge-bg: #C81E1E;
  --badge-ink: #FFFFFF;
  --alert-accent: #B91C1C;
  --status-a: #2C5E8A;
  --status-b: #C81E1E;
  --icon-stroke: #18181B;
  --icon-fill: #D4D2CA;
  --icon-surface: #FFFFFF;
  --shield-fill: #C81E1E;
  --shield-check: #FFFFFF;
}
```

---

## 05. `crimson-parchment` — 哈佛绛红 × 象牙羊皮纸（HBR × NEJM 学术风）

- 灵感与气质：哈佛商学院低明度绛红 `#6F1A26`、象牙羊皮纸 `#F7F4EE` 与 *NEJM* 学术钢蓝 `#2A5C82`，庄重典雅不陈旧。
- 典型场景：高校本科培养方案与教学改革、顶刊论文一图读懂、医院与公共部门规范解读。

```css
:root[data-theme="crimson-parchment"] {
  --header-bg: #6F1A26;
  --footer-bg: #5E1520;
  --accent-line: #C8A878;
  --header-accent: #E6CAA0;
  --pill-bg: #D2B484;
  --pill-ink: #381016;
  --tag-border: #C8A878;
  --tag-ink: #E6CAA0;
  --header-ink: #FBF7F0;
  --footer-muted: #D4B8BC;
  --canvas: #F7F4EE;
  --card-bg: #FFFDF9;
  --card-border: #E8E1D5;
  --card-shadow: 0 6px 14px rgba(111, 26, 38, 0.07);
  --ink-heading: #241C1E;
  --ink-bold: #2B2224;
  --ink-body: #544B4D;
  --divider: #DDD5C7;
  --badge-bg: #8F2433;
  --badge-ink: #FFFFFF;
  --alert-accent: #B85A2A;
  --status-a: #2A5C82;
  --status-b: #B58540;
  --icon-stroke: #4A1D24;
  --icon-fill: #D9CCC0;
  --icon-surface: #FFFFFF;
  --shield-fill: #D2B484;
  --shield-check: #5E1520;
}
```

---

## 06. `glacier-cobalt` — 冰川灰白 × 麦肯锡钴蓝（现代券商 / 科技咨询）

- 灵感与气质：麦肯锡高对比深蓝体系 + *Nature* 科研图表青绿辅色；清爽通透、信息吞吐量高。
- 典型场景：数据分析与招生报告、AI/软件架构与工作流、工具能力全景、日常高效汇报。

```css
:root[data-theme="glacier-cobalt"] {
  --header-bg: #0E2A47;
  --footer-bg: #0E2A47;
  --accent-line: #2574C8;
  --header-accent: #7CC0FF;
  --pill-bg: #E2EFFC;
  --pill-ink: #0E2A47;
  --tag-border: #6AA8E8;
  --tag-ink: #A3D1FF;
  --header-ink: #F4F8FC;
  --footer-muted: #95B0CC;
  --canvas: #F3F6FA;
  --card-bg: #FFFFFF;
  --card-border: #DFE7F0;
  --card-shadow: 0 6px 14px rgba(14, 42, 71, 0.07);
  --ink-heading: #0E2A47;
  --ink-bold: #1A2B3C;
  --ink-body: #475569;
  --divider: #D5DFEA;
  --badge-bg: #005EB8;
  --badge-ink: #FFFFFF;
  --alert-accent: #D96B27;
  --status-a: #0F766E;
  --status-b: #005EB8;
  --icon-stroke: #163A5F;
  --icon-fill: #B8D0E8;
  --icon-surface: #FFFFFF;
  --shield-fill: #7CC0FF;
  --shield-check: #0E2A47;
}
```

---

## 07. `espresso-linen` — 意式深棕 × 亚麻焦糖（Monocle × Kinfolk 老钱静奢）

- 灵感与气质：源自 *Monocle* / *Kinfolk* 与老钱静奢美学（Espresso + Raw Cotton + Cashmere Taupe）；浓萃深棕替代冷黑，配原棉暖纸与陶土棕红，如手握厚实精装书与高级羊绒，温润耐看。
- 典型场景：人物专访、书单与思维模型、管理哲学、品牌叙事、高端活动纪实。

```css
:root[data-theme="espresso-linen"] {
  --header-bg: #261C14;
  --footer-bg: #2C2118;
  --accent-line: #C29B58;
  --header-accent: #DFC18E;
  --pill-bg: #E6DED4;
  --pill-ink: #261C14;
  --tag-border: #BFA47D;
  --tag-ink: #DFC18E;
  --header-ink: #FAF5EE;
  --footer-muted: #B4A596;
  --canvas: #F7F3EE;
  --card-bg: #FFFDFB;
  --card-border: #E7DFD5;
  --card-shadow: 0 6px 14px rgba(38, 28, 20, 0.07);
  --ink-heading: #261C14;
  --ink-bold: #2E231A;
  --ink-body: #594F46;
  --divider: #DCD2C5;
  --badge-bg: #A85E48;
  --badge-ink: #FFFFFF;
  --alert-accent: #B85A3A;
  --status-a: #5C6E58;
  --status-b: #B38748;
  --icon-stroke: #3A2C21;
  --icon-fill: #D6C9B9;
  --icon-surface: #FFFFFF;
  --shield-fill: #DFC18E;
  --shield-check: #261C14;
}
```

---

## 08. `song-celadon` — 宋韵天青 × 松烟宣纸（汝窑青瓷 / 东方典藏）

- 灵感与气质：源自宋代极简美学——告别高饱和大红大紫，用深青黛松烟墨 `#253735`、未漂熟宣 `#F3EFE6`、龙泉青瓷绿 `#4F7A65` 与一方落款般的梅子印泥红 `#8A3C3E` 营造清雅书卷气。
- 典型场景：人文通识、高校院史与文化建设、临床人文、致辞与专题讲堂精要（主标题搭宋体衬线极佳）。

```css
:root[data-theme="song-celadon"] {
  --header-bg: #253735;
  --footer-bg: #2A3E3C;
  --accent-line: #C2A667;
  --header-accent: #CBDCC9;
  --pill-bg: #D8E4DC;
  --pill-ink: #1F302E;
  --tag-border: #9EB3A7;
  --tag-ink: #D8E4DC;
  --header-ink: #F5F2EA;
  --footer-muted: #9CB0A8;
  --canvas: #F3EFE6;
  --card-bg: #FCFBF8;
  --card-border: #E3DED2;
  --card-shadow: 0 6px 14px rgba(37, 55, 53, 0.07);
  --ink-heading: #1F2726;
  --ink-bold: #263130;
  --ink-body: #4D5755;
  --divider: #D6D1C4;
  --badge-bg: #8A3C3E;
  --badge-ink: #FFFFFF;
  --alert-accent: #9E423E;
  --status-a: #4F7A65;
  --status-b: #B59451;
  --icon-stroke: #2A403D;
  --icon-fill: #C7D6CD;
  --icon-surface: #FFFFFF;
  --shield-fill: #C2A667;
  --shield-check: #253735;
}
```

---

## 09. `nordic-fjord` — 北欧峡湾蓝灰 × 暖砂岩（斯堪的纳维亚建筑风）

- 灵感与气质：源自北欧建筑与极简设计刊物——冷冽的峡湾石板蓝灰 `#2C3E4C` 与雾青 `#658A8B` 遇上温润石灰砂岩 `#E3DCD2` 和石膏暖白 `#F4F2EE`，清透有空间秩序感。
- 典型场景：空间与体系规划、产品与 UX 设计指南、教学方案架构、极简工具手册。

```css
:root[data-theme="nordic-fjord"] {
  --header-bg: #2C3E4C;
  --footer-bg: #273744;
  --accent-line: #658A8B;
  --header-accent: #BDD4E0;
  --pill-bg: #E3DCD2;
  --pill-ink: #243440;
  --tag-border: #8BA4B4;
  --tag-ink: #CBDDE7;
  --header-ink: #F5F4F0;
  --footer-muted: #99AEB9;
  --canvas: #F4F2EE;
  --card-bg: #FDFCFB;
  --card-border: #E2DDD5;
  --card-shadow: 0 6px 14px rgba(44, 62, 76, 0.07);
  --ink-heading: #24333F;
  --ink-bold: #2B3B47;
  --ink-body: #52606C;
  --divider: #D7D2C9;
  --badge-bg: #477578;
  --badge-ink: #FFFFFF;
  --alert-accent: #BC6C47;
  --status-a: #4E7496;
  --status-b: #A67C52;
  --icon-stroke: #314656;
  --icon-fill: #BFD0DA;
  --icon-surface: #FFFFFF;
  --shield-fill: #BDD4E0;
  --shield-check: #243440;
}
```

---

## 10. `velvet-plum` — 丝绒绛紫 × 雾银香槟（Velvet Noir 典藏洞察）

- 灵感与气质：源自高端时尚评论与艺术馆画册（Deep Aubergine + Misty Silver + Champagne Gold）；深茄紫极度克制高级，搭冷调雾银灰底与香槟金线，在信息流中极具辨识度。
- 典型场景：前沿趋势洞察、人文艺术与科普专题、高端论坛演讲精要、学科/品牌亮点卡片。

```css
:root[data-theme="velvet-plum"] {
  --header-bg: #2D192E;
  --footer-bg: #341E36;
  --accent-line: #C8A86B;
  --header-accent: #DFC28C;
  --pill-bg: #D4BA8B;
  --pill-ink: #281429;
  --tag-border: #B59B78;
  --tag-ink: #DFC28C;
  --header-ink: #F8F5FA;
  --footer-muted: #B6A8BE;
  --canvas: #F1EFF4;
  --card-bg: #FDFCFE;
  --card-border: #E4E0EA;
  --card-shadow: 0 6px 14px rgba(45, 25, 46, 0.08);
  --ink-heading: #261829;
  --ink-bold: #2F1F33;
  --ink-body: #534959;
  --divider: #D9D4E0;
  --badge-bg: #7A355B;
  --badge-ink: #FFFFFF;
  --alert-accent: #B95E38;
  --status-a: #5C5470;
  --status-b: #B89352;
  --icon-stroke: #3A213D;
  --icon-fill: #CFC6D9;
  --icon-surface: #FFFFFF;
  --shield-fill: #DFC28C;
  --shield-check: #2D192E;
}
```

---

## 11. `obsidian-gold` — 黑曜极夜 × 铂金青光（全暗黑高管大屏 / Keynote）

- 灵感与气质：全库唯一的全暗黑模式（Full Dark Mode）——深黑曜石画布 `#11161D` 托起微亮边缘的浮雕深岩卡 `#1A222C`，用柔暖香槟白字替代刺眼纯白，配铂金黄 `#DFBE6F` 与极光青 `#14B8A6` 点亮核心数据。
- 典型场景：AI/算力/硬核技术复盘、夜间投屏汇报、金融量化分析、发布会式年度总结。

```css
:root[data-theme="obsidian-gold"] {
  --header-bg: #0B0F14;
  --footer-bg: #090D12;
  --accent-line: #C9A85C;
  --header-accent: #E0C27A;
  --pill-bg: #C9A85C;
  --pill-ink: #0E1319;
  --tag-border: #8B7A54;
  --tag-ink: #E0C27A;
  --header-ink: #F3EFE6;
  --footer-muted: #7F8FA2;
  --canvas: #11161D;
  --card-bg: #1A222C;
  --card-border: #2A3543;
  --card-shadow: 0 8px 20px rgba(0, 0, 0, 0.35);
  --ink-heading: #F3EFE6;
  --ink-bold: #EBE7DE;
  --ink-body: #A5B2C2;
  --divider: #2B3645;
  --badge-bg: #14B8A6;
  --badge-ink: #0B1215;
  --alert-accent: #E59A38;
  --status-a: #2DD4BF;
  --status-b: #DFBE6F;
  --icon-stroke: #DCE5EF;
  --icon-fill: #2E4054;
  --icon-surface: #1A222C;
  --shield-fill: #C9A85C;
  --shield-check: #0B0F14;
}
```

---

## 12. `slate-ochre` — 普鲁士蓝灰 × 复古赭金（欧洲精密工业设计风）

- 灵感与气质：冷调普鲁士靛灰 `#1B2838` 碰撞焦糖复古赭石 `#C47B34`，辅以冷石浅灰画布 `#EFF1F3`——既有欧洲工业与建筑博物馆的冷静精密感，又有复古暖铜的视觉锚点，耐看且极少撞色。
- 典型场景：系统与工程架构、精密工作流复盘、硬核商业拆解、高校实验教学与设备规范。

```css
:root[data-theme="slate-ochre"] {
  --header-bg: #1B2838;
  --footer-bg: #162230;
  --accent-line: #C47B34;
  --header-accent: #E2A45E;
  --pill-bg: #D38B44;
  --pill-ink: #17212C;
  --tag-border: #B58452;
  --tag-ink: #E2A45E;
  --header-ink: #F1F3F5;
  --footer-muted: #8FA0B2;
  --canvas: #EFF1F3;
  --card-bg: #FCFDFF;
  --card-border: #DFE3E8;
  --card-shadow: 0 6px 14px rgba(27, 40, 56, 0.08);
  --ink-heading: #1A2634;
  --ink-bold: #212E3D;
  --ink-body: #4B5663;
  --divider: #D4D9DF;
  --badge-bg: #BE6B28;
  --badge-ink: #FFFFFF;
  --alert-accent: #B9452C;
  --status-a: #2F5A83;
  --status-b: #C47B34;
  --icon-stroke: #24384E;
  --icon-fill: #BAC6D3;
  --icon-surface: #FFFFFF;
  --shield-fill: #E2A45E;
  --shield-check: #162230;
}
```
