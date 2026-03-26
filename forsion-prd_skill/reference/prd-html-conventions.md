# PRD HTML 排版与结构规范

## 格式要求

- 必须使用 HTML 格式输出，确保独立运行（浏览器直接打开可用）。
- 强制使用 Tailwind CSS（CDN）。

## 排版规范

### 目录导航（TOC）

页面左侧或顶部提供悬浮目录导航，支持快速跳转到各章节。

### 字体层级与间距

| 层级 | 用途 | 建议样式 |
|------|------|----------|
| H1 | 页面标题 | 文档标题，唯一 |
| H2 | 章节标题 | 如"一、需求背景" |
| H3 | 模块标题 | 如功能模块名 |

- `line-height`: 1.6
- 段落间距: `margin-bottom: 1.5rem`

### 版本切换器

PRD HTML 页面右上角必须有版本切换下拉菜单，用户可跳转到其他版本。若当前为历史版本，页面顶部显示警告横幅。

## 标准目录结构（10 章）

1. **项目信息与版本记录**（含右上角版本切换下拉菜单）
2. **一、需求背景**（现状问题、为什么现在做）
3. **二、需求目标**（目标类型、描述、衡量指标、目标值）
4. **三、用户与使用场景**（典型用户与 User Journey）
5. **四、需求功能清单**（骨架与优先级）
6. **五、详细方案**（带原型沙盒切片，参见 [iframe-sandbox-spec.md](iframe-sandbox-spec.md)）
7. **六、业务流程图**（Mermaid 格式，参见 [mermaid-guidelines.md](mermaid-guidelines.md)）
8. **七、异常与边界处理**（断网、空状态、无权限等）
9. **八、数据追踪与埋点**（可选）
10. **九、未来演进规划**（Roadmap）
11. **十、附件**（数据字典/工艺标准等）

## 文档库索引同步

每次产出新文件或变更内容，必须同步更新 `docs/index.html`：

1. 在 `#changelog` 最顶部插入 `timeline-dot` 变更条目
2. 更新 `#last-updated` 日期和 `#project-version` 版本号
3. 在对应列表区域添加或更新 `doc-card` 条目（`#prd-list` / `#proto-list` / `#chart-list` / `#annex-list`）
4. 更新统计数字（`#stat-prd` / `#stat-proto` / `#stat-chart` / `#stat-changes`）
5. 同步侧边栏统计（`#nav-stat-prd` / `#nav-stat-proto` / `#nav-stat-chart` / `#nav-stat-changes`）
6. `doc-card` 上的 `data-searchable` 属性包含标题、版本、关键词（供页面搜索功能使用）

## 版本记录行格式

```
| YYYY-MM-DD | vX.X | [简明描述：新增/修改/修复了什么] | AI |
```

## Impeccable Skills 集成（可选）

如果用户安装了 [Impeccable](https://impeccable.style/)，在生成 PRD 时调用相关指令（如 `/typeset`、`/arrange`、`/colorize`）对排版进行高级 UI 升级。

安装命令：`npx skills add pbakaus/impeccable`
初始化：在对话框输入 `/teach-impeccable`
