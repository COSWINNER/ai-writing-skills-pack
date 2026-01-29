# 基础类型配置

## 通用配置结构

所有文章类型共享的基础配置结构。

## 元信息字段
- article_type: 文章类型
- article_subtype: 子类型（可选）
- target_audience: 目标读者
- estimated_word_count: 预计字数
- core_value: 核心价值主张

## 对话配置
- dialogue_rounds: 对话轮次定义
- mode_preference: quick | deep
- question_style: 引导式 | 选择式

## 草稿结构字段
- core_points: 核心观点列表
- chapter_structure: 章节结构
- supplement_requirements: 补充要求
  - code_examples: 代码示例需求
  - data_support: 数据支撑需求
  - comparison_analysis: 对比分析需求
  - best_practices: 最佳实践需求
  - faq: FAQ需求

## 状态字段
- current_stage: 当前阶段
- workflow_mode: 工作流模式
