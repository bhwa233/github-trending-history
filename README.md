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

**最后更新**: 2026-11-29 | **成功**: 16 | **失败**: 0

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | A Claude Code skill bundle for bug hunting and ext... | Python | 28.8k | 1.2k | 这是一个专为 Claude Code 设计的漏洞挖掘与红队技能包，包含85个技能和16个斜杠命令。它涵盖了24类核心漏洞、681个已披露报告模式及企业攻击矩阵，支持Web应用、身份认证及基础设施攻击，旨在将 Claude 变身为专业的漏洞研究员。 |
| 2 | [obra/superpowers](https://github.com/obra/superpowers) | An agentic skills framework & software development... | Shell | 330.0k | 826 | Superpowers 是一个为编码代理设计的软件开发生命周期框架。它通过可组合的技能和自动工作流，引导代理从需求分析、规格确认到实施计划制定，并利用子代理进行自主开发。它强调 TDD、YAGNI 和 DRY 原则，支持多种主流 AI 编码工具。 |
| 3 | [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | "CLI-Anything: Making ALL Software Agent-Native" -... | Python | 68.3k | 622 | CLI-Anything 旨在让所有软件“代理原生化”，通过 CLI-Hub 注册中心提供统一的命令行接口。用户可通过 pip 安装社区构建的 CLI 工具，使 AI 代理（如 Claude Code, Cursor）能够自动化控制 CAD、笔记软件等多种桌面及服务器应用。 |
| 4 | [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | 🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from... | Python | 73.1k | 353 | 这是一个极简轻量级大语言模型训练项目，旨在让用户以极低成本（约3元）和极短时间（2小时）从零训练出64M参数的模型。项目完全使用原生PyTorch实现，不依赖高层抽象库，覆盖了从预训练、SFT、LoRA到RLHF、RLAIF及模型蒸馏的全流程代码，适合LLM入门学习与底层原理探索。 |
| 5 | [cursor/plugins](https://github.com/cursor/plugins) | Cursor plugin specification and official plugins... | TypeScript | 20.4k | 175 | 该项目是 Cursor 编辑器的官方插件集合，提供 AI 辅助编程、团队协作、代码审查及自动化工具。包含教学、持续学习、分支审查、文档生成及插件开发脚手架等功能，旨在提升开发效率与代码质量。 |
| 6 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | Knowledge infrastructure to make your agents smart... | TypeScript | 213.1k | 655 | Firecrawl 是一个知识基础设施，旨在通过单一 API 提供搜索、抓取和访问 550+ 数据提供商的能力。它提供本地、云端和自托管三种模式，支持将网站转换为干净的 Markdown，并可作为 MCP 服务器集成到 AI 代理中，帮助提升智能体的知识获取能力。 |
| 7 | [nginx/nginx](https://github.com/nginx/nginx) | The official NGINX Open Source repository.... | C | 33.9k | 94 | NGINX 是世界上使用最广泛的 Web 服务器、高性能负载均衡器、反向代理和内容缓存。采用 C 语言开发，遵循 BSD 风格开源协议，支持静态与动态模块，提供 SSL 加密、负载均衡等核心功能，是构建高并发网络服务的首选方案。 |
| 8 | [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | OpenVINO™ is an open source toolkit for optimizing... | C++ | 13.2k | 101 | OpenVINO 是一个开源的 AI 推理优化工具包，旨在提升深度学习模型在计算机视觉、NLP 等任务中的性能。它支持 PyTorch、TensorFlow 等多种框架，兼容 CPU、GPU 及 AI 加速器，适用于从边缘设备到云端的广泛部署场景。 |
| 9 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | Editorial diagram design for Claude Code, Codex, G... | HTML | 75.6k | 530 | 这是一个为 AI 编辑器设计的代理技能，支持生成 52 种类型的自包含 HTML/SVG 图表。它允许用户自定义品牌颜色和字体，无需 Mermaid，生成的文件可直接在浏览器中打开，适用于快速绘制架构图、象限图及序列图等。 |
| 10 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | AI agent skill that researches any topic across Re... | Python | 77.6k | 552 | 这是一个基于 Python 的 AI Agent 技能，能够在 Reddit、X、YouTube、HN、Polymarket 等多个平台并行搜索特定主题。它通过用户点赞、观看量和真实资金等指标对信息进行评分，而非依赖编辑筛选，最后由 AI 综合生成基于事实的简明摘要。支持零配置安装，适用于需要全网舆情分析的场景。 |
| 11 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | A library of Agent Skills designed to work with th... | TypeScript | 14.4k | 332 | 这是一个为 Google Stitch MCP 服务器设计的 Agent Skills 库，遵循 Agent Skills 开放标准。它包含设计、构建和工具类技能，兼容 Codex、Claude Code、Cursor 等多种编码代理。用户可以通过 CLI 或 npx 快速安装，提升 AI 编程辅助能力。 |
| 12 | [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | Avoid common App Store and Google Play rejections.... | Shell | 9.3k | 715 | 这是一个开源的 App Store 和 Google Play 合规检查工具。它包含 128 种常见拒绝模式及修复方案，支持隐私清单与数据安全检查，并追踪 117 个法律截止日期。通过命令行扫描项目，帮助开发者提前规避审核风险，避免应用被拒。 |
| 13 | [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | The open-source agent for CI/CD reliability.... | Python | 16.8k | 309 | OpenSRE 是一个开源的 CI/CD 可靠性代理，使用 Python 编写。它是一个 CLI 工具，能够读取失败的 CI 运行日志，自动追踪失败原因，并推送修复建议供审核。项目支持自托管模型，旨在解决 CI 失败时难以快速定位和修复的问题，目前处于公共 Alpha 阶段。 |
| 14 | [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) | There can be more than Notion and Miro. AFFiNE(pro... | TypeScript | 80.4k | 458 | AFFiNE 是一款开源、隐私优先的下一代知识库，旨在替代 Notion 和 Miro。它将文档、画布和表格深度融合，支持在无边框画布上放置任意形式的块。项目具备本地优先、实时协作和多模态 AI 集成功能，允许用户自托管并高度自定义，是一个全能型的创作与知识管理平台。 |
| 15 | [XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3) | The only downloader you need. 下载器的集大成者。... | Python | 21.3k | 614 | 这是一个功能强大的多合一下载器，集成了 HTTP、Magnet/BT、FTP、M3U8 等多种协议。它具备智能分块、自动带宽检测和浏览器 TLS 指纹伪装，能有效绕过反爬虫检测。支持 YouTube、Bilibili 等视频网站及 GitHub、HuggingFace 代码库下载，并提供浏览器扩展实现网页嗅探下载。 |
| 16 | [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | AutoClip｜The open-source OpusClip alternative — lo... | Python | 18.8k | 557 | AutoClip 是一个开源的本地优先 AI 视频剪辑工具，旨在替代 OpusClip。它支持将播客、访谈等长视频一键剪辑成适合 TikTok、Reels 等平台的短视频。具备智能重排、字幕生成、封面制作及文案生成功能。支持 OBS 直播回放，内置 MCP 服务器，零订阅费，完全在本地运行。 |

[查看完整数据](api/github/2026-11-29.json)
<!-- END GITHUB TRENDING -->




