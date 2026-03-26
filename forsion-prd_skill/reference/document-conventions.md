# Document/ 文档记录规范

`Document/` 是项目的开发知识库，贯穿整个工作流生命周期。

## 目录结构

```
Document/
├── Log/                    # 版本开发日志
│   └── v1.0-xxx.md         # 按版本命名
├── Bugs/                   # Bug 记录
│   ├── Bug Index.md        # 总索引（每次 Bug Review 更新后同步）
│   └── v1.0-bug-xxx.md     # 按版本+问题命名
└── Function/               # 功能实现方案
    ├── Function Index.md   # 总索引（每次 Function Review 更新后同步）
    └── v1.0-func-xxx.md    # 按版本+功能命名
```

## Log 规范

Log 在每个阶段性开发完成后**自动增量更新**（无需用户提醒）。

### 触发时机

| 工作流节点 | Log 更新内容 |
|-----------|------------|
| 步骤三完成（初版 PRD） | 记录需求采集结论、PRD 骨架确定 |
| 步骤四每轮迭代 | 记录原型变更、发现的交互问题、PRD 同步修改 |
| 步骤六完成（最终 PRD） | 记录最终交付物清单、各模块完成状态 |
| 步骤七版本迭代 | 记录新版本变更范围、与上一版本差异 |

### Log 文件格式

```markdown
# vX.X [项目名/版本主题]

**日期**：YYYY-MM-DD
**版本**：vX.X

---

## 变更概要

[一段话概括本次开发内容]

## 具体变更

### 1. [变更项标题]
- 做了什么
- 实现方式
- **原因**：为什么这么做

### 2. [变更项标题]
...

## 修正记录

> 如果本次开发否定或修复了前期内容，在此标注。

- [修正项]：原方案是 xxx，现改为 yyy，原因是 zzz
```

## Bug Review 规范

Bug Review 由**用户提醒时**创建，是一篇可供未来参考的问题分析报告。

### 命名格式

`vX.X-bug-[问题关键词].md`，如 `v1.0-bug-focus-mode-not-locking.md`

### Bug Review 模板

```markdown
# Bug Review: [问题标题]

**版本**：vX.X
**日期**：YYYY-MM-DD
**严重程度**：高/中/低
**状态**：已解决 / 待修复

---

## 问题描述

[现象是什么？在什么条件下发生？]

## 复现步骤

1. ...
2. ...

## 根因分析

[为什么会出现这个问题？]

## 解决方案

[如何修复的？修改了哪些文件？]

## 参考资料

- [相关链接或文档]

## 经验总结

[下次如何避免类似问题？]
```

### Bug Index 维护

每次新增或更新 Bug Review 后，在 `Bug Index.md` 中同步更新：

```markdown
# Bug Index

| 版本 | 问题 | 严重程度 | 状态 | 文件 |
|------|------|---------|------|------|
| v1.0 | Focus Mode 未锁定无关区域 | 高 | 已解决 | [v1.0-bug-focus-mode-not-locking.md](v1.0-bug-focus-mode-not-locking.md) |
```

## Function Review 规范

Function Review 由**用户提醒时**创建，是一篇可复现的功能实现方案。

### 命名格式

`vX.X-func-[功能关键词].md`，如 `v1.0-func-iframe-sandbox-slicing.md`

### Function Review 模板

```markdown
# Function Review: [功能名称]

**版本**：vX.X
**日期**：YYYY-MM-DD

---

## 功能描述

[这个功能是什么？解决什么问题？]

## 实现方案

### 技术选型

[用了什么技术/工具？为什么选它？]

### 核心实现

[关键代码或流程说明]

### 文件清单

| 文件 | 作用 |
|------|------|
| `xxx.html` | ... |

## 接口与适配

> 如果该功能具有跨项目接入的联动意义，说明接口和适配方式。

- **输入**：...
- **输出**：...
- **适配方式**：...

## 参考资料

- [相关链接或文档]
```

### Function Index 维护

每次新增或更新 Function Review 后，在 `Function Index.md` 中同步更新：

```markdown
# Function Index

| 版本 | 功能 | 类型 | 文件 |
|------|------|------|------|
| v1.0 | iframe 沙盒切片与 Focus Mode | 前端交互 | [v1.0-func-iframe-sandbox-slicing.md](v1.0-func-iframe-sandbox-slicing.md) |
```
