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

**最后更新**: 2026-12-20 | **成功**: 0 | **失败**: 14

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [google/GNM](https://github.com/google/GNM) | An open ecosystem of parametric human models and p... | Python | 4.3k | 1.2k | 处理失败 |
| 2 | [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core) | The open framework AI agents use to share knowledg... | JavaScript | 851 | 327 | 处理失败 |
| 3 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | Cinematic launch films and motion design from code... | TypeScript | 7.0k | 1.4k | 处理失败 |
| 4 | [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui) | AG-UI: the Agent-User Interaction Protocol. Bring ... | TypeScript | 23.4k | 57 | 处理失败 |
| 5 | [1jehuang/jcode](https://github.com/1jehuang/jcode) | High performance coding agent harness written in R... | Rust | 23.1k | 180 | 处理失败 |
| 6 | [antirez/ds4](https://github.com/antirez/ds4) | DeepSeek 4 Flash and PRO local inference engine fo... | C | 25.1k | 202 | 处理失败 |
| 7 | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 3,823+ reusable AI agent skills for Claude Code, C... | Python | 52.8k | 613 | 处理失败 |
| 8 | [google-research/harness2](https://github.com/google-research/harness2) | ... | Python | 31.0k | 352 | 处理失败 |
| 9 | [SnailSploit/Claude-Red](https://github.com/SnailSploit/Claude-Red) | claude-red is a curated library of offensive secur... | Python | 13.0k | 188 | 处理失败 |
| 10 | [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | Open-source, local-first AI notepad for private me... | Rust | 11.8k | 533 | 处理失败 |
| 11 | [immich-app/immich](https://github.com/immich-app/immich) | High performance self-hosted photo and video manag... | TypeScript | 123.0k | 682 | 处理失败 |
| 12 | [openhackai/OpenHack](https://github.com/openhackai/OpenHack) | The #1 Open Source Pentest Harness... | TypeScript | 3.0k | 511 | 处理失败 |
| 13 | [ZigZagBoi1/V14.00-v14.23-Research](https://github.com/ZigZagBoi1/V14.00-v14.23-Research) | Open-source PS5 14.00 Kernal R/W V14.00-14.23 jail... | Assembly | 953 | 42 | 处理失败 |
| 14 | [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | VoiceStudio is the open-source, fully-local Eleven... | Python | 131.6k | 659 | 处理失败 |

[查看完整数据](api/github/2026-12-20.json)
<!-- END GITHUB TRENDING -->




