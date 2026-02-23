# 深度解析型文章配置

## 类型特点
- 架构层面的深度分析
- 系统原理剖析
- 数据流和组件交互分析
- 设计思想和实现机制
- 源码层面的理解

## 对话策略
- **默认模式**: deep
- **对话轮次**: 12-15轮
- **分析层次**: architectural
- **可视化**: architecture_diagrams

## 对话轮次定义

### Round 1: 确定解析对象
**焦点**: 明确要解析的技术/系统/框架
**问题**:
- "要深度解析什么？"
- "解析的核心目标是什么？（理解原理/优化性能/二次开发）"
- "读者的技术背景如何？"
**输出**: analysis_target

### Round 2: 确定解析深度
**焦点**: 确定分析的深度层次
**问题**:
- "需要分析到哪个层次？（架构层/组件层/源码层）"
- "重点分析哪些方面？"
- "需要数学公式或算法分析吗？"
**输出**: analysis_depth

### Round 3: 系统架构概览
**焦点**: 理解整体架构
**问题**:
- "系统的整体架构是怎样的？"
- "有哪些核心组件？"
- "组件之间的关系？"
**输出**: architecture_overview

### Round 4: 核心原理剖析
**焦点**: 深入分析核心原理
**问题**:
- "系统的核心原理是什么？"
- "关键技术点有哪些？"
- "使用了哪些设计模式？"
**输出**: core_principles

### Round 5: 数据流分析
**焦点**: 分析数据流转过程
**问题**:
- "数据是如何在系统中流转的？"
- "有哪些关键的数据结构？"
- "数据是如何被处理的？"
**输出**: data_flow_analysis

### Round 6: 组件交互分析
**焦点**: 分析组件间的交互
**问题**:
- "组件之间如何通信？"
- "使用了哪些通信协议/机制？"
- "交互的时序如何？"
**输出**: component_interaction

### Round 7: 关键算法分析
**焦点**: 分析核心算法
**问题**:
- "使用了哪些核心算法？"
- "算法的时间/空间复杂度？"
- "为什么选择这些算法？"
**输出**: algorithm_analysis

### Round 8: 设计思想和模式
**焦点**: 提炼设计思想
**问题**:
- "体现了哪些设计思想？"
- "使用了哪些架构模式？"
- "有哪些值得学习的设计亮点？"
**输出**: design_philosophy

### Round 9: 性能分析
**焦点**: 分析性能特点
**问题**:
- "系统的性能瓶颈在哪里？"
- "有哪些性能优化手段？"
- "性能表现的权衡点？"
**输出**: performance_analysis

### Round 10: 源码导读（如需要）
**焦点**: 源码层面的分析
**问题**:
- "需要源码分析吗？"
- "哪些核心模块需要看源码？"
- "源码的关键流程是什么？"
**输出**: code_walkthrough

### Round 11: 实战案例分析
**焦点**: 通过案例说明原理
**问题**:
- "准备用什么案例来说明原理？"
- "案例如何体现系统特性？"
- "需要实际的运行示例吗？"
**输出**: case_analysis

### Round 12: 最佳实践和踩坑
**焦点**: 实践经验总结
**问题**:
- "使用时有哪些最佳实践？"
- "常见的错误用法？"
- "如何避免踩坑？"
**输出**: best_practices

### Round 13: 章节结构细化
**焦点**: 确定每章的具体内容
**问题**:
- "每个章节需要哪些详细内容？"
- "需要哪些架构图/流程图？"
- "需要代码示例吗？"
**输出**: detailed_chapter_structure

### Round 14: 可视化需求
**焦点**: 确定图表需求
**问题**:
- "需要架构图吗？几层？"
- "需要时序图吗？"
- "需要数据流图吗？"
- "需要组件交互图吗？"
**输出**: visualization_requirements

### Round 15: 补充需求
**焦点**: 确定补充内容
**问题**:
- "需要FAQ吗？"
- "需要延伸阅读推荐吗？"
- "需要对比其他实现吗？"
**输出**: supplement_requirements

## 草稿结构

### 架构概览
```markdown
## 系统架构

{{#if architecture_diagram}}
![架构图]({{architecture_diagram_path}})
{{/if}}

### 架构层次
{{#each architecture_layers}}
- **{{layer}}**: {{description}}
{{/each}}

### 核心组件
{{#each core_components}}
- **{{name}}**: {{responsibility}}
{{/each}}
```

### 数据流分析
```markdown
## 数据流分析

{{#if data_flow_diagram}}
![数据流图]({{data_flow_diagram_path}})
{{/if}}

{{#each data_flow_stages}}
### {{stage}}
- **输入**: {{input}}
- **处理**: {{processing}}
- **输出**: {{output}}
- **数据结构**: {{data_structure}}
{{/each}}
```

### 组件交互
```markdown
## 组件交互

{{#if sequence_diagram}}
![时序图]({{sequence_diagram_path}})
{{/if}}

{{#each interaction_patterns}}
### {{pattern}}
**参与者**: {{participants}}
**交互流程**:
{{#each steps}}
{{@index}}. {{step}}
{{/each}}
{{/each}}
```

## 特殊字段

### state.json 字段
```json
{
  "analysis_specific": {
    "analysis_target": {
      "name": "技术名称",
      "purpose": "理解原理",
      "reader_background": "中级开发者"
    },
    "analysis_depth": {
      "level": "architecture",
      "aspects": ["架构", "性能", "设计"],
      "math_required": false
    },
    "architecture_overview": {
      "layers": [],
      "components": [],
      "diagrams": []
    },
    "core_principles": {
      "key_concepts": [],
      "design_patterns": [],
      "technical_points": []
    },
    "data_flow_analysis": {
      "stages": [],
      "data_structures": [],
      "transformation_rules": []
    },
    "component_interaction": {
      "patterns": [],
      "protocols": [],
      "sequences": []
    },
    "algorithm_analysis": {
      "algorithms": [],
      "complexity": {},
      "tradeoffs": []
    },
    "design_philosophy": {
      "principles": [],
      "patterns": [],
      "highlights": []
    },
    "performance_analysis": {
      "bottlenecks": [],
      "optimizations": [],
      "tradeoffs": []
    },
    "code_walkthrough": {
      "modules": [],
      "key_flows": []
    },
    "visualizations": {
      "architecture_diagram": false,
      "data_flow_diagram": false,
      "sequence_diagram": false,
      "component_diagram": false
    }
  }
}
```
