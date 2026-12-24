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

**最后更新**: 2026-12-23 | **成功**: 0 | **失败**: 23

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [mlflow/mlflow](https://github.com/mlflow/mlflow) | The open source AI engineering platform for agents... | Python | 29.6k | 14 | 处理失败 |
| 2 | [pydantic/pydantic](https://github.com/pydantic/pydantic) | Data validation using Python type hints... | Python | 30.2k | 34 | 处理失败 |
| 3 | [apache/kafka](https://github.com/apache/kafka) | Apache Kafka - A distributed event streaming platf... | Java | 34.5k | 17 | 处理失败 |
| 4 | [solidjs/solid](https://github.com/solidjs/solid) | A declarative, efficient, and flexible JavaScript ... | TypeScript | 37.2k | 1 | 处理失败 |
| 5 | [sveltejs/svelte](https://github.com/sveltejs/svelte) | web development for the rest of us... | JavaScript | 90.2k | 24 | 处理失败 |
| 6 | [golang/go](https://github.com/golang/go) | The Go programming language... | Go | 138.4k | 45 | 处理失败 |
| 7 | [dmlc/xgboost](https://github.com/dmlc/xgboost) | Scalable, Portable and Distributed Gradient Boosti... | C++ | 29.2k | 5 | 处理失败 |
| 8 | [vllm-project/vllm](https://github.com/vllm-project/vllm) | A high-throughput and memory-efficient inference a... | Python | 99.4k | 55 | 处理失败 |
| 9 | [n8n-io/n8n](https://github.com/n8n-io/n8n) | Fair-code workflow automation platform with native... | TypeScript | 215.2k | 139 | 处理失败 |
| 10 | [electron/electron](https://github.com/electron/electron) | Build cross-platform desktop apps with JavaScript,... | C++ | 124.5k | 17 | 处理失败 |
| 11 | [eslint/eslint](https://github.com/eslint/eslint) | Find and fix problems in your JavaScript code.... | JavaScript | 27.8k | 4 | 处理失败 |
| 12 | [ruvnet/RuView](https://github.com/ruvnet/RuView) | π RuView turns commodity WiFi signals into real-ti... | Rust | 110.1k | 649 | 处理失败 |
| 13 | [gohugoio/hugo](https://github.com/gohugoio/hugo) | The world’s fastest framework for building website... | Go | 90.9k | 14 | 处理失败 |
| 14 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | An AI skill that provides design intelligence for ... | Python | 168.7k | 1.2k | 处理失败 |
| 15 | [mongodb/mongo](https://github.com/mongodb/mongo) | The MongoDB Database... | C++ | 28.8k | 7 | 处理失败 |
| 16 | [keycloak/keycloak](https://github.com/keycloak/keycloak) | Open Source Identity and Access Management For Mod... | Java | 38.6k | 23 | 处理失败 |
| 17 | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | Reverse engineer any website into a typed API clie... | Python | 8.7k | 851 | 处理失败 |
| 18 | [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | NVIDIA Open Computer Agent (NOCA): a computer-use ... | Python | 11.3k | 3.0k | 处理失败 |
| 19 | [earendil-works/pi](https://github.com/earendil-works/pi) | AI agent toolkit: unified LLM API, agent loop, TUI... | TypeScript | 129.0k | 526 | 处理失败 |
| 20 | [appwrite/appwrite](https://github.com/appwrite/appwrite) | The open-source cloud for agents & devs. Including... | TypeScript | 59.2k | 34 | 处理失败 |
| 21 | [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | Secure, fast, efficient, battle-tested at Alibaba'... | Go | 60.4k | 414 | 处理失败 |
| 22 | [mrdoob/three.js](https://github.com/mrdoob/three.js) | JavaScript 3D Library.... | JavaScript | 122.3k | 150 | 处理失败 |
| 23 | [evanw/esbuild](https://github.com/evanw/esbuild) | An extremely fast bundler for the web... | Go | 40.3k | 4 | 处理失败 |

[查看完整数据](api/github/2026-12-23.json)
<!-- END GITHUB TRENDING -->




