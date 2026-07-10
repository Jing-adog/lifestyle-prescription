# CLAUDE.md — 《今天适合你的生活方式处方》项目指引

> 本文件是 AI 编程助手的项目说明书。每次开发前请先阅读本文。

---

## 一、项目概览

一个单文件 HTML 网页产品。用户在浏览器中输入情绪状态，AI（DeepSeek）实时生成一份"今日生活方式处方"，包含 6 项治愈内容（每项配有感性推荐理由），并可下载为视觉海报分享。目标用户为 18-25 岁的年轻人。

---

## 二、核心原则

1. **单文件原则**：所有 HTML、CSS、JavaScript 写在 `index.html` 一个文件内。不拆分为多个文件。
2. **零安装原则**：用户双击 `index.html` 即可在浏览器使用。所有外部依赖（字体、html2canvas）通过 CDN 加载。
3. **文案有温度**：页面上的所有中文文案要文艺、温柔、不空洞。不写生硬的技术语言。
4. **不引入额外依赖**：不使用 npm、框架（React/Vue）、构建工具。纯原生 HTML/CSS/JS。
5. **渐进增强**：每个阶段完成后独立验证，验证通过才进入下一阶段。不跨阶段混做。
6. **中文注释**：代码注释使用中文。

---

## 三、文件结构速查

```
项目根目录/                              # c:\Users\jiang\Desktop\新建文件夹 (2)\
├── index.html                          # 【唯一代码文件】产品主文件
├── CLAUDE.md                           # 【本文件】AI 助手指引
├── 使用说明.txt                         # 【用户文档】给最终用户看的简短说明
└── docs/                               # 【规范文档】项目设计文档
    ├── requirements.md                 # 产品需求文档
    ├── tech-spec.md                    # 技术规范
    ├── design-spec.md                  # UI/视觉设计规范
    ├── dev-checklist.md                # 分步开发清单
    ├── changelog.md                    # 开发日志
    └── deepseek-setup-guide.md         # 用户获取 API Key 的教程
```

---

## 四、技术约束

| 约束项 | 要求 |
|--------|------|
| **文件数量** | 仅 1 个 HTML 文件包含所有代码 |
| **运行方式** | 双击在浏览器打开，无需服务器 |
| **浏览器兼容** | Chrome、Edge、Firefox 最新版；手机浏览器 |
| **数据存储** | 浏览器 localStorage |
| **AI 接口** | DeepSeek Chat API（`https://api.deepseek.com/v1/chat/completions`） |
| **海报导出** | html2canvas（CDN: `https://html2canvas.hertzen.com/dist/html2canvas.min.js`） |
| **字体** | Google Fonts：Noto Serif SC（思源宋体）+ Noto Sans SC（思源黑体） |
| **外部依赖** | 全部 CDN 加载，不本地打包 |

---

## 五、开发流程

本项目分 6 个阶段，**必须按顺序执行，每个阶段验证通过后才能进入下一阶段**。

| 阶段 | 名称 | 产出 | 状态 |
|------|------|------|------|
| 1 | 项目初始化 + 文档搭建 | 7 个文档文件 | ✅ 完成 |
| 2 | HTML 骨架 + 基础 CSS | 三个页面的静态框架 | ✅ 完成 |
| 3 | API 对接 + AI 生成逻辑 | 可输入情绪并获取 AI 处方 | ⬅ 当前 |
| 4 | 海报生成 + 下载 | 可下载 PNG 海报 | 待开始 |
| 5 | 历史记录系统 | 处方存档与回顾 | 待开始 |
| 6 | 打磨与收尾 | 最终成品 | 待开始 |

每个阶段详细的任务清单见 `docs/dev-checklist.md`。

---

## 六、代码风格约定

### HTML
- 语义化标签（`<section>`, `<header>`, `<main>` 等）
- class 命名使用 BEM 风格：`.card__title`, `.card__title--highlight`
- 所有中文文案直接写在 HTML 中

### CSS
- 使用 CSS 变量定义颜色、字体、间距
- 变量名使用 `--kebab-case`：`--color-bg`, `--font-heading`
- 媒体查询用于移动端适配（断点：768px）
- 动画使用 `transition` 和 `@keyframes`，保持在 0.3s 以内不过度花哨

### JavaScript
- 使用 ES6+ 语法（`const`/`let`、箭头函数、模板字符串、async/await）
- 函数命名：动词开头，驼峰式，如 `generatePrescription()`, `saveToHistory()`
- 所有 API 调用必须包含 try-catch 错误处理
- localStorage 读写封装为独立函数，不直接操作

### 注释
- 使用中文
- 每个函数上方简要说明用途
- 复杂逻辑处加行内注释

---

## 七、关键配置速查

```javascript
// DeepSeek API
const API_URL = 'https://api.deepseek.com/v1/chat/completions';
const MODEL = 'deepseek-chat';

// 莫兰迪配色（详见 docs/design-spec.md）
const COLORS = {
  bg:        '#F9F7F4',   // 暖奶油底
  text:      '#4A4458',   // 灰紫文字
  accent1:   '#9CAFAA',   // 鼠尾草绿
  accent2:   '#8E9CB5',   // 雾霾蓝
  accent3:   '#C4A882',   // 暖杏色
  accent4:   '#D4A5A5',   // 淡玫瑰
  tag:       '#B8A9C9',   // 淡紫标签
  cardBg:    '#FFFFFF',   // 卡片白
  divider:   '#E8E4DF',   // 暖灰分割线
};

// html2canvas CDN
const HTML2CANVAS_CDN = 'https://html2canvas.hertzen.com/dist/html2canvas.min.js';

// localStorage 键名
const STORAGE_KEYS = {
  apiKey: 'rx_api_key',
  history: 'rx_history',
};

// 海报尺寸（像素）
const POSTER = { width: 750, height: 1000, scale: 2 };

// 移动端断点
const MOBILE_BREAKPOINT = 768;
```
