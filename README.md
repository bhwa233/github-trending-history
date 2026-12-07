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

**最后更新**: 2026-12-06 | **成功**: 12 | **失败**: 0

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [Niko1221/Strata](https://github.com/Niko1221/Strata) | Big AI models on any consumer hardware: one-click ... | C++ | 54.4k | 1.2k | Strata 是一个开源的 C++ 推理引擎，旨在让用户在消费级硬件（Windows/Linux/Mac）上轻松运行大 AI 模型。它支持 Intel、AMD、Nvidia 和 Apple 硬件，提供一键安装，无需账号。项目支持多种主流模型（如 Qwen、Tencent Hy4 等），并兼容多种量化格式，以适应不同的显存和内存配置，实现本地化 AI 体验。 |
| 2 | [bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) | Bitcoin Core integration/staging tree... | C++ | 91.8k | 276 | Bitcoin Core 是比特币的核心实现，使用 C++ 编写。它连接到比特币 P2P 网络以下载和验证区块及交易，包含钱包和可选的图形界面。该项目采用 MIT 许可证，是安全关键型项目，强调严格的代码审查和自动化测试。 |
| 3 | [andrewyng/openworker](https://github.com/andrewyng/openworker) | ... | Python | 21.5k | 427 | OpenWorker 是一个桌面应用和 Harness SDK，旨在通过 AI 助手提升日常工作效率。桌面应用支持本地模型（如 Ollama）和云端模型，具备权限控制和沙箱安全机制，可执行代码审查等任务。SDK 允许开发者构建自己的代理应用，支持 TypeScript 和 Rust 引擎，处理代理循环、工具调用和流式传输。 |
| 4 | [jundot/omlx](https://github.com/jundot/omlx) | LLM inference server with continuous batching & SS... | Python | 24.8k | 306 | oMLX 是专为 Apple Silicon 优化的 LLM 推理服务器。它支持持续批处理和分层 KV 缓存（内存+SSD），确保上下文持久化。通过 macOS 菜单栏管理，支持 MCP 协议，适合本地编码和生产力工作。 |
| 5 | [jesdga95/basalt](https://github.com/jesdga95/basalt) | Local inference engine optimized for NVIDIA Blackw... | C++ | 3.5k | 304 | Basalt 是一个专为 NVIDIA Blackwell GPU 优化的本地大语言模型推理引擎。它支持 Qwen、DeepSeek、Gemma 等多种模型，能够处理 MoE 架构模型，将专家模型卸载到系统内存中，并提供 OpenAI 和 Anthropic API 兼容性。 |
| 6 | [Infisical/infisical](https://github.com/Infisical/infisical) | Infisical is the open-source platform for securing... | TypeScript | 32.7k | 702 | Infisical 是一个开源的安全基础设施平台，旨在统一管理应用密钥、证书、特权访问和 AI 代理权限。它提供密钥管理、版本控制、轮换、动态密钥生成以及密钥扫描等功能，支持 GitHub、Vercel、AWS 等平台同步，并拥有 Kubernetes Operator 和 Agent。其目标是让安全工具更易访问，提升开发者体验。 |
| 7 | [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Chrome DevTools for coding agents... | TypeScript | 61.4k | 405 | chrome-devtools-mcp 是一个 MCP 服务器和 CLI，允许 AI 编码代理控制实时 Chrome 浏览器。它提供性能洞察、高级调试（网络、截图、控制台）以及基于 Puppeteer 的可靠自动化，支持 Claude、Cursor 等工具进行深度调试和性能分析。 |
| 8 | [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | Agent skill: design any process, idea, or problem ... | Python | 7.5k | 2.7k | 这是一个基于 Python 的 Agent 技能，旨在将任何流程或想法转化为 ICM（可解释上下文方法论）工作区。它支持 Build 和 Restructure 两种模式，通过文件夹结构代替代码编排，使人类能直观查看系统状态，适用于 Codex、Claude Code 等多种代理框架。 |
| 9 | [unslothai/unsloth](https://github.com/unslothai/unsloth) | Local UI to run and train LLMs and diffusion model... | Python | 81.7k | 476 | Unsloth 是一款跨平台的本地桌面应用，旨在运行和训练大语言模型及扩散模型。支持 NVIDIA、AMD、Intel 等多种硬件及多 GPU 设置。提供工具调用、沙箱隔离、RAG 检索增强、远程访问及 OpenAI 兼容 API，支持 Qwen4、DeepSeek-V4.1、Gemma 4 等主流模型。 |
| 10 | [thesysdev/openui](https://github.com/thesysdev/openui) | The Open Standard for Generative UI... | TypeScript | 19.5k | 1.1k | OpenUI 是一个全栈、框架无关的生成式 UI 框架。它基于紧凑的流式语言 OpenUI Lang，支持 React、Vue、Svelte 和 Angular，内置组件库。相比 JSON 可减少 67% 令牌使用，支持从组件库生成提示并渐进式渲染，非常适合构建 AI 聊天界面和交互式应用。 |
| 11 | [ArnasDon/wacrm](https://github.com/ArnasDon/wacrm) | Self-hostable CRM template for WhatsApp — shared i... | TypeScript | 3.6k | 357 | 这是一个基于 WhatsApp Business API 的开源自托管 CRM 系统。提供共享收件箱、联系人管理、销售管道看板、广播消息及无代码自动化功能。支持集成 OpenAI/Anthropic 进行 AI 回复，数据存储在 Supabase，完全免费且开源。 |
| 12 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Autonomous Hacking Agent for Red Team... | Python | 7.9k | 73 | Decepticon 是一个自主红队黑客代理，目前提供基于 Docker 的 CLI/TUI 工具。它集成了 BloodHound、Sliver 等安全工具，利用 LangGraph 和大模型实现自动化渗透测试与规划。项目正在向 Rust 迁移以开发桌面应用，现有版本仍可本地运行。 |

[查看完整数据](api/github/2026-12-06.json)
<!-- END GITHUB TRENDING -->




