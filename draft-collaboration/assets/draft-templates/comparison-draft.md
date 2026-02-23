# {{title}}

## 元信息

- **文章类型**: {{article_type}} (技术对比型)
- **目标读者**: {{target_audience}}
- **对比方案**: {{#each comparison_solutions}}{{this}}{{#unless @last}} vs {{/unless}}{{/each}}
- **对比目的**: {{comparison_purpose}}
- **预计字数**: {{estimated_word_count}}
- **核心价值**: {{core_value}}

## 对比维度

{{#each comparison_dimensions}}
### {{dimension}}
- **对比重点**: {{focus}}
- **优先级**: {{priority}}
- **评价标准**: {{evaluation_criteria}}
{{/each}}

## 核心观点

{{#each core_points}}
### {{@index}}. {{point}}
- **章节对应**: {{chapter}}
- **论证方式**: {{argumentation}}
{{/each}}

## 方案详细分析

{{#each solutions}}
### {{name}}

#### 核心特点
{{#each key_features}}
- {{this}}
{{/each}}

#### 技术架构
{{architecture}}

#### 优势分析
{{#each advantages}}
- {{this}}
{{/each}}

#### 局限性分析
{{#each limitations}}
- {{this}}
{{/each}}

#### 适用场景
{{#each scenarios}}
- {{this}}
{{/each}}

#### 成本分析
- **学习成本**: {{learning_cost}}
- **开发成本**: {{development_cost}}
- **运维成本**: {{maintenance_cost}}
- **总体成本**: {{total_cost}}

---

{{/each}}

## 多维度对比表

| 维度 | {{#each solutions}}{{name}}{{#unless @last}} | {{/unless}}{{/each}} |
|------|{{#each solutions}}---------|{{/each}}|
{{#each comparison_dimensions}}
| {{dimension}} | {{#each solutions}}{{evaluation}}{{#unless @last}} \| {{/unless}}{{/each}} |
{{/each}}

## 使用场景决策

| 场景 | 推荐方案 | 理由 | 注意事项 |
|------|---------|------|----------|
{{#each scenario_decisions}}
| {{scenario}} | {{recommended}} | {{reason}} | {{notes}} |
{{/each}}

## 架构对比

{{#each architecture_comparisons}}
### {{title}}

{{diagram_description}}

**关键差异**:
{{#each key_differences}}
- {{this}}
{{/each}}

{{/each}}

## 生态系统对比

### 社区活跃度
{{#each ecosystem_comparison}}
- {{name}}: {{community_activity}}
{{/each}}

### 第三方支持
{{#each ecosystem_comparison}}
- {{name}}: {{third_party_support}}
{{/each}}

### 文档质量
{{#each ecosystem_comparison}}
- {{name}}: {{documentation_quality}}
{{/each}}

## 迁移分析

{{#if migration_needed}}
### 迁移难度
- {{from_solution}} 到 {{to_solution}}: {{migration_difficulty}}

### 迁移步骤
{{#each migration_steps}}
{{@index}}. {{step}}
{{/each}}

### 兼容性
{{compatibility_notes}}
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

**对比表格**: {{comparison_tables}}

**架构图**: {{architecture_diagrams}}

**预计字数**: {{estimated_words}}

{{/each}}

## 补充要求

### 对比表格
- 需要对比表格: {{comparison_table_needed}}
- 对比维度: {{comparison_dimensions}}

### 架构图
- 需要架构图: {{architecture_diagram_needed}}
- 图表类型: {{diagram_types}}

### 决策树
- 需要决策树: {{decision_tree_needed}}
- 决策因素: {{decision_factors}}

### 迁移指南
- 需要迁移指南: {{migration_guide_needed}}
- 迁移路径: {{migration_paths}}

## 参考资料

{{#each references}}
- [{{title}}]({{url}})
{{/each}}
