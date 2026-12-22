---
name: design-router
description: 前端界面、信息型 HTML 和网页演示文稿需求的统一入口与调度器。任何涉及做页面、写界面、搭组件、设计 UI、调 UX、改视觉、加动效、审设计、优化交互、重构外观、定风格方向、建设计系统，或制作横向翻页网页 PPT、分享 deck、演讲页面的需求，都先经过这里裁决该由哪个专业 design skill 承接。覆盖落地页、作品集、官网、活动页、dashboard、后台、产品 UI、表单、设置页、引导流程、空状态、单个组件、动画与微交互、设计评审与审计、设计令牌与主题，以及调研报告、选购对比、攻略指南这类信息型 HTML 页面。当用户只说「做个页面」「这个界面不好看」「帮我优化下 UI」「加点动效」「做成 HTML 对比一下」而没有指定用哪个 skill 时，必须使用本 skill 完成分派。也用于用户问「我这需求该用哪个设计 skill」。产出任何非纯文字的可视化交付物（页面、HTML 报告、PPT、图示、图表、文档单页）之前，即使用户没提设计，也先用本 skill 判断是否由它调度。不用于后端、数据、运维等非界面任务，也不用于 xlsx 表格、AI 生图和纯代码。
version: 1.3.1
---

# design-router — 设计需求调度器

本 skill 调度 10 个前端、网页演示文稿、图示与文档排版 skill，它们能力高度重叠。本 skill 负责三件事：**点名承接者**、**承接者没装时先装上**、**给承接者下达不可跳过的执行要求**。只点名不管执行，结果会退化成模型的默认审美，所有页面长得一样。

## 铁律

1. **先按任务类型和交付物路由。** 规则表是默认判断依据；只有用户明确点名或规则冲突时，才读取候选 Skill 的 frontmatter/定位，不要靠泛化印象派发。
2. **只点名 1 个主承接者。** 最多再加 1 个前置或后置。
3. **调度过程一句话说完**，格式见末尾。
4. **用户已点名 skill 时，跳过调度表**，但「移交后的执行要求」照样适用。
5. 判不出来时，先按交付物判断：文档单页 → `guizang-page-skill`，图示 → `diagram-design`，网页 PPT → `frontend-slides`；仍无法判断时才默认 `impeccable`，不要反问用户。
6. **产出前先判断，不等用户提设计。** 只要交付物不是纯文字（页面、HTML 报告、PPT、图示、图表、文档单页），动手前先判断是否落在本 skill 的承接范围，命中就走调度。xlsx 表格、AI 生图、纯代码不走本 skill，也不必特意说明。

## 调度表
## 触发与优先级

以下触发词直接进入专用路由，优先级高于普通页面表：

1. **演示文稿**：`PPT`、`deck`、`演讲`、`分享`、`发布会`、`pitch`、`slides`、`从 PPT 转网页`。
   - 出现“演讲者视图 / 观众同步 / 讲稿备注 / 排练计时” → `guizang-ppt-skill`
   - 出现“动画 / 固定 16:9 / 零依赖 / PPTX 转 HTML” → `frontend-slides`
   - 只说“做个 PPT”且没有更多线索 → 默认 `guizang-ppt-skill`，因为它的演讲运行能力更完整。
2. **文档单页**：`文章排版`、`PRD 网页化`、`笔记转 HTML`、`精排单页`、`Page Skill`、`PDF/长图导出` → `guizang-page-skill`。
3. **图示**：`架构图`、`流程图`、`时序图`、`状态机`、`ER 图`、`泳道图`、`服务蓝图`、`用户旅程`、`Mermaid`、`draw.io`、`PlantUML`、`数据图表` → `diagram-design`。
4. **普通页面**：以上专用触发词都不命中时，再进入下方的营销页 / 产品页 / 信息型长页 / 单组件矩阵。

专用路由命中后，不能再把主承接者改派给 `impeccable`、`frontend-design` 或 `design-taste-frontend`；这些只能作为明确的后置审查或视觉整合。


先定**任务性质**（纵轴），再定**界面性质**（横轴）。网页 PPT / 演讲 deck 先走演示文稿专用路由，不和普通落地页混派：

