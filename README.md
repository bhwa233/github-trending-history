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

**最后更新**: 2026-12-22 | **成功**: 0 | **失败**: 21

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | NVIDIA Open Computer Agent (NOCA): a computer-use ... | Python | 9.1k | 2.5k | 处理失败 |
| 2 | [google/GNM](https://github.com/google/GNM) | An open ecosystem of parametric human models and p... | Python | 8.3k | 2.3k | 处理失败 |
| 3 | [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | A high-performance distributed file system designe... | C++ | 12.2k | 568 | 处理失败 |
| 4 | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | Reverse engineer any website into a typed API clie... | Python | 8.0k | 324 | 处理失败 |
| 5 | [google/skills](https://github.com/google/skills) | Agent Skills for Google products and technologies... | Python | 26.8k | 117 | 处理失败 |
| 6 | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 3,913+ reusable AI agent skills for Claude Code, C... | Python | 54.3k | 828 | 处理失败 |
| 7 | [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | "Vibe-Trading: Your Personal Trading Agent"... | Python | 42.5k | 838 | 处理失败 |
| 8 | [NVIDIA/garak](https://github.com/NVIDIA/garak) | the LLM vulnerability scanner... | Python | 12.6k | 1.0k | 处理失败 |
| 9 | [google-research/harness2](https://github.com/google-research/harness2) | ... | Python | 32.5k | 510 | 处理失败 |
| 10 | [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | Secure, fast, efficient, battle-tested at Alibaba'... | Go | 60.1k | 63 | 处理失败 |
| 11 | [openhackai/OpenHack](https://github.com/openhackai/OpenHack) | The #1 Open Source Pentest Harness... | TypeScript | 5.1k | 1.1k | 处理失败 |
| 12 | [MengTo/Skills](https://github.com/MengTo/Skills) | Agent skills for designers and builders using Code... | HTML | 13.2k | 920 | 处理失败 |
| 13 | [1jehuang/jcode](https://github.com/1jehuang/jcode) | High performance coding agent harness written in R... | Rust | 23.8k | 338 | 处理失败 |
| 14 | [twbs/bootstrap](https://github.com/twbs/bootstrap) | The most popular HTML, CSS, and JavaScript framewo... | JavaScript | 175.4k | 22 | 处理失败 |
| 15 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | An AI skill that provides design intelligence for ... | Python | 167.5k | 432 | 处理失败 |
| 16 | [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | Open-source, local-first AI notepad for private me... | Rust | 13.3k | 802 | 处理失败 |
| 17 | [earendil-works/pi](https://github.com/earendil-works/pi) | AI agent toolkit: unified LLM API, agent loop, TUI... | TypeScript | 128.6k | 321 | 处理失败 |
| 18 | [Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev) | UI motion agent, a library of 43+ crafted transiti... | HTML | 7.5k | 127 | 处理失败 |
| 19 | [vitejs/vite](https://github.com/vitejs/vite) | Next generation frontend tooling. It's fast!... | TypeScript | 84.8k | 42 | 处理失败 |
| 20 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | Cinematic launch films and motion design from code... | TypeScript | 10.6k | 1.9k | 处理失败 |
| 21 | [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) | real time face swap and one-click video deepfake w... | Python | 100.8k | 417 | 处理失败 |

[查看完整数据](api/github/2026-12-22.json)
<!-- END GITHUB TRENDING -->




