# {{title}}

## 元信息

- **文章类型**: {{article_type}} (好物推荐型)
- **目标读者**: {{target_audience}}
- **推荐类型**: {{recommendation_type}}
- **推荐数量**: {{recommendation_count}}
- **对话模式**: {{dialogue_mode}}
- **预计字数**: {{estimated_word_count}}
- **核心价值**: {{core_value}}

## 核心观点

{{#each core_points}}
### {{@index}}. {{point}}
- **章节对应**: {{chapter}}
- **论证方式**: {{argumentation}}
{{/each}}

## 快速导航

{{#each recommendations}}
{{@index}}. [{{name}}](#{{anchor}})
{{/each}}

## 推荐列表

{{#each recommendations}}
## {{@index}}. {{name}}

### 核心卖点
{{#each key_features}}
- {{this}}
{{/each}}

### 获取成本
- **类型**: {{acquisition_type}}
- **成本详情**: {{cost_description}}
- **获取门槛**: {{access_barrier}}
- **获取方式**: {{acquisition_method}}

### 适用人群与场景

**目标人群**:
{{target_audience}}

**最适合的场景**:
{{#each suitable_scenarios}}
- {{this}}
{{/each}}

**不适合的场景**:
{{#each unsuitable_scenarios}}
- {{this}}
{{/each}}

### 潜在缺点

{{#each drawbacks}}
#### {{drawback_title}}
- **缺点**: {{drawback}}
- **影响程度**: {{impact}}
- **应对措施**: {{mitigation}}
{{/each}}

### 注意事项

{{#each caveats}}
- {{this}}
{{/each}}

### 快速上手

{{getting_started_guide}}

{{#if learning_resources}}
### 学习资源
- **官方文档**: {{official_documentation}}
- **教程推荐**: {{tutorials}}
- **社区资源**: {{community_resources}}
{{/if}}

### 官方信息
- **官方网站**: {{official_website}}
- **GitHub**: {{github_repo}}
- **文档**: {{documentation}}
- **社区**: {{community}}

{{#if real_case}}
### 实际使用案例
**案例背景**: {{case_background}}

**使用场景**: {{usage_scenario}}

**使用效果**: {{usage_effect}}

**经验总结**: {{experience_summary}}
{{/if}}

---

{{/each}}

## 快速对比表

| 推荐项 | 类型 | 成本 | 难度 | 生态 | 最适合场景 | 主要优点 | 主要缺点 |
|--------|------|------|------|------|-----------|---------|---------|
{{#each recommendations}}
| [{{name}}](#{{anchor}}) | {{type}} | {{cost}} | {{difficulty}} | {{ecosystem}} | {{best_scenario}} | {{main_pro}} | {{main_con}} |
{{/each}}

## 使用建议

### 新手推荐
**首选**: {{beginner_choice}}

**理由**:
{{#each beginner_reasons}}
- {{this}}
{{/each}}

**上手路径**:
{{#each beginner_path}}
{{@index}}. {{step}}
{{/each}}

### 进阶推荐
**推荐**: {{advanced_choice}}

**时机**: {{advanced_timing}}

**提升方向**: {{advanced_direction}}

### 组合使用建议
{{#if combination_strategy}}
**推荐组合**: {{recommended_combination}}

**组合理由**: {{combination_rationale}}

**使用场景**: {{combination_scenarios}}
{{/if}}

### 决策指南

**如果你...**:
{{#each decision_guide}}
- **{{condition}}**: 推荐 {{recommendation}}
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

**推荐项关联**: {{related_recommendations}}

**预计字数**: {{estimated_words}}

{{/each}}

## 补充要求

### 对比表格
- 需要对比表格: {{comparison_table_needed}}
- 对比维度: {{comparison_dimensions}}

### 快速导航
- 需要快速导航: {{quick_navigation_needed}}

### FAQ
- 需要FAQ: {{faq_needed}}
- 预计问题数: {{faq_count}}

### 决策树
- 需要决策树: {{decision_tree_needed}}

### 更新说明
- 文章更新频率: {{update_frequency}}
- 推荐项时效性: {{timeliness}}

## 参考资料

{{#each references}}
- [{{title}}]({{url}})
{{/each}}

### 推荐阅读
{{#each further_reading}}
- [{{title}}]({{url}})
{{/each}}

---
**更新日期**: {{updated_at}}
**推荐有效期**: {{validity_period}}
