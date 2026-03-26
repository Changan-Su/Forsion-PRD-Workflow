# Mermaid 流程图规范

## 适用场景

- **步骤五**：产出整体业务流程图（核心操作主线 + 异常分支）。
- **步骤六 §5 详细方案**：每个功能点的交互逻辑流程图。

## 推荐图表类型

| 场景 | 语法 |
|------|------|
| 功能交互分支 | `flowchart TD` |
| 多角色协作 | `sequenceDiagram` |
| 用户状态转换 | `stateDiagram-v2` |

## 语法注意事项

1. **节点 ID 不要用空格**：用 camelCase 或下划线。
   - 正确：`userLogin[用户登录]`
   - 错误：`user login[用户登录]`

2. **标签含特殊字符时用双引号**：
   - 正确：`A["处理 (主流程)"]`
   - 错误：`A[处理 (主流程)]`

3. **边标签含括号时用引号包裹**：
   - 正确：`A -->|"O(1) 查找"| B`
   - 错误：`A -->|O(1) 查找| B`

4. **避免用保留字作节点 ID**：`end`、`subgraph`、`graph` 等。
   - 正确：`endNode[结束]`
   - 错误：`end[结束]`

5. **中文括号必须转义或避免**：全角括号 `（）` 会导致渲染错误，统一使用半角 `()`。

6. **subgraph 用 ID + 标签分离**：
   - 正确：`subgraph auth [认证流程]`
   - 错误：`subgraph 认证流程`

## 示例：功能交互流程图

```mermaid
flowchart TD
    openApp[打开系统] --> checkAuth{是否已登录?}
    checkAuth -- 否 --> showLogin[展示登录界面]
    checkAuth -- 是 --> dashboard[进入工作台]
    showLogin --> inputCreds[输入手机号与验证码]
    inputCreds --> verify{验证成功?}
    verify -- 否 --> showError[提示错误并清空]
    verify -- 是 --> dashboard
```

## 示例：多角色协作时序图

```mermaid
sequenceDiagram
    participant staff as 员工
    participant sys as 系统
    participant owner as 业主
    
    staff->>sys: 进入工地，选择写日报
    sys-->>staff: 自动带出施工节点模板
    staff->>sys: 拍照勾选验收项，提交
    sys->>sys: 生成带水印图文简报
    sys->>owner: 发送推送通知
    owner->>sys: 点击查看并点赞
```
