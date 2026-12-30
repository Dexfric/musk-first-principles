# 马斯克的第一性原理

[English](../../README.md) · **简体中文** · [繁體中文](../../docs/zh-TW/README.md) · [日本語](../../docs/ja/README.md) · [한국어](../../docs/ko/README.md) · [Español](../../docs/es/README.md) · [Français](../../docs/fr/README.md) · [Deutsch](../../docs/de/README.md) · [Português](../../docs/pt-BR/README.md)

**让 AI 帮你优化方案之前，先问它一句：我的前提成立吗？**

这份给 AI 助手和智能体用的指南只有一个 Markdown 文件。它把《The Book of Elon》书末的 69 条方法带进日常决策，帮你分清事实与假设，找出真正的瓶颈，选出最值得做的下一次实验。

[阅读完整 Skill](../../SKILL.md) · [查看 69 条英文原文](../../SKILL.md#the-69-core-musk-methods) · [复制纯文本](https://raw.githubusercontent.com/Dexifin/musk-first-principles/main/SKILL.md)

## 这 10 秒花在哪儿了？

> 我们的应用要等 10 秒才出答案，目标是 3 秒。该买哪个更快的模型？

**这 10 秒里，模型到底用了几秒？**

假设应用先花 8 秒检索资料，再花 2 秒生成答案。即使模型瞬间答完，用户也得等 8 秒。只换模型，永远达不到 3 秒的目标。

先别换模型。生成答案占了 2 秒，留给检索的就只有 **1 秒**。追踪一次耗时较长的请求，看看有没有重复查询，再测试能否在保证答案质量的前提下，把检索时间压到 1 秒以内。

这就是第一性原理的用处。算清一笔账，采购决策就变了。

## 在 AI 对话里试试

把 [Skill 全文](https://raw.githubusercontent.com/Dexifin/musk-first-principles/main/SKILL.md) 粘贴到 ChatGPT、Claude、Gemini、DeepSeek 或其他支持长文本的 AI 助手里，再用你习惯的语言提问。

> 我打算用［方案］实现［目标］。我把哪些假设当成了事实？最关键的限制是什么？哪个最小的实验可能改变我的判断？

## 安装到 AI 智能体

安装 Node.js 后，运行以下命令，按提示选择 Claude Code、Cursor、Codex、OpenCode 或其他 [Skills CLI](https://github.com/vercel-labs/skills) 支持的工具。

```sh
npx skills add Dexifin/musk-first-principles
```

## 来源

Eric Jorgenson 著，[《The Book of Elon: A Guide to Purpose and Success》](https://scribemedia.com/published-books/the-book-of-elon)，2026 年第一版，第 335–338 页，〈The 69 Core Musk Methods〉。

项目名取自第 18 条。Skill 保留了书中 69 条英文的措辞和顺序。这些条目经过编者提炼或转述，未必是马斯克的逐字原话。分析步骤和示例由本项目编写。
