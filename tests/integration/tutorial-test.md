# 教程类集成测试

## 测试用例 1: 基础教程

### 选题
"如何使用 Docker 部署 Node.js 应用"

### 验证点
- [ ] 正确识别为 tutorial 类型
- [ ] 收集前置准备（Docker 安装、Node.js 环境）
- [ ] 收集操作步骤（含验证点）
- [ ] 收集实战案例
- [ ] 生成草稿包含教程类专属字段
- [ ] state.json 正确记录教程类字段

### 测试步骤
1. 运行 /ai-writing:start
2. 输入项目名: "Docker部署Node.js应用"
3. 运行 /ai-writing:topic-generation
4. 选择教程类选题
5. 运行 /ai-writing:draft-collaboration
6. 验证类型识别
7. 完成对话流程
8. 检查 03-draft.md 内容
9. 检查 state.json 字段

### 预期结果
- article_type = "tutorial"
- 03-draft.md 包含"前置准备"、"操作流程"章节
- state.json 包含 tutorial_specific 字段
