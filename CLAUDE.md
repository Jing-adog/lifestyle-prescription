# 文字 OC 生成器 — AI 助手指引

## 项目概述

Windows 本地网页应用，卡牌探索式文字 OC 生成器。用户通过翻转命运卡牌来创建角色，而非填问卷。

- **产品形态：** 单个 `index.html`，双击即用
- **技术栈：** 纯前端 HTML/CSS/JS，零依赖
- **交互风格：** 占卜卡牌风，3D 翻转 + 粒子特效 + SVG 剪影

---

## 关键文件路径

| 文件 | 路径 | 用途 |
|------|------|------|
| 需求文档 | [docs/requirements.md](docs/requirements.md) | 12 条完整用户需求：题目、选项、输出项、文案规范 |
| 设计规范 | [docs/design-spec.md](docs/design-spec.md) | UI/UX 规格：配色、卡牌系统、动画清单、线框 |
| 技术规范 | [docs/tech-spec.md](docs/tech-spec.md) | 技术架构：文件结构、数据模型、算法、兼容性 |
| 开发计划 | [docs/dev-plan.md](docs/dev-plan.md) | 8 步开发计划，每步有任务清单和验证标准 |
| 产品代码 | [index.html](index.html) | 全部产品代码（逐步构建） |
| 开发日志 | [devlog/](devlog/) | 每日开发记录 |

---

## 工作原则

1. **每次只做一个 Step**，完成并验证后再进入下一步
2. **修改 index.html 前先确认**当前版本能正常打开
3. **所有文案**需符合 `docs/requirements.md` 中的文风约束（人设小传风、OC 圈审美）
4. **所有动效**需符合 `docs/design-spec.md` 中的规格（时长、缓动曲线、触发条件）
5. **模板数据**统一管理在 JS 的 `OCGen.templates` 对象中
6. **不要跳过步骤**，严格按 `docs/dev-plan.md` 的依赖顺序执行

---

## 标准开发流程

每次写代码时，按以下流程：

```
1. 打开 docs/dev-plan.md → 找到当前要做的 Step
2. 打开相关的规范文档（design-spec.md / tech-spec.md）→ 确认规格
3. 编写代码
4. 对照 Step 的"验证标准"逐条验证
5. 更新 devlog/YYYY-MM-DD.md 记录完成情况
6. 更新 docs/dev-plan.md 勾选完成的 task
```

---

## 日常维护

### 每次对话结束时
- 更新 `devlog/` 当日日志

### 每完成一个 Step 后
- 在 `docs/dev-plan.md` 中勾选完成项
- 在日志中记录产出的验证结果

### 遇到需求变更时
- 先更新 `docs/requirements.md`
- 再同步更新 `docs/design-spec.md` 和 `docs/tech-spec.md`
- 最后评估是否需要调整 `docs/dev-plan.md` 的步骤

---

## 禁止事项

- ❌ 一次性写完整文件（逐步构建，每步验证）
- ❌ 跳过验证步骤
- ❌ 文风跑偏（如变成 AI 问答风、过于正式、辞藻堆砌）
- ❌ 引入外部依赖（CDN、npm 包等）
- ❌ 使用 ES modules（`file://` 协议兼容性问题）
