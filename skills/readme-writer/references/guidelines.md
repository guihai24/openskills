# README 编写规范与心智推演手册 (v3.3)

**制定时间**：2026-12-10  
**版本**：v3.3（八大模态、暗黑模式视觉排坑、能力边界与发布冷启动门禁版）  
**适用对象**：面向 AI Coding Agent（Claude Code / Antigravity / Cursor / Codex）与人类开源维护者

---

## 一、核心美学原则与视觉排坑

### 1.1 彻底拔除 Unicode Emoji（Zero Emoji Clutter）
大模型极易在每个标题前挂载花哨的表情符号（如 🚀、⚡、🤖、🏗️、🗂️、📖），会带来廉价模板感与明显 AI 味。
- **硬性红线**：严禁在各级标题（`#`、`##`、`###`）前堆砌 Unicode Emoji。
- **专业做法**：使用纯文字标题，或在必要时使用**统一风格的单色 SVG 矢量图标**。

### 1.2 SVG 矢量图标与深浅模式兼容（Dark Mode Safe）
GitHub Markdown 会过滤直接内联的 `<svg>` 标签，但完全支持通过 `<img>` 或 `<picture>` 引用 SVG。

- **本地图标引用（推荐）**：在 `assets/icons/` 或 `docs/assets/icons/` 存放简洁单色 24x24 矢量图标：
  ```html
  <img src="docs/assets/icons/terminal.svg" width="18" height="18" valign="middle" /> 终端速查
  ```
- **CDN 矢量图标引用**：使用 Lucide 或 SimpleIcons 等免鉴权矢量源：
  ```html
  <img src="https://api.iconify.design/lucide:terminal.svg?color=%233B82F6" width="18" height="18" valign="middle" />
  ```
- **暗黑模式硬性红线**：透明背景的 SVG 图标 **禁止使用深灰或纯黑（如 `#1F2937`、`#000`）** ，在 GitHub Dark Mode 下会直接隐身。统一选用深浅背景均可清晰辨识的品牌强调色（如 `#3B82F6`），或用 `<picture>` + `prefers-color-scheme` 提供明暗双版本。
- **排版对齐**：图标高度统一限制为 16px ~ 20px，添加 `valign="middle"` 确保与中英文字符基线垂直居中。

### 1.3 第三方生态与 Logo 矩阵图规范
多工具/多框架兼容矩阵图（常见于模态 7 等）必须遵循：
- **严禁手绘敷衍版 Logo**：第三方品牌图标必须取官方 SVG 源（官方仓库、官网品牌资产或 `@lobehub/icons`）。
- **合并画布防冲突**：将多枚外部 SVG 嵌入同一张总图时，必须为内部的 `<defs>`、`filter`、`linearGradient`、`clipPath` ID 加唯一前缀，防止跨图标 ID 冲突导致串色或裁切；按架构层级均衡分行，各行保持等宽对齐。
- **强制视觉验收**：自定义 SVG 必须先在本地栅格化检查（如 `rsvg-convert`）确认无裁切、无文字重叠，发布后在 GitHub 真实渲染页同时核对亮/暗模式。

### 1.4 宣传片 vs 真实 Demo 诚实区分
- **概念宣传片（Promo Video）**：如果没有真实产品操作界面，**严禁起名为 Demo**。应直接放在首屏作为 Hero 媒体，不加误导性标题，仅配 1–2 句克制的短说明（避免写成 70 字以上的多分句长句）。
- **真实界面演示（Demo / Screencast）**：只要产品有可见界面或终端交互，真实录屏/截图的信任转化率远高于抽象动画。
- **可播性验收**：通过 GitHub 原生附件嵌入的视频在渲染页可直接内联播放，更新后必须去真实页面确认可正常播放。

