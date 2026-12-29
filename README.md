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

**最后更新**: 2026-12-28 | **成功**: 0 | **失败**: 11

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Agent skills that turn a request into 2D game art:... | Python | 11.3k | 1.5k | 处理失败 |
| 2 | [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | 📡 Your personal AI news radar. Less noise, more s... | Python | 22.9k | 1.9k | 处理失败 |
| 3 | [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat) | Open source WeChat client alternative for desktop,... | Rust | 4.0k | 841 | 处理失败 |
| 4 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Autonomous Hacking Agent for Red Team... | Python | 28.6k | 1.5k | 处理失败 |
| 5 | [NVIDIA/warp](https://github.com/NVIDIA/warp) | A Python framework for GPU-accelerated simulation,... | Python | 8.8k | 680 | 处理失败 |
| 6 | [lusor-ai/lusor](https://github.com/lusor-ai/lusor) | Bring agents to mobile. Deploy real iPhones and An... | TypeScript | 2.7k | 920 | 处理失败 |
| 7 | [google/or-tools](https://github.com/google/or-tools) | Google's Operations Research tools:... | C++ | 16.6k | 605 | 处理失败 |
| 8 | [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser) | Open-source anti-detect fingerprint browser built ... | Python | 1.8k | 532 | 处理失败 |
| 9 | [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Give your AI agent eyes to see the entire internet... | Python | 128.9k | 2.2k | 处理失败 |
| 10 | [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | Transforms complex documents like PDFs and Office ... | Python | 88.5k | 1.1k | 处理失败 |
| 11 | [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) | Claude skills for LinkedIn. 12 Claude Code and Cod... | Python | 9.1k | 910 | 处理失败 |

[查看完整数据](api/github/2026-12-28.json)
<!-- END GITHUB TRENDING -->




