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

**最后更新**: 2026-12-25 | **成功**: 0 | **失败**: 15

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | 📡 Your own AI-powered news radar. Generates daily... | Python | 18.2k | 950 | 处理失败 |
| 2 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | dsh-go — DeepSeek Harness Claude Code Codex Antigr... | Dart | 77.9k | 2.4k | 处理失败 |
| 3 | [google-gemini/demolab](https://github.com/google-gemini/demolab) | Skills, prompts, and scripts used to build and rep... | JavaScript | 10.2k | 870 | 处理失败 |
| 4 | [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | Secure, fast, efficient, battle-tested at Alibaba'... | Go | 61.3k | 469 | 处理失败 |
| 5 | [mlflow/mlflow](https://github.com/mlflow/mlflow) | The open source AI engineering platform for agents... | Python | 30.3k | 69 | 处理失败 |
| 6 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | An AI skill that provides design intelligence for ... | Python | 171.9k | 2.0k | 处理失败 |
| 7 | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | Reverse engineer any website into a typed API clie... | Python | 11.6k | 1.5k | 处理失败 |
| 8 | [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) | Turn Amazon Echos (Echo Dot 3, Echo Dot 2, Echo 2)... | C | 3.8k | 281 | 处理失败 |
| 9 | [ccch1mneyyy/dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI) | DSH's officially top-recommended TUI plugin — high... | TypeScript | 9.7k | 83 | 处理失败 |
| 10 | [pydantic/monty](https://github.com/pydantic/monty) | A secure Python sandbox, written in Rust, for code... | Rust | 10.3k | 294 | 处理失败 |
| 11 | [armanlife/arman-vpn-client](https://github.com/armanlife/arman-vpn-client) | Unofficial Firefox VPN client for Android, Windows... | Go | 2.5k | 340 | 处理失败 |
| 12 | [thesysdev/openui](https://github.com/thesysdev/openui) | The Open Standard for Generative UI... | TypeScript | 26.1k | 354 | 处理失败 |
| 13 | [BerriAI/litellm](https://github.com/BerriAI/litellm) | The fastest, litest AI Gateway. Rust core with Pyt... | Python | 66.1k | 271 | 处理失败 |
| 14 | [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Agent skills that turn a request into 2D game art:... | Python | 7.5k | 142 | 处理失败 |
| 15 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | The best way to control Claude Code, Codex and mor... | TypeScript | 112.4k | 1.3k | 处理失败 |

[查看完整数据](api/github/2026-12-25.json)
<!-- END GITHUB TRENDING -->




