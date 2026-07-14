# 技术规范 — 文字 OC 生成器

## 1. 文件架构

单个 `index.html` 文件，内嵌 CSS 和 JS。零外部依赖，完全离线可用。

```
index.html
├── <head>
│   ├── <meta> 标签
│   └── <style> 全部 CSS（分段组织）
├── <body>
│   ├── #bg-canvas        Canvas 粒子层
│   ├── #app-container    主容器
│   │   ├── #silhouette-zone   剪影预览区
│   │   ├── #card-table        卡牌桌面区
│   │   ├── #birth-result     初版结果区
│   │   ├── #refine-modules   细化模块区
│   │   └── #full-archive     完整档案区
│   ├── #gallery-modal    角色库弹窗
│   └── #toast-container  提示弹窗
└── <script> 全部 JS（分段组织）
```

## 2. CSS 组织（按 section 顺序）

```
1. CSS 变量定义（:root）
2. Reset & 基础样式
3. 布局系统（#app-container, flex/grid）
4. 背景与粒子层
5. 剪影预览区样式
6. 卡牌 3D 翻转系统
7. 按钮样式（主按钮、次按钮、随机按钮、风味按钮）
8. 标签/气泡样式
9. 结果卡片样式
10. 细化模块样式
11. 完整档案样式
12. 画廊弹窗样式
13. 提示/Toast 样式
14. 动画关键帧定义（@keyframes）
15. 工具类（.hidden, .active 等）
```

## 3. JS 模块划分（IIFE 模式）

不使用 ES modules（`file://` 协议兼容性问题），采用 IIFE + 全局命名空间：

```javascript
const OCGen = {
  // === 数据层 ===
  templates: {},       // 模板词条库
  state: {},           // 当前角色状态

  // === 生成引擎 ===
  generator: {},       // 名称/简介/小传/档案/外貌/台词/引言生成

  // === 渲染层 ===
  ui: {},              // 各阶段 UI 渲染函数
  preview: {},         // 剪影预览更新

  // === 动画层 ===
  anim: {},            // 卡牌翻转、粒子、诞生动画

  // === 存储层 ===
  storage: {},         // localStorage CRUD

  // === 初始化 ===
  init() {}            // 入口函数
};
```

## 4. 数据模型

```javascript
const CharacterState = {
  // 首屏 6 题
  q1_firstImpression: null,    // string
  q2_storyWorld: null,         // string
  q3_storyRole: null,          // string
  q4_memoryPoint: null,        // string | { custom: true, value: string }
  q5_fateFeeling: [],          // string[] (max 2)
  q6_customSetting: null,      // string

  // 细化模块（可选）
  appearance: {
    faceFeel: null,       // A1
    bodyFeel: null,       // A2
    detail: null,         // A3
    clothing: null,       // A4
  },
  background: {
    origin: null,         // B1
    upbringing: null,     // B2
    turningPoint: null,   // B3
  },
  relationships: {
    bondType: null,       // C1
    expressCare: null,    // C2
    intolerance: null,    // C3
  },
  abilities: {
    powerType: null,      // D1
    cost: null,           // D2
    skill: null,          // D3
  },

  // 风味调整记录
  flavorHistory: [],      // string[] ("更虐", "更温柔" 等)

  // 生成结果
  result: {
    nameBlock: {},        // { name, nickname, alias, honorific, meaning }
    oneLiner: "",
    bio: "",
    profile: {},
    appearanceDesc: "",
    coreSetting: {},
    symbolicItem: "",
    characterLine: "",
    atmosphereQuote: "",
    socialCard: "",
  },

  // 元数据
  id: "",
  createdAt: "",
  updatedAt: "",
};
```

## 5. localStorage 规范

```
键名                  内容                大小估算
ocgen_characters     JSON Array           ~300KB (30个角色)
ocgen_current_draft  JSON Object          ~5KB
ocgen_settings       JSON Object          ~0.5KB
```

### 存储操作
- **保存：** 检查容量 → upsert → 超过 30 个则删除最旧的
- **加载全部：** `JSON.parse(localStorage.getItem('ocgen_characters')) || []`
- **加载单个：** 按 id 查找
- **删除：** filter 后重新写入
- **草稿自动保存：** 每次状态变更后 debounce 2 秒写入
- **草稿恢复：** 页面加载时检查，24 小时内有效

### 异常处理
- `QuotaExceededError`：提示用户清理旧角色
- localStorage 被禁用：页面顶部显示警告条
- JSON 解析失败：返回空数组/默认值

## 6. 生成算法设计

### 名称生成
```
输入：世界观 + 性别倾向 + 气质标签
过程：按世界观匹配命名规则库 → 随机选择音节/字 → 组合
输出：{ name, nickname, alias, honorific, meaning }
```

### 一句话简介生成
```
输入：第一印象 + 命运感标签组合
过程：标签组合 → 印象句库索引 → 匹配度排序 → 随机取 top3 中一个
输出：string（15-40 字）
```

### 人设小传生成
```
输入：全部首屏标签 + 细化标签
过程：
  1. 按世界观:角色定位:命运感 → 三级索引找到模板组
  2. 随机选模板
  3. 将标签填入 {name}, {impression}, {role} 等槽位
  4. 应用风味调节器
  5. 后处理（去重、连贯性检查）
输出：string（120-220 字）
```

### 风味调节器
```
输入：原始文案 + 风味标签
过程：每个风味标签对应一组修饰词/句式调整规则
  - "更虐" → +悲剧色彩短语、替换中性词为暗色词
  - "更温柔" → +暖色形容词、替换冷硬词为柔软词
  - "更疯" → +失控感短语、句式更破碎
  - ... 等
输出：调整后的文案
```

## 7. 剪影渲染

SVG 内联在 HTML 中，通过 JS 动态修改属性：
- `data-gender` 属性切换 → 调整肩宽和腰线
- `data-build` 属性切换 → 调整整体宽高比
- `data-color` 属性切换 → 填充色从灰 → 金 → 世界观主题色
- 呼吸动画通过 CSS animation 实现

## 8. 浏览器兼容性

- **目标浏览器：** Chrome 90+, Edge 90+, Firefox 88+（Windows）
- **关键兼容性检查：**
  - CSS 3D transforms: ✅ 均支持
  - CSS custom properties: ✅ 均支持
  - `backdrop-filter`: ✅ 均支持（glassmorphism）
  - Canvas API: ✅ 均支持
  - `localStorage`: ✅ 均支持
  - `file://` 协议: ✅ 均可用（注意不发生跨域请求）

## 9. 性能要求

- 初始加载：文件总大小 < 300KB（含全部模板数据）
- 卡牌翻转动画：60fps（仅用 transform + opacity，避免触发布局重排）
- 粒子系统：常驻 60 粒子，峰值 200 粒子
- localStorage 写入：debounce 2 秒
- 生成操作：同步执行（纯字符串拼接，无需异步）
