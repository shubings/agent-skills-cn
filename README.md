# agent-skills-cn

中文场景 Agent Skills 精选与二次整理，按分类组织。面向国内使用 Claude Code / Codex 等 AI 工具的用户：筛选好用的开源 Skills，配中文安装指南、场景预设和模板，装好就能用。

## 分类目录

| 分类 | 内容 | 适合谁 |
|---|---|---|
| `skills/writing/` 写作 | wewrite 全流程（选题→写稿→排版→发布）+ baoyu 发公众号/排版 | 公众号/头条/小红书作者 |
| `skills/image/` 生图 | baoyu 封面/配图/小红书图文 + garden-skills gpt-image-2、figure-studio | 自媒体、商家 |
| `skills/video/` 视频 | video-shotcraft 镜头配方 + remotion-superpowers 精选（字幕/配音/配乐/转场） | 商家短视频、产品宣传 |
| `skills/animation/` 动画 | 火柴人动画、animated-shorts、motion-showreel、web-video-presentation | 动画短片、讲解视频 |
| `skills/picture-book/` 绘本 | storybook-generator（角色一致性、分页提示词、排版 QA） | 绘本/IP 故事 |
| `skills/coding/` 编程 | mattpocock 工程精选 + ponytail + superpowers 方法论精选 | 程序员、接单开发者 |
| `skills/design/` 设计 | ui-ux-pro-max 设计系统 + web-design-engineer | 落地页/网站/小程序 |

中文指南在 `docs/`，场景模板在 `templates/`（商家行业预设、短视频脚本等）。

## 来源与许可证（重要）

本仓库**基于开源项目二次整理，不冒充原创**。收录的 Skill 全部来自 MIT / Apache-2.0 许可证项目，保留原作者署名，许可证全文在 `licenses/`，来源汇总见 [NOTICE.md](NOTICE.md)。我们做的工作：筛选子集、中文指南、国内场景预设与模板、组合工作流。代码本身免费开源，也可直接去上游获取原版。

## 快速开始

1. 把需要的 `skills/<分类>/<name>/` 目录复制到 AI 工具技能目录（如 Claude Code 的 `~/.claude/skills/`）。
2. 按 `docs/` 对应指南配置，用 `templates/` 模板开工。

## 免责声明

输出质量取决于模型与提示词；发布、付款、账号操作请人工确认。本仓库与上游作者无隶属关系。
