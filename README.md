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

**最后更新**: 2026-12-04 | **成功**: 11 | **失败**: 0

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [mattpocock/skills](https://github.com/mattpocock/skills) | Skills for Real Engineers. Straight from my .agent... | Shell | 339.7k | 694 | 这是一个为 AI 编程助手（如 Claude、Copilot 等）提供的小型、可组合技能集合。旨在帮助工程师进行真实的工程开发，而非简单的“氛围编码”。这些技能基于多年的工程经验设计，支持多种模型，用户可以通过插件轻松安装并自定义，以提升开发效率和代码质量。 |
| 2 | [bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) | Bitcoin Core integration/staging tree... | C++ | 91.1k | 49 | Bitcoin Core 是比特币的去中心化网络核心节点软件，使用 C++ 编写。它负责连接 P2P 网络，下载并验证区块链数据，同时提供钱包功能和可选的图形界面。项目采用 MIT 许可证，强调安全性和严格的测试流程，是比特币生态中最核心的软件之一。 |
| 3 | [thesysdev/openui](https://github.com/thesysdev/openui) | The Open Standard for Generative UI... | TypeScript | 17.3k | 231 | OpenUI 是一个全栈、框架无关的生成式 UI 框架，核心是 OpenUI Lang 语言。它支持 React、Vue、Svelte 和 Angular，通过流式渲染实现高效的 UI 生成。项目提供内置组件库，能从组件生成提示词，支持聊天界面和复杂交互应用，比 JSON 更节省 token。 |
| 4 | [andrewyng/openworker](https://github.com/andrewyng/openworker) | ... | Python | 20.5k | 297 | OpenWorker 是一个桌面 AI 助手及 Harness SDK，支持使用本地或云端模型安全地执行研究、代码编写与审查等任务。它利用 NVIDIA OpenShell 沙箱确保安全，支持 macOS 和 Windows。开发者可使用 TypeScript 或 Rust SDK 构建自定义代理应用，处理代理循环、工具调用及审批流程。 |
| 5 | [Universidade-Livre/ciencia-da-computacao](https://github.com/Universidade-Livre/ciencia-da-computacao) | 🎓 Um caminho para a educação autodidata em Ciênci... | - | 21.3k | 59 | 这是一个巴西的计算机科学自学课程项目。它基于开放教育资源，提供结构化的课程大纲，专注于基础概念而非特定技术。旨在帮助自律的学生通过社区支持获得高质量的计算机科学教育。 |
| 6 | [ravindu644/Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS) | A lightweight, LXC-like container runtime for Andr... | Kotlin | 3.1k | 135 | Droidspaces 是一个轻量级的 LXC 风格容器运行时，支持在 Android 和 Linux 上原生运行完整的 Linux 发行版。它无需模拟或虚拟机，性能无损耗，支持 systemd、网络（NAT/网关）、GPU 加速及嵌套容器。 |
| 7 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Autonomous Hacking Agent for Red Team... | Python | 7.3k | 28 | Decepticon 是一个基于 Python 的自主红队黑客代理，支持 Docker 部署及云托管。它集成了 LiteLLM、Neo4j 等管理组件，并能按需启动 BloodHound、Sliver 等工具。用户通过交互式 CLI 进行操作，利用多种 AI 模型自动化执行渗透测试流程。 |
| 8 | [Infisical/infisical](https://github.com/Infisical/infisical) | Infisical is the open-source platform for securing... | TypeScript | 31.4k | 66 | Infisical 是一个开源的安全基础设施平台，旨在为团队提供统一的密钥、证书和特权访问管理。它支持跨环境集中管理、版本控制、自动轮换以及与 Kubernetes 等工具的集成，同时具备代码库扫描功能以防止密钥泄露。其目标是让开发者也能轻松使用安全工具，提升开发体验。 |
| 9 | [cursor/plugins](https://github.com/cursor/plugins) | Cursor plugin specification and official plugins... | TypeScript | 21.7k | 279 | 该项目是 Cursor 编辑器的官方插件集合，包含教学、持续学习、团队协作、代码审查、文档渲染等多种开发工具。它提供了插件开发规范、SDK 以及用于 AI 代理的 CLI 模式，旨在提升开发效率、自动化工作流并支持团队协作。 |
| 10 | [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Chrome DevTools for coding agents... | TypeScript | 60.7k | 158 | 该项目为 AI 编码代理提供 Chrome DevTools MCP 服务器和 CLI，允许代理控制实时浏览器。支持通过 Puppeteer 进行自动化操作，利用 Chrome DevTools 进行性能分析、网络调试、截图及控制台检查，适用于 Claude、Cursor 等工具。 |
| 11 | [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | TradingAgents: Towards Agentic Finance Research... | TypeScript | 125.2k | 215 | 这是一个基于 TypeScript 的 CLI 工具，旨在实现代理式金融研究。用户通过输入问题，利用多种 AI 模型获取专业分析。系统包含主代理和专家代理（股票、宏观、量化、风险），能处理财报、估值、新闻等数据，生成带来源的答案和 PDF 报告。支持计划模式和多种导出功能。 |

[查看完整数据](api/github/2026-12-04.json)
<!-- END GITHUB TRENDING -->




