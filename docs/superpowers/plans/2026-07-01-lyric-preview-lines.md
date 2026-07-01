# 歌词预览行数 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在 FX 面板歌词设置里加入预览行数滑块（0–5），控制 Three.js 舞台歌词同时显示当前行 + 后续 N 行。

**Architecture:** 在 `stageLyrics` 对象加入 `upcoming[]` 数组存放预渲染的未来行 mesh；切换当前行时重建 upcoming 列表；每帧 tick 中对 upcoming mesh 做透明度和位置维护。`fx.lyricPreviewLines` 存储设置，走现有 `saveLyricLayout()` 持久化。

**Tech Stack:** Three.js（shader uniform opacity）、现有 `buildLyricMesh` / `disposeLyricMesh` API、FX 面板 `.fx-slider` 模式。

## Global Constraints

- 仅修改 `public/index.html`（单文件项目，所有逻辑内联）
- 复用 `buildLyricMesh(text)` 创建 mesh，`disposeLyricMesh(mesh)` 释放
- opacity 通过 `mesh.userData.textMat.uniforms.uOpacity.value` 设置
- 持久化走现有 `saveLyricLayout()` / `readSavedLyricLayout()`，不引入新的 localStorage key
- 不修改 outgoing（离场行）逻辑
- 不修改桌面悬浮歌词（desktop-lyrics.html）

---

### Task 1: 状态基础 — fxDefaults + stageLyrics.upcoming + saveLyricLayout

**Files:**
- Modify: `public/index.html:3196`（fxDefaults）
- Modify: `public/index.html:7204`（stageLyrics 初始化）
- Modify: `public/index.html:7634`（saveLyricLayout）

**Interfaces:**
- Produces: `fx.lyricPreviewLines`（Number 0–5，默认 2）
- Produces: `stageLyrics.upcoming`（Array of Three.js Mesh）

- [ ] **Step 1: 在 fxDefaults 加字段**

找到 `fxDefaults`（行 ~3196），在现有字段末尾加：

```js
lyricPreviewLines: 2,
```

- [ ] **Step 2: 在 stageLyrics 初始化加 upcoming 数组**

找到 `var stageLyrics = {`（行 ~7204），在 `outgoing: [],` 后加：

```js
upcoming: [],
```

- [ ] **Step 3: 在 saveLyricLayout 加持久化字段**

找到 `saveLyricLayout` 函数（行 ~7634），在序列化对象里加：

```js
lyricPreviewLines: fx.lyricPreviewLines,
```

- [ ] **Step 4: 验证默认值加载**

打开 app，打开 DevTools Console，运行：
```js
console.log(fx.lyricPreviewLines, stageLyrics.upcoming);
```
期望：`2  []`

- [ ] **Step 5: Commit**

```bash
git add public/index.html
git commit -m "feat: 添加歌词预览行数状态基础"
```

---

### Task 2: UI 控件 — 滑块 HTML + setLyricPreview + FX 初始化

**Files:**
- Modify: `public/index.html:2139`（#fx-lyric-fold 末尾）
- Modify: `public/index.html`（JS 函数区，靠近 setLyricFont）
- Modify: `public/index.html:21469`（FX 面板初始化 setRange 块）

**Interfaces:**
- Consumes: `fx.lyricPreviewLines`（来自 Task 1）
- Produces: `setLyricPreview(n)` 函数（供 HTML oninput 调用）

- [ ] **Step 1: 加滑块 HTML**

找到行 2139（`<div class="fx-slider"><label>左右角度</label>...`），在其后插入：

```html
      <div class="fx-slider"><label>预览行数</label><input id="fx-lyric-preview" type="range" min="0" max="5" step="1" value="2" oninput="setLyricPreview(this.value)"><output></output></div>
```

- [ ] **Step 2: 添加 setLyricPreview 函数**

在 JS 中靠近 `setLyricFont` 函数处（行 ~19000 附近），添加：

```js
function setLyricPreview(n) {
  fx.lyricPreviewLines = parseInt(n, 10);
  saveLyricLayout();
  rebuildUpcomingMeshes();
}
```

（`rebuildUpcomingMeshes` 在 Task 3 实现）

- [ ] **Step 3: FX 面板初始化加 setRange**

找到行 ~21469（`setRange('fx-lyrictilty', fx.lyricTiltY);`），在其后加：

```js
setRange('fx-lyric-preview', fx.lyricPreviewLines);
```

- [ ] **Step 4: 验证滑块显示**

打开 app → FX 面板 → 歌词外观折叠块，滑块"预览行数"出现，拖动时值变化，刷新后恢复为上次设置。

- [ ] **Step 5: Commit**

```bash
git add public/index.html
git commit -m "feat: 添加预览行数滑块 UI 和 setLyricPreview 函数"
```

---

### Task 3: Upcoming mesh 管理 — buildUpcomingMeshes / disposeUpcomingMeshes

