---
name: ai-writing:start
description: 创建或管理AI写作项目，初始化项目结构，引导用户开始写作流程。当用户想要开始新的AI技术文章写作项目，或继续现有项目时使用此skill。
---

## 触发条件

**何时使用**：
- 用户说"开始写作"、"新建项目"、"创建写作项目"
- 用户说"继续写作"、"查看项目"、"项目管理"
- 用户第一次使用AI写作skill包
- 用户想切换到不同的写作项目

**前置条件**：
- 无（这是入口skill，可以随时触发）

## 流程模式选择

**用户指导**：
- 首次使用时会询问你希望使用哪种写作模式
- 不同模式适合不同场景和经验水平的用户
- 你可以随时在项目间切换模式

**执行**：
使用AskUserQuestion询问用户选择写作模式：

**选项1：完整流程**（推荐新手）
- 包含所有阶段：热点分析 → 选题 → 草稿 → 正文 → 审查 → 读者测试 → 配图
- 每步都有详细引导和说明
- 适合：第一次使用、需要完整指导、想要系统化写作的用户
- 优点：质量保证、不会遗漏步骤、有读者测试验证

**选项2：快速流程**
- 跳过热点分析，直接从选题开始
- 减少交互轮次和辅助说明
- 适合：已有明确方向、想要快速开始、熟练用户
- 优点：节省时间、直接进入主题

**选项3：自由模式**
- 不使用state.json跟踪进度
- 随时跳转到任何skill
- 完全由用户控制流程
- 适合：熟练用户、特殊需求、非标准写作流程
- 优点：最大灵活性

**选项4：继续现有项目**
- 列出所有现有项目
- 选择要继续的项目
- 显示当前进度和下一步
- 适合：之前创建过项目、想要继续写作

根据用户选择，执行相应的初始化流程。

## 场景判断和执行

**用户指导**：
- 将检查你的AI写作环境
- 根据你的选择创建新项目或继续现有项目
- 会提供清晰的进度说明

**执行**：
根据情况执行相应操作：
- **首次使用**：创建完整的目录结构和配置文件
- **继续现有项目**：列出项目，让用户选择
- **创建新项目（完整流程）**：询问主题，创建项目目录和state.json
- **创建新项目（快速流程）**：跳过trend-analysis，直接创建state.json并设置current_stage为"topic-generation"

## 首次使用初始化

**用户指导**：
- 检测到你是第一次使用AI写作skill包
- 将创建必要的目录结构和配置文件
- 这些配置将用于所有写作项目

**执行**：
创建以下结构：
```
ai-writing/
  config/
    writing-style.md        # 写作风格配置（H-B-I-A模型）
    review-standards.md     # 审查标准配置
    citation-validation.md  # 引用验证规范（来自content-review技能）
    title-formulas.md       # 标题公式库（来自references目录）
  projects/
    {项目1}/
    {项目2}/
    ...
```

**初始化配置文件**：
- 复制references目录下的所有模板文件到config目录
- 包括：writing-style.md, review-standards.md, title-formulas.md
- 复制content-review技能的references/citation-validation.md到config目录
- 确保所有配置文件都可访问

配置文件模板在当前skill的references目录下。

**完成标准**：
✅ ai-writing目录已创建
✅ config目录已创建
✅ writing-style.md已创建（从references复制）
✅ review-standards.md已创建（从references复制）
✅ title-formulas.md已创建（从references复制）
✅ citation-validation.md已创建（从content-review/references复制）
✅ projects目录已创建

## 创建新项目

**用户指导**：
- 将为你创建一个新的写作项目
- 需要你提供项目的主题或方向
- 会自动生成项目目录和状态文件

**执行**：
1. **询问项目主题**
   - 使用AskUserQuestion询问："你想写什么主题的文章？"
   - 可以是一句话描述，如"RAG技术实践"、"AI Agent开发"等

2. **生成项目目录名**
   - 格式：`YYYY-MM-DD-主题关键词`
   - 示例：`2025-01-27-rag-practice`、`2025-01-27-ai-agent-dev`
   - 关键词从主题中提取，使用英文小写和连字符

3. **创建项目目录**
   - 在`ai-writing/projects/`下创建项目目录
   - 使用Bash命令执行

4. **初始化state.json**
   - 根据references/state-template.json创建项目的state.json
   - 根据选择的模式设置current_stage：
     - 完整流程：`current_stage: "trend-analysis"`
     - 快速流程：`current_stage: "topic-generation"`
   - 记录项目创建时间和主题

**完成标准**：
✅ 项目目录已创建
✅ state.json已初始化
✅ current_stage已正确设置
✅ 项目名称已记录

## 继续现有项目

**用户指导**：
- 将列出所有现有的写作项目
- 你可以选择要继续的项目
- 会显示当前进度和下一步建议

**执行**：
1. **列出所有项目**
   - 使用Bash命令列出`ai-writing/projects/`下的所有目录
   - 读取每个项目的state.json获取项目名称和进度

2. **显示项目列表**
   - 格式：
     ```
     现有项目：
     1. {项目名} - 创建于{日期} - 进度：{当前阶段}
     2. {项目名} - 创建于{日期} - 进度：{当前阶段}
     ...
     ```

3. **让用户选择**
   - 使用AskUserQuestion让用户选择要继续的项目
   - 提供"取消"选项

4. **显示选中项目的详细信息**
   - 读取该项目的state.json
   - 显示项目名称、创建时间、当前阶段
   - 进度可视化：
     ```
     当前项目: {project_name}
     创建时间: {created_at}
     当前阶段: {current_stage}

     进度可视化：
     [✓ 热点分析] [✓ 选题生成] [→ 草稿共创] [ 正文编写] [ 标题编写] [ 内容审查] [ 读者测试] [ 配图插入]
     ```

