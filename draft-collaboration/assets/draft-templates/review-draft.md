# {{title}}

## 元信息

- **文章类型**: {{article_type}} (测评类)
- **目标读者**: {{target_audience}}
- **测评对象**: {{review_target}}
- **预计字数**: {{estimated_word_count}}
- **核心价值**: {{core_value}}
- **测试状态**: {{test_status}}

## 测评框架

### 测评维度

{{#each evaluation_dimensions}}
### {{dimension}}
- **权重**: {{weight}}%
- **评分标准**: {{scoring_criteria}}
- **测试方法**: {{testing_method}}
- **评分依据**: {{scoring_basis}}
{{/each}}

### 评分体系
- 总分计算方式: {{scoring_method}}
- 评级标准: {{grading_criteria}}

## 核心观点

{{#each core_points}}
### {{@index}}. {{point}}
- **章节对应**: {{chapter}}
- **论证方式**: {{argumentation}}
{{/each}}

## 对比对象

{{#each comparison_targets}}
### {{name}}
- **版本**: {{version}}
- **选择理由**: {{rationale}}
- **官方信息**: {{official_info}}
- **核心特点**: {{key_features}}
{{/each}}

## 测试计划

### 测试环境
- **硬件配置**: {{hardware_config}}
- **软件环境**: {{software_environment}}
- **网络环境**: {{network_environment}}

### 测试数据集
{{#each test_datasets}}
- **{{name}}**: {{description}}
{{/each}}

### 测试步骤
{{#each test_procedures}}
{{@index}}. {{step}}
{{/each}}

### 预计测试时长
{{estimated_test_duration}}

## 测试结果

{{#if test_completed}}
### 性能测试
{{performance_test_results}}

### 功能测试
{{functionality_test_results}}

### 用户体验测试
{{ux_test_results}}

### 综合评分
| 维度 | 得分 | 权重 | 加权得分 |
|------|------|------|----------|
{{#each scores}}
| {{dimension}} | {{score}} | {{weight}}% | {{weighted_score}} |
{{/each}}
| **总分** | | | **{{total_score}}** |
{{else}}
测试尚未完成。请在正文编写前完成测试。
{{/if}}

## 文章结构

{{#each chapters}}
### 第{{@index}}章：{{title}}

**核心观点**: {{core_point}}

**论证方式**: {{argumentation_method}}

**内容需求**:
{{#each content_requirements}}
- {{this}}
{{/each}}

**数据需求**: {{data_requirements}}

**图表需求**: {{chart_requirements}}

**预计字数**: {{estimated_words}}

{{/each}}

## 补充要求

### 对比表格
- 需要对比表格: {{comparison_table_needed}}
- 对比维度: {{comparison_dimensions}}

### 性能图表
- 需要性能图表: {{performance_chart_needed}}
- 图表类型: {{chart_types}}

### 使用建议
- 需要使用建议: {{usage_advice_needed}}
- 建议类型: {{advice_types}}

### 选购指南
- 需要选购指南: {{buying_guide_needed}}
- 决策因素: {{decision_factors}}

## 参考资料

{{#each references}}
- [{{title}}]({{url}})
{{/each}}
