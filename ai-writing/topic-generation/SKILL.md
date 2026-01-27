---
name: ai-writing:topic-generation
description: 根据选定的热点方向深度搜索资料，生成3-5个具体选题方案，每个选题包含标题、描述、价值说明、目标读者、内容要点和参考资料。当用户需要将热点细化为具体选题时使用。
---

## 工作流程

### 1. 读取项目状态和热点分析

读取state.json和01-trend-analysis.md。

### 2. 深度搜索选定热点

- **技术文档**: 使用Context7查询框架的核心概念、最新特性、使用场景
- **实战案例**: `site:github.com {热点} example tutorial`
- **技术对比**: `{热点} vs comparison 对比`
- **问题痛点**: `site:stackoverflow.com {热点}` 和 `site:github.com {热点} issues`
- **最新动态**: `{热点} 2025 latest news update`

### 3. 分析切入角度

分析从哪些角度切入：实战教程型、技术对比型、深度解析型、最佳实践型、问题解决型、趋势分析型

### 4. 生成选题方案

生成3-5个选题，每个包括：
- 标题、类型、描述、价值、目标读者、内容要点、参考资料

**选题质量标准**：明确的读者、具体范围、实用价值、充足素材、差异化

### 5. 生成报告

写入`02-topics.md`，包含搜索摘要、选题方案、推荐。

### 6. 更新状态

更新state.json的current_stage为"draft-collaboration"。

### 7. 引导用户

显示选题列表，提示用户选择，并引导运行`/ai-writing:draft-collaboration`

## 实现要点

- 选题要SMART：具体、可衡量、可达成、相关、有时效
- 标题技巧：数字化、场景化、对比化、问题化、结果化
- 至少提供3个高质量选题
