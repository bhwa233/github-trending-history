# GitHub Trending History

[![Build Status](https://github.com/lxw15337674/github-trending-history/actions/workflows/github-trending.yml/badge.svg)](https://github.com/lxw15337674/github-trending-history/actions)
[![license](https://img.shields.io/github/license/lxw15337674/github-trending-history)](https://github.com/lxw15337674/github-trending-history/blob/master/LICENSE)

每日自动抓取 GitHub Trending 榜单，并使用 AI 生成项目总结。

## 功能特性

1. **自动抓取**: 每天 UTC 23:00 自动抓取 GitHub Trending 数据
2. **README 提取**: 使用 @mozilla/readability 提取每个项目的 README 内容
3. **AI 总结**: 默认通过 Cloudflare AI Gateway 调用 `workers-ai/@cf/zai-org/glm-4.7-flash` 生成中英文项目总结、技术栈和适用场景
4. **数据归档**: 将数据按日期归档到 `api/github/` 目录
5. **数据可视化**: [在线查看](https://github-trending-history.vercel.app/)每日 GitHub Trending 数据

## 数据结构

每个项目包含以下信息：
- `fullName`: 仓库全名（owner/repo）
- `description`: 项目描述
- `language`: 主要编程语言
- `stars`: 总 Star 数
- `forks`: Fork 数
- `todayStars`: 今日新增 Star 数
- `url`: 项目链接
- `aiSummary`: AI 生成的总结
  - `summary`: 项目核心功能总结
  - `summary_en`: 英文项目核心功能总结
  - `techStack`: 技术栈列表
  - `useCase`: 适用场景
  - `useCase_en`: 英文适用场景

## 技术栈

- **抓取**: axios + cheerio
- **README 提取**: @mozilla/readability + jsdom
- **AI 服务**: Cloudflare AI Gateway（OpenAI 兼容接口）
- **前端**: Next.js 14 + React 18 + Tailwind CSS
- **自动化**: GitHub Actions

## 本地运行

```bash
# 安装依赖
pnpm install

# 默认：Cloudflare AI Gateway
export AI_API_KEY=your_cloudflare_ai_gateway_token
export AI_API_URL=https://gateway.ai.cloudflare.com/v1/5697c41d4efbabcbac78eafe2cdf036b/default/compat/chat/completions
export AI_MODEL=workers-ai/@cf/zai-org/glm-4.7-flash

# 运行抓取
pnpm start
```

## 数据访问

原始数据存储在 `api/github/YYYY-MM-DD.json`，可以直接通过以下方式访问：

```
https://raw.githubusercontent.com/lxw15337674/github-trending-history/master/api/github/2025-12-15.json
```

## License

MIT

---

<!-- BEGIN GITHUB TRENDING -->
## 📊 GitHub Trending

**最后更新**: 2026-12-11 | **成功**: 14 | **失败**: 1

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [mksglu/context-mode](https://github.com/mksglu/context-mode) | Free, local plugin that keeps tool output out of y... | JavaScript | 36.1k | 469 | 这是一个免费的本地插件，旨在将工具输出从编码代理的上下文窗口中移除。通过本地沙箱和 SQLite FTS5 索引，它显著减少上下文大小（减少 99%），保护隐私且零遥测，支持 11 个主流编码代理。 |
| 2 | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | A coding-agent skill for multi-phase security audi... | JavaScript | 84.4k | 453 | 这是一个由 Cloudflare 开发的编码代理技能，旨在将 AI 代理转化为安全审计员。它通过六阶段工作流对代码库进行深度安全审计，支持 CI 审查和威胁建模。它能生成包含攻击路径、影响分析和修复建议的机器可读报告，并利用独立代理进行验证。 |
| 3 | [langbot-app/LangBot](https://github.com/langbot-app/LangBot) | AI agents that work in your chats - 让 AI 在对话里干活 / ... | Python | 22.6k | 1.6k | LangBot 是一个多平台 AI 机器人框架，支持 Discord、Telegram、WeChat 等主流聊天应用。它集成了 DeepSeek、ChatGPT 等多种 AI 模型，提供知识库、工作流和插件系统，旨在帮助用户管理社区、自动化任务及连接团队。支持云端和自托管部署。 |
| 4 | [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | Open-source real-time global intelligence dashboar... | TypeScript | 92.6k | 673 | 这是一个开源的实时全球情报仪表盘，提供 REST API 和 MCP 服务器。它集成了 AI 新闻聚合、地缘政治监控和基础设施跟踪。支持 Web、桌面（Tauri）、终端和 CLI 客户端，内置 3D 地图引擎、金融雷达和国家不稳定指数，支持本地 AI 运行，无需 API 密钥。 |
| 5 | [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | 数字生命卡兹克开源的 AI Skills 合集 | agent-cast（多模型协作）、leader... | Python | 23.3k | 175 | 这是一个开源的 AI Skills 合集，包含 agent-cast、leader、storage-analyzer 等 7 个实用技能。这些技能遵循 Agent Skills 开放标准，支持 Claude Code、Codex 等多种 Agent 工具。功能涵盖多模型协作、目标定义、磁盘清理、资讯查询、文档审计及产品分析等，旨在提升 AI 助手的自动化与专业化水平。 |
| 6 | [hindsightai/hindsight](https://github.com/hindsightai/hindsight) | Hindsight: Agent Memory That Learns... | Python | 70.2k | 1.3k | Hindsight 是一个专注于学习的智能体记忆系统，旨在超越 RAG 和知识图谱。它通过保留、回忆和反思机制，在长时记忆任务中实现 SOTA 性能，已被 Fortune 500 企业采用。 |
| 7 | [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) | Salesforce's curated collection of agent skills fo... | Python | 1.4k | 213 | 这是一个由 Salesforce 官方维护的 Agentforce 技能与插件库。它提供了构建 Salesforce 应用所需的各类技能，涵盖 Agentforce 代理、Lightning 组件、Flow、Apex 等。项目支持通过自然语言请求快速生成应用，兼容多种 AI 工具，旨在加速 Salesforce 开发流程。 |
| 8 | [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code) | MiniMax Code: Delivering Intelligence Under Cost a... | TypeScript | 3.2k | 413 | MiniMax Code 是一个开源的代理编码框架和本地运行时。它提供交互式终端 TUI、无头 CLI 以及 TypeScript 和 Python SDK。支持 OpenAI、Anthropic、Gemini 等多种协议，内置 Bunny 协调器和 SQLite 工作状态账本，旨在提高代理效率。 |
| 9 | [MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI) | Private AI agents for highly regulated teams, and ... | Python | 9.9k | 24 | PraisonAI 是一个开源的 Python AI 代理框架，支持完全离线运行。它专为受监管行业（如银行、医院）设计，强调数据隐私和任务质量验证。提供团队协作、工作流管理、记忆存储及工具调用功能，并支持集成 Telegram、Discord 等平台，以及通过 MCP 协议接入 Cursor 等编辑器。 |
| 10 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Makes your AI agent think like the laziest senior ... | JavaScript | 208.8k | 645 | Ponytail 是一个让 AI 代理表现得像最懒资深开发人员的工具。它通过复用现有组件和浏览器原生功能，生成更少但更安全的代码。在 Claude Code 中测试，它显著减少了代码量和时间，同时将测试覆盖率提高到 98%。它智能审查代码，确保安全性和错误处理，而不仅仅是削减代码。 |
| 11 | [weave-os/router](https://github.com/weave-os/router) | Model router for agentic systems. Routes every pro... | Go | 5.8k | 65 | 这是一个专为代理系统设计的模型路由代理，利用 HMM 分类器策略在 50ms 内将请求路由至最优模型。支持 Anthropic、OpenAI 和 Gemini，可显著降低成本。提供托管和自托管方案，支持流式传输、工具调用及视觉功能，易于集成至开发工具。 |
| 12 | [PathOfBuildingCommunity/PathOfBuilding-PoE2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) | ... | Lua | 2.0k | 12 | 这是一个 Path of Exile 2 的离线构建规划器。支持全面的进攻与防守计算（DPS、生命/法力/ES、光环保留等）。包含被动技能树规划器（支持珠宝与路径追踪）、技能规划器及物品规划器。具备自动应用修饰符、交易网站搜索及独有物品数据库功能，帮助玩家精准规划角色。 |
| 13 | [XiaomingX/ai-money-maker-handbook](https://github.com/XiaomingX/ai-money-maker-handbook) | ai副业赚钱大集合，教你如何利用ai做一些副业项目，赚取更多额外收益。The Ultimate Gu... | CSS | 11.8k | 1.3k | 处理失败 |
| 14 | [zed-industries/gpui](https://github.com/zed-industries/gpui) | A GPU-accelerated, open-source UI framework for Ru... | Rust | 5.1k | 1.1k | GPUI 是由 Zed 和 Delta 开发者打造的 Rust GPU 加速 UI 框架。它结合了即时和保留模式，支持 macOS、Windows、Linux 和 WebAssembly。框架设计目标为高性能（120fps），提供类似 Tailwind 的样式 API 和声明式视图更新机制，适合构建现代化的跨平台桌面及 Web 应用。 |
| 15 | [xtool-org/xtool](https://github.com/xtool-org/xtool) | Cross-platform Xcode replacement. Build and deploy... | Swift | 17.2k | 531 | xtool 是一个跨平台的 Xcode 替代品，支持在 Linux、Windows 和 macOS 上使用 SwiftPM 构建 iOS 应用。它提供命令行工具用于构建、签名、安装应用及与 Apple 开发者服务交互。目前 2.0 版本处于 Beta 阶段，支持热重载和 macOS 应用编译。此外，它还可作为 Swift Package 库使用。 |

[查看完整数据](api/github/2026-12-11.json)
<!-- END GITHUB TRENDING -->




