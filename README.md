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

**最后更新**: 2026-12-14 | **成功**: 12 | **失败**: 0

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [mksglu/context-mode](https://github.com/mksglu/context-mode) | Free, local plugin that keeps tool output out of y... | JavaScript | 39.8k | 1.1k | 这是一个免费的本地插件，旨在将工具输出从编码代理的上下文窗口中移除。它通过本地沙箱运行工作并将数据索引到 SQLite 中，仅返回代理请求的部分。这显著减少了上下文窗口使用量（99% 更小），支持 11 个编码代理，零遥测，且完全离线工作。 |
| 2 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Makes your AI agent think like the laziest senior ... | JavaScript | 212.8k | 1.3k | Ponytail 是一个让 AI 代理像懒惰的高级开发人员一样思考的工具。它通过智能审查代码，删除冗余，只保留必要的逻辑，从而大幅减少代码量、时间和成本。它确保安全性、错误处理和可访问性不被牺牲。 |
| 3 | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | A coding-agent skill for multi-phase security audi... | JavaScript | 87.4k | 820 | 这是一个将 AI 代理转化为安全审计员的编码技能，支持多阶段安全审计。它通过六阶段工作流在沙盒中重现漏洞，提供包含攻击路径、影响分析和修复建议的独立验证报告。该工具可审查 CI 变更，帮助开发者高效发现代码库中的安全缺陷。 |
| 4 | [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) | 跨平台成人内容聚合客户端：图集、视频、音声、小说与游戏资源，支持聚合搜索、排行榜、阅读播放、订阅追更... | TypeScript | 13.8k | 1.6k | 这是一个基于 TypeScript 开发的跨平台成人内容聚合客户端。支持图集、视频、音声、小说及游戏等多种资源，提供聚合搜索、排行榜、阅读播放、订阅追更、离线下载及隐私保护等功能。目前主要推荐 Android 手机使用，其他平台处于验证阶段。 |
| 5 | [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | Open-source real-time global intelligence dashboar... | TypeScript | 94.6k | 604 | 这是一个基于 TypeScript 的开源实时全球情报仪表板，提供 REST API 和 MCP 服务器。它集成了 AI 新闻聚合、地缘政治监控、冲突追踪和金融市场数据。支持 Web、桌面（Tauri）和终端界面，具备 3D/2D 地图引擎、国家不稳定指数及多领域变体，无需 API Key 即可运行本地 AI。 |
| 6 | [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) | Shannon is an AI pentester for web applications an... | TypeScript | 53.7k | 83 | Shannon 是一个自主的 AI 渗透测试工具，专注于 Web 应用和 API 安全。它通过分析源代码识别攻击向量，并利用浏览器自动化和命令行工具执行真实漏洞利用。只有具备可工作概念验证的漏洞才会被报告，确保在部署前验证安全性，支持本地运行及 CI/CD 集成。 |
| 7 | [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | Hundreds of models & providers. One command to fin... | Rust | 40.5k | 202 | 这是一个用 Rust 编写的工具，用于检测硬件配置并推荐适合的 LLM 模型。它支持多种硬件架构和量化格式，提供交互式 TUI、Web 仪表板和 REST API。新功能包括集群模式（支持 Kubernetes 和 Ray）以及基准测试与共享功能，通过真实数据优化模型推荐。 |
| 8 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | The agent that grows with you... | Python | 272.0k | 576 | Hermes Agent 是由 Nous Research 开发的自我改进 AI 代理，具备内置学习循环。它能从经验中创建技能，支持多平台接入（Telegram, Discord 等）和多种大模型，拥有强大的终端界面和自动化调度功能，适合作为伴随成长的个人智能助手。 |
| 9 | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) | Kronos: A Foundation Model for the Language of Fin... | Python | 49.2k | 67 | Kronos 是首个开源的金融蜡烛图基础模型，专为处理金融数据的高噪声特性设计。它采用两阶段框架，通过专用分词器量化 OHLCV 数据，并利用自回归 Transformer 进行预训练。该模型支持多种量化任务，已在 45+ 全球交易所数据上训练，并已发布 mini、small、base 等多个版本，支持微调。 |
| 10 | [MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI) | Private AI agents for highly regulated teams, and ... | Python | 10.5k | 31 | 这是一个开源的 Python 智能体框架，支持在本地计算机完全离线运行。它具备团队协作、工作流管理及记忆工具功能，特别适合银行、医院等对数据隐私有严格要求的受监管行业。此外，还支持多平台集成（如 Telegram、Discord）及本地模型微调。 |
| 11 | [antoniaci/blackbird](https://github.com/antoniaci/blackbird) | An OSINT tool to search for accounts by username a... | Python | 11.1k | 67 | Blackbird 是一款开源情报（OSINT）工具，支持通过用户名和电子邮件在 600 多个社交平台进行账号搜索。它集成了免费的 AI 引擎，能分析账号行为并生成技术档案，支持 PDF/CSV 导出，适合安全研究人员进行自动化网络足迹分析。 |
| 12 | [abhinavxd/libredesk](https://github.com/abhinavxd/libredesk) | Open-source, self-hosted customer support desk in ... | Go | 4.5k | 134 | LibreDesk 是一个用 Go 语言编写的开源、自托管客户支持软件。它支持邮件、实时聊天和 WhatsApp，提供共享收件箱、帮助中心、AI 助手及自动化工作流等功能。作为单个二进制文件分发，它是 Intercom 或 Zendesk 的轻量级替代方案。 |

[查看完整数据](api/github/2026-12-14.json)
<!-- END GITHUB TRENDING -->