| 任务 | 主承接者 | 适用范围 |
|---|---|---|
| 网页 PPT、横向翻页分享、演讲 deck，且需要演讲者视图/观众同步/讲稿备注 | `guizang-ppt-skill` | 需要完整演讲运行时和单文件网页 PPT |
| 网页 PPT、pitch、talk，重点是动画和固定 16:9 舞台，或从 PPT/PPTX 转网页 | `frontend-slides` | 需要零依赖 HTML、动画和 PPT 转换 |
| 既要演讲 deck，又要复杂产品 UI/数据页面 | 先按上面选一个 deck skill，再交 `impeccable` 做页面审查 | 只允许 1 个 deck 主承接者 |

`guizang-ppt-skill` 与 `frontend-slides` 是同一层级的替代承接者，不要同时调用。用户明确点名时尊重点名；未点名时按是否需要演讲者视图、观众同步和讲稿备注来选。

图示类需求单独交给 `diagram-design`：架构图、流程图、时序图、状态机、ER 图、泳道图、时间线、用户旅程、服务蓝图、数据图表、draw.io / Mermaid / PlantUML 等。它负责图的语义和结构，不替代页面视觉承接者；如果图需要嵌入 HTML 页面，先由 `diagram-design` 产出图，再由页面主承接者完成版式整合。不要把纯图示需求派给 `frontend-design` 或 `frontend-slides`。

文档、文章、笔记或 PRD 需要渲染成精排单页 HTML 时交给 `guizang-page-skill`。它负责 Markdown 到单文件 HTML 的内容保留、标注升格、TOC 和 PDF/长图导出；它不承接 PPT 演示，也不替代产品页面设计。若页面同时需要复杂交互或产品 UI，再由页面主承接者做后续改造。



| | 营销向<br>落地页/作品集/官网/活动页 | 产品向<br>dashboard/后台/表单/设置/多步流程 | 信息型长页<br>调研报告/选购对比/攻略指南 | 单组件<br>按钮/卡片/弹层 |
|---|---|---|---|---|
| **从零新建** | `design-taste-frontend` | `ui-ux-pro-max` | `ui-ux-pro-max`，图表交 `dataviz` | `frontend-design` |
| **改进已有** | `impeccable` | `impeccable` | `impeccable` layout，图表交 `dataviz` | `emil-design-eng` |
| **只评审不改** | `impeccable` critique | `impeccable` audit | `impeccable` critique | `emil-design-eng` |
| **纯动效/微交互** | `emil-design-eng` | `emil-design-eng` | `emil-design-eng` | `emil-design-eng` |

「信息型长页」以前没有单独一列，只能被塞进「单文件 demo」走 `frontend-design`，导致报告类页面几乎全由同一个承接者做。不要再把报告、对比、指南归到单组件。

### 覆盖规则（优先级高于上表）

- **没有视觉方向**：需求里没有任何风格线索时，由 `qiaomu-design` 定方向。
  - 营销页、品牌页，或用户说「出几个方案挑」：走风格试衣间，出 4 个小样让用户挑。
  - 报告、对比、指南这类页面：不打断用户，从 `qiaomu-design` 的设计系统库里**自动挑一个**，挑的时候要避开下面「防同质化」里列出的近期风格，在移交那一行写明选了哪个方向。
- **明确反 AI 味**：用户说「别一眼假」「不要 AI 味」，主承接者不变，移交时必须带上这句约束。
- **动效只是需求的一部分**：主承接者按上表走，做完再交 `emil-design-eng` 收动效。
- **页面里有图表、价格对比、参数对比**：图表部分必须先加载 `dataviz`，再写图表代码。环境里没有 `dataviz` 时，改用 `ui-ux-pro-max` 的图表规则。

## 承接者缺失时先安装

点名之后、移交之前，先确认承接者在当前 harness 里能加载（技能列表里有它，或者全局技能目录下有 `<name>/SKILL.md`）。没有就按下表安装，装完再移交。

