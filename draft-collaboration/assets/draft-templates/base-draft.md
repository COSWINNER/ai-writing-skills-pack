# {{title}}

## 元信息

- **文章类型**: {{article_type}}
- **目标读者**: {{target_audience}}
- **预计字数**: {{estimated_word_count}}
- **核心价值**: {{core_value}}
- **创建时间**: {{created_at}}

## 核心观点

{{#each core_points}}
### {{@index}}. {{point}}
- **章节对应**: {{chapter}}
- **论证方式**: {{argumentation}}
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

{{/each}}

## 补充要求

### 代码示例
{{#if code_examples_needed}}
- 需要代码示例
- 预计数量: {{code_example_count}}
- 涉及技术: {{technologies}}
{{else}}
- 不需要代码示例
{{/if}}

### 数据支撑
{{#if data_support_needed}}
- 需要数据支撑
- 数据类型: {{data_types}}
{{else}}
- 不需要数据支撑
{{/if}}

### 对比分析
{{#if comparison_needed}}
- 需要对比分析
- 对比对象: {{comparison_objects}}
{{else}}
- 不需要对比分析
{{/if}}

### 最佳实践
{{#if best_practices_needed}}
- 需要最佳实践总结
- 关注点: {{practice_focus}}
{{else}}
- 不需要最佳实践
{{/if}}

### FAQ
{{#if faq_needed}}
- 需要FAQ
- 预计问题数: {{faq_count}}
{{else}}
- 不需要FAQ
{{/if}}

## 参考资料

{{#each references}}
- [{{title}}]({{url}})
{{/each}}
