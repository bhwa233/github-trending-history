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

**最后更新**: 2026-12-04 | **成功**: 10 | **失败**: 0

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [mattpocock/skills](https://github.com/mattpocock/skills) | Skills for Real Engineers. Straight from my .agent... | Shell | 338.9k | 743 | 这是一个专为工程师设计的 AI 技能集合，旨在辅助进行真实的工程实践而非“摆烂编码”。这些技能设计为小型、可组合且易于适应，适用于 Claude Code、Copilot、Codex 等多种 AI 编程助手。通过简单的安装命令，用户可以将这些技能集成到自己的开发环境中，提升编码效率和工程质量。 |
| 2 | [bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) | Bitcoin Core integration/staging tree... | C++ | 90.9k | 47 | Bitcoin Core 是比特币的去中心化网络核心节点软件，使用 C++ 编写。它负责连接 P2P 网络，下载并验证区块与交易，同时提供钱包和可选的图形界面。项目采用 MIT 许可证，强调安全性和代码审查，包含单元测试和回归测试，是比特币生态中最重要、最稳定的软件之一。 |
| 3 | [thesysdev/openui](https://github.com/thesysdev/openui) | The Open Standard for Generative UI... | TypeScript | 16.7k | 222 | OpenUI 是一个全栈、框架无关的生成式 UI 框架。它使用紧凑的 OpenUI Lang 语言，比 JSON 节省 67% 的 token。支持 React、Vue、Svelte 和 Angular，提供流式渲染和内置组件库，旨在让模型直接生成结构化 UI。 |
| 4 | [andrewyng/openworker](https://github.com/andrewyng/openworker) | ... | Python | 20.2k | 291 | OpenWorker 提供一个运行在本地、支持自定义模型的 AI 桌面助手，用于代码审查、研究和任务执行，具备安全沙箱控制。同时，它提供 Harness SDK，允许开发者使用 TypeScript 或 Rust 构建自己的代理应用，处理代理循环、工具调用等复杂逻辑。 |
| 5 | [Universidade-Livre/ciencia-da-computacao](https://github.com/Universidade-Livre/ciencia-da-computacao) | 🎓 Um caminho para a educação autodidata em Ciênci... | - | 21.2k | 58 | 这是一个巴西的计算机科学自学课程项目，旨在为自学者提供结构化的完整教育路径。它基于巴西计算机学会等官方指导方针，精选自各大高校的开放教育资源，专注于计算机基础概念，而非特定技术培训。 |
| 6 | [ravindu644/Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS) | A lightweight, LXC-like container runtime for Andr... | Kotlin | 2.9k | 134 | 这是一个轻量级的容器运行时，支持在 rooted Android 手机或 Linux PC 上原生运行完整的 Linux 发行版（如 Ubuntu, Arch 等）。它不依赖模拟器或虚拟机，性能无损耗，支持 systemd、网络、GPU 加速及嵌套容器。适用于需要在移动设备上部署完整 Linux 环境的场景。 |
| 7 | [Infisical/infisical](https://github.com/Infisical/infisical) | Infisical is the open-source platform for securing... | TypeScript | 31.1k | 102 | Infisical 是一个开源的安全基础设施平台，旨在统一管理应用程序机密、证书、密钥及特权访问。它提供机密管理（如版本控制、轮换、动态生成）、机密扫描（防止泄露）以及 AI Agent 访问支持。平台致力于改善开发者体验，支持 Kubernetes Operator 和 Agent 等多种集成方式，帮助团队安全地管理敏感信息。 |
| 8 | [cursor/plugins](https://github.com/cursor/plugins) | Cursor plugin specification and official plugins... | TypeScript | 21.5k | 279 | 该仓库包含 Cursor 的官方插件规范及多种实用工具。涵盖教学辅助、团队协作（代码审查、CI/CD）、AI 代理开发（插件脚手架、CLI 模式）、文档与 PR 可视化、任务编排以及 Origin API 集成。开发者可利用 TypeScript SDK 构建自动化脚本和复杂应用。 |
| 9 | [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Chrome DevTools for coding agents... | TypeScript | 60.4k | 156 | 该项目为 AI 编码代理（如 Claude、Cursor）提供 Chrome DevTools 功能，支持通过 MCP 服务器或 CLI 控制 Chrome 浏览器。它利用 Puppeteer 实现自动化操作、网络调试、截图及性能分析，帮助 AI 进行可靠的自动化测试和深度调试。 |
| 10 | [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | TradingAgents: Towards Agentic Finance Research... | TypeScript | 124.7k | 212 | TradingAgents 是一个基于 TypeScript 的 CLI 工具，旨在实现代理金融研究。它利用多个 AI 模型（如 OpenAI、DeepSeek）进行深度分析，涵盖股票、宏观策略、量化研究和风险分析。用户可通过自然语言提问，获取带有来源引用的详细报告，并支持导出 PDF 和 Markdown。 |

[查看完整数据](api/github/2026-12-04.json)
<!-- END GITHUB TRENDING -->




