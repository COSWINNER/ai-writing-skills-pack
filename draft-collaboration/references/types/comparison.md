# 技术对比型文章配置

## 类型特点
- 多维度深度对比（非简单评分矩阵）
- 每个维度详细分析优缺点
- 使用场景和决策建议
- 对比方案的架构差异
- 技术选型指导

## 对话策略
- **默认模式**: deep
- **对话轮次**: 10-15轮
- **对比方式**: multi_dimensional
- **决策支持**: scenario_based

## 对话轮次定义

### Round 1: 确认对比主题
**焦点**: 明确对比的技术/方案/工具
**问题**:
- "要对比哪些技术/方案/工具？"
- "对比的核心目的是什么？（技术选型/学习理解/团队决策）"
- "读者最关心哪些方面？"
**输出**: comparison_subject

### Round 2: 对比维度设计
**焦点**: 确定对比的具体维度
**问题**:
- "从哪些维度进行对比？（性能/易用性/生态系统/学习曲线/成本等）"
- "每个维度的对比重点是什么？"
- "需要优先级排序吗？"
**输出**: comparison_dimensions

### Round 3: 收集方案A详细信息
**焦点**: 深入了解第一个方案
**问题**:
- "方案{{方案A名称}}的核心特点是什么？"
- "它的技术架构是怎样的？"
- "主要优势在哪里？"
- "存在哪些局限性？"
**输出**: solution_a_details

### Round 4: 收集方案B详细信息
**焦点**: 深入了解第二个方案
**问题**: (同Round 3)
**输出**: solution_b_details

### Round 5: 收集方案C详细信息（如有）
**焦点**: 深入了解第三个方案
**问题**: (同Round 3)
**输出**: solution_c_details

### Round 6: 使用场景分析
**焦点**: 分析各方案适用的场景
**问题**:
- "方案{{方案A}}最适合什么场景？"
- "方案{{方案B}}最适合什么场景？"
- "有没有明确的决策边界？"
**输出**: scenario_analysis

### Round 7: 技术架构对比
**焦点**: 对比技术架构差异
**问题**:
- "各方案的架构层次有何不同？"
- "核心组件的设计差异？"
- "数据流/处理流程的差异？"
**输出**: architecture_comparison

### Round 8: 生态系统对比
**焦点**: 对比周边生态
**问题**:
- "各方案的社区活跃度如何？"
- "第三方库/插件支持情况？"
- "文档和学习资源丰富度？"
**输出**: ecosystem_comparison

### Round 9: 成本和资源对比
**焦点**: 对比投入成本
**问题**:
- "各方案的学习成本如何？"
- "开发/部署/运维成本？"
- "需要哪些资源投入？"
**输出**: cost_comparison

### Round 10: 迁移和兼容性
**焦点**: 分析迁移难度和兼容性
**问题**:
- "从方案A迁移到方案B的难度？"
- "各方案的兼容性如何？"
- "有没有混用的可能？"
**输出**: migration_analysis

### Round 11-12: 实战案例对比
**焦点**: 通过真实案例对比实际效果
**问题**:
- "有没有各方案的实际应用案例？"
- "案例中的表现差异？"
- "案例中的踩坑经验？"
**输出**: case_comparison

### Round 13: 决策建议
**焦点**: 提供选型建议
**问题**:
- "什么情况下选择方案A？"
- "什么情况下选择方案B？"
- "有没有混合使用的策略？"
**输出**: decision_recommendations

### Round 14: 章节结构细化
**焦点**: 确定每章的具体内容
**问题**:
- "每个对比章节需要哪些具体内容？"
- "需要对比表格吗？"
- "需要架构图对比吗？"
**输出**: detailed_chapter_structure

### Round 15: 补充需求
**焦点**: 确定补充内容
**问题**:
- "需要选型决策树吗？"
- "需要快速对比总结表吗？"
- "需要迁移指南吗？"
**输出**: supplement_requirements

## 草稿结构

### 对比维度详情
```markdown
## 对比维度

{{#each comparison_dimensions}}
### {{dimension}}
- **对比重点**: {{focus}}
- **优先级**: {{priority}}
- **评价标准**: {{evaluation_criteria}}
{{/each}}
```

### 方案详细分析
```markdown
## 方案对比

{{#each solutions}}
### {{name}}

**核心特点**:
{{#each key_features}}
- {{this}}
{{/each}}

**技术架构**:
{{architecture}}

**优势**:
{{#each advantages}}
- {{this}}
{{/each}}

**局限性**:
{{#each limitations}}
- {{this}}
{{/each}}

**适用场景**:
{{#each scenarios}}
- {{this}}
{{/each}}

**成本分析**:
- 学习成本: {{learning_cost}}
- 开发成本: {{development_cost}}
- 运维成本: {{maintenance_cost}}

---

{{/each}}
```

### 场景决策表
```markdown
## 使用场景决策

| 场景 | 推荐方案 | 理由 | 注意事项 |
|------|---------|------|----------|
{{#each scenario_decisions}}
| {{scenario}} | {{recommended}} | {{reason}} | {{notes}} |
{{/each}}
```

### 架构对比图说明
```markdown
## 架构对比

{{#each architecture_diagrams}}
### {{title}}

{{diagram_description}}

**关键差异**:
{{#each key_differences}}
- {{this}}
{{/each}}
{{/each}}
```

## 特殊字段

### state.json 字段
```json
{
  "comparison_specific": {
    "comparison_subject": {
      "solutions": ["方案A", "方案B"],
      "purpose": "技术选型",
      "reader_concerns": ["性能", "成本"]
    },
    "comparison_dimensions": [
      {
        "dimension": "性能",
        "focus": "响应时间、吞吐量",
        "priority": "高",
        "evaluation_criteria": "基准测试结果"
      }
    ],
    "solutions": [
      {
        "name": "方案A",
        "key_features": ["特点1", "特点2"],
        "architecture": "架构描述",
        "advantages": ["优势1", "优势2"],
        "limitations": ["限制1", "限制2"],
        "scenarios": ["场景1", "场景2"],
        "learning_cost": "中等",
        "development_cost": "低",
        "maintenance_cost": "中等"
      }
    ],
    "scenario_decisions": [
      {
        "scenario": "高并发场景",
        "recommended": "方案A",
        "reason": "性能优势明显",
        "notes": "需要注意资源消耗"
      }
    ],
    "architecture_comparison": {
      "diagrams": [],
      "key_differences": []
    },
    "ecosystem_comparison": {
      "community_activity": {},
      "third_party_support": {},
      "documentation_quality": {}
    },
    "decision_tree": {},
    "migration_analysis": {}
  }
}
```
