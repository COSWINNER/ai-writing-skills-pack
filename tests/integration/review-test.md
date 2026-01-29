# 测评类集成测试

## 测试用例 1: 工具测评

### 选题
"VSCode vs WebStorm：2025年深度对比"

### 验证点
- [ ] 正确识别为 review 类型
- [ ] 收集测评框架（性能、功能、生态等维度）
- [ ] 收集对比对象
- [ ] 收集测试方法
- [ ] 预测试引导正常触发
- [ ] 生成草稿包含测评类专属字段
- [ ] state.json 正确记录测评类字段

### 测试步骤
1. 运行 /ai-writing:start
2. 输入项目名: "编辑器测评"
3. 运行 /ai-writing:topic-generation
4. 选择测评类选题
5. 运行 /ai-writing:draft-collaboration
6. 验证类型识别
7. 完成对话流程
8. 验证预测试引导
9. 检查 03-draft.md 内容
10. 检查 state.json 字段

### 预期结果
- article_type = "review"
- 03-draft.md 包含"测评框架"、"对比对象"章节
- state.json 包含 review_specific 字段
