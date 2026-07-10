# 技术规范 — 《今天适合你的生活方式处方》

---

## 1. 技术选型

| 层级 | 技术选择 | 理由 |
|------|----------|------|
| **结构** | HTML5 语义化标签 | 浏览器原生支持，无需编译 |
| **样式** | CSS3 + CSS 变量 | 变量便于主题管理，支持响应式 |
| **逻辑** | 原生 JavaScript (ES6+) | 无需框架，减少依赖 |
| **AI 接口** | DeepSeek Chat API | 国内可访问、中文好、便宜 |
| **存储** | localStorage | 纯浏览器端，隐私安全 |
| **海报** | html2canvas | 成熟的 DOM→图片库，CDN 引用 |
| **字体** | Google Fonts (Noto Serif/Sans SC) | 思源字体，中英文优秀，免费 |

---

## 2. 数据流

```
用户输入情绪
     │
     ▼
┌──────────────┐     调用 API      ┌──────────────┐
│  首页表单     │ ──────────────→   │ DeepSeek API │
│  (情绪+日期)  │ ←──────────────  │              │
└──────────────┘   JSON 返回       └──────────────┘
     │
     ▼
┌──────────────┐     存 localStorage  ┌──────────────┐
│  结果页渲染   │ ─────────────────→   │  history[]   │
│  (处方卡片)   │                     │              │
└──────────────┘                     └──────────────┘
     │
     ▼
┌──────────────┐     html2canvas     ┌──────────────┐
│  海报区 DOM  │ ─────────────────→   │  PNG 下载     │
└──────────────┘                     └──────────────┘
```

---

## 3. localStorage 数据结构

### 3.1 API Key
```javascript
// Key: 'rx_api_key'
// Value: string
"sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
```

### 3.2 历史记录
```javascript
// Key: 'rx_history'
// Value: JSON 数组
[
  {
    "id": "rx_20260710_143022",         // 唯一 ID（时间戳生成）
    "timestamp": 1750609822000,          // Unix 毫秒时间戳
    "date": "2026年7月10日 14:30",        // 可读日期
    "emotion": "迷茫",                    // 用户情绪
    "prescription": {                    // AI 返回的处方内容
      "action": {
        "suggestion": "今天去街角那家从未进过的书店，随手翻开一本书读第一章",
        "reason": "当你不知道该往哪走时，先让一本书替你做个小小的决定..."
      },
      "music": {
        "name": "平凡之路",
        "artist": "朴树",
        "reason": "朴树花了十年才写出这首歌，就像你不需要急着找到答案..."
      },
      "movie": {
        "name": "心灵奇旅",
        "reason": "..."
      },
      "walk": {
        "scene": "傍晚沿着家附近那条种满梧桐的路，慢慢走，不看手机",
        "reason": "..."
      },
      "drink": {
        "name": "热蜂蜜柠檬水",
        "reason": "..."
      },
      "quote": {
        "text": "万物皆有裂痕，那是光照进来的地方。",
        "from": "莱昂纳德·科恩《Anthem》",
        "reason": "..."
      }
    }
  }
]
```

---

## 4. API 调用规范

### 4.1 请求
```
POST https://api.deepseek.com/v1/chat/completions
Headers:
  Content-Type: application/json
  Authorization: Bearer {API_KEY}

Body:
{
  "model": "deepseek-chat",
  "messages": [
    {
      "role": "system",
      "content": "你是一位温暖、有品味、善于感性表达的生活策展人。..."
    },
    {
      "role": "user",
      "content": "我现在的情绪是：{用户输入的情绪}"
    }
  ],
  "temperature": 0.8,
  "max_tokens": 1500,
  "response_format": { "type": "json_object" }
}
```

### 4.2 响应（期望格式）
```json
{
  "choices": [
    {
      "message": {
        "content": "{\"action\":{...},\"music\":{...},...}"
      }
    }
  ]
}
```

### 4.3 DeepSeek API 参数说明

| 参数 | 值 | 说明 |
|------|-----|------|
| `model` | `deepseek-chat` | 标准对话模型 |
| `temperature` | `0.8` | 略高以保证创意性 |
| `max_tokens` | `1500` | 足够输出完整 JSON |
| `response_format` | `{"type": "json_object"}` | 强制 JSON 输出 |

---

## 5. 错误处理矩阵

| 错误类型 | 用户提示 | 处理方式 |
|----------|----------|----------|
| 无网络连接 | "🌐 网络好像不太稳定，检查一下网络再试一次吧" | 显示重试按钮 |
| API Key 无效 (401) | "🔑 API Key 好像不对，去设置里检查一下" | 跳转设置面板 |
| 余额不足 (402) | "💰 DeepSeek 账户余额用完了，去充值一下" | 显示提示 |
| API 超时 (>15s) | "⏳ 今天 AI 有点慢，换个时间再试试" | 超时中断 |
| JSON 解析失败 | "🤖 AI 返回的内容格式有点怪，再试一次？" | 尝试重新生成 |
| 未知错误 | "💫 出了点小意外，刷新页面再试试" | 记录错误日志 |

---

## 6. 性能指标

| 指标 | 目标值 |
|------|--------|
| 页面首次内容绘制 (FCP) | < 1.5s |
| html2canvas 截图耗时 | < 2s |
| API 响应时间 | < 8s |
| 历史列表渲染（100条） | < 200ms |
| 总 JS 代码量 | < 500 行（含注释） |
