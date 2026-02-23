# 最佳实践型文章配置

## 类型特点
- 最佳实践和避坑指南并重
- 成功经验和失败教训
- 生产环境的实战经验
- 具体的操作指导
- 可落地的建议

## 对话策略
- **默认模式**: quick
- **对话轮次**: 8-12轮
- **内容比重**: success_and_failure (50:50)
- **可操作性**: actionable

## 对话轮次定义

### Round 1: 确定实践主题
**焦点**: 明确实践领域和场景
**问题**:
- "要分享什么技术的最佳实践？"
- "主要针对什么场景？"
- "读者的经验水平如何？"
**输出**: practice_domain

### Round 2: 成功经验收集
**焦点**: 收集有效的实践方法
**问题**:
- "有哪些经过验证的成功经验？"
- "每个经验解决了什么问题？"
- "效果如何？"
**输出**: success_practices

### Round 3: 踩坑经验收集
**焦点**: 收集失败的教训
**问题**:
- "踩过哪些坑？"
- "每个坑的根本原因是什么？"
- "如何避免或解决？"
**输出**: failure_lessons

### Round 4: 最佳实践分类
**焦点**: 对实践进行分类
**问题**:
- "这些实践可以分为哪几类？（架构/开发/测试/部署/运维）"
- "每类的核心关注点是什么？"
**输出**: practice_categories

### Round 5: 深入某个最佳实践
**焦点**: 详细展开重要实践
**问题**:
- "最重要的最佳实践是哪个？"
- "具体如何实施？"
- "有哪些注意事项？"
**输出**: detailed_practice

### Round 6: 深入某个避坑指南
**焦点**: 详细展开重要坑点
**问题**:
- "最容易踩的坑是哪个？"
- "为什么容易踩？"
- "有什么预警信号？"
**输出**: detailed_pitfall

### Round 7: 实施检查清单
**焦点**: 创建可操作的检查清单
**问题**:
- "实施时应该检查哪些要点？"
- "有没有优先级顺序？"
- "如何验证实施效果？"
**输出**: implementation_checklist

### Round 8: 反模式识别
**焦点**: 识别反面模式
**问题**:
- "有哪些常见的反模式？"
- "为什么这些做法是错的？"
- "正确的做法是什么？"
**输出**: anti_patterns

### Round 9: 性能优化实践（如适用）
**焦点**: 性能相关的实践
**问题**:
- "有哪些性能优化的最佳实践？"
- "优化前后的对比？"
- "如何衡量优化效果？"
**输出**: performance_practices

### Round 10: 安全实践（如适用）
**焦点**: 安全相关的实践
**问题**:
- "有哪些安全相关的最佳实践？"
- "常见的安全陷阱？"
- "如何保障安全性？"
**输出**: security_practices

### Round 11: 真实案例
**焦点**: 通过案例说明实践效果
**问题**:
- "有没有真实的案例？"
- "案例中的问题和解决方案？"
- "案例的启示是什么？"
**输出**: real_world_cases

### Round 12: 章节结构细化
**焦点**: 确定每章的具体内容
**问题**:
- "每个章节需要哪些具体内容？"
- "需要代码示例吗？"
- "需要对比示例吗？"
**输出**: detailed_chapter_structure

## 草稿结构

### 最佳实践清单
```markdown
## 最佳实践清单

{{#each practice_categories}}
### {{category}}

{{#each practices}}
- **{{name}}**: {{description}}
  - 优先级: {{priority}}
  - 难度: {{difficulty}}
  - 效果: {{impact}}
{{/each}}

{{/each}}
```

### 避坑指南
```markdown
## 避坑指南

{{#each pitfalls}}
### {{pitfall_name}}

**问题描述**: {{problem}}

**根本原因**: {{root_cause}}

**预警信号**: {{warning_signs}}

**解决方案**: {{solution}}

**预防措施**: {{prevention}}

{{/each}}
```

### 反模式对比
```markdown
## 反模式识别

| 反模式 | 为什么错 | 正确做法 | 改进效果 |
|--------|---------|---------|---------|
{{#each anti_patterns}}
| {{name}} | {{why_wrong}} | {{correct_approach}} | {{improvement}} |
{{/each}}
```

## 特殊字段

### state.json 字段
```json
{
  "practice_specific": {
    "practice_domain": {
      "technology": "技术名称",
      "scenario": "使用场景",
      "audience_level": "中级"
    },
    "success_practices": [
      {
        "name": "实践名称",
        "problem_solved": "解决的问题",
        "effectiveness": "效果描述",
        "category": "分类",
        "priority": "高",
        "difficulty": "中等",
        "implementation": "实施步骤"
      }
    ],
    "failure_lessons": [
      {
        "pitfall_name": "坑点名称",
        "problem": "问题描述",
        "root_cause": "根本原因",
        "warning_signs": "预警信号",
        "solution": "解决方案",
        "prevention": "预防措施",
        "impact": "影响程度"
      }
    ],
    "practice_categories": {
      "architecture": [],
      "development": [],
      "testing": [],
      "deployment": [],
      "maintenance": []
    },
    "anti_patterns": [
      {
        "name": "反模式名称",
        "why_wrong": "错误原因",
        "correct_approach": "正确做法",
        "improvement": "改进效果"
      }
    ],
    "implementation_checklist": [
      {
        "item": "检查项",
        "priority": "优先级",
        "verification": "验证方法"
      }
    ],
    "real_world_cases": []
  }
}
```
