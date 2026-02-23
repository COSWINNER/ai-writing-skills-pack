# 教程类文章配置

## 类型特点
- step-by-step 教学
- 包含前置准备步骤
- 操作验证点
- 实战案例
- 支持交互式操作

## 对话策略
- **默认模式**: deep
- **对话轮次**: 8-15轮
- **交互式**: 支持用户自主验证
- **验证方式**: user_self

## 对话轮次定义

### Round 1: 确认读者和场景
**焦点**: 理解目标读者和使用场景
**问题**:
- "目标读者的技术背景？"
- "是否有前置知识要求？"
- "读者想通过这篇教程学会什么？"
**输出**: reader_profile

### Round 2: 前置准备
**焦点**: 确定所需的环境、工具、材料
**问题**:
- "需要准备哪些环境、工具、材料？"
- "如何验证准备完成？"
**输出**: preparation_checklist

### Round 3: 操作流程设计
**焦点**: 设计核心操作步骤
**问题**:
- "核心操作步骤有哪些？"
- "每步之后如何验证结果？"
- "是否需要交互式操作引导？"
**输出**: operation_steps_with_verification

### Round 4-5: 实战案例设计
**焦点**: 设计贯穿全文的真实案例
**问题**:
- "准备用什么真实案例贯穿全文？"
- "案例是否需要预操作验证？"
- "案例的技术复杂度如何？"
**输出**: case_study_specification

### Round 6-7: 章节结构细化
**焦点**: 确定每章的具体内容
**问题**:
- "每个章节需要哪些内容？"
- "需要代码示例吗？需要多少？"
- "需要截图或图示吗？"
**输出**: detailed_chapter_structure

### Round 8: 补充需求
**焦点**: 确定补充内容
**问题**:
- "需要常见问题（FAQ）吗？"
- "需要最佳实践总结吗？"
- "需要避坑指南吗？"
**输出**: supplement_requirements

## 草稿结构

### 前置准备清单
```markdown
## 前置准备

{{#each preparation_items}}
### {{name}}
- **目的**: {{purpose}}
- **操作步骤**: {{steps}}
- **验证方法**: {{verification}}
- **预期结果**: {{expected_output}}
{{/each}}
```

### 操作流程（含验证点）
```markdown
## 操作流程

{{#each operation_steps}}
### 步骤{{@index}}: {{title}}
- **操作指令**: {{instruction}}
- **验证检查点**:
  - 验证方法: {{method}}
  - 预期输出: {{expected}}
{{/each}}
```

### 实战案例
```markdown
## 实战案例

**案例名称**: {{case_name}}
**案例描述**: {{case_description}}
**技术栈**: {{tech_stack}}
**复杂度**: {{complexity}}

### 案例步骤
{{#each case_steps}}
{{@index}}. {{step}}
{{/each}}
```

## 交互式操作配置

### 启用条件
- article_type = "tutorial"
- interactive_mode = true

### 操作循环流程
1. 给出操作指令
2. AskUserQuestion: "准备好执行了吗？"
3. 用户执行操作
4. AskUserQuestion: "请描述操作结果（成功/遇到问题）"
5. 用户自主验证
6. 记录操作结果

## 特殊字段

### state.json 字段
```json
{
  "tutorial_specific": {
    "preparation_checklist": [
      {
        "name": "Docker安装",
        "purpose": "容器化部署",
        "steps": "brew install docker",
        "verification": "docker --version",
        "expected_output": "Docker version X.Y.Z"
      }
    ],
    "operation_steps": [
      {
        "title": "创建Dockerfile",
        "instruction": "在项目根目录创建Dockerfile",
        "verification_point": {
          "method": "检查文件",
          "expected": "Dockerfile文件存在"
        }
      }
    ],
    "case_study": {
      "name": "部署Node.js应用",
      "description": "完整的容器化部署流程",
      "tech_stack": ["Node.js", "Docker", "Express"],
      "complexity": "中等"
    }
  }
}
```
