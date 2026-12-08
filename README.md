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

**最后更新**: 2026-12-08 | **成功**: 16 | **失败**: 0

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | Agent skill: design any process, idea, or problem ... | Python | 9.3k | 1.3k | 这是一个 Python Agent 技能，旨在将任意流程或问题转化为 ICM（可解释上下文方法论）工作区。它支持“构建”和“重构”两种模式，利用文件夹结构（编号序列、层级上下文、Markdown 状态）替代传统编排代码。该工具兼容多种 AI 代理框架，通过检查和验证机制确保流程的准确性与可解释性。 |
| 2 | [Niko1221/Strata](https://github.com/Niko1221/Strata) | Big AI models on any consumer hardware: one-click ... | C++ | 56.9k | 2.9k | Strata 是一个开源的本地 AI 推理引擎，支持在 Windows、Linux 和 Mac 上运行，兼容 Intel、AMD、Nvidia 和 Apple 硬件。它提供了一键安装，允许用户在消费级设备上本地运行大语言模型，用于聊天、编码和图像处理。项目支持多种模型格式，如 Qwen 和 Tencent Hy4，无需账户即可使用。 |
| 3 | [bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) | Bitcoin Core integration/staging tree... | C++ | 92.1k | 573 | Bitcoin Core 是比特币的去中心化网络核心软件，使用 C++ 编写。它连接 P2P 网络以验证区块和交易，提供钱包功能，并包含可选的图形用户界面。项目采用 MIT 许可证，拥有严格的开发流程和全面的测试机制，确保区块链的安全性和稳定性。 |
| 4 | [thesysdev/openui](https://github.com/thesysdev/openui) | The Open Standard for Generative UI... | TypeScript | 21.0k | 1.3k | OpenUI 是一个全栈、框架无关的生成式 UI 框架，核心是紧凑的流式语言 OpenUI Lang。它支持 React、Vue、Svelte 等多种前端框架，并能将 UI 渲染到 Slack、Teams 等聊天平台。项目提供组件库和 CLI 工具，旨在通过更少的 token 生成结构化 UI，适用于构建 AI 助手和交互式应用。 |
| 5 | [Infisical/infisical](https://github.com/Infisical/infisical) | Infisical is the open-source platform for securing... | TypeScript | 33.2k | 582 | Infisical 是一个开源安全基础设施平台，专注于密钥、证书、特权访问和 AI Agent 的管理。它提供密钥版本控制、轮换、动态生成、扫描和同步功能，旨在通过重新设计的开发者体验，让安全工具更易获取，适用于需要集中管理和保护敏感信息的团队。 |
| 6 | [jesdga95/basalt](https://github.com/jesdga95/basalt) | Local inference engine optimized for NVIDIA Blackw... | C++ | 4.3k | 523 | Basalt 是一个专为 NVIDIA Blackwell GPU 优化的本地大语言模型推理引擎。它支持 Qwen、DeepSeek、Gemma 等多种主流模型，能够处理混合专家模型，将部分专家加载至系统内存。支持 Linux/Windows x64 和 Arm64 平台，提供 OpenAI/Anthropic API 兼容服务，适合在本地硬件上高效运行大模型。 |
| 7 | [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | Open source inference engine that spreads models a... | Rust | 12.2k | 1.0k | Magnitude 是一个用 Rust 编写的开源推理引擎，旨在让普通用户在 Mac 和 PC 上运行大型 AI 模型。它通过将模型分布在 GPU、RAM 和 SSD 上，支持稀疏 MoE 架构，无需昂贵硬件即可高效推理。项目支持多种硬件平台，开箱即用，并与主流 AI 代理无缝集成。 |
| 8 | [unslothai/unsloth](https://github.com/unslothai/unsloth) | Local UI to run and train LLMs and diffusion model... | Python | 82.3k | 483 | Unsloth 是一款本地桌面应用，旨在简化大语言模型（LLM）和扩散模型的运行与训练。支持 Windows、macOS 和 Linux，兼容 NVIDIA、AMD、Intel GPU 及 Vulkan 后端。功能涵盖本地模型部署、Agent 工具调用、浏览器自动化、私有 RAG 搜索及 OpenAI 兼容 API 服务，适合在本地高效开发和部署 AI 应用。 |
| 9 | [jundot/omlx](https://github.com/jundot/omlx) | LLM inference server with continuous batching & SS... | Python | 25.1k | 305 | oMLX 是一个专为 Apple Silicon 优化的 LLM 推理服务器。它支持持续批处理和分层 KV 缓存（内存 + SSD），确保上下文持久化。通过 macOS 菜单栏管理，提供便捷的本地大模型运行体验，支持 MCP 协议，适合 Mac 用户进行高效的本地 AI 编程和开发。 |
| 10 | [lukasz-madon/awesome-remote-job](https://github.com/lukasz-madon/awesome-remote-job) | A curated list of awesome remote jobs and resource... | - | 54.8k | 1.8k | 该项目是一个精选的远程工作机会与资源列表，灵感源自 awesome-python。它汇集了众多提供远程工作的公司信息，旨在帮助开发者寻找灵活的工作机会。 |
| 11 | [flectar/mail](https://github.com/flectar/mail) | Built from the ground up for speed. Flectar Mail d... | Rust | 3.3k | 270 | Flectar Mail 是一款基于 Rust 开发的轻量级原生邮件客户端，集成了日历和联系人功能。它以极低的内存占用（空闲约 20MB）和极速启动著称，支持多种协议，强调隐私安全和离线使用，旨在替代传统重量级邮件客户端。 |
| 12 | [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | Make Any Website your CLI & automate your logged-i... | JavaScript | 32.4k | 124 | OpenCLI 是一个通用的浏览器自动化 CLI 工具，提供 170+ 内置网站适配器。它允许 AI 代理（如 Claude Code）通过已登录的 Chrome 直接操作网页，无需 Cookie 导出。支持导航、点击、填表和截图，为人类和 AI 提供确定性接口。 |
| 13 | [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Chrome DevTools for coding agents... | TypeScript | 61.9k | 432 | 这是一个为 AI 编码助手（如 Claude, Cursor）提供 Chrome DevTools 能力的 MCP 服务器和 CLI。它允许代理控制实时浏览器，进行性能分析、网络调试、截图和控制台检查，并利用 Puppeteer 实现可靠的自动化操作，提升开发调试效率。 |
| 14 | [avelino/awesome-go](https://github.com/avelino/awesome-go) | A curated list of awesome Go frameworks, libraries... | Go | 198.3k | 219 | 这是一个 Go 语言开发者必备的资源导航列表，收录了各类优秀的框架、库和软件。它旨在帮助开发者快速发现和选择高质量的 Go 生态工具，是 Go 生态系统的核心参考。 |
| 15 | [tt-a1i/archify](https://github.com/tt-a1i/archify) | Turn any idea, plan, or codebase into an interacti... | JavaScript | 105.9k | 712 | Archify 是一个开源工具，可将想法、计划或代码库转化为交互式图表或单页答案。支持 10 种图表类型、架构诊断、故事视频及 PR 演示。作为 AI 代理技能，它帮助用户可视化理解系统、规划项目或分享架构设计，无需仓库即可开始。 |
| 16 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Autonomous Hacking Agent for Red Team... | Python | 8.8k | 684 | Decepticon 是一个面向红队的自主黑客代理，目前提供基于 Docker 的 CLI/TUI 工具。项目正逐步迁移至 Rust 并开发桌面应用，集成了多种安全工具与服务，支持交互式命令操作，可辅助渗透测试与蓝队调查。 |

[查看完整数据](api/github/2026-12-08.json)
<!-- END GITHUB TRENDING -->




