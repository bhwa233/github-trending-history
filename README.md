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

**最后更新**: 2026-12-16 | **成功**: 10 | **失败**: 1

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Autonomous Hacking Agent for Red Team... | Python | 17.0k | 1.7k | 处理失败 |
| 2 | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | Open-source AI video editor: edit your own footage... | TypeScript | 107.7k | 3.2k | HyperFrames 是 HeyGen 推出的开源 AI 视频编辑框架，支持通过描述、上传素材或重制视频生成 MP4。它提供浏览器和桌面应用，支持本地 CLI，并能与 Claude Code 等编码代理集成，无需 React 即可实现高效的视频创作与编辑。 |
| 3 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | The agent that grows with you... | Python | 273.3k | 672 | Hermes Agent 是 Nous Research 开发的自改进 AI 智能体，具备内置学习循环。它能从经验中创建和优化技能，跨会话记忆用户信息。支持多平台（Telegram、Discord 等）接入，兼容多种大模型，具备强大的终端交互、自动化调度及子代理并行处理能力，可运行于云端或本地。 |
| 4 | [horizon-rust/horizon](https://github.com/horizon-rust/horizon) | Minecraft 26.3 rewritten in Rust.... | Rust | 14.4k | 1.2k | 这是一个用 Rust 从零重写的 Minecraft 26.3 版客户端与服务器。它兼容现有的 Java 版世界和服务器，支持多人联机、内置模组系统、HDR、控制器支持及高性能专用服务器。项目需用户自行提供 Java 版 Minecraft 文件。 |
| 5 | [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) | 跨平台成人内容聚合客户端：图集、视频、音声、小说与游戏资源，支持聚合搜索、排行榜、阅读播放、订阅追更... | TypeScript | 18.2k | 2.7k | 跨平台成人内容聚合客户端，支持图集、视频、小说、游戏等多种资源。具备聚合搜索、阅读播放、订阅追更、离线下载及隐私保护功能。支持 Android、iOS、Windows 等多端，目前 Android 体验最佳。 |
| 6 | [obra/superpowers](https://github.com/obra/superpowers) | An agentic skills framework & software development... | Shell | 338.9k | 588 | Superpowers 是一个为编码代理设计的软件开发方法论和技能框架。它通过自动技能触发，引导代理从需求分析、设计评审到 TDD 实现的全流程。支持多种主流 AI 编码工具，旨在实现代理的自主、高效开发。 |
| 7 | [mksglu/context-mode](https://github.com/mksglu/context-mode) | Free, local plugin that keeps tool output out of y... | JavaScript | 41.5k | 968 | 这是一个免费的本地插件，旨在将工具输出从编码代理的上下文窗口中移除。它通过本地沙箱运行工作并将数据存储在 SQLite FTS5 索引中，仅返回代理请求的部分。这显著减少了上下文窗口使用量（99%），支持 11 个编码代理，零遥测，注重隐私。 |
| 8 | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) | Kronos: A Foundation Model for the Language of Fin... | Python | 49.6k | 76 | Kronos 是首个开源的金融蜡烛图基础模型，专为处理金融数据的高噪声特性设计。它采用两阶段框架，利用专用分词器量化 OHLCV 数据，并通过自回归 Transformer 进行预训练。该项目支持多种量化任务，已在 45 个全球交易所数据上训练，并推出了 mini、small、base 等不同规模的模型。 |
| 9 | [mattpocock/skills](https://github.com/mattpocock/skills) | Skills for Real Engineers. Straight from my .agent... | Shell | 348.9k | 953 | 这是一个为真实工程师设计的AI编程助手技能集，包含Shell脚本。它旨在提供小型、可组合且易于适应的工程技能，而非简单的“氛围编码”。支持Claude、Copilot等多种主流AI工具，通过插件形式安装，帮助开发者进行高质量的应用开发。 |
| 10 | [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) | A fast, native Microsoft Teams chat client.... | Rust | 2.2k | 621 | 这是一个用 Rust 编写的非官方 Microsoft Teams 客户端，支持 Windows、Linux 和 macOS。它提供了完整的聊天、频道、通话、会议和日历功能，使用 Teams Web API，支持离线搜索和本地缓存，安全且快速。 |
| 11 | [openai/plugins](https://github.com/openai/plugins) | OpenAI Plugins... | JavaScript | 9.4k | 106 | 该项目是一个精选的 Codex 插件示例集合，展示了如何构建各类 AI 应用。它提供了标准的插件目录结构、清单文件及市场配置，包含 Figma、Notion、iOS/macOS/Web 应用构建、Expo 等丰富的插件示例，支持技能、MCP 和命令等扩展功能。 |

[查看完整数据](api/github/2026-12-16.json)
<!-- END GITHUB TRENDING -->