| 调用名 | 仓库 | 仓库内路径 |
|---|---|---|
| `frontend-design` | https://github.com/anthropics/skills | `skills/frontend-design` |
| `ui-ux-pro-max` | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | `.claude/skills/ui-ux-pro-max` |
| `design-taste-frontend` | https://github.com/Leonxlnx/taste-skill | `skills/taste-skill` |
| `impeccable` | https://github.com/pbakaus/impeccable | `.claude/skills/impeccable` |
| `qiaomu-design` | https://github.com/joeseesun/qiaomu-design | 仓库根目录 |
| `emil-design-eng` | https://github.com/emilkowalski/skills | `skills/emil-design-eng` |

安装规则：

1. **先说一句再装**：「本机缺少 `{skill}`，从 `{仓库}` 安装到 `{目标目录}`」。用户反对就不装，改由 `impeccable` 承接；`impeccable` 也没有，就按本 skill 的执行要求直接做。
2. **有技能管理器就用管理器**（如 Skills Manager、`d-skills`、`skill-installer`），把来源登记成上面的 git 仓库和路径，方便以后更新。
3. **没有管理器就手动装**，目标是当前 harness 的全局技能目录（Claude Code 是 `~/.claude/skills/`，Codex 是 `~/.codex/skills/`，其他 harness 用各自的目录）：

   ```bash
   tmp=$(mktemp -d)
   git clone --depth 1 --filter=blob:none --sparse "<仓库>" "$tmp/repo"
   git -C "$tmp/repo" sparse-checkout set "<仓库内路径>"   # 仓库根目录时跳过这一步
   cp -R "$tmp/repo/<仓库内路径>" "<全局技能目录>/<调用名>"
   ```

   目标目录的文件夹名必须等于调用名，例如 `taste-skill` 要装成 `design-taste-frontend`。
4. **装完验证**：`<全局技能目录>/<调用名>/SKILL.md` 能读，且 frontmatter 的 `name` 等于调用名。新装的 skill 本会话可能还没进技能列表，这时直接读它的 `SKILL.md` 照做即可。
5. **只装本次点名的那 1～2 个**，不要一次装全套。
6. **`dataviz` 不在表里**：它是 Claude Code 内置 skill，没有公开仓库。当前环境没有它时不用安装，图表部分按 `ui-ux-pro-max` 的图表规则（`charts.csv`）做。

## 移交后的执行要求（承接者必须做到）

### 1. 把 skill 读完再动手

- 承接者的 `SKILL.md` 必须读完，不能只读开头。
- `SKILL.md` 里指名要读的 `reference/` 文件，与本次任务相关的也要读完。
- 只读了前几十行就按自己的习惯写，等于没调用这个 skill。这是页面同质化的头号原因。

### 2. 先出设计简报，再写代码

动手前用 5 行写清楚，并在回复里给用户看：

1. **方向**：一个具体的风格方向，例如「光学检测报告」「户外杂志」「瑞士网格」，不能写「简洁现代」这种空话。
2. **字体**：标题和正文分别用什么，为什么。
3. **配色**：底色、文字色、一个强调色，以及颜色是否承载数据含义。
4. **版式**：栅格、密度、对齐方式。
5. **记忆点**：这一页唯一的标志性元素，最好就是最关键的那张对比图。

### 3. 防同质化

- **动手前先看近期产物**：在当前项目目录和同主题目录里找最近 5 份 HTML，各看一眼标题、配色、字体和页面结构。
- **新页面至少在 3 个维度上和它们不同**：底色、标题字体、强调色、版式结构、记忆点元素。
- **以下是已经被用滥的默认组合，没有明确理由不要再用**：
  - 暖米白或纸色底，配宋体、衬线的两行大标题，第一行用逗号断开，比如「去崇礼，／滑过新年。」
  - 森林绿或墨绿的大色块，或者芥末黄的「结论」框
  - 小号、加大字距的 eyebrow 标签，加上「01 ·」这种章节编号
  - 满屏的圆角胶囊标签，以及「＋优点／－缺点」列表
  - 柔和阴影的卡片网格，章节之间用浅色底色交替分隔
  - 固定的页面结构：大标题 → 先说结论 → 逐款卡片 → 参数总表 → 到店清单 → 来源

### 4. 对比类页面必须讲清楚