5. **引导下一步**
   - 根据current_stage提示用户运行对应的skill
   - 提供快速命令

**引导规则**：
- `trend-analysis`: 运行 `/ai-writing:trend-analysis` 开始热点分析
- `topic-generation`: 运行 `/ai-writing:topic-generation` 开始选题生成
- `draft-collaboration`: 运行 `/ai-writing:draft-collaboration` 开始草稿共创
- `content-writing`: 运行 `/ai-writing:content-writing` 开始正文编写
- `title-writing`: 运行 `/ai-writing:title-writing` 开始标题编写
- `content-review`: 运行 `/ai-writing:content-review` 开始内容审查
- `reader-testing`: 运行 `/ai-writing:reader-testing` 开始读者测试
- `image-placeholder`: 运行 `/ai-writing:image-placeholder` 开始配图规划
- `completed`: 项目已完成，可以查看最终成果

## 完成标准

**首次使用**：
✅ 目录结构已创建
✅ 配置文件已复制
✅ 引导用户选择下一步

**创建新项目**：
✅ 项目目录已创建
✅ state.json已初始化
✅ 已显示项目信息和下一步引导

**继续现有项目**：
✅ 已列出所有项目
✅ 用户已选择项目
✅ 已显示项目进度和下一步建议

## 下一步引导

根据用户的场景和选择，提供相应的下一步引导：

**首次使用完成后**：
```
✅ 写作环境已配置完成！

下一步：
1. 创建新项目 - 再次运行本skill选择"创建新项目"
2. 或使用其他skill直接开始写作
```

**创建新项目后（完整流程）**：
```
✅ 项目"{project_name}"已创建！

当前进度：[→ 热点分析] [ 选题生成] [ 草稿共创] [ 正文编写] [ 标题编写] [ 内容审查] [ 读者测试] [ 配图插入]

建议操作：
运行 `/ai-writing:trend-analysis` 开始热点分析，寻找写作方向
```

**创建新项目后（快速流程）**：
```
✅ 项目"{project_name}"已创建！（快速模式）

当前进度：[⊘ 热点分析] [→ 选题生成] [ 草稿共创] [ 正文编写] [ 标题编写] [ 内容审查] [ 读者测试] [ 配图插入]

建议操作：
运行 `/ai-writing:topic-generation` 直接开始选题
```

**继续现有项目后**：
```
当前项目：{project_name}
进度：[根据current_stage显示]

下一步：
运行 /ai-writing:{current_stage} 继续写作
```

## 处理特殊情况

### 用户想切换模式
- **场景**：用户在快速流程中想切换到完整流程
- **处理**：
  - 允许用户随时切换模式
  - 更新state.json记录当前模式
  - 调整current_stage（如果需要）

### 用户想删除项目
- **场景**：用户想删除某个项目
- **处理**：
  - 使用AskUserQuestion确认删除操作
  - 警告：删除后无法恢复
  - 使用Bash命令删除项目目录
  - 更新项目列表

### 用户想重命名项目
- **场景**：用户想修改项目名称
- **处理**：
  - 询问新的项目名称
  - 使用Bash命令重命名项目目录
  - 更新state.json中的project_name

### 项目目录损坏或state.json丢失
- **场景**：state.json文件损坏或丢失
- **处理**：
  - 检测到错误时告知用户
  - 提供修复选项：
    - 从备份恢复（如果有）
    - 重新初始化state.json（会丢失进度信息）
    - 删除项目重新开始

### 用户想跳过某个阶段
- **场景**：用户想跳过某个写作阶段
- **处理**：
  - 询问跳过原因
  - 如果合理，提供快速跳转选项
  - 更新state.json的current_stage
  - 说明跳过的风险

### 用户困惑或不知道如何开始
- **场景**：用户对流程不熟悉，需要帮助
- **处理**：
  - 提供简化的说明
  - 推荐使用"完整流程"模式
  - 提供示例项目流程
  - 或询问具体困惑点并针对性解答

## AI执行指南

### 目录管理
- **首次初始化**：使用`mkdir -p`创建多级目录
- **检查目录是否存在**：使用`test -d`检查
- **列出项目目录**：使用`ls -1`只显示目录名
- **项目目录命名**：
  - 使用日期前缀：`date +%Y-%m-%d`
  - 关键词提取：取主题中的2-3个关键词
  - 转换为英文小写，用连字符连接

### 状态管理
- **读取state.json**：使用Read工具
- **创建state.json**：使用Write工具，基于template
- **更新state.json**：使用Edit工具修改特定字段
- **必填字段**：
  - project_name: 用户输入的主题
  - created_at: ISO格式时间戳
  - updated_at: 每次更新时刷新
  - current_stage: 当前所处的阶段

### 用户交互策略
- **多使用选择题**：降低用户思考成本
- **提供取消选项**：每个AskUserQuestion都要有"取消"选项
- **清晰说明后果**：删除、跳过等操作要说明影响
- **实时反馈**：每步操作完成后立即反馈结果

### 进度可视化
- **使用符号**：✓已完成、→进行中、⊘跳过、 未开始
- **保持一致**：所有skill使用相同的进度条格式
- **更新及时**：每个skill完成后更新进度条

### 错误处理
- **目录创建失败**：检查权限，提供替代方案
- **state.json损坏**：提供修复或重新初始化选项
- **项目不存在**：提示用户检查或重新创建
- **权限问题**：提供解决建议（检查目录权限等）

### 质量控制
- **项目名称唯一性**：确保同一天内不会创建重名项目
- **state.json完整性**：创建后验证所有必需字段存在
- **配置文件存在性**：首次使用时验证config文件已创建
- **用户输入验证**：项目主题不能为空或过于简短
