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

**最后更新**: 2026-12-10 | **成功**: 12 | **失败**: 0

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [langbot-app/LangBot](https://github.com/langbot-app/LangBot) | Production-grade platform for building agentic IM ... | Python | 21.1k | 265 | LangBot 是一个生产级的多平台 AI 机器人开发平台，支持 Discord、Slack、微信等主流 IM 平台。它集成了多种大模型（如 GPT、DeepSeek），提供可视化工作流编排、RAG 知识库、插件系统及 Web 管理面板，旨在帮助企业快速构建智能对话代理。 |
| 2 | [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | Open source inference engine that spreads models a... | Rust | 15.6k | 1.6k | Magnitude 是一个用 Rust 编写的开源推理引擎，旨在让普通电脑运行大型 AI 模型。它通过将模型分布在 GPU、内存和 SSD 上，支持 Apple Silicon、NVIDIA、AMD 等多种硬件。该引擎针对稀疏 MoE 模型进行了优化，支持并发代理，无需 Token 费用且完全本地运行。 |
| 3 | [mksglu/context-mode](https://github.com/mksglu/context-mode) | Free, local plugin that keeps tool output out of y... | JavaScript | 35.6k | 114 | 这是一个免费的本地插件，旨在将工具输出从编码代理的上下文窗口中移除。它在本地沙箱运行工作，利用 SQLite FTS5 索引输出，仅返回代理请求的部分。支持 11 个编码代理，零遥测，上下文回复大小减少 99%。 |
| 4 | [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) | Salesforce's curated collection of agent skills fo... | Python | 1.2k | 4 | 这是一个由 Salesforce 维护的技能与插件库，旨在加速 Salesforce 应用开发。它包含用于 Agentforce 代理、Lightning 应用、Flow、Apex、SOQL 和 LWC 的多种技能。该库支持通过自然语言请求构建应用，兼容 MCP 服务器和各类 AI 工具，针对 Agentforce Vibes 进行了优化。 |
| 5 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | The agent that grows with you... | Python | 269.8k | 376 | 这是一个由 Nous Research 开发的自我改进 AI 代理。它具备内置学习循环，能从经验中创建技能并自我优化。支持多平台（Telegram, Discord 等）接入和多种大模型。拥有强大的终端界面和记忆管理功能，能跨会话理解用户。支持自动化任务和子代理并行处理，部署灵活，可在云端或本地运行。 |
| 6 | [hindsightai/hindsight](https://github.com/hindsightai/hindsight) | Hindsight: Agent Memory That Learns... | Python | 69.0k | 1.6k | Hindsight 是一个专注于智能体“学习”而非单纯“记忆”的系统。它声称通过消除 RAG 和知识图谱的缺点，在长期记忆任务中实现了最先进的性能。项目支持 LLM 包装器、集成和编码智能体，被 Fortune 500 企业采用。 |
| 7 | [XiaomingX/ai-money-maker-handbook](https://github.com/XiaomingX/ai-money-maker-handbook) | ai副业赚钱大集合，教你如何利用ai做一些副业项目，赚取更多额外收益。The Ultimate Gu... | CSS | 10.5k | 232 | 这是一个汇集了多种利用人工智能开展副业赚钱项目的综合指南。项目旨在教授用户如何利用AI技术进行创新，从而获得额外收益。内容包含中英文版本，适合希望探索AI商业化应用的人群。 |
| 8 | [zed-industries/gpui](https://github.com/zed-industries/gpui) | A GPU-accelerated, open-source UI framework for Ru... | Rust | 4.0k | 918 | GPUI 是一个由 Zed 和 Delta 开发者打造的 Rust GPU 加速 UI 框架。它结合了即时和保留模式，支持 macOS、Windows、Linux 和 WebAssembly。它提供 120fps 的高性能渲染，采用类似 Tailwind 的 Rust 方法调用进行样式设计，以及类似 React 的声明式视图更新机制，目前处于 Pre-1.0 阶段。 |
| 9 | [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | Open-source real-time global intelligence dashboar... | TypeScript | 92.0k | 104 | 这是一个开源的实时全球情报仪表板，提供AI驱动的新闻聚合、地缘政治监控和基础设施跟踪。支持Web、桌面（Tauri）及终端界面，集成3D地图、金融雷达、国家不稳定指数等功能，无需API密钥即可使用本地AI。 |
| 10 | [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code) | MiniMax Code: Delivering Intelligence Under Cost a... | TypeScript | 2.8k | 200 | MiniMax Code 是一个开源的代理编码框架和本地运行时，旨在提高代理效率。它提供交互式终端 TUI、无头 CLI 及多语言 SDK，支持 Bunny 协调器、QuickJS WebAssembly 工具编排和多协议 API（OpenAI, Anthropic, Gemini），适用于构建智能编码助手。 |
| 11 | [elastic/elasticsearch](https://github.com/elastic/elasticsearch) | Free and Open Source, Distributed, RESTful Search ... | Java | 79.3k | 202 | Elasticsearch 是一个免费开源的分布式 RESTful 搜索引擎，使用 Java 编写。它支持通过 REST API 或语言客户端与集群交互，高效存储和索引结构化、非结构化、数值及地理空间数据，支持快速搜索，并适用于日志和指标等时间序列数据流。 |
| 12 | [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | The all-in-one local AI studio for your desktop: c... | TypeScript | 6.8k | 504 | 这是一个集聊天、图像/视频生成及代码代理于一体的本地 AI 桌面工作室。支持 Windows、Linux、macOS 和 Android，无需 Docker 或终端即可在本地运行模型。免费开源，也提供可选的云端 GPU 访问以运行大模型。 |

[查看完整数据](api/github/2026-12-10.json)
<!-- END GITHUB TRENDING -->




