<p align="center">
  <img src="assets/readme/hero.jpg" width="100%" alt="踏雪寻仙：雪原上，「寻」字拖出一条路，通向远处的「仙」">
</p>

<div align="center">

# 踏雪寻仙 · taxueseek

> 在 AI 时代寻仙问道，把搜索、代码把关、写作、视觉设计与投资研究中的高频经验，做成一个个装上就能用的 Agent Skill 与生态插件。
>
> In the age of AI, turning everyday workflows in search, code review, writing, visual design, and investment research into ready-to-use Agent Skills and ecosystem plugins.

[![X（Twitter）@TaXue2025](https://img.shields.io/twitter/follow/TaXue2025?style=for-the-badge&logo=x&logoColor=white&color=0f172a&labelColor=0f172a&label=X%20%40TaXue2025)](https://x.com/TaXue2025)
[![GitHub Followers](https://img.shields.io/github/followers/taxueseek?style=for-the-badge&logo=github&logoColor=white&color=38bdf8&label=Followers)](https://github.com/taxueseek?tab=followers)
[![Total Stars](https://img.shields.io/github/stars/taxueseek?style=for-the-badge&logo=github&logoColor=white&color=fbbf24&label=Total%20Stars)](https://github.com/taxueseek?tab=repositories)
[![Public Repos](https://img.shields.io/badge/dynamic/json?style=for-the-badge&label=Repositories&query=%24.public_repos&color=0ea5e9&url=https%3A%2F%2Fapi.github.com%2Fusers%2Ftaxueseek)](https://github.com/taxueseek?tab=repositories)

<p><a href="#zhongwen">中文</a> · <a href="#english">English</a></p>

</div>

---

<a id="zhongwen"></a>

## 精选项目 · Featured Projects

| 项目 | 方向 | 它能帮你做什么 |
|---|---|---|
| [**argo**](https://github.com/taxueseek/argo) | 搜索与核验 | 让 AI 联网搜索更靠谱：自动调度 300+ 数据源与 18 种语言，直接返回带来源和可信度评分的精炼结论 |
| [**plainspoken-writing**](https://github.com/taxueseek/plainspoken-writing) | 写作去 AI 味 | 精准找出文章里的空话套话，克制改写，留住原本的语气和表达习惯（支持通用 Skill 与 DSH 插件） |
| [**plugin-fast-adapt**](https://github.com/taxueseek/plugin-fast-adapt) | DSH 插件适配 | 宿主升级不怕插件报错：自动比对新旧接口差异、生成修复方案，并提供开箱即用的插件模板 |
| [**dsh-files**](https://github.com/taxueseek/dsh-files) | DSH 文档解析 | 支持一键上传整个文件夹，内置 PDF / Word / Excel 解析，让模型直接读懂本地资料 |
| [**session-digger**](https://github.com/taxueseek/session-digger) | 跨工具记忆库 | 打通 Claude Code、Codex、Grok、Kimi Code、WorkBuddy 与 Trae 的本地聊天记录，把过往对话变成可检索的经验库 |
| [**taxue-invest**](https://github.com/taxueseek/taxue-invest) | 投资研究 | 集成 11 套分析框架与 17 个数据源，覆盖个股、基金、资产配置与宏观周期 |
| [**dsh-suggestion-chips**](https://github.com/taxueseek/dsh-suggestion-chips) | DSH 交互增强 | 对话末尾自动给出下一步建议，支持 Tab 键一键补全，并在执行高危操作前自动拦截确认 |
| [**agy-tune**](https://github.com/taxueseek/agy-tune) | Antigravity 优化 | 帮 Antigravity 省 Token、提速度：内置极速上下文守卫，防止大文件撑爆对话窗口 |
| [**code-gate**](https://github.com/taxueseek/code-gate) | 代码审查把关 | 写完代码自动做多维度审查与反例自检，还能以极低成本批量巡检整套 Skill 与插件状态 |

---

## 核心方向 · Core Pillars

### 1. 搜索与核验：[argo](https://github.com/taxueseek/argo)
**专为 AI Agent 打造的轻量级开源搜索与证据核验工具**
- **300+ 数据源自动调度**：覆盖 18 种语言，遇到学术、代码、金融行情、新闻或百科问题时自动匹配最合适的信源。
- **直接交付可用结论**：附带来源与可信度拆解，输出精炼的 Markdown 内容，省去反复点开网页核对的时间，也不挤占上下文空间。
- **主流工具即插即用**：免费源优先，API Key 全按需选填；原生支持 Claude Code、Cursor、MCP 服务与 DeepSeek Harness（DSH）。

### 2. 工程把关与生态工具：[plugin-fast-adapt](https://github.com/taxueseek/plugin-fast-adapt) · [code-gate](https://github.com/taxueseek/code-gate) · [agy-tune](https://github.com/taxueseek/agy-tune)
**让 Agent 技能与插件开发更稳、更快、更省 Token**
- [**plugin-fast-adapt**](https://github.com/taxueseek/plugin-fast-adapt) —— DSH 插件维护助手：自动追踪上游更新与接口变更，支持本地快速冒烟测试、批量巡检与 PR 合并前检查。
- [**code-gate**](https://github.com/taxueseek/code-gate) —— 代码审查把关 Skill：对单次改动、PR 或指定目录做深度排查，并支持零 Token 批量扫描整套 Skill 与插件库。
- [**agy-tune**](https://github.com/taxueseek/agy-tune) —— Antigravity 性能与 Token 优化插件：从源头控制上下文膨胀，搭配毫秒级文件读取守卫与环境诊断，让日常对话更流畅。

### 3. 文字表达：[plainspoken-writing](https://github.com/taxueseek/plainspoken-writing)
**去掉文章里的机器味，找回自然准确的人话**
- **先诊断再动手**：精准识别空洞套话、过度对称排比、强行拔高与生硬转折，先给修改建议，再按需动笔。
- **克制改写不跑偏**：尽量保留原作者的句式与意图，只删冗余、改生硬，让文字回归干净平实的白描质感。
- **跨平台可用**：同时提供通用 Agent Skill 与专用的 [plainspoken-writing-dsh](https://github.com/taxueseek/plainspoken-writing-dsh) 插件。

### 4. 视觉设计：踏雪美学生图家族
**做出有纸张肌理、版画印痕与东方韵味的图像作品**
- [**taxue-creative-style**](https://github.com/taxueseek/taxue-creative-style) —— 踏雪创意插画 Skill：内置 14 套风格模板、提示词多维润色与 3D 东方书法生成。
- [**taxue-halftone**](https://github.com/taxueseek/taxue-halftone) —— 半调海报 Skill：支持双色半调、Riso 孔版印刷、蓝染与网点质感，把一句话或一张图做成艺术海报。
- [**taxue-solar-polaroid**](https://github.com/taxueseek/taxue-solar-polaroid) —— 节气拍立得 Skill：结合二十四节气风物与地域文化记忆，生成有纪念感的纸本拍立得画幅。

### 5. 跨工具记忆：[session-digger](https://github.com/taxueseek/session-digger)
**把多平台 AI 聊天记录变成你的个人经验库**
- 统一读取 Claude Code、Grok、Kimi Code、Codex、WorkBuddy 与 Trae 的本地历史会话。
- 将散落在各处的原始对话整理成可检索的结构化索引，让以前踩过的坑、总结过的方法随时能被新对话调用。

---

## 视觉画廊 · Visual Gallery

从一句灵感变成有触感的纸本作品。以下图片均由踏雪美学家族生成，点击图片直达对应开源仓库：

<p align="center">
  <a href="https://github.com/taxueseek/taxue-creative-style"><img src="assets/readme/proof-calligraphy.jpg" width="32%" alt="3D 书法「道」"></a>
  <a href="https://github.com/taxueseek/taxue-creative-style"><img src="assets/readme/proof-autumn.jpg" width="32%" alt="治愈插画「晚秋」"></a>
  <a href="https://github.com/taxueseek/taxue-solar-polaroid"><img src="assets/readme/proof-lichun.jpg" width="32%" alt="节气拍立得「立春」"></a>
</p>

---

## 垂类决策与效率技能 · Domain Skills

把日常高频的复杂思考与工具操作，变成装上就能用的 Agent 能力：

- [**taxue-invest**](https://github.com/taxueseek/taxue-invest) —— 投资研究助手：集成 11 套分析框架与 17 个数据源（同花顺、东财、妙想、yfinance、FMP、Wind、天天基金等），覆盖个股、基金、资产配置与宏观周期。
- [**taxueskills**](https://github.com/taxueseek/taxueskills) —— 踏雪思考与决策系统：13 个协同技能，帮你把工作和生活中的模糊难题拆解成可执行的第一步。
- [**ime-lexicon**](https://github.com/taxueseek/ime-lexicon) —— 输入法词库管理工具：支持微信输入法与豆包输入法的词库识别、备份导出、纠错以及行业专词构建。
- [**agent-relay**](https://github.com/taxueseek/agent-relay) —— 跨平台 Agent 任务接力：在不同 AI 工具之间无缝切换环境、接力额度与委派任务。

---

## DSH 与 Antigravity 生态插件 · Ecosystem Plugins

围绕 DeepSeek Harness（DSH）与 Antigravity 打造的轻量级工具链，装上就能直接提升日常使用体验：

| 插件 | 所属生态 | 它能帮你做什么 |
|---|---|---|
| [**dsh-files**](https://github.com/taxueseek/dsh-files) | DSH | 支持一键上传整个文件夹，内置 PDF / Word / Excel 解析，让模型直接读懂本地文件 |
| [**plugin-fast-adapt**](https://github.com/taxueseek/plugin-fast-adapt) | DSH | 宿主升级后自动检查接口差异并生成修复方案，附带插件模板与批量巡检 |
| [**dsh-suggestion-chips**](https://github.com/taxueseek/dsh-suggestion-chips) | DSH | 回复末尾自动生成下一步建议，支持 Tab 键补全，高危操作前自动弹出确认 |
| [**agy-tune**](https://github.com/taxueseek/agy-tune) | Antigravity | 帮 Antigravity 省 Token、提速度：限制上下文膨胀，加速大文件读取并诊断环境问题 |
| [**dsh-router-flash**](https://github.com/taxueseek/dsh-router-flash) | DSH | 针对轻量级探索任务优化路由，在保证准确度的同时明显降低 Token 消耗、加快响应 |
| [**dsh-healthcheck**](https://github.com/taxueseek/dsh-healthcheck) | DSH | 一键只读体检：查看磁盘、内存、延迟与插件版本状态，并记录历史变化基线 |
| [**dsh-lexicon**](https://github.com/taxueseek/dsh-lexicon) | DSH | 把豆包 / 微信输入法的个人词库接进模型工具，写专业内容时用词更准 |
| [**dsh-models**](https://github.com/taxueseek/dsh-models) | DSH | 模型与推理控制面板：在一个界面里集中管理主模型、子代理委派与推理深度 |
| [**taxue-dsh-artisan**](https://github.com/taxueseek/taxue-dsh-artisan) | DSH | 集成化 AI 画师：自动润色生图提示词，支持多生图服务后台异步出图 |

---

<a id="english"></a>

## Core Pillars (English)

### 1. Search & Verification: [argo](https://github.com/taxueseek/argo)
**Lightweight, open-source search and verification tool built for AI Agents.**
- **300+ Sources Across 18 Languages**: Automatically routes academic, code, financial, news, and encyclopedia queries to the right sources.
- **Verified Answers Over Raw Links**: Delivers clean Markdown with source credibility scores directly into the agent's context, saving tokens and manual checking.
- **Ready Out of the Box**: Free sources first with optional API keys; works natively with Claude Code, Cursor, MCP servers, and DeepSeek Harness (DSH).

### 2. Engineering Gates & Ecosystem Tooling: [plugin-fast-adapt](https://github.com/taxueseek/plugin-fast-adapt) · [code-gate](https://github.com/taxueseek/code-gate) · [agy-tune](https://github.com/taxueseek/agy-tune)
**Keeping Agent Skills and plugins reliable, fast, and token-efficient.**
- [**plugin-fast-adapt**](https://github.com/taxueseek/plugin-fast-adapt) — DSH plugin maintenance toolkit: tracks upstream breaking changes, diffs `.d.ts` types, runs smoke tests, and checks fleets before release.
- [**code-gate**](https://github.com/taxueseek/code-gate) — Code review gate: deep multi-angle diff/PR checks paired with zero-token batch sweeps across skills and plugins.
- [**agy-tune**](https://github.com/taxueseek/agy-tune) — Antigravity performance and token optimizer: prevents context bloat with a millisecond-level file-read guard and environment diagnostics.

### 3. Writing & Text Craft: [plainspoken-writing](https://github.com/taxueseek/plainspoken-writing)
**Strip away robotic AI phrasing and restore a clear, natural human voice.**
- **Diagnose Before Rewriting**: Flags filler, forced parallelism, and artificial hype before suggesting targeted edits.
- **Restrained Editing**: Preserves the author's original intent and cadence instead of rewriting everything into generic prose.

### 4. Visual Design: The taxue Generative Suite
**Moving beyond generic AI visuals toward tactile print textures and Oriental aesthetics.**
- [**taxue-creative-style**](https://github.com/taxueseek/taxue-creative-style) — 14 curated visual styles, multi-dimensional prompt refinement, and 3D calligraphy.
- [**taxue-halftone**](https://github.com/taxueseek/taxue-halftone) — Halftone poster generator: duo-tone, Risograph, indigo dye, and dot-matrix textures.
- [**taxue-solar-polaroid**](https://github.com/taxueseek/taxue-solar-polaroid) — 24 solar terms and cultural archive Polaroid-style illustrations.

### 5. Cross-Tool Memory: [session-digger](https://github.com/taxueseek/session-digger)
**Turn scattered local AI chat histories into a searchable personal knowledge base.**
- Indexes past sessions from Claude Code, Grok, Kimi Code, Codex, WorkBuddy, and Trae.
- Organizes raw local logs so lessons learned in one session can be reused anywhere later.

---

## Connect & Collaborate

- **X (Twitter)**: [@TaXue2025](https://x.com/TaXue2025)
- **Feedback & Issues**: Feel free to open an issue or pull request in the respective repositories.

<div align="center">

> 晚来天欲雪，能饮一杯无？
> 
> *In the quiet before the snow falls, care to share a warm cup?*

<sub>如果这里的工具对你有所启发，欢迎点亮 Star 支持。 / If something here is useful, a Star is appreciated.</sub>

</div>
