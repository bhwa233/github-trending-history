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

**最后更新**: 2026-12-16 | **成功**: 12 | **失败**: 0

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [openai/plugins](https://github.com/openai/plugins) | OpenAI Plugins... | JavaScript | 10.2k | 620 | 这是一个 OpenAI Codex 插件的精选示例集合。项目展示了如何构建包含技能、代理和命令的插件，涵盖 Figma 设计、iOS/macOS/Web 应用开发、Expo 以及 Netlify 等部署场景。开发者可参考这些示例快速上手插件开发。 |
| 2 | [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) | A fast, native Microsoft Teams chat client.... | Rust | 2.7k | 825 | 这是一个用 Rust 编写的跨平台（Windows/Linux/macOS）原生 Microsoft Teams 客户端。支持聊天、频道、通知、富文本编辑、文件预览等功能，使用 Teams Web API 进行同步。应用安全，不存储密码，支持离线搜索和键盘快捷键，旨在提供比网页版更快的体验。 |
| 3 | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | Open-source AI video editor: edit your own footage... | TypeScript | 108.7k | 2.1k | HyperFrames 是 HeyGen 推出的开源 AI 视频编辑框架，支持通过描述、素材或重制生成 MP4 视频。它将 HTML、CSS、JS 和动画转换为确定性视频，无需 React。支持浏览器 Studio、桌面应用及与 Claude Code 等代理集成，适合快速生成和编辑视频内容。 |
| 4 | [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | from vibe coding to agentic engineering - practice... | HTML | 71.4k | 753 | 这是一个关于 Claude Code 最佳实践的开源项目，旨在帮助开发者从“氛围编码”转向“代理工程”。它详细介绍了 Subagents、Commands、Skills、Workflows 等核心概念，并提供了丰富的提示词库和热门功能示例（如 Ultrareview、Auto Mode 等），帮助用户提升 Claude Code 的使用效率和代码质量。 |
| 5 | [mattpocock/skills](https://github.com/mattpocock/skills) | Skills for Real Engineers. Straight from my .agent... | Shell | 349.8k | 1.3k | 该项目提供了一套专为 AI 编程助手（如 Claude、Copilot、Codex 等）设计的工程技能集。旨在帮助开发者进行“真实工程”而非“氛围编码”，技能小巧、可组合且支持自动更新，基于数十年的工程经验。 |
| 6 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Autonomous Hacking Agent for Red Team... | Python | 18.1k | 2.6k | Decepticon 是一个面向红队的自主 AI 黑客代理。它提供 CLI 和自托管 Web 工作空间，集成终端、浏览器、Ghidra 和 BloodHound，允许用户实时监控代理操作。目前正移植至 Rust 并开发桌面应用。 |
| 7 | [Zaneris/passenger](https://github.com/Zaneris/passenger) | An open-source IDE for C# and .NET, built with Ava... | C# | 1.9k | 523 | 这是一个基于 Avalonia 构建的跨平台开源 IDE，专为 C# 和 .NET 设计。它集成了 Roslyn 引擎、内置调试器（支持热重载和回溯调试）、CPU/内存分析器以及数据库管理工具。支持 Windows、macOS 和 Linux，提供 XAML 设计器和 MCP 服务器，完全免费且无遥测数据，适合个人和商业项目开发。 |
| 8 | [horizon-rust/horizon](https://github.com/horizon-rust/horizon) | Minecraft 26.3 rewritten in Rust.... | Rust | 14.9k | 1.0k | Horizon 是一个使用 Rust 从零重写的 Minecraft 26.3 版本客户端和服务器。它兼容现有世界与服务器，支持多人联机、模组系统及高级图形特性（如 HDR、动态光照）。项目旨在提供高性能、低内存占用的游戏体验，并包含官方生存服务器。 |
| 9 | [jamwithai/production-agentic-rag-course](https://github.com/jamwithai/production-agentic-rag-course) | ... | Python | 11.0k | 173 | 这是一个生产级 RAG 系统的实战课程，旨在教授现代 AI 系统构建。项目通过构建 arXiv 论文研究助手，涵盖从基础设施、数据管道、BM25 关键词搜索、混合检索到 RAG 管道及代理系统的全过程。强调从基础搜索到 AI 增强的专业路径，包含 Docker、FastAPI、LangGraph 等技术栈。 |
| 10 | [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend) | Community maintained hardware plugin for vLLM on H... | Python | 3.4k | 6 | 这是一个由社区维护的 vLLM 硬件插件，旨在支持在华为 Ascend（NPU）上运行大语言模型推理。它提供了高性能的推理能力，支持专家并行、微调、评估和强化学习等多种场景。项目活跃，定期发布新版本，并集成了 vLLM 社区资源，帮助用户在 Ascend 硬件上获得最佳体验。 |
| 11 | [aquasecurity/trivy](https://github.com/aquasecurity/trivy) | Find vulnerabilities, misconfigurations, secrets, ... | Go | 40.5k | 48 | Trivy 是一款用 Go 语言编写的多功能安全扫描器，支持扫描容器、文件系统、Git 仓库、虚拟机及 Kubernetes 集群。它能检测 OS 包漏洞、CVE、IaC 配置错误、敏感信息及许可证。Trivy 兼容多种平台，并支持与 GitHub Actions 等工具集成，是 DevSecOps 流程中的关键安全工具。 |
| 12 | [gofiber/fiber](https://github.com/gofiber/fiber) | ⚡️ Express inspired web framework written in Go... | Go | 40.7k | 33 | Fiber 是一个受 Express 启发的 Go Web 框架，基于 Fasthttp 构建。它专注于高性能、零内存分配和快速开发，提供了类似 Express 的 API。框架支持 v3 版本，包含 CLI 迁移工具，适合构建高性能 Web 应用和 API。 |

[查看完整数据](api/github/2026-12-16.json)
<!-- END GITHUB TRENDING -->




