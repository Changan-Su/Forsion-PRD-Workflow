# iframe 沙盒切片与 Focus Mode 规范

PRD "详细方案"中每个核心功能点的原型嵌入，必须遵循以下规范。

## 原型切片三要素

对于每一个核心功能点，必须包含：

1. **交互逻辑流程图**：使用 Mermaid 画出该功能的具体交互分支和异常流转。
2. **详细规则描述**：文字说明触发条件、交互反馈、异常处理（如断网、空数据）。
3. **专注模式沙盒切片**：使用 `<iframe>` 嵌入对应原型。

## Focus Mode 实现

### 原型端（prototype HTML）

在原生 JavaScript 中加入 URL 参数解析逻辑：

```javascript
const params = new URLSearchParams(window.location.search);
const focusTarget = params.get('focus');
if (focusTarget) {
  document.querySelectorAll('[data-feature]').forEach(el => {
    if (el.dataset.feature !== focusTarget) {
      el.style.pointerEvents = 'none';
      el.style.opacity = '0.5';
    }
  });
}
```

### PRD 端（iframe 嵌入）

1. **Hash 路由定位**：确保原型 HTML 支持 URL Hash 路由（如 `index.html#login`）。
2. **Focus 模式参数**：在 iframe 的 src 中加上专注参数（如 `?sandbox=true&focus=login`），原型代码据此锁定无关功能。
3. **尺寸控制**：
   - 移动端原型：`width: 375px; height: 812px;`，可通过 `transform: scale(0.7)` 缩小。
   - Web 端/后台原型：`width: 100%; height: 600px;`。
   - 去除边框：`border: none; background: transparent;`。
4. **沙盒隔离**：添加 `sandbox="allow-scripts allow-same-origin"` 属性。

## HTML 结构模板

```html
<div class="feature-module">
  <h3>功能：[功能名称]</h3>
  <div class="feature-content" style="display: flex; gap: 20px;">
    <div class="logic-rules" style="flex: 1;">
      <h4>交互流程图</h4>
      <div class="mermaid">
        flowchart TD
        ...
      </div>
      <h4>规则描述</h4>
      <ul>
        <li><strong>触发条件</strong>: ...</li>
        <li><strong>交互反馈</strong>: ...</li>
        <li><strong>异常处理</strong>: ...</li>
      </ul>
    </div>
    <div class="sandbox-preview">
      <div style="background: #f3f4f6; padding: 8px 12px; font-size: 12px; color: #6b7280; border-bottom: 1px solid #e5e7eb;">
        专注模式演示 — 已锁定无关功能
      </div>
      <iframe
        src="../prototype/prototype_v1.0.html?sandbox=true&focus=feature_id#feature_id"
        style="width:375px; height:812px; border:none;"
        sandbox="allow-scripts allow-same-origin">
      </iframe>
    </div>
  </div>
</div>
```
