---
name: git-commit
description: 在提交代码到 Git 时自动生成符合项目规范的中文提交信息。当 Codex 需要创建 git commit 时触发，从 git diff 分析变更内容并用中文撰写语义清晰、格式规范的提交信息。
---

# Git 中文提交

## 触发条件

当你准备创建 git commit（包括通过 `git commit`、`git add` + `git commit`、或在工作流中自动提交）时，先做以下判断：

1. 用户是否已指定 commit message？若已指定，直接使用用户的 message，不需要调用本技能。
2. 若用户未指定，调用本技能生成中文 commit message。

## 工作流程

### 1. 分析变更内容

运行以下命令了解此次提交的范围：

```bash
git diff --cached --stat     # 查看改动的文件列表
git diff --cached            # 查看具体的代码变更
```

如果暂存区为空但有未暂存的文件改动（用户通常不区分 add 和 commit），先确认用户意图：
- 若用户明确要"提交所有改动"，则先 `git add -A`，再继续。
- 若不确定，问用户是否要把所有改动都提交。

### 2. 生成 commit message

根据 `git diff --cached` 的分析结果，撰写一条中文 commit message。

**格式**：严格遵循 Conventional Commits 规范，主体内容使用中文。

```
<type>(<scope>): <中文描述>
```

**type 取值**：

| type | 使用场景 |
|------|----------|
| feat | 新功能 |
| fix | 修复 Bug |
| refactor | 重构（不改变外部行为的代码调整） |
| docs | 文档变更 |
| test | 测试相关 |
| chore | 构建、CI、依赖等杂项 |
| style | 代码格式调整（非业务逻辑） |
| perf | 性能优化 |

**scope**（可选）：标明改动影响的模块层级或功能域，从以下取值（如果匹配）：

| scope | 对应项目层 |
|-------|------------|
| domain | ErpPlatform.Domain |
| application | ErpPlatform.Application |
| infrastructure | ErpPlatform.Infrastructure |
| web | ErpPlatform.Web |
| 或具体模块名 | MasterData、Inventory、Production 等 |

**描述规则**：
- 使用中文，简洁明了，不超过 50 个中文字符。
- 说明"做了什么"，不需要解释"为什么"（原因可以写在 body 中）。
- 使用动词开头：新增、修复、重构、删除、升级、调整、合并等。
- 如果改动涉及多个方面，用顿号或逗号分隔。

**示例**：

```
feat: 新增物料分类 CRUD 功能
fix: 修复入库单审核后库存未更新的问题
refactor(web): 重构生产工单列表页面，提取共用组件
docs: 补充库存模块 API 文档
chore: 升级 Serilog 版本到 4.0
feat(production): 新增 BOM 版本管理功能
```

### 3. 提交

```bash
git commit -m "生成的 commit message"
```

如果用户希望自动推送，再执行：

```bash
git push
```

## 特殊场景处理

- **多个不相关改动**：如果 `git diff` 显示多个完全不相关的模块改动（如同时改库存和生产），且改动较大，建议拆分为多个提交。询问用户是否要拆分为多个 commit。
- **仅小范围修改**：直接生成一条概括性的 commit message。
- **合并提交**：如果分析发现是 merge commit 或已经包含了合并信息，直接保留。
- **项目 AGENTS.md 约束**：如果项目 AGENTS.md 或其他规范文件中有关于 commit message 的特殊要求，优先遵循项目规范。

## 项目风格适配

生成 message 前先看一眼最近的 commit 风格，保持一致性：

```bash
git log --oneline -5 --format="%s"
```

## 参考

可阅读 [references/commit-examples.md](references/commit-examples.md) 获取更多中文 commit message 示例。
