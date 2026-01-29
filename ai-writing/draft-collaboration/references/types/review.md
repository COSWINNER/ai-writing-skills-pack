# 测评类文章配置

## 类型特点
- 产品/工具评测
- 评分框架和维度
- 竞品对比
- 测试数据支撑
- 正文编写前完成测试

## 对话策略
- **默认模式**: deep
- **对话轮次**: 10-15轮
- **预测试**: true（正文编写前）
- **测试时机**: before_content

## 对话轮次定义

### Round 1: 确认测评对象
**焦点**: 明确测评的工具/产品
**问题**:
- "要测评的工具/产品是什么？"
- "主要针对哪些使用场景？"
- "测评的核心目的是什么？"
**输出**: review_target

### Round 2: 测评框架设计
**焦点**: 确定测评维度和权重
**问题**:
- "从哪些维度进行测评？（性能/易用性/功能/成本等）"
- "每个维度的权重如何分配？"
- "每个维度的评分标准是什么？"
**输出**: evaluation_framework

### Round 3: 对比对象选择
**焦点**: 选择竞品进行对比
**问题**:
- "选择哪些竞品进行对比？"
- "对比的公平性如何保证？"
- "每个对比对象的版本是什么？"
**输出**: comparison_targets

### Round 4: 测试方法设计
**焦点**: 确定测试方法
**问题**:
- "如何进行测试？"
- "需要收集哪些数据？"
- "测试数据的获取方式？"
- "测试环境如何配置？"
**输出**: testing_methodology

### Round 5: 预测试计划
**焦点**: 正文编写前的测试准备
**问题**:
- "测试环境如何准备？"
- "预计测试需要多长时间？"
- "是否需要准备测试数据集？"
**输出**: pretest_plan

### Round 6-8: 章节结构细化
**焦点**: 确定每章的具体内容
**问题**:
- "每个测评维度需要哪些内容？"
- "需要性能对比图表吗？"
- "需要功能对比表格吗？"
**输出**: detailed_chapter_structure

### Round 9: 补充需求
**焦点**: 确定补充内容
**问题**:
- "需要使用建议吗？"
- "需要最佳实践吗？"
- "需要选购指南吗？"
**输出**: supplement_requirements

## 草稿结构

### 测评框架
```markdown
## 测评框架

### 测评维度
{{#each evaluation_dimensions}}
### {{dimension}}
- **权重**: {{weight}}%
- **评分标准**: {{scoring_criteria}}
- **测试方法**: {{testing_method}}
{{/each}}

### 评分体系
- 总分计算方式: {{scoring_method}}
- 评级标准: {{grading_criteria}}
```

### 对比对象
```markdown
## 对比对象

{{#each comparison_targets}}
### {{name}}
- **版本**: {{version}}
- **选择理由**: {{rationale}}
- **官方信息**: {{official_info}}
{{/each}}
```

### 测试计划
```markdown
## 测试计划

### 测试环境
- 硬件配置: {{hardware_config}}
- 软件环境: {{software_environment}}
- 网络环境: {{network_environment}}

### 测试数据集
{{#each test_datasets}}
- {{name}}: {{description}}
{{/each}}

### 测试步骤
{{#each test_procedures}}
{{@index}}. {{step}}
{{/each}}
```

## 预测试配置

### 时机
草稿骨架生成完成后，正文编写之前

### 流程
1. 显示测试计划摘要
2. AskUserQuestion: "是否现在开始预测试？"
3. 如果开始，提供测试指导
4. 确认测试完成
5. 记录测试数据
6. 引导进入正文编写

## 特殊字段

### state.json 字段
```json
{
  "review_specific": {
    "evaluation_framework": {
      "dimensions": [
        {
          "name": "性能",
          "weight": 30,
          "scoring_criteria": "响应时间、吞吐量、资源占用",
          "testing_method": "性能测试工具"
        }
      ],
      "scoring_method": "加权平均",
      "grading_criteria": "90+优秀, 80-90良好, 70-80中等, <70需改进"
    },
    "comparison_targets": [
      {
        "name": "VSCode",
        "version": "1.95",
        "rationale": "市场占有率最高",
        "official_info": "https://code.visualstudio.com"
      }
    ],
    "testing_plan": {
      "test_environment": {
        "hardware": "M1 Pro, 16GB RAM",
        "software": "macOS 15.2"
      },
      "test_datasets": [],
      "test_procedures": []
    },
    "test_data": {
      "completed": false,
      "results": {},
      "collected_at": ""
    }
  }
}
```
