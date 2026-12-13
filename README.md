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

**最后更新**: 2026-12-13 | **成功**: 12 | **失败**: 0

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [mksglu/context-mode](https://github.com/mksglu/context-mode) | Free, local plugin that keeps tool output out of y... | JavaScript | 38.3k | 1.3k | 这是一个免费的本地插件，旨在将工具输出从编码代理的上下文窗口中移除。它利用本地沙箱和 SQLite FTS5 搜索，显著减少上下文大小（99%），同时确保零遥测和数据隐私。支持 11 种主流编码代理。 |
| 2 | [zed-industries/gpui](https://github.com/zed-industries/gpui) | A GPU-accelerated, open-source UI framework for Ru... | Rust | 6.2k | 649 | GPUI 是由 Zed 和 Delta 创作者开发的 Rust GPU 加速 UI 框架，结合了即时和保留模式。它支持 macOS、Windows、Linux 及 WebAssembly，目标实现 120fps 高性能渲染。采用类似 Tailwind 的样式和类似 React 的声明式视图设计，无需虚拟 DOM，目前处于 Pre-1.0 活跃开发阶段。 |
| 3 | [langbot-app/LangBot](https://github.com/langbot-app/LangBot) | AI agents that work in your chats - 让 AI 在对话里干活 / ... | Python | 24.2k | 927 | LangBot 是一个多平台 AI 机器人框架，支持 Discord、Slack、WeChat 等主流聊天应用。它集成了 ChatGPT、DeepSeek 等多种 AI 模型，提供知识库、工作流和插件系统。用户可通过云端或自托管方式部署，用于社区管理、团队协作及自动化任务处理。 |
| 4 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | ARTEX: AI autonomous penetration testing system. S... | Go | 39.7k | 1.1k | ARTEX 是一个基于 AI 的自主渗透测试系统。采用多智能体架构，由规划者分解目标并指挥工作者执行真实工具。系统通过 MITM 代理捕获流量，为每个发现提供证据，并维护资产与探索图。支持自托管和多种 LLM，强调安全控制（如审批门控和预算）。 |
| 5 | [PathOfBuildingCommunity/PathOfBuilding-PoE2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) | ... | Lua | 2.2k | 108 | 这是一个为《流放之路2》设计的离线构建规划器。它提供全面的攻防计算、技能树规划、技能和物品管理功能。支持光环、诅咒、辅助宝石等复杂机制，并能自动应用装备和宝石的属性，帮助玩家优化角色构建。 |
| 6 | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | A coding-agent skill for multi-phase security audi... | JavaScript | 86.5k | 1.4k | 这是一个将编码代理转化为安全审计员的技能。它通过六阶段工作流对代码库进行全面审计，支持CI审查和沙盒重现。它能生成包含攻击路径、影响分析和独立验证的详细报告，帮助发现潜在漏洞。 |
| 7 | [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | Open-source real-time global intelligence dashboar... | TypeScript | 93.7k | 607 | 这是一个基于 TypeScript 的开源实时全球情报仪表板。它提供 AI 驱动的新闻聚合、地缘政治监控、冲突追踪、市场数据和基础设施状态。支持 Web、桌面（Tauri）、终端和 CLI 多种界面，包含 MCP 服务器，并利用本地 AI 进行数据处理，旨在提供统一的态势感知能力。 |
| 8 | [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot) | The open, self-hostable alternative to closed AI b... | TypeScript | 15.6k | 229 | OpenBot 是一个开源、自托管的 AI 同事工作空间，支持多种大模型和代理。它提供生产就绪的模块化解决方案，允许企业自定义基础设施，集成 Web、移动端及聊天应用，并具备完善的权限管理与审计功能。 |
| 9 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | The agent that grows with you... | Python | 271.3k | 342 | 这是一个由 Nous Research 开发的自我改进 AI 代理。它具备内置的学习循环，能从经验中创建和优化技能，跨会话深度建模用户。支持多平台（Telegram, Discord 等）和终端 TUI，可运行在云端或本地。它允许用户自定义模型，并能通过子代理并行处理任务。 |
| 10 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Makes your AI agent think like the laziest senior ... | JavaScript | 211.1k | 1.1k | Ponytail 是一个让 AI 代理模仿‘懒惰资深开发者’的代码优化工具。它通过复用现有组件和避免冗余逻辑，显著减少代码量、时间和成本，同时保持高测试覆盖率与安全性。适用于需要降低 AI 代码生成成本并提升质量的场景。 |
| 11 | [weave-os/router](https://github.com/weave-os/router) | Model router for agentic systems. Routes every pro... | Go | 6.4k | 293 | 这是一个专为代理系统设计的模型路由器，使用 Go 语言开发。它能在 50 毫秒内智能路由请求至最佳模型，通过更改端点即可节省 40-70% 的成本。支持 Anthropic、OpenAI 和 Gemini，具备流式传输、工具调用及视觉功能。提供托管或自托管两种方式，使用 HMM 分类器策略进行模型选择。 |
| 12 | [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) | 跨平台成人内容聚合客户端：图集、视频、音声、小说与游戏资源，支持聚合搜索、排行榜、阅读播放、订阅追更... | TypeScript | 10.4k | 1.6k | 这是一个基于 TypeScript 开发的跨平台成人内容聚合客户端。支持 Android、iOS、Windows 和 Web。主要功能包括跨站检索、阅读播放、收藏订阅、离线下载、图片反搜、翻译过滤及隐私保护。旨在为用户提供一站式的发现、管理和收藏体验。 |

[查看完整数据](api/github/2026-12-13.json)
<!-- END GITHUB TRENDING -->




