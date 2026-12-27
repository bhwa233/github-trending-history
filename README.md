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

**最后更新**: 2026-12-26 | **成功**: 0 | **失败**: 15

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | 📡 Your own AI-powered news radar. Generates daily... | Python | 19.7k | 1.3k | 处理失败 |
| 2 | [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Agent skills that turn a request into 2D game art:... | Python | 8.1k | 512 | 处理失败 |
| 3 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | An AI skill that provides design intelligence for ... | Python | 173.1k | 1.3k | 处理失败 |
| 4 | [google/or-tools](https://github.com/google/or-tools) | Google's Operations Research tools:... | C++ | 15.4k | 207 | 处理失败 |
| 5 | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | Reverse engineer any website into a typed API clie... | Python | 13.0k | 1.4k | 处理失败 |
| 6 | [anthropics/claude-code-action](https://github.com/anthropics/claude-code-action) | ... | TypeScript | 11.0k | 253 | 处理失败 |
| 7 | [thesysdev/openui](https://github.com/thesysdev/openui) | The Open Standard for Generative UI... | TypeScript | 26.9k | 938 | 处理失败 |
| 8 | [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | Secure, fast, efficient, battle-tested at Alibaba'... | Go | 61.9k | 433 | 处理失败 |
| 9 | [google-gemini/demolab](https://github.com/google-gemini/demolab) | Skills, prompts, and scripts used to build and rep... | JavaScript | 10.8k | 740 | 处理失败 |
| 10 | [future-agi/future-agi](https://github.com/future-agi/future-agi) | Open-source, end-to-end platform for evaluating, o... | Python | 6.5k | 906 | 处理失败 |
| 11 | [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) | Claude skills for LinkedIn. 12 Claude Code and Cod... | Python | 7.3k | 71 | 处理失败 |
| 12 | [meta/astryx](https://github.com/meta/astryx) | An open source design system that's fully customiz... | TypeScript | 37.9k | 183 | 处理失败 |
| 13 | [RxinnotRstar/Rxinns-video-museum](https://github.com/RxinnotRstar/Rxinns-video-museum) | 收录某些奇怪的视频。... | JavaScript | 6.3k | 930 | 处理失败 |
| 14 | [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | Transforms complex documents like PDFs and Office ... | Python | 86.4k | 71 | 处理失败 |
| 15 | [agegr/pi-web](https://github.com/agegr/pi-web) | Web UI for the pi coding agent... | TypeScript | 9.3k | 157 | 处理失败 |

[查看完整数据](api/github/2026-12-26.json)
<!-- END GITHUB TRENDING -->




