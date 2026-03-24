# IP 适配规则说明文档

## 核心设计要求
1. **探身子分层动效**：IP 身体在内容区下方，手在内容区上方。Hover 时产生视差探头效果。
2. **零延迟同步缩放**：IP 必须与主内容区同步居中，无任何滞后感。
3. **自适应降级**：屏幕宽度小于 1120px 时，IP 隐藏并转化为 Meta 栏按钮。
4. **常驻入口**：底部居中常驻“去扣子聊聊”按钮。

## 研发实现建议 (纯 CSS 方案)

### 1. 解决同步延迟 (Sync Positioning)
不要使用 `calc(50vw)`。为了让 IP 与 `margin: auto` 的内容区 100% 同步，建议内容区也采用 `left: 50% + margin-left` 的定位方式，使其处于同一坐标系。

### 2. 探身子分层 (The Sandwich Effect)
通过 `z-index` 控制：
- 身体 (Body): `z-index: 5`
- 阅读区 (Reading Area): `z-index: 10`
- 手部 (Hand): `z-index: 15`
*注意：不要在父容器设置 z-index 导致层叠上下文被打包。*

### 3. 响应式断点 (Breakpoint: 1120px)
使用 `@media (max-width: 1120px)`：
- 隐藏悬浮 IP 相关元素。
- 展示内联按钮 `.inline-ip-button`。
- 内容区改为 `width: 92%` 并绝对居中。

## 目录结构
- `index.html`: 包含所有结构和样式。
- `image/`: 存放 IP 素材。
