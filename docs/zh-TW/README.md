# 馬斯克的第一性原理

[English](../../README.md) · [简体中文](../../docs/zh-CN/README.md) · **繁體中文** · [日本語](../../docs/ja/README.md) · [한국어](../../docs/ko/README.md) · [Español](../../docs/es/README.md) · [Français](../../docs/fr/README.md) · [Deutsch](../../docs/de/README.md) · [Português](../../docs/pt-BR/README.md)

**請 AI 最佳化方案之前，先讓它問一句：這個方案的前提成立嗎？**

只要一個 Markdown 檔案，就能讓 AI 助理與智慧代理用第一性原理分析問題。它從《The Book of Elon》書末的 69 條方法出發，幫你釐清事實與假設，找出真正的限制，決定下一步最值得驗證什麼。

[閱讀完整 Skill](../../SKILL.md) · [查看 69 條英文原文](../../SKILL.md#the-69-core-musk-methods) · [複製純文字](https://raw.githubusercontent.com/Dexifin/musk-first-principles/main/SKILL.md)

## 一個關於 10 秒的問題

> 我們的應用程式要等 10 秒才有答案，目標是 3 秒。該買哪個更快的模型？

**這 10 秒裡，模型到底用了幾秒？**

假設程式先花 8 秒檢索資料，再花 2 秒產生答案。即使模型立刻答完，使用者也得等 8 秒。光靠更換模型，永遠達不到 3 秒的目標。

先保留現有模型，追蹤一次耗時的請求，看看有沒有重複查詢。產生答案需要 2 秒，留給檢索的就只有 **1 秒**。接著測試能否在維持答案品質的前提下，將檢索時間縮短到 1 秒以內。

這就是第一性原理的用處。算清楚時間花在哪裡，採購決策就改變了。

## 在 AI 對話中試用

把 [Skill 全文](https://raw.githubusercontent.com/Dexifin/musk-first-principles/main/SKILL.md) 貼到 ChatGPT、Claude、Gemini、DeepSeek 或其他支援長文字的 AI 助理中，再用你習慣的語言提問。

> 我打算用［方案］達成［目標］。我把哪些假設當成了事實？最關鍵的限制是什麼？做哪個小實驗就可能讓我改變主意？

## 安裝到 AI 代理工具

如果你使用 Claude Code、Cursor、Codex、OpenCode 或其他 [Skills CLI](https://github.com/vercel-labs/skills) 支援的工具，安裝 Node.js 後執行以下指令，選擇你使用的工具。

```sh
npx skills add Dexifin/musk-first-principles
```

## 來源

Eric Jorgenson 著，[《The Book of Elon: A Guide to Purpose and Success》](https://scribemedia.com/published-books/the-book-of-elon)，2026 年第一版，第 335–338 頁，〈The 69 Core Musk Methods〉。

專案名稱取自第 18 條。Skill 保留了書中 69 條英文的措辭與順序。這些條目經過編者提煉或轉述，未必是馬斯克的逐字原話。分析步驟與範例由本專案撰寫。
