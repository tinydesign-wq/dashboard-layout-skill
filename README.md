# Dashboard Layout Skill — 高级感 B 端后台布局 Skill

> 告别 AI 满屏等大卡片的呆板后台 — **便当盒网格 · 总分明细 · 左右分屏工作台** | by 吴哲轩Chris

本 Skill 内置 **3 套大厂级 B 端后台布局范式**、**暗黑/浅色双主题 Design Tokens**、**数据可视化质感细节**、**React + Tailwind 生产级代码骨架**与**输出自检清单**，发给 AI 即可直接套用。

---

## 三套核心布局效果预览

### 01 · 便当盒网格（Bento Grid）
> 放大核心营收主图占 64% 视觉重心，右侧配日历与当日流水，底部三等分 AI 助手、消费环形图与账单。用卡片大小拉开层级。

![01 Bento Grid](./assets/01-bento-grid.png)

### 02 · 总分明细（Master-Detail）
> 顶部合并成一整条 4 指标通栏卡，下方按 `8 : 4` 切开，左边看完整账单，选中哪一条，右边实时联动明细与快捷操作按钮，零页面跳转。

![02 Master-Detail](./assets/02-master-detail.png)

### 03 · 左右分屏工作台（Split View）
> 右侧固定 `360px` 可筛选账单列表，左侧顶部放账户操作栏，下面合并成一整张主卡片，内部只用 `1px` 极细线条分隔。

![03 Split View](./assets/03-split-view.png)

---

## 快速使用

### 方式一：安装为 Agent Skill（Cursor / Claude Code / Antigravity 等）

```bash
# 方式 A：使用 npx skills 一键安装
npx skills add tinydesign-wq/dashboard-layout-skill

# 方式 B：直接克隆到全局 Skills 目录
git clone https://github.com/tinydesign-wq/dashboard-layout-skill.git ~/.agents/skills/dashboard-layout-skill
```

### 方式二：直接粘贴给任意 AI 聊天框

打开 [`SKILL.md`](./SKILL.md)，复制全文发送给 AI，然后直接下指令：

- `按 dashboard-layout-skill 的「01 便当盒网格」，帮我做一个暗黑金融风格的 SaaS 营收总览后台（React + Tailwind）。`
- `按 dashboard-layout-skill 的「02 总分明细」，帮我做一个账单管理页面，点击左侧任意账单，右侧实时联动明细与快捷操作按钮。`
- `按 dashboard-layout-skill 的「03 左右分屏工作台」，帮我做一个客户深度分析工作台，右侧固定 360px 可筛选列表，左侧单卡用 1px 细线分隔。`

---

## 目录结构

```text
dashboard-layout-skill/
├── README.md                        # 项目说明、效果图与安装方式
├── SKILL.md                         # 核心 Skill 规范（路由表、三套布局、双主题 Tokens、自检清单）
├── references/
│   └── layout-templates.md          # 三套布局 React + Tailwind 生产级代码骨架
└── assets/
    ├── 01-bento-grid.png            # 便当盒网格预览图
    ├── 02-master-detail.png         # 总分明细预览图
    └── 03-split-view.png            # 左右分屏工作台预览图
```
