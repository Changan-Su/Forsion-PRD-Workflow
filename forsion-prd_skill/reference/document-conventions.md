# Document/ 文档记录规范

`Document/` 是项目的开发知识库，贯穿整个工作流生命周期。  
**Log、Bug Reviews、Function Reviews 均自动更新，无需用户提醒。**

## 目录结构

```
Document/
├── vX.X.md                 # 版本汇总文档（每版本一份，关联 Log/Bug/Function）
├── Log/
│   └── vX.X-[主题].md      # 版本开发日志，按阶段增量追加
├── Bugs/
│   ├── Bug Index.md        # 总索引，每次新增 Bug Review 后自动更新
│   └── vX.X-bug-[关键词].md
└── Function/
    ├── Function Index.md   # 总索引，每次新增 Function Review 后自动更新
    └── vX.X-func-[关键词].md
```

---

## 一、Log 规范

### 触发时机（自动，无需提醒）

| 工作流节点 | 触发条件 | Log 更新内容 |
|-----------|---------|------------|
| 步骤三完成 | 初版 PRD 产出 | 需求采集结论、PRD 骨架结构 |
| 步骤四每轮迭代 | 用户提出修改意见并完成 | 原型变更内容、发现的交互问题、PRD 同步修改 |
| 步骤六完成 | 最终 PRD 产出 | 交付物清单、各模块完成状态 |
| 步骤七版本迭代 | 新版本启动 | 迭代范围、与上一版本差异、是否否定前期方案 |

Log 文件按版本命名（`v1.0-初版PRD.md`），同一版本内跨阶段**增量追加**，不新建文件。

### Log 文件模板

```markdown
# vX.X [版本主题]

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

## 修正记录

> 如果本次否定或修复了前期内容，在此标注。

- [修正项]：原方案是 xxx，现改为 yyy，原因是 zzz
```

---

## 二、Bug Review 规范

### 触发时机（自动，无需提醒）

| 触发场景 | 说明 |
|---------|------|
| 步骤四原型审查中发现并修复了交互问题 | 包括逻辑缺陷、遗漏状态、交互死路等 |
| PRD §七「异常与边界处理」新增了条目 | 每新增一条有解决方案的异常，写一篇 Bug Review |
| PRD §五 规则描述因问题被修正 | 任何因 bug 导致的规则更改 |

### 命名格式

`vX.X-bug-[问题关键词].md`，例：`v1.0-bug-focus-mode-not-locking.md`

### Bug Review 模板

```markdown
# Bug Review: [问题标题]

**版本**：vX.X
**日期**：YYYY-MM-DD
**严重程度**：高 / 中 / 低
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

每次新增 Bug Review 后，在 `Bug Index.md` 中最顶部插入新行：

```markdown
# Bug Index

| 版本 | 问题 | 严重程度 | 状态 | 文件 |
|------|------|---------|------|------|
| v1.0 | Focus Mode 未锁定无关区域 | 高 | 已解决 | [v1.0-bug-focus-mode-not-locking.md](v1.0-bug-focus-mode-not-locking.md) |
```

---

## 三、Function Review 规范

### 触发时机（自动，无需提醒）

| 触发场景 | 说明 |
|---------|------|
| 步骤四用户对某功能模块的原型表示满意 | 每个达到用户满意的核心功能模块写一篇 |
| 步骤六最终 PRD §五 中完成某个详细方案模块 | 每个 §五 子模块对应一篇 Function Review |
| 步骤七版本迭代中有新增功能 | 新增的功能点完成后写 |

### 命名格式

`vX.X-func-[功能关键词].md`，例：`v1.0-func-iframe-focus-mode.md`

### Function Review 模板

```markdown
# Function Review: [功能名称]

**版本**：vX.X
**日期**：YYYY-MM-DD
**关联 PRD**：[prd/prd_vX.X.html §5.X]

---

## 功能描述

[这个功能是什么？解决什么问题？]

## 实现方案

### 技术选型

[用了什么技术/工具？为什么选它？]

### 核心实现

[关键代码逻辑或流程说明]

### 文件清单

| 文件 | 作用 |
|------|------|
| `prototype/prototype_vX.X.html` | ... |

## 接口与适配

> 如果该功能具有跨项目接入意义，说明接口和适配方式。

- **输入**：...
- **输出**：...
- **适配方式**：...

## 参考资料

- [相关链接或文档]
```

### Function Index 维护

每次新增 Function Review 后，在 `Function Index.md` 中最顶部插入新行：

```markdown
# Function Index

| 版本 | 功能 | 类型 | 关联 PRD | 文件 |
|------|------|------|---------|------|
| v1.0 | iframe 沙盒切片与 Focus Mode | 前端交互 | §5.1 | [v1.0-func-iframe-focus-mode.md](v1.0-func-iframe-focus-mode.md) |
```

---

## 四、版本汇总文档（Version Document）

### 触发时机（自动）

每个版本完成时（步骤六 PRD 交付 / 步骤七版本迭代）**自动创建或更新**版本汇总文档。

### 位置与命名

`Document/vX.X.md`

### 版本汇总文档模板

```markdown
# vX.X 版本汇总

**版本**：vX.X
**日期**：YYYY-MM-DD
**状态**：进行中 / 已交付 / 已归档

---

## 版本目标

[本版本要解决什么问题？达到什么状态？]

## 交付物清单

| 文件 | 类型 | 状态 |
|------|------|------|
| [prd/prd_v1.0.html](../prd/prd_v1.0.html) | PRD | 已定稿 |
| [prototype/prototype_v1.0.html](../prototype/prototype_v1.0.html) | 原型 | 已定稿 |
| [flowcharts/main_v1.0.md](../flowcharts/main_v1.0.md) | 流程图 | 已完成 |

## 关联开发日志

- [v1.0-初版PRD.md](Log/v1.0-初版PRD.md)

## 关联 Bug Reviews

- [v1.0-bug-xxx.md](Bugs/v1.0-bug-xxx.md)：问题简述

> 本版本无 Bug 记录，则写「无」

## 关联 Function Reviews

- [v1.0-func-xxx.md](Function/v1.0-func-xxx.md)：功能简述

## 版本变更摘要

[与上一版本相比，新增了什么、修改了什么、下线了什么]

## 遗留问题

[本版本已知但未解决的问题，作为下一版本输入]
```
