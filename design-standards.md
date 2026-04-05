# Design Standards

本文件定义 discussion-to-html skill 的设计质量标准，供 SKILL.md 中 Step 3 引用。

---

## 六种风格详细参数

### ① 严肃框架 Structured
> 适合：方法论、设计原则、产品策略

- **气质**：克制、权威、结构感强
- **视觉特征**：深色边框线条、单色系（黑/深灰/米白）、衬线标题字体、大量留白、模块间有明确分隔
- **字体组合**：`Cormorant Garamond`（标题）+ `DM Mono`（正文/标注）
- **配色参考**：
  - `--bg: #f5f2ec`（米白）
  - `--surface: #ffffff`
  - `--border: #1a1a1a`
  - `--text: #1a1a1a`
  - `--muted: #666`
  - `--accent: #1a1a1a`

---

### ② 温暖叙述 Narrative
> 适合：思考过程、洞察总结、概念解释

- **气质**：亲近、有温度、易读
- **视觉特征**：暖色调（米黄/赭石/棕）、圆润排版、无边框卡片、段落感强、柔和的背景纹理
- **字体组合**：`Lora`（标题）+ `Source Sans 3`（正文）
- **配色参考**：
  - `--bg: #fdf6ee`（暖米色）
  - `--surface: #fff9f2`
  - `--border: #e8d5bc`
  - `--text: #3d2b1f`
  - `--muted: #8a6e5a`
  - `--accent: #c4622d`（赭石）

---

### ③ 技术精确 Technical
> 适合：逻辑分析、系统设计、规则定义

- **气质**：精准、冷静、代码感
- **视觉特征**：等宽字体、深色背景、绿色/青色强调色、网格对齐、极少装饰
- **字体组合**：`JetBrains Mono`（标题/标注）+ `IBM Plex Sans`（正文）
- **配色参考**：
  - `--bg: #0d1117`（深黑）
  - `--surface: #161b22`
  - `--border: #30363d`
  - `--text: #e6edf3`
  - `--muted: #8b949e`
  - `--accent: #3fb950`（绿色）

---

### ④ 创意活泼 Creative
> 适合：产品概念、创意方向、用户洞察

- **气质**：有能量、现代、有个性
- **视觉特征**：大胆撞色、不对称布局、粗体大字、渐变强调色、元素有呼吸感
- **字体组合**：`Syne`（标题）+ `Plus Jakarta Sans`（正文）
- **配色参考**：
  - `--bg: #f0ebe3`
  - `--surface: #ffffff`
  - `--border: #e0d6ca`
  - `--text: #1c1c1c`
  - `--muted: #888`
  - `--accent: #ff4d1c`（橙红）
  - `--accent2: #1c1cff`（电蓝）

---

### ⑤ 优雅展示 Editorial
> 适合：需要分享给他人、有展示需求的内容

- **气质**：精致、有设计感、适合传阅
- **视觉特征**：杂志排版感、主视觉区域突出、字体混搭（衬线+无衬线）、图文节奏感强
- **字体组合**：`Playfair Display`（标题）+ `Karla`（正文）
- **配色参考**：
  - `--bg: #1a1a2e`（深蓝黑）
  - `--surface: #16213e`
  - `--border: #0f3460`
  - `--text: #eaeaea`
  - `--muted: #a0a0b0`
  - `--accent: #e94560`（玫红）

---

### ⑥ 极简聚焦 Minimal
> 适合：单一核心结论、需要高度聚焦的内容

- **气质**：干净、直接、无干扰
- **视觉特征**：几乎没有装饰、超大标题字、只有一个强调色、大量空白、内容极度精炼
- **字体组合**：`Bebas Neue`（标题）+ `Outfit`（正文）
- **配色参考**：
  - `--bg: #ffffff`
  - `--surface: #f8f8f8`
  - `--border: #ebebeb`
  - `--text: #111111`
  - `--muted: #999`
  - `--accent: #111111`

---

## CSS 变量系统模板

每个页面必须在 `:root` 中定义完整的色彩系统，根据所选风格填入对应数值：

```css
:root {
  --bg: ...;        /* 页面背景 */
  --surface: ...;   /* 卡片/模块背景 */
  --border: ...;    /* 边框颜色 */
  --text: ...;      /* 主文字 */
  --muted: ...;     /* 次要文字 */
  --accent: ...;    /* 强调色 */
  --accent2: ...;   /* 第二强调色（可选） */
}
```

---

## 动效规范

```css
/* 标准入场动画 */
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(16px); }
  to   { opacity: 1; transform: translateY(0); }
}

/* 每个 section 错开延迟 */
section { animation: fadeUp 0.6s ease both; }
section:nth-child(1) { animation-delay: 0.1s; }
section:nth-child(2) { animation-delay: 0.3s; }
section:nth-child(3) { animation-delay: 0.5s; }
section:nth-child(4) { animation-delay: 0.7s; }

/* hover 反馈 */
.card:hover {
  transform: translateY(-2px);
  transition: transform 0.2s ease;
}
```

---

## 交互组件规范

页面必须包含以下三类交互，全部用原生 JS + CSS 实现，不引入任何外部库。

---

### 1. 阅读进度条

固定在页面顶部，随滚动填充，宽度 3px，颜色取 `--accent`。

```html
<div id="progress-bar"></div>
```

```css
#progress-bar {
  position: fixed;
  top: 0; left: 0;
  height: 3px;
  width: 0%;
  background: var(--accent);
  z-index: 1000;
  transition: width 0.1s linear;
}
```