**Files:**
- Modify: `public/index.html`（JS 函数区，靠近 showStageLine）

**Interfaces:**
- Consumes: `fx.lyricPreviewLines`、`stageLyrics.currentIdx`、`lyricsLines[]`（全局）
- Consumes: `buildLyricMesh(text)`、`disposeLyricMesh(mesh)`、`stageLyrics.group`
- Produces: `disposeUpcomingMeshes()` — 清空 stageLyrics.upcoming，释放 mesh
- Produces: `rebuildUpcomingMeshes()` — 重建 upcoming 列表

opacity 公式：第 k 行（k 从 1 起）= `0.6 * Math.pow(0.55, k - 1)`
- k=1: 0.60，k=2: 0.33，k=3: 0.18，k=4: 0.10，k=5: 0.055

Y 位置：第 k 行 = `-(k * 0.42)`（负Y 向下，单位与 lyricOffsetY 一致）

- [ ] **Step 1: 实现 disposeUpcomingMeshes**

在 `showStageLine` 函数附近（行 ~8945）添加：

```js
function disposeUpcomingMeshes() {
  for (var i = 0; i < stageLyrics.upcoming.length; i++) {
    var m = stageLyrics.upcoming[i];
    if (stageLyrics.group) stageLyrics.group.remove(m);
    disposeLyricMesh(m);
  }
  stageLyrics.upcoming = [];
}
```

- [ ] **Step 2: 实现 rebuildUpcomingMeshes**

紧接 disposeUpcomingMeshes 后添加：

```js
function rebuildUpcomingMeshes() {
  disposeUpcomingMeshes();
  var n = fx.lyricPreviewLines || 0;
  if (n <= 0 || !stageLyrics.group || stageLyrics.currentIdx < 0) return;
  var total = lyricsLines ? lyricsLines.length : 0;
  for (var k = 1; k <= n; k++) {
    var idx = stageLyrics.currentIdx + k;
    if (idx >= total) break;
    var mesh = buildLyricMesh(lyricsLines[idx].text);
    var opacity = 0.6 * Math.pow(0.55, k - 1);
    mesh.position.y = -(k * 0.42);
    if (mesh.userData.textMat && mesh.userData.textMat.uniforms) {
      mesh.userData.textMat.uniforms.uOpacity.value = opacity;
    }
    stageLyrics.group.add(mesh);
    stageLyrics.upcoming.push(mesh);
  }
}
```

- [ ] **Step 3: 验证函数存在**

DevTools Console 运行：
```js
console.log(typeof disposeUpcomingMeshes, typeof rebuildUpcomingMeshes);
```
期望：`function function`

- [ ] **Step 4: Commit**

```bash
git add public/index.html
git commit -m "feat: 实现 rebuildUpcomingMeshes / disposeUpcomingMeshes"
```

---

### Task 4: Tick 集成 — 切行时重建 upcoming，每帧维护透明度

**Files:**
- Modify: `public/index.html:8950`（showStageLine 函数）
- Modify: `public/index.html:9334`（tickLyricsParticles 行切换处）

**Interfaces:**
- Consumes: `rebuildUpcomingMeshes()`、`disposeUpcomingMeshes()`（Task 3）
- Consumes: `stageLyrics.currentIdx`、`stageLyrics.upcoming`

- [ ] **Step 1: showStageLine 末尾调用 rebuildUpcomingMeshes**

找到 `showStageLine` 函数末尾（行 ~8961，`stageLyrics.current = mesh;` 之后），加：

```js
rebuildUpcomingMeshes();
```

- [ ] **Step 2: tickLyricsParticles 中在 currentIdx 变化时清理 upcoming**

找到行 ~9334 的 currentIdx 变化分支：

```js
if (newIdx !== stageLyrics.currentIdx) {
  stageLyrics.currentIdx = newIdx;
  showStageLine(lyricsLines[newIdx].text);
}
```

在 `stageLyrics.currentIdx = newIdx;` 之前加：

```js
disposeUpcomingMeshes();
```

（showStageLine 末尾的 rebuildUpcomingMeshes 会在设置好新 currentIdx 后重建）

- [ ] **Step 3: 验证切行后 upcoming 出现**

播放一首有歌词的歌，在 DevTools Console 运行：
```js
console.log(stageLyrics.upcoming.length, fx.lyricPreviewLines);
```
期望：`upcoming.length === fx.lyricPreviewLines`（或歌曲末尾时 ≤ N）

- [ ] **Step 4: 拖动滑块验证实时生效**

拖动 FX 面板"预览行数"滑块：
- 0：舞台只有当前行
- 3：当前行下方出现3行递减透明度的预览行
- 切歌后预览行数保持

- [ ] **Step 5: 边界验证**

跳到歌曲最后3行，upcoming.length 不超过剩余行数，无 JS 报错。

- [ ] **Step 6: Commit**

```bash
git add public/index.html
git commit -m "feat: 集成预览行数到 showStageLine 和 tickLyricsParticles"
```
