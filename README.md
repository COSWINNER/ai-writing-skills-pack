# AI Writing Skill Pack — doc-skill

一套基于 Claude AI 的**技术文章写作全流程自动化技能包**，通过 9 个相互协作的 Skill 模块，将一篇技术文章的生产过程系统化、标准化，覆盖从热点捕捉到最终配图规划的完整链路。

---

## 功能概览

```
热点分析 → 选题生成 → 草稿共创 → 正文编写 → 标题编写 → 内容审查 → 读者测试 → 配图规划
```

| 技能模块 | Skill 指令 | 功能说明 |
|---------|-----------|---------|
| 项目管理 | `/ai-writing:start` | 创建/管理写作项目，初始化环境 |
| 热点分析 | `/ai-writing:trend-analysis` | 分析 AI 领域热点，输出趋势报告 |
| 选题生成 | `/ai-writing:topic-generation` | 深度搜索，生成 3-5 个完整选题方案 |
| 草稿共创 | `/ai-writing:draft-collaboration` | 交互式对话，形成文章骨架草稿 |
| 正文编写 | `/ai-writing:content-writing` | 将骨架扩写为完整正文 |
| 标题编写 | `/ai-writing:title-writing` | 基于公式库生成高质量标题 |
| 内容审查 | `/ai-writing:content-review` | 两轮审查：事实核查 + 可读性优化 |
| 读者测试 | `/ai-writing:reader-testing` | 模拟真实读者，发现信息盲点 |
| 配图规划 | `/ai-writing:image-placeholder` | 智能识别插图位置，生成占位描述 |

---

## 快速开始

### 第一步：初始化写作环境

```
/ai-writing:start
```

首次运行时会自动创建以下目录结构：

```
ai-writing/
├── config/
│   ├── writing-style.md        # 写作风格配置
│   ├── review-standards.md     # 审查标准配置
│   ├── title-formulas.md       # 标题公式库
│   └── citation-validation.md  # 引用验证规范
└── projects/
    └── {YYYY-MM-DD-项目名}/
        ├── state.json           # 项目进度状态
        ├── 01-trend-analysis.md
        ├── 02-topics.md
        ├── 03-draft.md
        └── 04-content.md
```

### 第二步：选择工作流模式

| 模式 | 适用场景 | 流程说明 |
|-----|---------|---------|
| **完整流程**（推荐） | 新手，需要完整指导 | 热点分析 → 全部 8 个阶段 |
| **快速流程** | 已有明确主题方向 | 跳过热点分析，直接从选题开始 |
| **自由模式** | 熟练用户，非标准需求 | 不追踪进度，随时跳转任意技能 |

### 第三步：按顺序执行各技能

每个技能完成后会自动更新 `state.json` 进度，并提示下一步操作。

---

## 技能模块详解

### `start` — 项目入口

- 初始化写作环境（首次使用）
- 创建新写作项目（自动生成日期前缀目录名）
- 列出和继续现有项目
- 可视化进度追踪：`[✓ 热点分析] [✓ 选题生成] [→ 草稿共创] ...`

### `trend-analysis` — 热点分析

从 GitHub、Hacker News、Reddit、知乎等渠道扫描 AI 领域动态，输出 3-5 个带热度评分的方向供选题参考，结果保存为 `01-trend-analysis.md`。

### `topic-generation` — 选题生成

基于热点分析或用户指定方向，深度搜索后生成完整选题方案，包含：
- 2-3 个候选标题（标注公式类型）
- 文章价值说明与目标读者
- 内容要点与参考资料

结果保存为 `02-topics.md`。

### `draft-collaboration` — 草稿共创

通过多轮交互式对话形成文章骨架。支持 **6 种文章类型**，各有专属对话流程：

| 类型 | 对话重点 |
|-----|---------|
| `tutorial` 实战教程型 | 前置准备 → 操作流程 → 实战案例 → 章节细化 |
| `review` 工具测评型 | 测评对象 → 测评框架 → 对比目标 → 测试方案 |
| `comparison` 技术对比型 | 对比维度 → 横向对比 → 场景匹配 |
| `analysis` 深度解析型 | 核心命题 → 论证结构 → 论据支撑 |
| `practice` 最佳实践型 | 实践场景 → 经验提炼 → 避坑指南 |
| `recommendation` 好物推荐型 | 推荐标准 → 入选理由 → 使用建议 |