### 1.5 GFM 排版暗坑
- **中文加粗边界**：在 GitHub Flavored Markdown 中，`**...**` 若紧贴中文引号、书名号或括号（例如 `必须**点击「发布」**才会生效`），容易导致加粗解析失效。规避方法：在 `**...**` 两侧保留半角空格（`必须 **点击「发布」** 才会生效`）。
- **居中副标题孤行**：`<p align="center">` 里的多行副标题应主动用 `<br />` 控制成均衡两行，避免末尾掉出 2–3 个字的孤行。
- **表格信息密度**：特性表、问题对照表的右栏坚持「**加粗短语 + 一句话**」；需要展开的背景、边界和原理解析下沉到 `/docs`。

---

## 二、开源全景八大模态专属骨架 (The 8 Archetypes)

### 模态 1：CLI 命令行工具 (CLI Tools)
- **判定指纹**：`package.json` 含 `bin`；`Cargo.toml` 有 `[[bin]]`；使用 `clap`/`click`/`argparse`。
- **专属结构**：
  1. **首屏**：纯净标题 + 唯一性动宾定位 + 统一规格 Badges + **`console` 真实终端执行高亮模拟（带耗时与状态）**；
  2. **The Pitch**：痛点故事 + 一个工具取代 N 个工具的清单 + 核心竞品对比表；
  3. **Quickstart**：2–3 行前置要求 + 一行安装（macOS/Win/Linux） + `my-tool --version` 验证输出片段 + 高频 1 号坑提醒；
  4. **Commands**：常用子命令速查表（命令 / 功能说明 / 示例，放在架构之前）；
  5. **Deep Dive**：架构原理 + `<details>` 折叠完整参数字典（Flag Reference）与管道协作高级示例。

### 模态 2：SDK 与基础代码库 (Libraries & SDKs)
- **判定指纹**：导出纯函数或类（`exports` / `lib.rs`）；无前端 UI 依赖；测试集中在输入输出。
- **专属结构**：
  1. **首屏**：项目名 + 唯一性动宾定位 + Badges（包版本 / CI 状态 / 覆盖率 / 运行时版本）；
  2. **The Pitch**：Benchmark 吞吐量与内存开销对比图表；
  3. **Quickstart**：`npm install` / `pip install` + **严格 3–5 行开箱即用代码块（Quick Snippet）** + 预期打印结果；
  4. **Core Concepts**：核心类/方法的输入输出类型定义；
  5. **Deep Dive**：`<details>` 折叠完整 API 签名表格与生命周期钩子说明。

### 模态 3：Web UI 组件库与设计系统 (UI Components & Design Systems)
- **判定指纹**：包含 `components/ui/`、`tailwind.config`、依赖 `react`/`vue`/`radix`，或有 `storybook`。
- **专属结构**：
  1. **首屏**：项目名 + 唯一性动宾定位 + **Live Playground 在线交互预览直达按钮** + 组件视觉 Showcase 矩阵图；
  2. **The Pitch**：为什么用它（相比其他组件库的体积优势、无依赖度、定制自由度）；
  3. **Quickstart**：原子化添加命令（如 `npx my-ui add dialog`）或包安装；
  4. **Component Showcase**：常用基础组件（Button, Dialog, Sheet, Form）的代码调用片段；
  5. **Design Tokens**：Tailwind 变量配置、暗黑模式切换支持、无障碍（A11y/WCAG）声明。

### 模态 4：后台守护服务与基础设施 (Infra & Backend Daemons)
- **判定指纹**：有 `docker-compose.yml`、`Dockerfile`、监听网络端口、有 `.env.example`。
- **专属结构**：
  1. **首屏**：项目名 + 唯一性动宾定位 + 架构拓扑简图；
  2. **The Pitch**：高并发场景下的资源占用与稳定性指标；
  3. **Quickstart**：前置要求 + `docker compose up -d` 一键拉起 + `curl http://localhost:8080/health` 验证探针输出；
  4. **Commands & Env**：高频运维指令 + **环境变量配置字典表**（变量名 / 类型 / 默认值 / 是否必填）；
  5. **Deep Dive**：系统服务守护配置（systemd / launchd）与数据持久化挂载卷说明。

