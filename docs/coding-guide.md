# 编程接单效率包使用指南

基于 MIT 开源 mattpocock/skills + ponytail + superpowers 二次整理，来源见 NOTICE.md。

## 装什么
- mattpocock 精选：tdd、code-review、diagnosing-bugs、implement、to-spec、prototype
- ponytail：ponytail（少写代码）、ponytail-review、ponytail-audit
- superpowers 精选：brainstorming、writing-plans、test-driven-development、systematic-debugging、verification-before-completion、requesting-code-review

## 接单场景组合（照着用）
| 场景 | 组合 | 一句话触发 |
|---|---|---|
| 接新需求先摸清 | to-spec + brainstorming | 「先把需求写成规格，别急着写代码」 |
| 快速验证想法 | prototype | 「先做个能跑的原型给我看」 |
| 正式开发 | writing-plans + implement + tdd | 「按计划分步实现，每步先写测试」 |
| 代码臃肿返工多 | ponytail + ponytail-review | 「只写必要的代码，删掉多余的」 |
| 线上 bug | diagnosing-bugs + systematic-debugging | 「先定位根因再改，别乱试」 |
| 交付前 | verification-before-completion + code-review | 「跑完验证再说完成」 |

## 安装
目录复制到 `~/.claude/skills/`（或对应工具目录），重启后按上表触发。

## 避坑
- AI 写的代码交付前必须自己跑通测试，客户项目别直接合主分支。
- 报价、改价、退款等商务动作人工确认。
