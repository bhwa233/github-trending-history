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

**最后更新**: 2026-12-12 | **成功**: 10 | **失败**: 2

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [mksglu/context-mode](https://github.com/mksglu/context-mode) | Free, local plugin that keeps tool output out of y... | JavaScript | 37.4k | 1.3k | 处理失败 |
| 2 | [zed-industries/gpui](https://github.com/zed-industries/gpui) | A GPU-accelerated, open-source UI framework for Ru... | Rust | 5.7k | 648 | GPUI 是由 Zed 和 Delta 创作者开发的 Rust GPU 加速 UI 框架，结合了立即模式和保留模式。它支持 macOS、Windows、Linux 和 WebAssembly，提供 120fps 的高性能渲染、类似 Tailwind 的样式以及声明式视图更新。目前处于 Pre-1.0 阶段。 |
| 3 | [langbot-app/LangBot](https://github.com/langbot-app/LangBot) | AI agents that work in your chats - 让 AI 在对话里干活 / ... | Python | 23.5k | 926 | LangBot 是一个基于 Python 的多平台 AI 机器人框架，支持 Discord、Slack、微信、Telegram 等多种聊天平台。它集成了 ChatGPT、DeepSeek、Claude 等多种大模型，提供工作流编排、知识库管理和插件系统。用户可以轻松部署用于社区管理、团队协作、自动化任务和客户服务。 |
| 4 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | ARTEX: AI autonomous penetration testing system. S... | Go | 38.5k | 1.5k | ARTEX 是一个基于 LLM 的自托管多智能体自主渗透测试平台。它通过规划者分解目标，工人执行真实工具，并将结果写入两个关联图中。每个发现都附带证明其存在的请求和响应证据。系统包含人类审批、预算控制等安全机制，支持多种 LLM 模型，旨在提供可审计、可验证的自动化安全测试。 |
| 5 | [PathOfBuildingCommunity/PathOfBuilding-PoE2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) | ... | Lua | 2.1k | 108 | 处理失败 |
| 6 | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | A coding-agent skill for multi-phase security audi... | JavaScript | 85.8k | 1.4k | 这是一个将编码代理转化为安全审计员的技能。它支持多阶段安全审计，通过六阶段工作流在沙盒中重现发现，并独立验证漏洞。它可审查整个代码库或 CI 变更，提供攻击路径、影响和修复建议，适合自动化安全检查和威胁建模。 |
| 7 | [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | Open-source real-time global intelligence dashboar... | TypeScript | 93.2k | 608 | 这是一个开源的实时全球情报仪表板，提供 REST API 和 MCP 服务器。集成了 AI 新闻聚合、地缘政治监控、基础设施跟踪及金融雷达。支持 3D 地球与 2D 地图引擎，提供国家不稳定指数 (CII) 和市场数据。支持 Web、桌面 (Tauri)、终端和 CLI 等多种使用方式，支持本地 AI (Ollama) 运行，无需 API 密钥。 |
| 8 | [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot) | The open, self-hostable alternative to closed AI b... | TypeScript | 15.3k | 223 | OpenBot 是一个开源、自托管的 AI 机器人工作空间，旨在替代封闭的 AI 机器人。它支持多种模型（如 OpenAI、Claude）和前端（Web、移动端、聊天应用），允许用户完全掌控基础设施。项目提供生产就绪的解决方案，支持企业级功能如权限管理和审计，并兼容各种技术栈。 |
| 9 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | The agent that grows with you... | Python | 270.8k | 336 | 这是一个具备自我进化能力的 AI 代理，通过内置学习循环从经验中创建和优化技能，建立跨会话的用户模型。支持多平台接入（Telegram, Discord 等）和多种大模型，具备强大的终端界面、自动化调度及子代理并行处理能力，适合需要长期记忆和复杂自动化任务的场景。 |
| 10 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Makes your AI agent think like the laziest senior ... | JavaScript | 209.9k | 1.1k | Ponytail 是一个让 AI 代理模仿“懒惰资深开发者”的 JavaScript 工具。它通过智能重写代码，在减少 53% 代码量和成本的同时，将测试覆盖率提升至 98%。其核心原则是“只写必要代码”，绝不牺牲安全性和错误处理，并包含智能代码审查功能，确保交付高质量、低成本的代码。 |
| 11 | [weave-os/router](https://github.com/weave-os/router) | Model router for agentic systems. Routes every pro... | Go | 6.1k | 293 | Weave Router 是一个高性能的模型路由代理，专为代理系统设计。它使用 HMM 分类器策略，能在 50ms 内将请求路由至最优模型。支持 Anthropic、OpenAI 和 Gemini，提供流式传输、工具调用等功能，可显著降低 40-70% 的 API 成本。 |
| 12 | [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) | 跨平台成人内容聚合客户端：图集、视频、音声、小说与游戏资源，支持聚合搜索、排行榜、阅读播放、订阅追更... | TypeScript | 9.0k | 1.6k | 这是一个基于 TypeScript 开发的跨平台成人内容聚合客户端。支持本子、视频、小说等多种资源，提供跨站检索、阅读播放、收藏追更、离线下载及图片反搜等功能。具备翻译过滤与隐私保护机制，目前主要推荐 Android 使用，支持多端部署。 |

[查看完整数据](api/github/2026-12-12.json)
<!-- END GITHUB TRENDING -->