### 模态 5：完整 Web / 桌面应用 (Fullstack & Desktop Apps)
- **判定指纹**：包含前端页面路由（Pages/App）+ 后端 API，有数据库迁移脚本。
- **专属结构**：
  1. **首屏**：项目名 + 唯一性动宾定位 + **全景产品 UI 截图/GIF 录屏（明暗主题自适应）**；
  2. **The Pitch**：业务痛点与核心功能看板（Card Layout）；
  3. **One-Click Deploy**：**一键云端部署徽章**（Deploy to Vercel / Railway / Docker）；
  4. **Local Development**：前置要求 + `pnpm install` -> `pnpm dev` -> 数据库迁移初始化步骤；
  5. **Deep Dive**：账号权限体系、三方 OAuth 配置指引。

### 模态 6：宿主扩展与插件 (Extensions & Plugins)
- **判定指纹**：存在 `manifest.json`（浏览器扩展）；`package.json` 含 `contributes`（IDE 插件）；`raycast` 元数据。
- **专属结构**：
  1. **首屏**：项目名 + 唯一性动宾定位 + **官方应用市场一键安装徽章**（Chrome Web Store / VS Code Marketplace / Raycast Store）；
  2. **The Pitch**：工作流提效痛点动图对比（Before vs After）；
  3. **Keybindings**：**快捷键绑定表**（默认快捷键 / 作用 / 自定义修改指引）；
  4. **Permissions Transparency**：**权限透明度声明**（向用户解释申请各项权限的具体用途）；
  5. **Local Debugging**：开发者「加载已解压的扩展程序」本地调试步骤。

### 模态 7：AI Agent 资产与规则中枢 (AI Agents, Skills & MCP)
- **判定指纹**：根目录或子目录存在 `SKILL.md`、`mcp.json`、`AGENTS.md`、`CLAUDE.md` 等。
- **专属结构**：
  1. **首屏**：项目名 + 唯一性动宾定位 + Hero 视觉证据（真实交互截图 / 终端模拟 / 宣传片）+ 官方多 Agent 兼容矩阵；
  2. **The Pitch**：开发者的真实抓狂场景 + 核心方案降维对比表 + **分层/多模式能力边界声明**；
  3. **Agent Launchpad**：2–3 行前置要求 + **显式一键 Prompt 块** + 存量配置接入分流 + 1 号高频坑 `> [!IMPORTANT]`；
  4. **Commands & Verification**：高频指令速查（标注适用层级）+ 3 步验证闭环（Verify It Works）+ 自动化排障/向导；
  5. **Deep Dive**：系统架构原理 + 安全脱敏/权限边界声明 + 目标导向文档表 + 独立 `AGENTS.md`。

### 模态 8：知识库、学习教程与精选清单 (Knowledge Bases, Courses & Awesome-Lists)
- **判定指纹**：仓库全为 `.md` / `.pdf` / 静态图片，无代码构建脚本与包管理配置。
- **专属结构**：
  1. **首屏**：知识库/课程名称 + 定位标语 + 涵盖模块统计；
  2. **Learning Paths**：**按基础分级选路（30 秒自测）**：
     - *零基础入门*：推荐先读哪几章；
     - *实战进阶*：直接从哪一节开始；
     - *资深架构师*：核心设计参考目录；
  3. **Curriculum Matrix**：全景知识架构看板表格（章节 / 核心知识点 / 预估用时 / 练习材料）；
  4. **Inclusion Criteria**：收录与评选标准（为什么收录这些内容，如何保证质量）；
  5. **Contribution Guide**：如何提交新资源、纠错 PR 规范与免责声明。
  *(注：本模态自动豁免代码安装与运行闭环要求)*

---

## 三、首屏黄金律与呈现顺序（3 秒定生死）

### 3.1 唯一性动宾定位（≤ 25 字）
不要只写平庸的功能描述，要先讲**不可替代的差异组合**。
遵循：`[动词] + [唯一差异机制] + [具体价值]`（主定位 ≤ 25 字；如需展开技术细节，可在下一行补 1 句短说明）。
- **反例**：*“一个功能强大的跨工具记忆共享工具。”*（空洞、无差异点）
- **正例**：*“用 Git 自动同步多款 AI 编程助手的本地记忆。”*（21 字，机制与价值一次到位）