```javascript
window.addEventListener('scroll', () => {
  const scrolled = window.scrollY;
  const total = document.documentElement.scrollHeight - window.innerHeight;
  document.getElementById('progress-bar').style.width = (scrolled / total * 100) + '%';
});
```

---

### 2. 浮动目录（TOC）

页面右侧悬浮，列出所有 `section` 标题，随滚动高亮当前区域，点击跳转。仅在页面有 3 个及以上 section 时生成。

```html
<nav id="toc"></nav>
```

```css
#toc {
  position: fixed;
  right: 24px;
  top: 50%;
  transform: translateY(-50%);
  display: flex;
  flex-direction: column;
  gap: 8px;
  z-index: 100;
}
#toc a {
  display: block;
  width: 6px; height: 6px;
  border-radius: 50%;
  background: var(--border);
  transition: all 0.2s;
  cursor: pointer;
  position: relative;
}
#toc a.active {
  background: var(--accent);
  transform: scale(1.4);
}
/* 悬停时展示标题文字 */
#toc a:hover::after {
  content: attr(data-title);
  position: absolute;
  right: 16px;
  top: 50%;
  transform: translateY(-50%);
  white-space: nowrap;
  background: var(--surface);
  color: var(--text);
  border: 1px solid var(--border);
  padding: 3px 8px;
  border-radius: 4px;
  font-size: 0.7rem;
  pointer-events: none;
}
```

```javascript
function buildTOC() {
  const sections = document.querySelectorAll('section[id]');
  if (sections.length < 3) return;
  const toc = document.getElementById('toc');
  sections.forEach(sec => {
    const a = document.createElement('a');
    a.href = '#' + sec.id;
    a.dataset.target = sec.id;
    a.dataset.title = sec.querySelector('.section-title, h2')?.textContent || '';
    a.addEventListener('click', e => {
      e.preventDefault();
      sec.scrollIntoView({ behavior: 'smooth' });
    });
    toc.appendChild(a);
  });
  // IntersectionObserver 高亮当前节
  const obs = new IntersectionObserver(entries => {
    entries.forEach(entry => {
      const link = toc.querySelector(`[data-target="${entry.target.id}"]`);
      if (link) link.classList.toggle('active', entry.isIntersecting);
    });
  }, { threshold: 0.3 });
  sections.forEach(sec => obs.observe(sec));
}
buildTOC();
```

---

### 3. 卡片展开/折叠

所有 `.concept-card`、`.flow-step` 内容默认截断，点击展开完整内容。展开时其他卡片不受影响（可同时展开多个）。

```html
<!-- 卡片结构模板 -->
<div class="concept-card" onclick="toggleCard(this)">
  <div class="card-header">
    <span class="card-title">标题</span>
    <span class="card-arrow">›</span>
  </div>
  <div class="card-body">
    <!-- 完整内容 -->
  </div>
</div>
```

```css
.concept-card { cursor: pointer; }

.card-arrow {
  margin-left: auto;
  font-size: 1.2rem;
  color: var(--muted);
  transition: transform 0.25s ease;
  flex-shrink: 0;
}

.card-body {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.35s ease, opacity 0.25s ease;
  opacity: 0;
}

.concept-card.open .card-body {
  max-height: 600px;
  opacity: 1;
}

.concept-card.open .card-arrow {
  transform: rotate(90deg);
}
```

```javascript
function toggleCard(card) {
  card.classList.toggle('open');
}

// 页面加载时默认展开第一张卡片
document.addEventListener('DOMContentLoaded', () => {
  const first = document.querySelector('.concept-card');
  if (first) first.classList.add('open');
});
```

---

### 4. Section 折叠（可选，长页面使用）

当页面 section 超过 4 个时，允许折叠 section。在 `.section-label` 旁加折叠按钮。

```css
.section-toggle {
  cursor: pointer;
  user-select: none;
  display: flex;
  align-items: center;
  gap: 8px;
}
.section-toggle::after {
  content: '▾';
  font-size: 0.9rem;
  color: var(--muted);
  transition: transform 0.2s;
}
.section-collapsed .section-toggle::after {
  transform: rotate(-90deg);
}
.section-content {
  overflow: hidden;
  transition: max-height 0.4s ease, opacity 0.3s ease;
  max-height: 2000px;
  opacity: 1;
}
.section-collapsed .section-content {
  max-height: 0;
  opacity: 0;
}
```

```javascript
document.querySelectorAll('.section-toggle').forEach(toggle => {
  toggle.addEventListener('click', () => {
    toggle.closest('section').classList.toggle('section-collapsed');
  });
});
```

---

### 交互实现检查清单

生成前确认：

- [ ] `#progress-bar` 已加入 `<body>` 顶部
- [ ] 所有 `<section>` 有唯一 `id`（供 TOC 使用）
- [ ] 所有 `<section>` 有 `.section-title` 或 `<h2>`（供 TOC 读取标题）
- [ ] `.concept-card` 使用标准 header + body 结构
- [ ] `toggleCard()` 函数已定义，第一张卡片默认展开
- [ ] section 数 ≥ 3 时调用 `buildTOC()`
- [ ] section 数 ≥ 5 时添加 section 折叠功能

---

## 空间与构图规范

- 允许不对称布局、元素重叠、网格破格
- 大量留白 OR 有控制的高密度，二选一，不要不上不下
- 装饰性背景可选用：渐变 mesh、噪点纹理、几何图案、半透明叠加层

---

## 绝对禁止

- 紫色渐变白底（最烂 AI 审美）
- 每个页面都长一个样
- 平庸的卡片 + 平庸的配色 + 平庸的字体组合
- 使用 Arial、Inter、Roboto、Space Grotesk 等通用字体
