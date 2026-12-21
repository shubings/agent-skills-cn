# 写作包使用指南（公众号/自媒体）

基于 MIT 开源 wewrite + baoyu-skills 二次整理，来源见 NOTICE.md。

## 装什么
- `skills/wewrite*`（10 个）：选题→风格→写稿→审稿→配图→发布→数据复盘全流程
- `skills/baoyu-post-to-wechat`：推公众号草稿箱
- `skills/baoyu-cover-image` / `baoyu-article-illustrator`：封面与正文配图
- `skills/baoyu-markdown-to-html` / `baoyu-format-markdown`：排版转换
- `skills/baoyu-xhs-images`：小红书图文

## 安装
把上述目录复制到 AI 工具技能目录（Claude Code：`~/.claude/skills/`；Codex 按其 skills 目录）。重启工具后在对话里直接说「用 wewrite 帮我选题」即可触发。

## 国内实操流程（头条+公众号双平台）
1. 选题：wewrite-topic 抓热点，先过三筛——国内能用、有具体数字、能落到免费/额度/账单/避坑角度。
2. 写稿：wewrite-write 出初稿，要求结论前置、口语化、去 AI 味；标题 ≤30 字带钩子。
3. 审稿：wewrite-review 查事实与敏感词；没验证的不能写成实测。
4. 配图：baoyu-cover-image 做大字封面（查中文错字），正文每 2-3 段一张图。
5. 发布：公众号用 baoyu-post-to-wechat 推草稿箱人工确认后发；头条复制排版后发布，开广告收益。
6. 复盘：wewrite-stats 看阅读/收益，哪类角度跑出来就加码哪类。

## 避坑
- 官方支持地区、免费额度等事实先查证再写，别把宣传口径当实测。
- 发布、付款类操作人工确认，不让 AI 自动发。
