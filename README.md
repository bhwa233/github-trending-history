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

**最后更新**: 2026-12-15 | **成功**: 9 | **失败**: 2

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Autonomous Hacking Agent for Red Team... | Python | 15.3k | 1.7k | Decepticon 是一个自主红队黑客代理，通过 Docker Compose 快速部署本地服务栈。它集成了终端、浏览器、Ghidra 和 BloodHound 等工具，支持用户交互式控制并实时观看代理执行渗透任务。目前支持多平台，正逐步移植至 Rust。 |
| 2 | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | Open-source AI video editor: edit your own footage... | TypeScript | 106.2k | 3.2k | HyperFrames 是 HeyGen 推出的开源 AI 视频编辑框架。它允许用户通过编写 HTML/CSS/JS 或使用 AI 代理（如 Claude Code）来创建、编辑和重制视频，最终渲染为 MP4 格式。支持浏览器 Studio、桌面应用及命令行等多种使用方式，旨在为人和 AI Agent 提供高效的视频制作工具。 |
| 3 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | The agent that grows with you... | Python | 272.8k | 671 | 这是一个由 Nous Research 构建的自我改进 AI 智能体。它具备内置学习循环，能从经验中创建并优化技能，拥有强大的记忆系统。支持在 Telegram、Discord 等多平台运行，提供全功能的终端界面，并内置自动化调度和子代理并行处理能力，可部署在云端或本地。 |
| 4 | [horizon-rust/horizon](https://github.com/horizon-rust/horizon) | Minecraft 26.3 rewritten in Rust.... | Rust | 13.7k | 1.2k | Horizon 是一个使用 Rust 从零开始重写的 Minecraft 26.3 版本。它完美兼容原版世界与服务器，内置模组系统，支持 HDR、动态光照等增强特性，并具备高性能低内存的专用服务器。需配合原版 Minecraft 使用。 |
| 5 | [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) | 跨平台成人内容聚合客户端：图集、视频、音声、小说与游戏资源，支持聚合搜索、排行榜、阅读播放、订阅追更... | TypeScript | 17.1k | 2.7k | 这是一个基于 TypeScript 开发的跨平台成人内容聚合客户端，支持图集、视频、小说等多种资源。具备跨站检索、离线下载、隐私保护及翻译功能，旨在为用户提供一站式的发现、阅读和收藏体验。 |
| 6 | [obra/superpowers](https://github.com/obra/superpowers) | An agentic skills framework & software development... | Shell | 338.3k | 589 | 处理失败 |
| 7 | [mksglu/context-mode](https://github.com/mksglu/context-mode) | Free, local plugin that keeps tool output out of y... | JavaScript | 41.0k | 970 | 这是一个免费的本地插件，旨在将工具输出从编码代理的上下文窗口中移除。它利用本地沙箱和 SQLite FTS5 搜索技术索引输出，仅返回代理请求的部分。支持 11 个编码代理，节省 99% 上下文空间，零遥测，数据完全本地化。 |
| 8 | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) | Kronos: A Foundation Model for the Language of Fin... | Python | 49.4k | 109 | Kronos 是首个开源的金融蜡烛图基础模型，专为处理金融数据的高噪声特性设计。它采用两阶段框架，先通过专用分词器将 OHLCV 数据量化为离散标记，再利用自回归 Transformer 进行预训练。支持多种模型规模，可用于金融时间序列预测。 |
| 9 | [mattpocock/skills](https://github.com/mattpocock/skills) | Skills for Real Engineers. Straight from my .agent... | Shell | 348.0k | 904 | 这是一个为 AI 编程助手提供实用工程技能的开源库。项目包含一系列经过验证、可组合的技能，旨在帮助开发者进行真实的工程实践而非“氛围编码”。支持 Claude、Copilot、Codex 等多种主流工具，提供一键安装和自动更新功能，提升开发效率。 |
| 10 | [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) | A fast, native Microsoft Teams chat client.... | Rust | 1.6k | 616 | 处理失败 |
| 11 | [openai/plugins](https://github.com/openai/plugins) | OpenAI Plugins... | JavaScript | 9.0k | 232 | 该项目是 OpenAI Codex 插件的精选示例集合。每个插件遵循特定的目录结构，包含必要的 manifest 文件和辅助组件。项目展示了如何利用 Figma、Notion、iOS/macOS/Web 开发、Expo 等工具构建丰富的 AI 插件，涵盖设计、知识管理及全栈应用开发场景。 |

[查看完整数据](api/github/2026-12-15.json)
<!-- END GITHUB TRENDING -->




