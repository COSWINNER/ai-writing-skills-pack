# {{title}}

## 元信息

- **文章类型**: {{article_type}} (教程类)
- **目标读者**: {{target_audience}}
- **技术背景**: {{technical_background}}
- **预计字数**: {{estimated_word_count}}
- **核心价值**: {{core_value}}
- **交互式操作**: {{interactive_mode}}

## 前置准备

{{#each preparation_items}}
### {{name}}
- **目的**: {{purpose}}
- **操作步骤**: {{steps}}
- **验证方法**: {{verification}}
- **预期结果**: {{expected_output}}
{{/each}}

## 核心观点

{{#each core_points}}
### {{@index}}. {{point}}
- **章节对应**: {{chapter}}
- **论证方式**: {{argumentation}}
{{/each}}

## 实战案例

**案例名称**: {{case_name}}
**案例描述**: {{case_description}}
**技术栈**: {{#each tech_stack}}{{this}}{{#unless @last}}, {{/unless}}{{/each}}
**复杂度**: {{complexity}}

### 案例概述
{{case_overview}}

### 预期结果
{{expected_outcome}}

## 操作流程

{{#each operation_steps}}
### 步骤{{@index}}: {{title}}

**操作指令**: {{instruction}}

**详细说明**:
{{detailed_instructions}}

**验证检查点**:
- 验证方法: {{verification_point.method}}
- 预期输出: {{verification_point.expected}}

**常见问题**:
{{#each common_issues}}
- **问题**: {{issue}}
- **解决**: {{solution}}
{{/each}}

{{/each}}

## 文章结构

{{#each chapters}}
### 第{{@index}}章：{{title}}

**核心观点**: {{core_point}}

**论证方式**: {{argumentation_method}}

**内容需求**:
{{#each content_requirements}}
- {{this}}
{{/each}}

**技术深度**: {{technical_depth}}

**预计字数**: {{estimated_words}}

**代码示例**: {{code_examples}}

**截图需求**: {{screenshots}}

{{/each}}

## 补充要求

### 代码示例
- 需要代码示例: {{code_examples_needed}}
- 预计数量: {{code_example_count}}

### 常见问题（FAQ）
- 需要FAQ: {{faq_needed}}
- 预计问题数: {{faq_count}}

### 最佳实践
- 需要最佳实践: {{best_practices_needed}}
- 关注点: {{practice_focus}}

### 避坑指南
- 需要避坑指南: {{pitfall_guide_needed}}
- 常见坑点: {{common_pitfalls}}

## 参考资料

{{#each references}}
- [{{title}}]({{url}})
{{/each}}

## 交互式操作记录

{{#if interactive_mode}}
{{#each operation_records}}
### 操作{{@index}}: {{operation_name}}
- **时间**: {{timestamp}}
- **状态**: {{status}}
- **结果**: {{result}}
- **备注**: {{notes}}
{{/each}}
{{/if}}
