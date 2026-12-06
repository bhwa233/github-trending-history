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

**最后更新**: 2026-12-05 | **成功**: 14 | **失败**: 0

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [Infisical/infisical](https://github.com/Infisical/infisical) | Infisical is the open-source platform for securing... | TypeScript | 32.0k | 499 | Infisical 是一个开源安全基础设施平台，旨在让安全工具对开发者更友好。它提供集中化的密钥、证书和特权访问管理，支持版本控制、自动轮换、动态生成及密钥扫描防护。通过 Kubernetes Operator 和 Agent，它能无缝集成到应用中，确保敏感信息的安全。 |
| 2 | [jundot/omlx](https://github.com/jundot/omlx) | LLM inference server with continuous batching & SS... | Python | 24.5k | 81 | oMLX 是专为 Apple Silicon 优化的 LLM 推理服务器。它支持连续批处理和分层 KV 缓存（内存+SSD），确保上下文持久化。通过 macOS 菜单栏管理，提供便捷的本地大模型运行体验，适合日常编程和复杂任务。 |
| 3 | [unslothai/unsloth](https://github.com/unslothai/unsloth) | Local UI to run and train LLMs and diffusion model... | Python | 81.3k | 181 | Unsloth 是一款本地桌面应用，用于运行和训练 LLM 及扩散模型。支持多 GPU、NVIDIA/AMD/Intel 硬件及多种前沿模型（如 Qwen4、DeepSeek、Gemma 4）。提供 Agents 工具、浏览器自动化、RAG、远程访问及 OpenAI 兼容 API 等功能，旨在简化本地 AI 模型的部署与微调流程。 |
| 4 | [mattpocock/skills](https://github.com/mattpocock/skills) | Skills for Real Engineers. Straight from my .agent... | Shell | 340.6k | 1.1k | 该项目为 Claude、Copilot 等 AI 编程助手提供了一套实用的工程技能。它通过可组合、可定制的脚本和提示词，帮助开发者进行“真正的工程”而非“氛围编码”，旨在提升代码质量和开发效率。 |
| 5 | [bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) | Bitcoin Core integration/staging tree... | C++ | 91.3k | 307 | Bitcoin Core 是比特币的去中心化 P2P 网络核心软件。它负责下载和验证区块链数据，包含完整的比特币钱包和可选的图形用户界面。项目采用 MIT 开源协议，代码经过严格测试，是比特币网络的基础设施。 |
| 6 | [Niko1221/Strata](https://github.com/Niko1221/Strata) | Big AI models on any consumer hardware: one-click ... | C++ | 52.1k | 804 | Strata 是一个开源的 C++ AI 推理引擎，旨在让用户在消费级硬件上轻松运行大语言模型。它支持 Windows、Linux 和 Mac，兼容 Intel、AMD、Nvidia 和 Apple 硬件。项目提供一键安装，支持聊天、代码编写和图像处理，并集成了 Unsloth、ISTA-DASLab 等多种模型提供商的量化模型。 |
| 7 | [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) | LLM inference in C/C++... | C++ | 137.7k | 173 | llama.cpp 是一个基于 C++ 的高性能 LLM 推理库，旨在最小化设置并提供最先进的性能。它支持本地和云端硬件，提供 CLI 工具、API 服务器等功能，并兼容多种模型格式。项目基于 ggml 构建，支持多 GPU、Docker 和 Android 平台，适合在资源受限设备上运行大语言模型。 |
| 8 | [cursor/plugins](https://github.com/cursor/plugins) | Cursor plugin specification and official plugins... | TypeScript | 21.9k | 274 | 该项目是 Cursor IDE 的官方插件仓库，包含教学、持续学习、团队协作、代码审查、自动化工具等多种插件。它提供了构建 Cursor 应用的 TypeScript SDK，支持代理兼容性检查、文档渲染、PR 审查画布等功能，旨在提升开发效率和代码质量。 |
| 9 | [thesysdev/openui](https://github.com/thesysdev/openui) | The Open Standard for Generative UI... | TypeScript | 18.4k | 964 | OpenUI 是一个全栈、框架无关的生成式 UI 框架，基于紧凑的流式语言 OpenUI Lang。它支持 React、Vue、Svelte 和 Angular，提供内置组件库和聊天界面，能显著减少 token 使用量。通过组件库生成提示并实现流式渲染，为 AI 生成结构化界面提供了标准解决方案。 |
| 10 | [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) | Use Claude Code, Codex, Antigravity, VSCode, Pi, a... | Python | 77.4k | 397 | 这是一个开源项目，旨在通过路由技术免费使用 Claude Code、Codex 等多种 AI 编码模型。它支持 12 种工具集成（如 VS Code、终端），允许用户通过 Anthropic、OpenAI 等多种 API 获取超过 13 亿免费令牌，并提供语音支持和高可靠性功能，帮助开发者以低成本进行高效编程。 |
| 11 | [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide) | A guide on how to use the Figma MCP server... | Python | 2.4k | 14 | 这是一个关于 Figma MCP 服务器的使用指南，旨在将 Figma 设计文件直接集成到 AI 工作流中。项目提供 Python 实现，支持 AI 代理从 Figma 生成代码、写入画布（创建/修改组件/变量）、生成占位图及提取设计上下文。目前处于 Beta 阶段，部分功能（如写入画布）免费，但需注意速率限制。 |
| 12 | [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Chrome DevTools for coding agents... | TypeScript | 61.0k | 345 | 这是一个为 AI 编码助手提供的 Chrome DevTools MCP 服务器和 CLI。它利用 Puppeteer 让 AI 控制和检查实时 Chrome 浏览器，提供性能分析、高级调试（网络、截图、控制台）以及可靠的自动化操作，支持 Claude、Cursor 等助手进行深度开发。 |
| 13 | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | A collection of DESIGN.md files analysis by popula... | - | 135.0k | 1.6k | 这是一个由开发者网站分析整理的 DESIGN.md 文件集合。DESIGN.md 是一种纯文本设计文档，AI 代理通过读取它可以生成视觉一致的 UI。该项目无需 Figma 导出或特殊工具，旨在帮助开发者利用 AI 快速构建高质量界面。 |
| 14 | [ArnasDon/wacrm](https://github.com/ArnasDon/wacrm) | Self-hostable CRM template for WhatsApp — shared i... | TypeScript | 3.3k | 167 | 这是一个基于 WhatsApp Business API 的开源自托管 CRM 模板。它提供共享收件箱、销售管道、广播消息和无代码自动化功能。支持 AI 回复助手，数据存储在用户的 Supabase 项目中，采用 MIT 许可证，适合企业自主部署。 |

[查看完整数据](api/github/2026-12-05.json)
<!-- END GITHUB TRENDING -->




