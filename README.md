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

**最后更新**: 2026-12-03 | **成功**: 16 | **失败**: 0

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | A Claude Code skill bundle for bug hunting and ext... | Python | 34.4k | 1.4k | Claude-BugHunter 是专为漏洞挖掘和红队工作设计的 Claude Code 技能包，包含 85 个技能、16 个斜杠命令及 681 个已披露报告模式。它覆盖 24 个核心漏洞类别，提供从 Web 应用狩猎到企业基础设施攻击的完整工作流，支持 Burp MCP 集成，旨在让 Claude 拥有资深安全研究员的能力。 |
| 2 | [obra/superpowers](https://github.com/obra/superpowers) | An agentic skills framework & software development... | Shell | 332.2k | 906 | Superpowers 是一个面向 AI 编码代理的技能框架和软件开发方法论。它通过一套可组合的技能，指导代理在编码前先与用户确认需求、拆解规格、制定计划，并采用 TDD、YAGNI 等原则进行子代理驱动的自主开发。旨在让 AI 代理具备结构化、高质量的自主编程能力。 |
| 3 | [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | "CLI-Anything: Making ALL Software Agent-Native" -... | Python | 70.5k | 588 | CLI-Anything 旨在让所有软件具备 AI 代理原生能力。通过 CLI-Hub 注册表，用户可安装和管理社区构建的命令行工具，使 AI 代理（如 Claude Code、Cursor）能够通过简单的命令行指令与各类软件进行交互，实现自动化操作。 |
| 4 | [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | 🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from... | Python | 75.3k | 512 | 这是一个开源的轻量级大语言模型训练项目，旨在让用户以极低成本（约3元）和极短时间（2小时）从零训练出64M参数的MiniMind模型。项目提供原生PyTorch实现的完整训练链路，覆盖预训练、SFT、RLHF等全流程，包含多模态变体，是LLM入门与实践的绝佳教程。 |
| 5 | [cursor/plugins](https://github.com/cursor/plugins) | Cursor plugin specification and official plugins... | TypeScript | 21.4k | 287 | 该项目提供 Cursor 插件规范及一系列官方开发工具。包含持续学习、团队工作流、代码审查、文档可视化、任务编排等插件，旨在增强 AI 编程体验，支持自动化、安全审计及多代理协作。 |
| 6 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | Firecrawl is the knowledge infrastructure to make ... | TypeScript | 216.2k | 969 | Firecrawl 是一个为 AI 智能体提供知识基础设施的项目。它通过连接网络和 Alexandria 数据库，帮助智能体抓取网页内容（支持动态页面）、获取公司文件及研究论文等结构化数据。支持本地、云端和自托管三种部署方式，提供 Markdown 或结构化数据输出，旨在提升智能体的数据获取效率。 |
| 7 | [nginx/nginx](https://github.com/nginx/nginx) | The official NGINX Open Source repository.... | C | 34.3k | 119 | NGINX 是全球最流行的 Web 服务器、高性能负载均衡器、反向代理和内容缓存。它采用 C 语言编写，支持模块化扩展，提供稳定且高效的 Web 服务解决方案，广泛应用于高并发场景。 |
| 8 | [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | OpenVINO™ is an open source toolkit for optimizing... | C++ | 13.7k | 128 | OpenVINO 是一个开源的 AI 推理优化和部署工具包。它支持多种深度学习框架（如 PyTorch、TensorFlow、ONNX 等）的模型转换与加速，能够显著提升计算机视觉、自然语言处理及生成式 AI 等任务的推理性能。该工具包兼容 CPU、GPU 和 AI 加速器，适用于从边缘设备到云端的各种平台部署场景。 |
| 9 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | Editorial diagram design for Claude Code, Codex, G... | HTML | 78.5k | 761 | 这是一个用于 Claude Code、Cursor 等编辑器的 Agent 技能，能够根据自然语言指令生成 54 种类型的自包含 HTML/SVG 图表文件。它支持品牌定制，无需 Mermaid，生成的文件可直接双击在浏览器中打开。 |
| 10 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | The #1 agentic social search engine. AI agent skil... | Python | 80.2k | 687 | 这是一个基于 Python 的 AI 代理技能，被誉为排名第一的社交搜索引擎。它通过并行搜索 Reddit、X、YouTube、TikTok、HN、Polymarket 等超过 15 个来源，利用用户互动（点赞、观看、金钱）而非编辑来评分。它能将海量社交数据综合成简报，提供 Google 等传统搜索引擎无法触及的深度信息。 |
| 11 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | A library of Agent Skills designed to work with th... | TypeScript | 16.1k | 493 | 这是一个基于 TypeScript 的 Agent Skills 库，专为 Google Stitch MCP 服务器设计。它遵循 Agent Skills 开放标准，旨在与 Claude Code、Cursor、Codex 等多种编码代理无缝集成，提供丰富的交互技能。 |
| 12 | [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | Avoid common App Store and Google Play rejections.... | Shell | 10.9k | 399 | 这是一个用于检测 iOS 和 Android 应用在 App Store 和 Google Play 上被拒原因的开源工具。它包含 128 种常见的拒绝模式修复方案、隐私清单检查以及法律截止日期跟踪。通过 Shell 脚本扫描项目，帮助开发者提前发现并修复关键问题，避免审核被拒。 |
| 13 | [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | The open-source agent for CI/CD reliability.... | Python | 18.0k | 366 | OpenSRE 是一个开源的 CI/CD 可靠性代理，旨在解决 CI 失败时无法快速定位原因的问题。它是一个 CLI 工具，能读取失败日志、分析原因并生成修复建议供审查。项目支持自托管，允许用户使用自己的模型，目前处于公共 Alpha 阶段。 |
| 14 | [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) | There can be more than Notion and Miro. AFFiNE(pro... | TypeScript | 82.1k | 448 | AFFiNE 是一个开源、隐私优先的知识库操作系统，融合了文档、画布和表格。它支持本地优先、实时协作和多模态 AI 集成，允许用户在无边框画布上放置各种块，是 Notion 和 Miro 的强大替代品。 |
| 15 | [XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3) | The only downloader you need. 下载器的集大成者。... | Python | 24.2k | 834 | 这是一个功能强大的 Python 下载器，集成了 HTTP、BT、FTP、流媒体等多种协议。支持 YouTube 和 Bilibili 的多画质、字幕及播放列表下载，具备智能分块、自动带宽检测和浏览器 TLS 指纹伪装，能有效绕过反爬虫检测。还提供浏览器扩展，方便在网页上直接下载视频。 |
| 16 | [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | AutoClip｜The open-source OpusClip alternative — lo... | Python | 21.5k | 702 | AutoClip 是一个开源的本地优先 AI 视频剪辑工具，替代 OpusClip。它支持将长视频一键剪辑成适合 TikTok、Reels 等平台的短视频。具备自动识别精彩片段、生成字幕、封面和文案功能。采用本地渲染，无需订阅，支持 Ollama 和 Whisper 等本地模型，零隐私风险。 |

[查看完整数据](api/github/2026-12-03.json)
<!-- END GITHUB TRENDING -->




