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

**最后更新**: 2026-12-01 | **成功**: 14 | **失败**: 2

| # | 仓库 | 描述 | 语言 | Stars | 今日新增 | AI 总结 |
|---|------|------|------|-------|----------|---------|
| 1 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | A Claude Code skill bundle for bug hunting and ext... | Python | 30.9k | 1.6k | 这是一个专为 Claude Code 设计的漏洞挖掘和红队技能包，包含85个技能、16个斜杠命令和681个披露报告模式。它覆盖24种核心漏洞类别，集成了企业身份与基础设施攻击矩阵，支持自动触发。适用于授权的红队演练和漏洞赏金平台，能帮助 Claude 扮演资深研究员角色。 |
| 2 | [obra/superpowers](https://github.com/obra/superpowers) | An agentic skills framework & software development... | Shell | 331.3k | 1.0k | Superpowers 是一个面向编码代理的技能框架与软件开发方法论。它通过一套可组合的技能，引导代理在编码前确认需求、制定包含 TDD 和 YAGNI 的实施计划，并支持子代理驱动的自主开发。该框架兼容多种主流 AI 工具，旨在提升代理的开发效率与代码质量。 |
| 3 | [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | "CLI-Anything: Making ALL Software Agent-Native" -... | Python | 69.1k | 617 | CLI-Anything 旨在让所有软件具备代理原生能力。通过 CLI-Hub 注册表，它允许 AI 代理（如 Claude Code、Cursor）通过单一命令行指令控制各类软件，实现自动化操作，涵盖 CAD、3D 场景、笔记处理等多种场景。 |
| 4 | [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | 🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from... | Python | 74.1k | 696 | 这是一个开源的极小语言模型训练项目，旨在让用户以极低成本（约3元）和极短时间（2小时）从零训练出64M参数的模型。项目使用PyTorch原生实现，覆盖了从预训练、微调到RLHF、RLAIF等全流程代码，包含Dense和MoE架构，适合LLM入门学习与底层原理理解。 |
| 5 | [cursor/plugins](https://github.com/cursor/plugins) | Cursor plugin specification and official plugins... | TypeScript | 20.7k | 231 | 该项目是 Cursor 编辑器的官方插件集合，涵盖团队协作、代码审查、持续学习、文档渲染及任务编排等开发者工具。通过 TypeScript SDK 和 CLI 规范，旨在增强 AI 辅助编程能力，支持自动化工作流与插件开发。 |
| 6 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | Firecrawl is the knowledge infrastructure to make ... | TypeScript | 214.1k | 814 | 处理失败 |
| 7 | [nginx/nginx](https://github.com/nginx/nginx) | The official NGINX Open Source repository.... | C | 34.1k | 145 | NGINX 是全球最受欢迎的开源高性能 Web 服务器、负载均衡器、反向代理和内容缓存。采用 C 语言编写，支持模块化架构，提供跨平台支持，广泛应用于高并发场景。 |
| 8 | [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | OpenVINO™ is an open source toolkit for optimizing... | C++ | 13.4k | 165 | OpenVINO 是一个开源的 AI 推理优化工具包，旨在提升深度学习模型在计算机视觉、语音识别、自然语言处理等任务中的性能。它支持多种主流框架（如 PyTorch、TensorFlow）的模型转换与部署，兼容 CPU、GPU 和 AI 加速器等广泛平台。项目提供丰富的教程和示例，帮助开发者高效地将模型从训练环境迁移到生产环境，实现边缘到云端的灵活部署。 |
| 9 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | Editorial diagram design for Claude Code, Codex, G... | HTML | 76.7k | 893 | 这是一个专为 Claude Code、Cursor 等开发环境设计的 Agent 技能，能够生成 52 种类型的自包含 HTML/SVG 图表。它支持品牌定制，生成的文件可直接在浏览器中打开，无需依赖 Mermaid，非常适合用于技术文档和系统架构设计。 |
| 10 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | AI agent skill that researches any topic across Re... | Python | 78.6k | 754 | 这是一个基于 Python 的 AI agent 技能，能够跨 Reddit、X、YouTube、Hacker News 和 Polymarket 等平台搜索特定主题。它通过用户点赞、评论和真实资金投票来对信息进行评分，并利用 AI 代理合成一个基于事实的摘要。该项目旨在提供超越传统搜索引擎的、由真实用户参与驱动的最新信息。 |
| 11 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | A library of Agent Skills designed to work with th... | TypeScript | 15.1k | 468 | 处理失败 |
| 12 | [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | Avoid common App Store and Google Play rejections.... | Shell | 10.0k | 569 | 这是一个开源的 App Store 和 Google Play 合规检查工具，旨在帮助开发者避免常见审核拒绝。项目包含 128 种拒绝模式与修复方案、隐私清单检查及 117 个合规截止日期跟踪。通过 Shell 脚本提供预提交守卫，扫描应用以识别关键风险，确保应用符合最新法规要求。 |
| 13 | [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | The open-source agent for CI/CD reliability.... | Python | 17.2k | 316 | OpenSRE 是一个开源的 CI/CD 可靠性代理，旨在解决 CI 失败后无法快速定位原因的问题。它是一个 CLI 工具，能自动读取失败的构建日志，追踪失败原因，并生成修复建议供开发者审查。项目支持自托管，允许用户使用自己的模型，旨在帮助团队更快恢复构建，区分 CI 故障与代码故障。 |
| 14 | [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) | There can be more than Notion and Miro. AFFiNE(pro... | TypeScript | 81.1k | 489 | AFFiNE 是一个开源、本地优先的下一代知识库和工作空间，融合了文档、画布和表格。它支持实时协作、自托管以及多模态 AI 集成，允许用户在无边框画布上自由放置各种构建块，是 Notion 和 Miro 的强力替代方案。 |
| 15 | [XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3) | The only downloader you need. 下载器的集大成者。... | Python | 22.4k | 826 | 这是一个功能强大的多合一下载器，支持HTTP、BT、FTP、流媒体等多种协议。具备智能分块、带宽检测和浏览器TLS指纹伪装，能有效绕过反爬虫检测。支持YouTube、Bilibili等主流视频网站，提供剪辑选择、字幕和画质切换功能，并支持GitHub和HuggingFace加速下载。 |
| 16 | [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | AutoClip｜The open-source OpusClip alternative — lo... | Python | 19.9k | 796 | AutoClip 是一个开源的本地优先 AI 视频剪辑工具，作为 OpusClip 的替代品。它支持将播客、访谈等长视频一键生成适合 TikTok、Reels 等平台的短视频。具备自动生成字幕、封面、文案功能，支持 AI 风格克隆和 OBS 直播回放剪辑，完全本地运行，零订阅费用。 |

[查看完整数据](api/github/2026-12-01.json)
<!-- END GITHUB TRENDING -->