### 3.2 首屏视觉锤（Visual Hammer）
首屏必须包含视觉证据：
1. **真实产物图 / 界面截图**：使用 `<picture>` 标签自适应明暗模式：
   ```html
   <p align="center">
     <picture>
       <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.png">
       <img src="docs/assets/banner-light.png" alt="产品界面预览" width="800">
     </picture>
   </p>
   ```
2. **终端高亮模拟（Console Mockup）**：CLI 工具在无图时，使用 `console` 代码块模拟带命令提示符 `$`、状态对勾 `✓` 与执行耗时的真实反馈：
   ```console
   $ sync-brain
   [Memory Hub] Scanning active agents...
     -> Pulled latest memories from remote (git rebase)
     -> Extracted 3 technical gotchas from Claude Code
     -> Injected safe-fence into ~/.gemini/GEMINI.md
   [OK] All agents synchronized successfully (0.38s)
   ```
3. **Hero 视频**：概念宣传片遵循 1.4 节，不叫 Demo，只留 1–2 句短说明。

### 3.3 诚实的边界与分层能力声明
用直接客观的边界建立工程师信任：
- **适合 / 不适合对照**：
  - **适合**：多 AI 工具重度用户、注重本地隐私与 Git 历史、追求零额外后台进程负载。
  - **不适合**：仅在单一 IDE 中工作、或愿意付费使用云端闭源 SaaS 向量托管的用户。
- **多模式 / 分层能力边界（关键防误判规则）**：
  当项目同时包含「轻量协议 / 外部接入模式」与「内置完整运行时」时，必须在首屏、指令表与验收步骤中**显式标注每项能力的归属层级**（例如：协议必选 vs 内置运行时专属）。否则外部接入用户看到没有内置交互卡片或斜杠命令时，会误判为接入失败。

### 3.4 零摩擦上手呈现顺序（别把关键信息埋太深）
人类开发者看 README 的真实路径是：**我能不能跑 -> 怎么最快跑起来 -> 常用命令是什么 -> 底层怎么工作**。
1. **前置条件显式前置**：运行环境版本、包管理器、必需 CLI 依赖用 2–3 行直接写在 Quickstart 开头，**不要藏进 `<details>` 折叠区**。
2. **1 号高频坑紧贴 Quickstart**：把新人第一个最容易撞上的墙（例如：改完平台权限必须重新发版生效、系统安全软件误报）用 `> [!IMPORTANT]` 提到 Quickstart 旁边，不要等用户报错才去文末 FAQ 翻。
3. **消灭最大摩擦 + 存量迁移分流**：
   - 如果项目提供自动化初始化向导（如免手工配 Key / 一键建应用），单独拎出来突出说明；
   - 如果存在“已有同类配置/已有现成 Bot 怎么无损接入”的场景，单独给一条迁移分流入口，不要埋在从零部署的折叠步骤里。
4. **高频命令速查放在架构之前**：Quickstart 之后紧接常用命令或基本用法速查表，再展开深层架构原理与模块说明。

---

## 四、核心方案横向对比（Vs Alternatives）

除纯知识类项目外，中大型项目应包含客观的竞品降维对比表，切中**隐形成本与架构摩擦**：

```markdown
### 方案横向对比

| 功能特性 | 本项目 (Agent Memory Hub) | 向量化方案 (Mem0 / Letta) | 手写规则文件 (.cursorrules) |
| :--- | :---: | :---: | :---: |
| **基础依赖** | **零外部依赖** (纯 Git + Python 标准库) | 重型 (需向量数据库 / Docker / SaaS) | 无 |
| **数据隐私** | **本地优先 / 私有仓库** (数据自持) | 第三方云端托管存储 | 本地存储 |
| **使用成本** | **完全免费且开源** | 需支付 Embedding API / 订阅费 | 免费 |
| **多 Agent 互通** | **双向自动同步** (已打通 5+ 款主流工具) | 需自行接入各工具 SDK | 无法跨工具同步 |
| **敏感密钥过滤** | **提交前正则自动脱敏** | 需人工识别过滤 | 需人工识别过滤 |
| **非破坏性注入** | **锚点安全隔离** (保留原手写配置) | 覆盖文件或需自定义 Hook | 无机制 |
```