支持**快速模式**（3-5 轮）和**深度模式**（8-15 轮），结果保存为 `03-draft.md`。

### `content-writing` — 正文编写

将草稿骨架扩写为完整正文，调用 Context7 查询最新 API 文档和代码示例，严格遵循 **H-B-I-A 写作模型**：

- **H (Hook)** — 场景钩子：具体场景 + 强烈情绪反应
- **B (Bridge)** — 对话桥梁：预判质疑 + 颠覆反转
- **I (Insight)** — 核心洞察：清晰编号 + 观点表述
- **A (Action)** — 行动指南：下一步可执行指令

结果保存为 `04-content.md`。

### `title-writing` — 标题编写

基于完整正文分析核心观点和关键词，从 5 类标题公式库生成 6-8 个候选标题，用户交互确认后更新到文章中：

- 工具测评型、方法论型、热点结合型、反共识型、经验复盘型

### `content-review` — 内容审查

两轮审查机制：

1. **第一轮**：引用 URL 可访问性验证 + 数据事实核查 + 逻辑一致性检查
2. **第二轮**：可读性优化 + AI 味清理 + 最终润色

### `reader-testing` — 读者测试

生成 5-10 个模拟读者问题，通过 sub-agent 进行文章验证，按严重程度（严重/中等/轻微）输出改进建议，帮助发现作者视角盲点。

### `image-placeholder` — 配图规划

对正文中每个段落按 4 个维度评分，智能判断是否需要配图：

- 视觉化程度（权重 40%）
- 信息冗余度（权重 30%）
- 情感冲击需求（权重 20%）
- 文章节奏（权重 10%）

评分 ≥7 生成「替图」，4-6 生成「配图」，<4 则不需要图，输出 Markdown 图片占位符。

---

## 项目结构

```
doc-skill/
├── start/                          # 项目入口技能
│   ├── SKILL.md
│   └── references/
│       ├── writing-style.md        # H-B-I-A 写作风格配置
│       ├── review-standards.md     # 各类型审查严格度配置
│       ├── title-formulas.md       # 标题公式库
│       └── state-template.json     # 项目状态模板
├── trend-analysis/SKILL.md
├── topic-generation/SKILL.md
├── draft-collaboration/
│   ├── SKILL.md
│   ├── references/
│   │   └── types/                  # 6 种文章类型配置
│   │       ├── _base.md
│   │       ├── _type-registry.md
│   │       ├── tutorial.md
│   │       ├── review.md
│   │       ├── comparison.md
│   │       ├── analysis.md
│   │       ├── practice.md
│   │       └── recommendation.md
│   └── assets/
│       └── draft-templates/        # 6 种类型草稿模板
│           ├── base-draft.md
│           ├── tutorial-draft.md
│           ├── review-draft.md
│           ├── comparison-draft.md
│           ├── analysis-draft.md
│           ├── practice-draft.md
│           └── recommendation-draft.md
├── content-writing/SKILL.md
├── title-writing/SKILL.md
├── content-review/
│   ├── SKILL.md
│   └── references/
│       └── citation-validation.md  # 引用验证规范
├── reader-testing/SKILL.md
└── image-placeholder/SKILL.md
```

---

## 技术说明

本技能包基于 **Claude AI Skill** 机制构建，所有技能以 Markdown 格式定义，通过 `name` 字段注册为可调用指令。

**依赖工具**：

- `Context7` — 查询最新 API 文档和代码示例
- `WebReader` / `WebSearch` — 热点分析和引用验证
- `AskUserQuestion` — 多轮交互式用户引导
- `Bash` / `Read` / `Write` / `Edit` — 文件和状态管理

**状态管理**：每个项目使用独立的 `state.json` 追踪当前阶段、文章类型、目标读者、引用统计等信息，支持随时中断和继续。
