---
name: ai-writing:start
description: 创建或管理AI写作项目，初始化项目结构，引导用户开始写作流程。当用户想要开始新的AI技术文章写作项目，或继续现有项目时使用此skill。
---

检查是否已有ai-writing目录和项目，根据情况执行相应操作。

## 场景判断

**首次使用**：创建完整的目录结构和配置文件
**继续现有项目**：列出项目，让用户选择
**创建新项目**：询问主题，创建项目目录和state.json

## 首次使用初始化

创建结构：
```
ai-writing/
  config/
    writing-style.md
    review-standards.md
  projects/
```

配置文件模板见references/config-templates.md。

## 创建新项目

1. 询问项目主题（一句话描述）
2. 生成项目目录名：`YYYY-MM-DD-主题关键词`
3. 创建项目目录
4. 初始化state.json（模板见references/state-template.json）

## 继续现有项目

1. 读取项目的state.json
2. 显示项目信息和当前进度
3. 根据current_stage提示下一步skill

进度可视化：
```
当前项目: {project_name}
进度: [✓ 热点分析] [→ 草稿共创] [ 正文编写] [ 信息审查] [ 配图插入]
```

## 引导下一步

- trend-analysis: 运行 `/ai-writing:trend-analysis`
- topic-generation: 运行 `/ai-writing:topic-generation`
- draft-collaboration: 运行 `/ai-writing:draft-collaboration`
- content-writing: 运行 `/ai-writing:content-writing`
- content-review: 运行 `/ai-writing:content-review`
- image-placeholder: 运行 `/ai-writing:image-placeholder`
- completed: 项目已完成

## 实现要点

- 使用Bash检查和创建目录
- 使用Write创建配置文件和state.json
- 使用Read读取现有项目的state.json
- 使用AskUserQuestion与用户交互
