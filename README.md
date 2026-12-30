# Musk First Principles

**English** · [简体中文](docs/zh-CN/README.md) · [繁體中文](docs/zh-TW/README.md) · [日本語](docs/ja/README.md) · [한국어](docs/ko/README.md) · [Español](docs/es/README.md) · [Français](docs/fr/README.md) · [Deutsch](docs/de/README.md) · [Português](docs/pt-BR/README.md)

**Before you ask AI to optimize a solution, ask it to challenge the premise.**

A single Markdown file for AI assistants and agents. It draws on 69 maxims from *The Book of Elon* to help you separate facts from assumptions, find the real constraint, and decide what to test next.

[Read the skill](SKILL.md) · [Explore the 69 maxims](SKILL.md#the-69-core-musk-methods) · [Copy the plain text](https://raw.githubusercontent.com/Dexifin/musk-first-principles/main/SKILL.md)

## The ten-second problem

> Our app takes 10 seconds to answer. We need it down to 3. Which faster model should we buy?

**How much of those 10 seconds does the model actually use?**

Suppose the app spends 8 seconds retrieving data, then 2 seconds generating the answer. Even an instant model leaves you waiting 8 seconds. Switching models alone can never hit the target.

Keep the model. Trace a slow request and check for duplicate lookups. With 2 seconds spent on generation, retrieval has **1 second** left. Test whether you can meet that budget without losing answer quality.

That’s first-principles reasoning in practice. The arithmetic changes the buying decision.

## Try it in a chat

Paste the [full text](https://raw.githubusercontent.com/Dexifin/musk-first-principles/main/SKILL.md) into ChatGPT, Claude, Gemini, DeepSeek, or another assistant that accepts long prompts. Add your question in your preferred language.

> I’m considering [a solution] to achieve [a goal]. What am I taking for granted? Which constraint matters most? What’s the smallest experiment that could change my mind?

## Install for an AI agent

For Claude Code, Cursor, Codex, OpenCode, and other agents supported by the [Skills CLI](https://github.com/vercel-labs/skills), run this with Node.js and choose your agent.

```sh
npx skills add Dexifin/musk-first-principles
```

## Source

Eric Jorgenson, [*The Book of Elon: A Guide to Purpose and Success*](https://scribemedia.com/published-books/the-book-of-elon), first edition (2026), pp. 335–338, “The 69 Core Musk Methods.”

The skill takes its name from maxim #18. It preserves the book’s English wording and order. The editors condensed or paraphrased Musk’s ideas, so individual entries may differ from his exact words. The workflow and example are original to this project.
