# 好物推荐型文章配置

## 类型特点
- 混合推荐类型（软件/工具/硬件/资源）
- 独立列表式结构（多个推荐项并列）
- 每个推荐项完整独立
- 动态对话模式（根据推荐数量调整）
- 客观评价优缺点

## 对话策略
- **默认模式**: dynamic
- **模式切换规则**:
  - 推荐项 ≤ 5: quick 模式 (7-8轮)
  - 推荐项 > 5: deep 模式 (10-12轮)
- **文章结构**: independent_list
- **评价方式**: objective_eval

## 对话轮次定义

### Round 1: 确定推荐主题和类型
**焦点**: 明确推荐什么类型的资源
**问题**:
- "要推荐什么？(软件/工具/硬件/课程/资源)"
- "推荐的主题领域是什么？"
- "目标读者的需求场景？"
**输出**: recommendation_theme

### Round 2: 收集推荐项列表
**焦点**: 确定要推荐的候选列表
**问题**:
- "准备推荐哪些？(请列出候选)"
- "每个推荐项的基本类型？"
- "是否已经确定数量？"
**输出**: recommendation_list

### Round 3: 确定对话模式
**焦点**: 根据推荐项数量选择模式
**执行**:
- 如果推荐项数量 ≤ 5: 使用 quick 模式
- 如果推荐项数量 > 5: 使用 deep 模式
**输出**: dialogue_mode

#### [Quick模式分支] Round 4-5: 快速收集推荐详情
**焦点**: 快速收集每个推荐的核心信息
**问题**:
- "推荐项{{name}}的核心卖点是什么？"
- "获取门槛是什么？（免费/付费/开源）"
- "最适合什么人群/场景？"
**输出**: quick_recommendation_details

#### [Deep模式分支] Round 4-7: 深度收集推荐详情
**焦点**: 逐个深度收集推荐信息
**问题**:
- "推荐项{{name}}的详细功能特点？"
- "技术优势/特色是什么？"
- "生态支持如何？"
- "实际使用体验如何？"
**输出**: detailed_recommendation_info

### Round [Quick-6]/[Deep-8]: 缺点和注意事项
**焦点**: 客观评价潜在问题
**问题**:
- "推荐项{{name}}有哪些缺点？"
- "不适合哪些场景？"
- "使用时要注意什么？"
**输出**: limitations_and_caveats

### Round [Quick-7]/[Deep-9]: 对比和区分
**焦点**: 帮助读者选择
**问题**:
- "这些推荐项之间如何对比？"
- "各适合什么需求？"
- "有没有推荐的优先级？"
**输出**: comparison_matrix

### Round [Quick-8]/[Deep-10]: 使用建议
**焦点**: 提供使用指导
**问题**:
- "新手建议从哪个开始？"
- "如何快速上手？"
- "有没有组合使用的建议？"
**输出**: usage_recommendations

### [Deep模式] Round 11: 深度对比
**焦点**: 深度分析差异
**问题**:
- "从哪些维度深度对比？"
- "性能差异如何？"
- "学习曲线差异？"
**输出**: deep_comparison

### [Deep模式] Round 12: 进阶建议
**焦点**: 针对不同经验层次
**问题**:
- "新手/进阶/专家分别适合什么？"
- "如何根据经验选择？"
- "成长路径建议？"
**输出**: advanced_guidance

### Final Round: 补充和总结
**焦点**: 补充内容需求
**问题**:
- "需要FAQ吗？"
- "需要快速导航表吗？"
- "需要总结推荐表吗？"
**输出**: supplement_requirements

## 草稿结构

### 推荐项独立卡片
```markdown
{{#each recommendations}}
## {{@index}}. {{name}}

### 核心卖点
{{#each key_features}}
- {{this}}
{{/each}}

### 获取成本
- **类型**: {{acquisition_type}} (免费/付费/开源/订阅)
- **成本**: {{cost_description}}
- **门槛**: {{access_barrier}}

### 适用人群/场景
**目标人群**: {{target_audience}}

**适用场景**:
{{#each suitable_scenarios}}
- {{this}}
{{/each}}

**不适用场景**:
{{#each unsuitable_scenarios}}
- {{this}}
{{/each}}

### 潜在缺点
{{#each drawbacks}}
- **缺点**: {{drawback}}
- **影响**: {{impact}}
- **应对**: {{mitigation}}
{{/each}}

### 注意事项
{{#each caveats}}
- {{this}}
{{/each}}

### 快速上手
{{getting_started_guide}}

### 官方信息
- **官网**: {{official_website}}
- **文档**: {{documentation}}
- **社区**: {{community}}

---
{{/each}}
```

### 对比总结表
```markdown
## 快速对比表

| 推荐 | 类型 | 成本 | 适用场景 | 优点 | 缺点 |
|------|------|------|---------|------|------|
{{#each recommendations}}
| {{name}} | {{type}} | {{cost}} | {{best_scenario}} | {{main_pro}} | {{main_con}} |
{{/each}}
```

## 特殊字段

### state.json 字段
```json
{
  "recommendation_specific": {
    "recommendation_theme": {
      "type": "software/tool/hardware/resource",
      "domain": "主题领域",
      "target_audience": "目标读者"
    },
    "recommendation_list": [
      {
        "name": "推荐项名称",
        "type": "软件/工具/硬件/课程",
        "rank": 1
      }
    ],
    "dialogue_mode": "quick/deep",
    "recommendations": [
      {
        "name": "名称",
        "type": "类型",
        "key_features": ["特点1", "特点2"],
        "acquisition": {
          "type": "free/paid/open-source/subscription",
          "cost": "成本描述",
          "barrier": "获取门槛"
        },
        "target_audience": "目标人群",
        "suitable_scenarios": ["场景1", "场景2"],
        "unsuitable_scenarios": ["场景1"],
        "drawbacks": [
          {
            "drawback": "缺点",
            "impact": "影响",
            "mitigation": "应对措施"
          }
        ],
        "caveats": ["注意事项1", "注意事项2"],
        "getting_started": "快速上手指南",
        "official_info": {
          "website": "官网",
          "documentation": "文档",
          "community": "社区"
        }
      }
    ],
    "comparison_matrix": {
      "dimensions": ["类型", "成本", "难度", "生态"],
      "priority_order": []
    },
    "usage_recommendations": {
      "beginner_choice": "新手推荐",
      "advanced_choice": "进阶推荐",
      "combination_strategy": "组合使用建议"
    }
  }
}
```
