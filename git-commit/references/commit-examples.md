# 中文 Commit Message 参考示例

## 项目实际风格参考

当前项目 Ideal ERP 使用的 commit message 风格：

```
<type>(<scope>): <中文描述>
```

如果改动跨度大（涉及多个层），也可以省略 scope 写概括信息。

## 按场景分类示例

### 新功能（feat）

```
feat: 新增物料分类 CRUD 功能
feat(web): 新增库存预警列表页面
feat(infrastructure): 实现 MenuRepository
feat(application): 新增 GetMenuTreeForCurrentUserQuery
feat(domain): 新增 Menu 聚合
feat(inventory): 新增入库单审核后自动生成库存流水
```

### 修复 Bug（fix）

```
fix: 修复入库单审核后库存未更新的问题
fix: 修复 Users/Roles IDENTITY_INSERT 冲突，迁移重建
fix(web): 修复筛选条件重置后分页未重置的问题
fix: 修复负数库存校验未生效的问题
```

### 重构（refactor）

```
refactor(web): 重构生产工单列表页面，提取共用组件
refactor: 迁移重建、修复重复代码及 SDK 版本调整
refactor(application): 提取通用查询逻辑到 BaseQueryHandler
refactor(infrastructure): 统一仓储基类实现
```

### 文档（docs）

```
docs: 补充库存模块 API 文档
docs: 更新 AGENTS.md 中的库存规则
docs: 新增数据库表结构设计文档
```

### 测试（test）

```
test: 新增入库单审核单元测试
test(domain): 覆盖库存状态机边界值
test: 补充租户隔离集成测试
```

### 杂项（chore）

```
chore: 升级 Serilog 版本到 4.0
chore: 更新 Docker Compose 配置
chore: 调整解决方案文件结构
```

## 组合变化示例

### 多 scope 的宽泛修改

如果一次改动涉及多个模块层，可以不写 scope 或写概括 scope：

```
feat: 新增部门和产线管理功能
fix: 修复多个查询场景的租户过滤遗漏
refactor: 统一各模块的异常处理方式
```

### 较复杂的改动

可以用逗号或顿号连接多个动作：

```
feat: 新增物料分类管理，完善编码唯一性校验
feat(web): 重构列表页面 UI，新增部门和产线管理
fix: 修复 Users/Roles IDENTITY_INSERT 冲突，命名空间调整
```

## 不建议的写法

```
❌ 已修改代码                   （缺乏具体性）
❌ 修bug                        （口语化，类型不明确）
❌ update                       （英文/不明确）
❌ 2024-01-01 的工作             （无意义）
❌ fix some issues              （描述模糊）
✅ fix: 修复入库单审核后库存未更新的问题
```

## 规则总结

| 规则 | 说明 |
|------|------|
| 语言 | 中文描述，英文 type/scope |
| 格式 | `type(scope): 描述` |
| 长度 | 描述不超过 50 个中文字符 |
| 开头 | 动词：新增、修复、重构、删除、升级等 |
| 单次提交 | 聚焦一个主题，避免混合无关改动 |
| 一致性 | 先看最近 5 条 commit 再写，风格统一 |
