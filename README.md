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

**最后更新**: 2026-12-02 | **成功**: 16 | **失败**: 0

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | A Claude Code skill bundle for bug hunting and ext... | Python | 32.9k | 1.6k | 这是一个专为漏洞挖掘和红队工作设计的 Claude Code 技能包，包含 85 个技能、16 个斜杠命令及 681 个已披露报告模式，覆盖 24 个核心漏洞类别。项目集成了企业攻击矩阵与 Burp MCP，提供从思维框架到漏洞交付的完整工作流，旨在帮助安全研究人员快速识别并利用 Web 应用及企业基础设施中的安全漏洞。 |
| 2 | [obra/superpowers](https://github.com/obra/superpowers) | An agentic skills framework & software development... | Shell | 331.2k | 975 | Superpowers 是一个基于 Shell 的代理技能框架和软件开发方法论。它通过一套可组合的技能和初始指令，指导编码代理（如 Claude、Cursor 等）进行自主开发。核心流程包括需求分析、规范拆解、实施计划制定以及子代理驱动的 TDD 开发，强调 YAGNI 和 DRY 原则，实现代理的自主工作流。 |
| 3 | [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | "CLI-Anything: Making ALL Software Agent-Native" -... | Python | 69.8k | 578 | CLI-Anything 旨在让所有软件具备 AI 代理原生能力。通过 CLI-Hub 注册中心，用户可浏览、安装和管理社区构建的 CLI 工具。它为 Claude Code、Cursor 等 AI 代理提供统一的命令行接口，使其能够自动化操作 CAD、3D 场景、笔记软件等各类软件。 |
| 4 | [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | 🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from... | Python | 74.7k | 557 | 这是一个极简的 LLM 训练项目，旨在用 3 块钱和 2 小时从零训练出 64M 大模型。项目提供完整的训练链路，包括预训练、SFT、RLHF 等，代码基于 PyTorch 原生实现，不依赖高层抽象，适合个人 GPU 复现，旨在降低 LLM 学习门槛，帮助开发者理解模型内部机制。 |
| 5 | [cursor/plugins](https://github.com/cursor/plugins) | Cursor plugin specification and official plugins... | TypeScript | 21.0k | 232 | 该项目是 Cursor 编辑器的官方插件集合，旨在增强 AI 编程能力。包含教学、持续学习、团队协作、代码审查、安全审计、文档可视化及并行任务编排等多种工具，支持开发者通过 TypeScript SDK 构建自动化脚本和应用。 |
| 6 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | Firecrawl is the knowledge infrastructure to make ... | TypeScript | 215.1k | 842 | Firecrawl 是一个让 AI 代理更智能的知识基础设施，连接代理到网络和 Alexandria 数据库。它支持抓取网页、获取公司文件和学术论文等源数据，提供 Local、Cloud 和 Self-hosted 三种部署方式，支持处理 JavaScript 页面，输出干净的 Markdown 或结构化数据。 |
| 7 | [nginx/nginx](https://github.com/nginx/nginx) | The official NGINX Open Source repository.... | C | 34.2k | 130 | NGINX 是全球最流行的开源高性能 Web 服务器，集成了负载均衡、反向代理和内容缓存功能。它采用 C 语言开发，支持模块化架构，可灵活配置，广泛应用于高并发 Web 服务及 API 网关场景。 |
| 8 | [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | OpenVINO™ is an open source toolkit for optimizing... | C++ | 13.6k | 157 | OpenVINO™ 是一个开源的 AI 推理优化工具包，旨在提升深度学习性能。它支持多种主流框架（如 PyTorch、TensorFlow、ONNX 等）的模型转换与部署，兼容 CPU、GPU 和 NPU 等多种硬件平台。该工具包广泛应用于计算机视觉、自然语言处理及生成式 AI 等领域，帮助用户在边缘到云端的设备上高效运行模型。 |
| 9 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | Editorial diagram design for Claude Code, Codex, G... | HTML | 77.7k | 807 | 这是一个代理技能，用于生成符合品牌风格的 54 种图表（如架构图、象限图）。它将图表渲染为自包含的 HTML + SVG 文件，支持 Claude Code、Cursor 等环境，无需 Mermaid，可直接双击预览。 |
| 10 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | AI agent skill that researches any topic across Re... | Python | 79.4k | 691 | 这是一个基于 Python 的 AI Agent 技能，能够并行搜索 Reddit、X、YouTube、HN、Polymarket 等多个平台的内容，并根据用户点赞和真实资金投入进行评分。它通过 AI 代理综合生成 grounded summary，解决了单一 AI 无法访问所有平台的问题，提供了一种由用户参与度而非编辑评分的搜索体验。 |
| 11 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | A library of Agent Skills designed to work with th... | TypeScript | 15.6k | 399 | 这是一个为 Google Stitch 设计的 Agent Skills 库，遵循 Agent Skills 开放标准。它支持与 Claude Code、Cursor、Antigravity 等多种编码代理集成，提供详细的配置指南以连接 Stitch MCP 服务器。 |
| 12 | [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | Avoid common App Store and Google Play rejections.... | Shell | 10.5k | 395 | 这是一个开源的 App Store 和 Google Play 合规检查工具。它提供 128 种已记录的拒绝模式及修复方案，包含隐私清单、数据安全检查及法律截止日期跟踪。通过 Shell 脚本扫描应用代码，帮助开发者在提交前发现关键问题，并支持 AI 编码工具集成，有效降低被拒风险。 |
| 13 | [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | The open-source agent for CI/CD reliability.... | Python | 17.5k | 303 | OpenSRE 是一个开源的 CI/CD 可靠性代理，基于 Python 构建。它是一个 CLI 工具，能在 CI 运行失败时自动读取日志、分析失败原因并生成修复建议。项目支持自托管，允许用户使用自己的模型，旨在帮助团队快速从构建失败中恢复，区分 CI 故障与代码故障，减少对资深工程师的依赖。 |
| 14 | [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) | There can be more than Notion and Miro. AFFiNE(pro... | TypeScript | 81.6k | 466 | AFFiNE 是一款开源的下一代知识库，融合了文档、画布和表格。它支持边缘画布、实时协作和本地优先数据管理，并集成了多模态 AI。作为 Notion 和 Miro 的替代品，它允许用户在一个平台上进行写作、绘图和规划，支持自托管和高度定制。 |
| 15 | [XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3) | The only downloader you need. 下载器的集大成者。... | Python | 23.4k | 771 | 这是一个功能强大的多合一下载器，集成了 HTTP、BT、FTP、流媒体等多种协议。具备智能分块、带宽检测和浏览器 TLS 指纹伪装，能有效绕过反爬虫检测。支持 YouTube、Bilibili 等视频网站下载，并提供浏览器扩展用于嗅探和下载。 |
| 16 | [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | AutoClip｜The open-source OpusClip alternative — lo... | Python | 20.9k | 793 | AutoClip 是一个开源的本地优先 AI 视频剪辑工具，旨在替代 OpusClip。它支持将播客、访谈等长视频一键生成多平台短视频，具备智能重排、自动字幕、封面生成及文案撰写功能。支持 OBS 直播回放，且完全离线运行，零订阅费用。 |

[查看完整数据](api/github/2026-12-02.json)
<!-- END GITHUB TRENDING -->




