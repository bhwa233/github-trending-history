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

**最后更新**: 2026-12-17 | **成功**: 11 | **失败**: 0

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [openai/plugins](https://github.com/openai/plugins) | OpenAI Plugins... | JavaScript | 11.3k | 1.2k | 这是一个 OpenAI Codex 插件示例集合仓库。它展示了如何构建符合特定规范的插件，涵盖 Figma、Notion、iOS/macOS/Web 应用开发等丰富场景。每个插件包含必要的清单文件和辅助文件，支持技能、代理和 MCP 等功能，供开发者参考创建自己的 AI 应用插件。 |
| 2 | [mattpocock/skills](https://github.com/mattpocock/skills) | Skills for Real Engineers. Straight from my .agent... | Shell | 350.9k | 1.3k | 这是一个为 AI 代理（如 Claude、Copilot）提供的小型、可组合工程技能集合。旨在帮助开发者进行真正的工程实践，而非“氛围编码”。项目包含 Shell 脚本和配置，支持多种 AI 工具的插件安装，强调可定制性和易用性，基于作者多年的工程经验。 |
| 3 | [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | from vibe coding to agentic engineering - practice... | HTML | 72.6k | 1.3k | 该项目是 Claude Code 的最佳实践指南，旨在从 Vibe Coding 进阶到 Agentic Engineering。它详细展示了如何配置 Subagents、Commands、Skills、Workflows、MCP Servers 等核心功能，并介绍了 Ultrareview、Devcontainers、Auto Mode 等热门插件与高级工作流，帮助用户构建高效的 AI 辅助编程环境。 |
| 4 | [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | Skills for the Gemini API, SDK and model/agent int... | Python | 6.0k | 265 | 这是一个为 Gemini API 提供技能库的项目，旨在解决大模型知识滞后的问题。它包含多个技能，如 gemini-api-dev（涵盖 API 开发、多模态处理）、gemini-api-cli（命令行工具）和 gemini-embeddings-rag（检索增强生成）。通过添加这些技能，能显著提升代理生成符合最佳实践代码的能力（准确率高达 96%），帮助开发者更高效地构建应用。 |
| 5 | [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) | A fast, native Microsoft Teams chat client.... | Rust | 3.1k | 670 | 这是一个用 Rust 编写的原生 Microsoft Teams 客户端，支持 Windows、Linux 和 macOS。它提供聊天、频道、消息编辑、反应、GIF 和搜索等功能。虽然音视频通话目前不稳定，但它是一个快速且非官方的替代方案。 |
| 6 | [gofiber/fiber](https://github.com/gofiber/fiber) | ⚡️ Express inspired web framework written in Go... | Go | 41.0k | 385 | Fiber 是一个基于 Fasthttp 的高性能 Go Web 框架，灵感来源于 Express。它专注于零内存分配和极速开发，提供类似 Express 的 API 体验，适合构建高并发、低延迟的 Web 服务。 |
| 7 | [commaai/openpilot](https://github.com/commaai/openpilot) | openpilot is an operating system for robotics. Cur... | Python | 65.4k | 218 | openpilot 是一个开源的机器人操作系统，旨在升级汽车的驾驶员辅助系统。它支持 300 多种车型，通过 comma four 硬件实现。项目提供多种分支版本，并欢迎社区贡献代码和文档。 |
| 8 | [aquasecurity/trivy](https://github.com/aquasecurity/trivy) | Find vulnerabilities, misconfigurations, secrets, ... | Go | 40.8k | 369 | Trivy 是一个用 Go 语言编写的多功能安全扫描器。它能够扫描容器、文件系统、Git 仓库、虚拟机和 Kubernetes，检测漏洞、配置错误、敏感信息和许可证。支持多种语言和平台，集成广泛，是 DevSecOps 流程中不可或缺的安全工具。 |
| 9 | [Zaneris/passenger](https://github.com/Zaneris/passenger) | A free, open-source IDE for C# and .NET on Windows... | C# | 2.2k | 386 | 这是一个跨平台的免费开源 C#/.NET IDE，支持 Windows、macOS 和 Linux。它内置了高级调试功能，如“Step Back”调试、热重载、CPU 和内存分析器，以及强大的数据库工具（DB Deck）。此外，它还提供实时 XAML 预览、Windows Forms 设计器和持续测试支持，且无需账户或遥测，非常适合开发者和 AI 编码代理使用。 |
| 10 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Autonomous Hacking Agent for Red Team... | Python | 19.2k | 1.4k | Decepticon 是一个基于 Python 的开源自主黑客代理，专为红队渗透测试设计。它利用 AI 自动化攻击链，集成了多种安全工具（如 Ghidra、BloodHound），支持 Docker 部署及浏览器实时监控，旨在提升渗透测试效率与自动化水平。 |
| 11 | [obra/superpowers](https://github.com/obra/superpowers) | An agentic skills framework & software development... | Shell | 339.8k | 571 | Superpowers 是一个面向 AI 编码代理的框架和软件开发方法论。它通过一套可组合的技能，引导代理从需求分析、规范确认、实施计划制定到自主开发的全过程。支持多种主流 AI 编码工具，强调 TDD、YAGNI 和 DRY 原则，旨在让代理具备自主完成复杂工程任务的能力。 |

[查看完整数据](api/github/2026-12-17.json)
<!-- END GITHUB TRENDING -->




