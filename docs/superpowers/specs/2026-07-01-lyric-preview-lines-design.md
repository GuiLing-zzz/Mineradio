---
name: lyric-preview-lines
description: 歌词预览行数滑块——在 FX 面板歌词设置中加入 0~5 行预览控制
metadata:
  type: project
---

# 歌词预览行数设计文档

**日期**：2026-07-01  
**作者**：沈弦  
**范围**：普通歌词面板（主界面滚动歌词）

---

## 需求

在 FX 面板歌词设置（`#fx-lyric-fold`）中加入一个滑块，控制歌词面板显示的预览行数：

- **0**：仅显示当前行，其余行淡出（opacity 0.12），保留空间感
- **1–5**：当前行 + 后续 N 行可见，按距离指数衰减 opacity

状态跨会话持久化，切歌后设置保持。

---

## 架构

### 新增控件

文件：`public/index.html`  
位置：`#fx-lyric-fold` 内，角度滑块（`#fx-lyrictilty`）之后

```html
<div class="fx-slider">
  <label>预览行数</label>
  <input type="range" id="fx-lyric-preview" min="0" max="5" step="1" value="2"
         oninput="setLyricPreview(this.value)">
  <output id="fx-lyric-preview-out">2</output>
</div>
```

### 状态存储

`fx` 对象新增字段：

```js
lyricPreviewLines: 2  // 默认值，持久化到 localStorage
```

通过现有 `saveLyricLayout()` 保存，加载时从 `fx` 对象读取并初始化滑块。

---

## 实现细节

### setLyricPreview(n)

新增函数，调用时：
1. `fx.lyricPreviewLines = parseInt(n)`
2. 更新 `#fx-lyric-preview-out` 文本显示
3. `saveLyricLayout()`
4. 触发歌词行重渲染

### 歌词行 opacity 计算

修改现有歌词行渲染逻辑，当前行之后各行 opacity 规则：

| 行位置 | opacity 公式 |
|--------|-------------|
| 当前行 | 1.0 |
| 后续第 k 行（k ≤ n） | `0.6 × 0.55^(k-1)` |
| n 之外的后续行 | 0.12 |
| 过去的行 | 维持现有行为不变 |

指数衰减效果：+1行 ≈ 0.60，+2行 ≈ 0.33，+3行 ≈ 0.18。

---

## 边界处理

- **歌曲末尾行不足 N 行**：显示剩余所有行，不报错
- **纯音乐/无歌词**：滑块存在但无视觉效果，无需特殊处理
- **首次启动无存储值**：默认 `lyricPreviewLines: 2`

---

## 验证步骤

1. 拖动滑块 0→5，歌词面板实时响应，opacity 变化符合预期
2. 切歌后重新打开 FX 面板，滑块值与上次设置一致
3. 进入歌曲最后 3 行，预览行不越界，无 JS 错误
