# 类型配置使用指南

## 配置文件说明

### 核心文件
- `_type-registry.md`: 类型注册表，定义所有支持的文章类型
- `_base.md`: 基础配置，定义通用字段和结构
- `{type}.md`: 特定类型的详细配置（tutorial.md, review.md等）

## 添加新类型

### 步骤

1. 在 `_type-registry.md` 中注册新类型
2. 创建 `{type}.md` 配置文件
3. 创建对应的草稿模板 `../assets/draft-templates/{type}-draft.md`
4. 在 SKILL.md 中实现类型特定的逻辑（如需要）

### 配置文件结构

每个类型配置文件应包含：
- 对话策略配置
- 对话轮次定义
- 草稿结构定义
- 特殊字段定义
- 可选功能配置（如交互式操作、预测试等）

## 模板使用

### 模板优先级
1. 类型特定模板: `assets/draft-templates/{type}-draft.md`
2. 基础模板: `assets/draft-templates/base-draft.md`

### 模板变量
- 使用 `{{variable}}` 替换变量
- 使用 `{{#each}}` 循环数组
- 使用 `{{#if}}` 条件渲染