在对比表下方给出 1 句极简有力的决策判断（Decision Axiom）。

---

## 五、排版收敛、`AGENTS.md` 解耦与双语同步

### 5.1 折叠收敛规则（Collapsing Policy）
主页面垂直高度尽量控制在 3–4 屏以内。以下内容使用 `<details>` 折叠（但**禁止**折叠 Quickstart 前置要求与 1 号高频坑）：
- 多操作系统差异命令（如 Windows PowerShell / Linux Systemd 手动配置）；
- 完整的 CLI 参数参考表（Flag Reference）；
- 环境变量字典与源码模块调用深层原理解析。

````markdown
<details>
<summary><b>展开查看 Windows (PowerShell) 安装与命令行参数直装方式...</b></summary>

```powershell
.\scripts\daemon_manager.ps1 -Action install -Interval 900
```
</details>
````

### 5.2 任务驱动型文档导航（Goal-oriented Table）
替代传统的扁平文件列表，以用户要达成的目标为引导：

```markdown
## 文档指引与支持

| 你想实现的目标 (Goal) | 推荐入口 (Start Here) |
| :--- | :--- |
| 为新 Agent 编写适配器规则 | [Agent 适配规范手册](./docs/agent_adapters.md) |
| 后台守护进程未运行排查 | [故障排查与诊断手册](./docs/troubleshooting.md) |
| 参与核心引擎功能贡献 | [CONTRIBUTING.md](./CONTRIBUTING.md) |
```

### 5.3 `README.md` 与 `AGENTS.md` 职责解耦
- **`README.md`**：面向人类读者与首次冷启动接入。顶部可放极简 `AI-CONTEXT` 注释块（仅留项目名、运行时、安装、验证、真实入口 `entry`、指向 `AGENTS.md` 的路径）或显式 Agent Launchpad。
- **根目录 `AGENTS.md`**：对于中大型代码库，将面向 Coding Agent 的模块地图、不可变安全约束（Invariants）、开发/测试命令独立拆成根目录 `AGENTS.md`，避免把内部研发规范塞进 `README.md` 造成臃肿或失真。

### 5.4 双语同步策略
- **主语言随核心生态决定**：不要机械规定英文优先。面向中文平台/生态的工具（如飞书、微信生态）应以中文 `README.md` 为主，配 `README.en.md`；面向全球开发者的工具以英文 `README.md` 为主，配 `README.zh-CN.md`。
- **顶部语言切换**：在首屏醒目位置放置简洁切换链接（如 `**中文** · [English](README.en.md)`）。
- **事实严格同步**：双语版本在版本号、测试数、能力边界、信任件链接上保持一致，不随意删减某一方的关键章节（如安全披露、贡献指南），且图片的 `alt` 文本语言必须与当前文档语言一致。

---

## 六、开源信任件与发布前冷启动门禁

### 6.1 开源信任件清单（对外公开项目必查）
对外发布的开源项目仅靠正文叙述不够，需要可验证的工程信任件：
- **版本与 Release**：切出真实 GitHub Release 后再挂版本徽章并链到 `/releases`（严禁挂指向 404 的 Release 徽章）；
- **CI 状态**：配置真实可运行的 CI workflow（如 `.github/workflows/ci.yml`），通过后再挂 passing 徽章；
- **治理与安全文件**：根目录配备 `LICENSE`、`CONTRIBUTING.md`、`SECURITY.md`（推荐在仓库设置开启 Private Vulnerability Reporting）；
- **协作指引**：多模块代码库配独立 `AGENTS.md`。

