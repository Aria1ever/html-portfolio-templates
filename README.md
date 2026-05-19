# HTML Portfolio Templates

34套开箱即用的 HTML 演示文稿 / 作品集模板，全部支持：

- **图片上传** — 点击图片槽上传，实时预览
- **一键导出 PDF** — 右上角按钮，标准 16:9 PPT 规格（33.867cm × 19.05cm）
- **键盘 / 点击 / 滑动** 翻页
- **纯单文件** — 大部分模板只需一个 HTML 文件，本地打开即用

> 基于 [beautiful-html-templates](https://github.com/zarazhangrui/beautiful-html-templates) 设计系统，新增 PDF 导出能力。

---

## 模板列表

| 文件夹 | 风格 |
|---|---|
| `8-bit-orbit` | 像素游戏 · 赛博朋克 · 深色 |
| `biennale-yellow` | 艺术展览 · 暖黄 · 文艺 |
| `block-frame` | 几何方框 · 现代 · 高对比 |
| `blue-professional` | 蓝色专业 · 商务 · 正式 |
| `bold-poster` | 海报风 · 红黑 · 强烈 |
| `broadside` | 版报风格 · 排版感强 |
| `capsule` | 胶囊配色 · 活泼 · 多色 |
| `cartesian` | 坐标网格 · 数据感 |
| `cobalt-grid` | 钴蓝网格 · 冷静 · 现代 |
| `coral` | 珊瑚色 · 温暖 · 设计感 |
| `creative-mode` | 创意模式 · 实验风 |
| `daisy-days` | 雏菊 · 清新 · 浅色 |
| `editorial-forest` | 森林绿 · 编辑风 |
| `editorial-tri-tone` | 三色调 · 杂志感 |
| `emerald-editorial` | 祖母绿 · 高级感 |
| `grove` | 自然绿 · 深色 |
| `long-table` | 长桌版式 · 表格密度高 |
| `mat` | 哑光 · 深色 · 克制 |
| `monochrome` | 单色 · 极简 |
| `neo-grid-bold` | 新网格 · 加粗 · 设计感 |
| `peoples-platform` | 大众平台 · 活力 |
| `pin-and-paper` | 图钉纸张 · 手绘风 |
| `pink-script` | 粉色手写 · 温柔 |
| `playful` | 活泼 · 多彩 · 轻松 |
| `raw-grid` | 原始网格 · 粗粝感 |
| `retro-windows` | 复古 Windows · 像素 |
| `retro-zine` | 复古杂志 · 剪报风 |
| `sakura-chroma` | 樱花 · 色彩丰富 |
| `scatterbrain` | 散乱风 · 创意随机 |
| `signal` | 信号 · 深色 · 科技感 |
| `soft-editorial` | 柔和编辑 · 浅色 · 文艺 |
| `stencil-tablet` | 模板印刷 · 工业感 |
| `studio` | 工作室 · 深色 · 专业 |
| `vellum` | 羊皮纸 · 奶油色 · 优雅 |

---

## 使用方法

1. 下载任意文件夹
2. 用浏览器（Chrome / Edge）打开 `template.html`
3. 填写内容，点击图片槽上传截图
4. 点右上角 **↓ PDF** 导出：纸张 A4 / 无边距 / 打开背景图形

---

## PDF 导出说明

所有模板均已注入 `@media print` CSS：

```css
@page { size: 33.867cm 19.05cm; margin: 0; }
```

每个 `.slide` 对应 PDF 的一页，颜色完整保留（`print-color-adjust: exact`）。

---

Made with [Claude Code](https://claude.ai/claude-code) · MIT License
