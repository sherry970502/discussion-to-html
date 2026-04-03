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