### 6.2 代码事实核验与发布前冷启动门禁（Pre-Publish Gate）
在仓库对外公开或发版前，必须跑完以下 5 项硬核验：
1. **文码一致**：逐项核对 README 中的命令、参数、默认配置、白名单数量及 `AI-CONTEXT` 字段（例如实核 `entry` 不与 `test` 写重），确保与真实代码零漂移。
2. **清理过渡语**：仓库翻公开后，删掉所有“若仓库暂为私有导致无法拉取…”之类的临时提示。
3. **无凭据冷启动实测**：
   - 执行匿名克隆：`git -c credential.helper= clone --depth 1 <repo_url> /tmp/cold-test`；
   - 对一键 Prompt 与正文中引用的每个 `raw.githubusercontent.com` 链接做无鉴权 `curl -fsSI` 探测，确认全部返回 HTTP 200。
4. **零死链与零泄露**：
   - 检查顶部导航每一个 `#anchor` 锚点与全部相对路径链接有效；
   - 扫描全文与示例配置，确认零本机绝对路径、零真实账号/租户 ID、零密钥或 Token 残留。
5. **真实渲染页复核**：在 GitHub 页面同时切换亮/暗模式检查 SVG 与排版，确认视频可播放、CI 徽章绿标生效。

---

## 七、自适应行动级质检矩阵 (Audit Matrix)

| # | 检查项 | 满分标准 (Pass Criteria) | 扣分项 (Fail Reason) |
|---|--------|--------------------------|---------------------|
| 1 | **无 Emoji 纯净标题** | 各级标题严禁出现 Unicode Emoji，如需图标必须使用标准单色 SVG | 标题包含 🚀、⚡、🤖、🏗️ 等装饰符号 |
| 2 | **模态精准适配** | 准确命中 8 大模态之一，并呈现该模态的核心专属展示（如插件带商店徽章、组件带 Playground、教程带学习分流看板） | 用通用代码模板生硬套在组件库或纯教程上 |
| 3 | **唯一性动宾定位** | 讲清差异化机制与具体价值，主定位 ≤ 25 字 | 出现“功能强大”、“现代化”、“简单好用”等空词或纯描述无差异点 |
| 4 | **视觉证据与诚实标注** | 有真实截图/录屏、Live 链接或带状态与耗时的 `console` 模拟；概念宣传片不标 Demo、配 1–2 句短说明 | 纯文字无视觉反馈，或把无界面的宣传片误标成 Demo |
| 5 | **零摩擦上手与 Agent 入口** | Quickstart 开头显式写清 2–3 行前置要求、旁置 1 号高频坑、含一键 Prompt 块；有向导或存量迁移场景时单独分流 | 前置要求藏进折叠区、1 号坑埋在文末 FAQ，或仅有隐藏注释无显式 Prompt |
| 6 | **降维对比与能力边界** | 软件类含竞品横向对比表与适合/不适合边界；分层/多模式项目显式区分通用必选与内置运行时专属能力 | 仅自夸无替代方案对比，或混淆层级导致外部用户误判失败 |
| 7 | **命令前置与验证闭环** | 高频命令/用法速查在架构之前，代码类含预期成功输出；知识类含明确分级学习路径 | 先讲长篇架构再给命令，或只有安装无验证闭环 |
| 8 | **折叠收敛与视觉排坑** | 冗长参数表与多系统差异封装在 `<details>` 中；SVG 深浅模式安全、品牌 Logo 取官方源、无中文加粗失效或孤行 | 暗黑模式下 SVG 隐身、手绘粗糙 Logo、GFM 加粗断裂或表格右栏写大段散文 |
| 9 | **文码一致与双语/职责拆分** | 命令、默认值、数量与 `AI-CONTEXT`（`entry != test`）和代码完全一致；双语版本事实与 `alt` 同步；中大型库拆出独立 `AGENTS.md` | 文档数字/入口字段与代码漂移，或双语内容脱节 |
| 10 | **信任件与发布冷启动门禁** | 对外公开项目齐备真实 Release/CI/`CONTRIBUTING`/`SECURITY`/`LICENSE`，通过匿名 clone、raw 链接 200、零死链零泄露与亮暗页实测（纯内部未公开仓库可标「豁免」） | 挂 404 Release 徽章、残留私有提示语、存在死链或隐私/路径泄露 |

**判定**：适用项全过为发布标准（内部仓库第 10 项豁免时为 9/9）。
