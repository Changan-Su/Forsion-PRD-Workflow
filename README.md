# Forsion-PRD 产品需求产出工作流

AI 辅助的结构化产品需求产出工作流，适用于产品经理快速、规范地产出 PRD 文档和高保真原型。

采用「对话式需求采集 → 初版 PRD → HTML 原型验证 → 逻辑补全 → 最终 PRD」的迭代路径，借助 AI 引导完成从模糊想法到结构化产出的全过程。

---

## 核心能力

- **对话式需求采集**：AI 主动按维度评估需求完整度，通过多轮启发式追问替代填表，降低信息收集门槛。
- **原型先行验证**：在业务逻辑成型前先产出高保真 HTML 原型，通过视觉界面发现逻辑漏洞。
- **PRD 与原型联动**：PRD 文档通过 `iframe` 沙盒切片直接嵌入对应功能的可交互原型，规则描述与界面并排呈现。
- **自动化项目初始化**：自动生成标准目录结构（prd/、prototype/、flowcharts/、docs/ 等）并初始化文档库索引。
- **结构化版本管理**：通过文件物理隔离和 PRD 内嵌版本切换器，规范管理多版本迭代历史。

---

## 仓库目录结构

- `pm_workflow_template/`：工作流核心指令定义（`pm_workflow_definition.md`）、标准 PRD 模板（`prd_template.md`）及使用指南。
- `forsion-prd_skill/`：已封装的 Trae/Cursor 专属 AI Skill，支持一键安装调用。

---

## 使用方式（无 Skill 系统）

在任意 AI 助手（如 ChatGPT、Claude 等）中手动使用：

1. 打开 `pm_workflow_template/pm_workflow_definition.md`，将全部内容发送给 AI 助手。
2. 附上你的初步想法或需求描述。
3. 跟随 AI 引导，依次完成：需求采集与确认 → 目录架构搭建 → 第一版 PRD → HTML 原型 → 流程图 → 最终 PRD。

详细说明见 `pm_workflow_template/README.md`。

---

## AI IDE Skill 安装与使用

适用于支持 Skill 扩展的 IDE（Trae、Cursor、Claude Code、Codex CLI 等），安装后输入 `/forsion-prd` 触发工作流。

### 安装步骤

1. 下载或 `git clone` 本仓库到本地。
2. 找到 `forsion-prd_skill` 文件夹。
3. 将该文件夹复制到对应 AI IDE 的全局技能目录：
   - Trae / Cursor：
     - Windows: `C:\Users\<用户名>\.trae\skills\forsion-prd` 或 `.cursor\skills\forsion-prd`
     - Mac/Linux: `~/.trae/skills/forsion-prd` 或 `~/.cursor/skills/forsion-prd`
   - Claude Code: `~/.claude/skills/forsion-prd`
   - Gemini CLI: `~/.gemini/skills/forsion-prd`
4. 重启 AI IDE。

### 触发方式

在 AI 对话框中输入 `/forsion-prd`，然后描述你的项目需求，AI 将自动建立目录结构并开始逐步引导产出文档。

---

进阶推荐：搭配 [Impeccable Skills](https://impeccable.style/) 前端设计专家指令集，可显著提升 HTML 原型的设计质量。
