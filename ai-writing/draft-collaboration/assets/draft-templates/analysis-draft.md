# {{title}}

## 元信息

- **文章类型**: {{article_type}} (深度解析型)
- **目标读者**: {{target_audience}}
- **解析对象**: {{analysis_target}}
- **解析深度**: {{analysis_depth}}
- **预计字数**: {{estimated_word_count}}
- **核心价值**: {{core_value}}

## 核心观点

{{#each core_points}}
### {{@index}}. {{point}}
- **章节对应**: {{chapter}}
- **论证方式**: {{argumentation}}
{{/each}}

## 系统架构概览

### 架构层次
{{#each architecture_layers}}
- **{{layer}}**: {{description}}
{{/each}}

### 核心组件
{{#each core_components}}
- **{{name}}**: {{responsibility}}
{{/each}}

{{#if architecture_diagram_needed}}
### 架构图
- 需要架构图: {{architecture_diagram_type}}
- 架构图描述: {{architecture_diagram_description}}
{{/if}}

## 核心原理剖析

{{#each core_principles}}
### {{principle}}

**概念解释**:
{{explanation}}

**技术实现**:
{{implementation}}

**设计亮点**:
{{#each highlights}}
- {{this}}
{{/each}}

{{/each}}

## 数据流分析

{{#each data_flow_stages}}
### {{stage}}

- **输入**: {{input}}
- **处理过程**: {{processing}}
- **输出**: {{output}}
- **关键数据结构**: {{data_structure}}
- **转换规则**: {{transformation_rules}}

{{/each}}

{{#if data_flow_diagram_needed}}
### 数据流图
- 需要数据流图: {{data_flow_diagram_type}}
{{/if}}

## 组件交互分析

{{#each interaction_patterns}}
### {{pattern}}

**参与者**: {{participants}}

**交互机制**:
{{mechanism}}

**交互流程**:
{{#each steps}}
{{@index}}. {{step}}
{{/each}}

{{/each}}

{{#if sequence_diagram_needed}}
### 时序图
- 需要时序图: {{sequence_diagram_description}}
{{/if}}

## 关键算法分析

{{#each algorithms}}
### {{algorithm_name}}

**算法描述**: {{description}}

**时间复杂度**: {{time_complexity}}

**空间复杂度**: {{space_complexity}}

**选择理由**: {{rationale}}

**优化空间**: {{optimization}}

{{/each}}

## 设计思想与模式

### 设计原则
{{#each design_principles}}
- {{this}}
{{/each}}

### 架构模式
{{#each architecture_patterns}}
- **{{name}}**: {{description}}
{{/each}}

### 设计模式
{{#each design_patterns}}
- **{{name}}**: {{description}}
{{/each}}

### 设计亮点
{{#each design_highlights}}
- {{this}}
{{/each}}

## 性能分析

### 性能特点
{{#each performance_characteristics}}
- {{this}}
{{/each}}

### 性能瓶颈
{{#each bottlenecks}}
- **瓶颈点**: {{point}}
- **影响**: {{impact}}
- **优化方案**: {{optimization}}
{{/each}}

### 性能优化
{{#each optimizations}}
- **优化点**: {{optimization_point}}
- **方法**: {{method}}
- **效果**: {{effect}}
{{/each}}

### 性能权衡
{{#each tradeoffs}}
- **权衡**: {{tradeoff}}
- **选择**: {{choice}}
- **理由**: {{reason}}
{{/each}}

{{#if code_analysis_needed}}
## 源码导读

### 核心模块
{{#each core_modules}}
#### {{module_name}}
- **文件路径**: {{file_path}}
- **核心功能**: {{functionality}}
- **关键流程**: {{key_flow}}
{{/each}}

### 关键代码片段
{{#each key_code_snippets}}
**位置**: {{location}}
**功能**: {{purpose}}
```
{{code}}
```
**解析**: {{analysis}}
{{/each}}
{{/if}}

## 实战案例分析

**案例名称**: {{case_name}}

**案例描述**: {{case_description}}

**如何体现原理**: {{principle_demonstration}}

**运行示例**:
{{#if example_needed}}
```{{example_language}}
{{example_code}}
```
{{/if}}

**案例总结**: {{case_summary}}

## 最佳实践

{{#each best_practices}}
### {{practice_title}}
- **实践建议**: {{recommendation}}
- **原因**: {{reason}}
- **效果**: {{effect}}
{{/each}}

## 常见错误与避坑

{{#each common_mistakes}}
### {{mistake}}
- **错误行为**: {{wrong_action}}
- **后果**: {{consequence}}
- **正确做法**: {{correct_approach}}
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

**可视化需求**: {{visualization_requirements}}

**代码示例**: {{code_examples}}

**技术深度**: {{technical_depth}}

**预计字数**: {{estimated_words}}

{{/each}}

## 补充要求

### 架构图
- 需要架构图: {{architecture_diagram_needed}}
- 图表类型: {{diagram_types}}
- 层次数量: {{layers_count}}

### 流程图
- 需要流程图: {{flow_diagram_needed}}
- 流程数量: {{flow_count}}

### 代码示例
- 需要代码示例: {{code_examples_needed}}
- 预计数量: {{code_example_count}}
- 语言: {{programming_languages}}

### 数学公式
- 需要数学公式: {{math_formulas_needed}}
- 公式数量: {{formula_count}}

### 对比分析
- 需要对比其他实现: {{comparison_needed}}
- 对比对象: {{comparison_objects}}

## 参考资料

{{#each references}}
- [{{title}}]({{url}})
{{/each}}

### 延伸阅读
{{#each further_reading}}
- [{{title}}]({{url}})
{{/each}}
