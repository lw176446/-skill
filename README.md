# Competitive Analysis Skill

[English](#english) | [中文](#中文)

> AI 驱动的竞品分析系统 —— 一个会规划、会汇报、会停下来等你确认的竞品分析伙伴，而不是一个闷头输出的报告生成器。
>
> An AI-driven competitive analysis system — a research partner that plans, reports progress, and pauses for your confirmation, rather than a black-box report generator.

---

<a id="中文"></a>

## 中文

一个面向设计师 / 用户研究员 / 产品经理的 [Claude Code Skill](https://docs.claude.com/en/docs/claude-code)，覆盖竞品分析全流程：**规划 → 搜集 → 洞察 → 可视化交付**。

### 为什么做这个 Skill

直接让 AI"帮我分析竞品"，通常会得到三类问题：

- **目标模糊就开跑**：没搞清楚你要做什么决策，产出一堆没有指向性的功能罗列
- **信息不可信**：数据没有来源、截图张冠李戴，甚至编造功能细节
- **过程黑盒**：跑十分钟不说话，最后甩给你一份你没法插手方向的报告

这个 Skill 的设计原则正好相反：

| 原则 | 做法 |
|------|------|
| **决策导向** | Stage 1 强制 Interactive Mode，先问清"这次分析要帮你做什么决策"，复述确认后才动手 |
| **事实可追溯** | 关键数据必须标注来源链接；无法验证的标「⚠️ 待核查」，绝不编造；所有入库截图经多模态视觉验证，拒绝用 Logo 图、媒体配图凑数 |
| **人在回路** | 全流程 10 个 `⏸ 等待确认` 检查点，每个关键分叉必须停下等用户决策，禁止自动连续推进 |
| **过程透明** | 每完成一个竞品汇报一次进度；每次回复末尾附「当前阶段 / 已完成 / 下一步」，多轮对话不迷路 |

### 核心能力

```
Stage 1 规划 → Stage 2 搜集 → Stage 3 分析（MD 报告） → [可选] Stage 4 可视化（HTML）
```

- **Stage 1 · 分析规划**：多轮引导明确目标 / 竞品名单 / 核心场景 / 分析维度，生成分析规划并存档
- **Stage 2 · 信息搜集**：多源交叉搜集（官方资料 > 权威评测 > UGC），支持 YouTube 视频解析、浏览器截图采集、链接下钻；图文必备 + 视觉验证
- **Stage 3 · 洞察分析**：体验地图、模式识别、SWOT、差距矩阵；每条洞察满足「证据 → 分析 → 建议」三要素闭环
- **Stage 4 · 可视化报告**（可选）：生成多页 HTML 报告，5 种骨架类型（UX 旅程 / PM 功能全景 / UI 设计语言 / Tech 能力架构 / Strategy 竞争格局）× 10 种表达模式，支持 Snap Scroll、双层导航、多端 Mockup 变体

#### 专家视角按需切换

分析中根据当前维度切换视角，不同时激活所有角色：

| 视角 | 聚焦 |
|------|------|
| PM | 功能范围、用户价值、商业模式、定价 |
| UX | 任务流、信息架构、交互模式、可用性 |
| UI | 视觉系统、组件设计、动效、品牌表达 |
| Tech | 技术架构、性能、API、集成能力 |
| Strategy | 市场定位、竞争格局、差异化方向 |

#### 长期资产沉淀

不止做一次性分析。`tracking/` 沉淀竞品跟踪表，`context/` 积累业务背景，`materials/` 留存可追溯素材 —— 下次分析可以直接 `continue` 接着上次的进度做。

### 快速开始

#### 安装

```bash
# 将 skill 复制到你的项目
cp -r competitive-analysis <your-project>/.claude/skills/

# 或安装为全局个人 skill
cp -r competitive-analysis ~/.claude/skills/
```

#### 使用

在 Claude Code 中直接说出你的意图即可触发：

```
# 完整流程（推荐首次使用）
帮我做一次竞品分析

# 带初步目标新建
/competitive-analysis new Figma设计转代码工具

# 继续历史项目
/competitive-analysis continue figma-d2c

# 对已有报告生成可视化版本
/competitive-analysis visualize figma-d2c

# 快速查询（不建档、不生成报告）
/competitive-analysis query Framer最新定价
```

#### 典型对话流程

```
你：帮我分析 Figma 设计转代码赛道的竞品

AI：这次竞品分析最终要帮你做什么决策？
    比如：功能优先级规划、体验优化、市场摸底、还是找设计灵感？

你：我们在评估要不要做 D2C 功能，想知道现有玩家的能力边界

AI：好的，我理解你的目标是：评估 D2C 功能立项可行性，
    产出应该是各家能力边界对比 + 机会点建议，对吗？
    ⏸ 等待确认

……（确认名单 → 确认维度 → 批准规划 → 搜集 → 分析 → 报告）
```

### 目录结构

```
competitive-analysis/
├── SKILL.md                        # 入口：流程定义、交互规则、意图路由
├── references/                     # 方法论文档（按需加载）
│   ├── research-methodology.md     # 搜索策略与信息搜集方法论
│   ├── analysis-frameworks.md      # 分析框架与洞察提炼（含用户旅程 4 行结构）
│   ├── visualization-framework.md  # 可视化报告框架（骨架类型、设计系统、Mockup）
│   ├── verification-protocol.md    # 事实核查与减少幻觉协议
│   └── image-acquisition-notes.md  # 图片获取与视觉验证经验
├── assets/
│   ├── report-template.md          # 分析报告模板
│   └── tracking-template.md        # 竞品跟踪表模板
├── context/                        # 业务背景（按 _template.md 创建，持续积累）
├── tracking/                       # 竞品跟踪表（长期资产）
├── materials/                      # 搜集素材（截图 / 来源链接 / 视频摘要）
└── reports/                        # 输出：MD 报告 + HTML 可视化报告
```

### 设计细节

几个在实际使用中打磨出来的机制：

- **图文一致性视觉验证**：所有截图入库前经多模态判定"是不是该产品该功能的真实 UI"，连续 3 次不合格则记入 `failed-links.md` 交由用户决策，杜绝配图造假
- **可视化前置硬性检查**：Stage 4 开始前按骨架类型检查 Stage 3 产物是否齐备，缺项先回补，不硬上
- **信息缺口不跳过**：找不到关键信息时给出「跳过并标注 / 换替代来源 / 用户直接提供」三个选项，由用户决策
- **报告带版本管理**：`reports/{project}-{date}-v{N}.md`，同项目修订递增版本号

### 环境要求

- [Claude Code](https://docs.claude.com/en/docs/claude-code)
- 联网搜索能力（Stage 2 信息搜集）
- 浏览器工具（可选，用于截图采集与链接下钻）
- YouTube 视频解析（可选，可搭配 YouTube 字幕解析类 skill 使用）

### 输出语言

默认中文。所有用户交互与报告产出为中文。流程本身与语言无关，如需英文产出，在会话开始时说明即可。

---

<a id="english"></a>

## English

A [Claude Code Skill](https://docs.claude.com/en/docs/claude-code) built for designers, UX researchers, and product managers. It covers the full competitive analysis pipeline: **Planning → Research → Insights → Visual Delivery**.

### Why This Skill

Ask an AI to "analyze my competitors" and you typically get three problems:

- **It starts before understanding the goal**: without knowing what decision you're trying to make, it produces a directionless feature dump
- **The information can't be trusted**: no sources for data, mismatched screenshots, sometimes fabricated feature details
- **The process is a black box**: it runs silently for ten minutes, then hands you a report whose direction you never had a chance to steer

This skill is designed around the opposite principles:

| Principle | How |
|-----------|-----|
| **Decision-driven** | Stage 1 enforces an Interactive Mode: it first asks "what decision should this analysis support?", restates its understanding, and only proceeds after your confirmation |
| **Traceable facts** | Key data must carry source links; anything unverifiable is flagged "⚠️ needs verification" — never fabricated. Every screenshot passes multimodal visual verification before use; logos, press images, and stock illustrations are rejected |
| **Human-in-the-loop** | 10 mandatory `⏸ awaiting confirmation` checkpoints across the pipeline. At every critical fork, it stops and waits for your decision — no auto-advancing |
| **Transparent process** | Progress report after each competitor is researched; every reply ends with a "Current Stage / Done / Next" footer so you never get lost in long conversations |

### Core Capabilities

```
Stage 1 Plan → Stage 2 Research → Stage 3 Analyze (MD report) → [Optional] Stage 4 Visualize (HTML)
```

- **Stage 1 · Planning**: multi-turn guidance to clarify goals / competitor list / key scenarios / analysis dimensions, producing an approved plan that gets archived
- **Stage 2 · Research**: multi-source collection (official docs > authoritative reviews > UGC), with YouTube video parsing, browser screenshot capture, and link drill-down; text + visuals required, all images visually verified
- **Stage 3 · Insights**: journey mapping, pattern recognition, SWOT, gap matrices; every insight closes the loop of "Evidence → Analysis → Recommendation"
- **Stage 4 · Visual Report** (optional): multi-page HTML reports with 5 skeleton types (UX Journey / PM Feature Landscape / UI Design Language / Tech Architecture / Strategy Positioning) × 10 expression patterns, featuring snap-scroll, dual-layer navigation, and device mockup variants

#### Expert Perspectives, Switched On Demand

The analysis switches perspectives based on the current dimension — not all roles are active at once:

| Perspective | Focus |
|-------------|-------|
| PM | Feature scope, user value, business model, pricing |
| UX | Task flows, information architecture, interaction patterns, usability |
| UI | Visual systems, component design, motion, brand expression |
| Tech | Architecture, performance, APIs, integration capabilities |
| Strategy | Market positioning, competitive landscape, differentiation |

#### Long-Term Asset Accumulation

This isn't one-off analysis. `tracking/` accumulates competitor tracking tables, `context/` builds up business background, and `materials/` preserves traceable evidence — so your next analysis can simply `continue` from where the last one ended.

### Quick Start

#### Installation

```bash
# Copy the skill into your project
cp -r competitive-analysis <your-project>/.claude/skills/

# Or install as a global personal skill
cp -r competitive-analysis ~/.claude/skills/
```

#### Usage

Just state your intent in Claude Code:

```
# Full pipeline (recommended for first use)
Help me run a competitive analysis

# Start a new project with an initial goal
/competitive-analysis new Figma design-to-code tools

# Continue a previous project
/competitive-analysis continue figma-d2c

# Generate a visual report from an existing analysis
/competitive-analysis visualize figma-d2c

# Quick lookup (no tracking files, no report generated)
/competitive-analysis query Framer latest pricing
```

#### A Typical Conversation

```
You: Analyze competitors in the Figma design-to-code space

AI:  What decision should this analysis ultimately support?
     e.g. feature prioritization, UX optimization, market landscape
     scan, or design inspiration?

You: We're evaluating whether to build a D2C feature and want to
     understand the capability boundaries of existing players

AI:  Got it. My understanding: evaluate the feasibility of a D2C
     feature, delivering a capability-boundary comparison plus
     opportunity recommendations. Correct?
     ⏸ Awaiting confirmation

...(confirm competitor list → confirm dimensions → approve plan →
   research → analysis → report)
```

### Directory Structure

```
competitive-analysis/
├── SKILL.md                        # Entry point: pipeline, interaction rules, intent routing
├── references/                     # Methodology docs (loaded on demand)
│   ├── research-methodology.md     # Search strategy & research methodology
│   ├── analysis-frameworks.md      # Analysis frameworks & insight distillation
│   ├── visualization-framework.md  # Visual report framework (skeletons, design system, mockups)
│   ├── verification-protocol.md    # Fact-checking & hallucination-reduction protocol
│   └── image-acquisition-notes.md  # Image acquisition & visual verification notes
├── assets/
│   ├── report-template.md          # Analysis report template
│   └── tracking-template.md        # Competitor tracking table template
├── context/                        # Business background (created per _template.md, grows over time)
├── tracking/                       # Competitor tracking tables (long-term assets)
├── materials/                      # Collected evidence (screenshots / source links / video summaries)
└── reports/                        # Output: MD reports + HTML visual reports
```

### Design Details

A few mechanisms refined through real-world use:

- **Image-text consistency verification**: every screenshot is checked by multimodal judgment — "is this the real UI of product X's feature Y?" — before entering the library. Three consecutive failures for the same target get logged to `failed-links.md` and escalated to the user. No faked visuals
- **Hard preflight checks before visualization**: Stage 4 verifies that the required Stage 3 outputs exist for the chosen skeleton type; missing items are backfilled first — no forcing through
- **Information gaps are never skipped**: when key information can't be found, the skill presents three options — skip with annotation / try an alternative source / user provides it directly — and lets you decide
- **Versioned reports**: `reports/{project}-{date}-v{N}.md`, with version numbers incremented on revision

### Requirements

- [Claude Code](https://docs.claude.com/en/docs/claude-code)
- Web search capability (for Stage 2 research)
- Browser tools (optional, for screenshot capture and link drill-down)
- YouTube video parsing (optional, pairs well with a YouTube subtitle-parsing skill)

### Output Language

Chinese by default — all user-facing interactions and reports are in Chinese. The pipeline itself is language-agnostic: if you'd like English output, simply say so at the start of a session.

---

## License

MIT

## Contributing / 贡献

Issues and PRs are welcome. If you hit friction in the workflow or have ideas for new expression patterns, feel free to open an issue.

欢迎提 Issue 和 PR。如果你在使用中遇到了流程卡点或有新的表达模式想法，也欢迎在 Issue 里讨论。

