---
name: ai-writing:trend-analysis
description: 分析AI领域热点趋势，从多个数据源（GitHub、Hacker News、Reddit、知乎、技术文档）搜索资料，为用户提供3-5个热点方向选择。当用户需要进行热点分析或寻找写作灵感时使用。
---

## 工作流程

### 1. 读取项目状态

找到当前项目并读取state.json获取project_name。

### 2. 综合搜索

使用多个数据源搜索，**重点关注特定平台**：

- **GitHub**: `site:github.com trending AI {关键词}`
- **Hacker News**: `site:news.ycombinator.com {关键词} AI`
- **Reddit AI**: `site:reddit.com/r/MachineLearning {关键词}`
- **知乎**: `site:zhihu.com AI {关键词}`
- **技术文档**: 使用Context7查询相关框架的最新文档
- **通用搜索**: `{关键词} AI 2024 2025 latest trends`

### 3. 提炼热点

从搜索结果提炼3-5个热点方向，每个包括：
- 标题、来源、热度（⭐1-5）、价值说明

**评估标准**：信息新鲜度、讨论热度、实用价值、技术深度、差异化

### 4. 生成报告

写入`01-trend-analysis.md`，包含搜索摘要、热点方向、推荐。

### 5. 更新状态

更新state.json的current_stage为"topic-generation"。

### 6. 引导用户

显示热点列表，提示用户选择，并引导运行`/ai-writing:topic-generation`

## 实现要点

- 并行搜索多个数据源
- 标注信息来源平台
- 优先展示近3个月内容
- 至少提供3个热点方向
