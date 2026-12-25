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

**最后更新**: 2026-12-24 | **成功**: 0 | **失败**: 18

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | An AI skill that provides design intelligence for ... | Python | 170.2k | 1.3k | 处理失败 |
| 2 | [google-gemini/demolab](https://github.com/google-gemini/demolab) | Skills, prompts, and scripts used to build and rep... | JavaScript | 9.5k | 560 | 处理失败 |
| 3 | [google/skills](https://github.com/google/skills) | Agent Skills for Google products and technologies... | Python | 27.5k | 267 | 处理失败 |
| 4 | [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | NVIDIA Open Computer Agent (NOCA): a computer-use ... | Python | 12.4k | 1.7k | 处理失败 |
| 5 | [earendil-works/pi](https://github.com/earendil-works/pi) | AI agent toolkit: unified LLM API, agent loop, TUI... | TypeScript | 129.4k | 422 | 处理失败 |
| 6 | [stablyai/orca](https://github.com/stablyai/orca) | Orca lets you run a fleet of bots with your own su... | TypeScript | 211.2k | 3.0k | 处理失败 |
| 7 | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | Reverse engineer any website into a typed API clie... | Python | 10.2k | 986 | 处理失败 |
| 8 | [f/prompts.chat](https://github.com/f/prompts.chat) | f.k.a. Awesome ChatGPT Prompts. Share, discover, a... | MDX | 181.2k | 127 | 处理失败 |
| 9 | [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) | real time face swap and one-click video deepfake w... | Python | 102.0k | 450 | 处理失败 |
| 10 | [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | Secure, fast, efficient, battle-tested at Alibaba'... | Go | 60.9k | 444 | 处理失败 |
| 11 | [BerriAI/litellm](https://github.com/BerriAI/litellm) | The fastest, litest AI Gateway. Rust core with Pyt... | Python | 65.8k | 75 | 处理失败 |
| 12 | [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | Open-source, local-first AI notepad for private me... | Rust | 14.2k | 373 | 处理失败 |
| 13 | [anthropics/skills](https://github.com/anthropics/skills) | Public repository for Agent Skills... | Python | 211.9k | 414 | 处理失败 |
| 14 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | The best way to control Claude Code, Codex and mor... | TypeScript | 111.1k | 1.1k | 处理失败 |
| 15 | [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime) | A lightweight sandboxing tool for enforcing filesy... | TypeScript | 8.4k | 435 | 处理失败 |
| 16 | [pydantic/monty](https://github.com/pydantic/monty) | A secure Python sandbox, written in Rust, for code... | Rust | 9.9k | 118 | 处理失败 |
| 17 | [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | 📡 Your own AI-powered news radar. Generates daily... | Python | 17.1k | 361 | 处理失败 |
| 18 | [x119/OpenIHU](https://github.com/x119/OpenIHU) | Take control of your Volvo.... | Python | 248 | 37 | 处理失败 |

[查看完整数据](api/github/2026-12-24.json)
<!-- END GITHUB TRENDING -->