- **决定性变量放第一屏**：先用一张图或一张表回答「哪个能满足硬要求、要花多少钱」，不要先放大段介绍。
- **先筛必须项，再比加分项**：必须项用「过／不过」展示，不过的直接淘汰或者弱化显示。加分项再分开比较。
- **能画成图的数字就画成图**：价格、透光率、重量、评分范围这类数值，用条形、刻度轴或区间来表示，不要只写在文字里。
- **同一列只用一种单位**：数字右对齐，用 tabular 数字。只突出各款之间的差异，所有款都一样的属性合并成一句说明，不要每行重复。
- **不要编评分**：没有实测依据，就不要打 1～5 分。改用可核实的参数，或者直接引用原文。
- **每个价格和参数都要有来源和采集日期**，查不到的标成「待核实」，不要猜。

### 5. 事实交叉核对

- 同一主题以前有报告的，动手前把旧报告里的关键结论（推荐款、价格、链接、参数）拿来和本次数据逐条对照。
- 两边有冲突的，先查清楚再写，不能把相互矛盾的结论交给用户。

### 6. 交付前验证

- 在浏览器里截三张图：桌面宽度、约 390px 的手机宽度、深色模式。
- 检查：图片全部能加载，没有横向滚动，交互能用，内联脚本语法正确。
- 拿截图和近期产物放在一起看，如果一眼看上去还是同一个模板，就回到第 3 条重做。

## 关键陷阱

- **`taste-skill` 的调用名是 `design-taste-frontend`**，不是目录名。写错了不会被加载。
- **`design-taste-frontend` 明确不接产品向界面和数据表格**。报告和对比页也不要派给它。
- **`impeccable` 要带子命令才有效**：`critique` `audit` `polish` `bolder` `quieter` `animate` `colorize` `typeset` `layout` `harden` `onboard` `distill` `shape`。用户说的动词直接对应子命令。
- **`dataviz` 是独立 skill**：凡是图表、刻度、迷你图、KPI 数字，写代码前先加载它。没有它时按「承接者缺失时先安装」第 6 条兜底。

## 承接者的一句话画像

| Skill | 擅长 | 别派给它 |
|---|---|---|
| `frontend-design` | 地基。动手前先锁视觉方向，黑名单最硬 | 大型多页产品、长篇报告 |
| `ui-ux-pro-max` | 带检索脚本的设计数据库：51 种在用风格、194 套调色板、74 组字体搭配、25 种图表规则，兼顾信息架构、设计令牌、可访问性 | 纯动效打磨 |
| `design-taste-frontend` | 反模板落地页。三个旋钮：设计方差、动画强度、信息密度 | dashboard、数据表格、报告 |
| `impeccable` | 23 个子命令，自带检测脚本。改进和评审最全面 | 「从零给我个惊艳落地页」 |
| `qiaomu-design` | 风格试衣间，58 个真实站点的设计系统 | 方向已定、只差实现 |
| `emil-design-eng` | 动效决策、spring、手势、性能、组件手感 | 整站从零搭建 |
| `guizang-ppt-skill` | 电子杂志 / Swiss 风格网页 PPT，演讲者视图与观众同步 | 普通产品页面、需要高密度表格的报告 |
| `frontend-slides` | 零依赖、固定 16:9、动画丰富的网页演示文稿，也支持 PPT/PPTX 转网页 | 普通落地页和产品 UI |
| `diagram-design` | 结构图、流程图、架构图、数据图表和多种图示格式 | 普通页面排版、完整演讲 deck |
| `guizang-page-skill` | Markdown / 文档 / PRD 的精排单页 HTML，支持忠实与解释模式、TOC、PDF/长图导出 | PPT、复杂产品交互、社交卡片 |

## 输出格式

移交前只说一行，然后立刻调用：

> 🎯 判定：{任务性质} × {界面性质} → 交给 `{skill}`{ 子命令}{，随后 `{skill2}`}{；方向：{风格方向}}

例：

> 🎯 判定：改进已有 × 产品向 → 交给 `impeccable` audit
> 🎯 判定：从零新建 × 营销向，方向未定 → 先 `qiaomu-design` 出小样，随后 `design-taste-frontend` 落地
> 🎯 判定：改进已有 × 信息型长页 → 交给 `impeccable` layout，图表交 `dataviz`；方向：光学检测报告
