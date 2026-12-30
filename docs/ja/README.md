# イーロン・マスクの第一原理思考

[English](../../README.md) · [简体中文](../../docs/zh-CN/README.md) · [繁體中文](../../docs/zh-TW/README.md) · **日本語** · [한국어](../../docs/ko/README.md) · [Español](../../docs/es/README.md) · [Français](../../docs/fr/README.md) · [Deutsch](../../docs/de/README.md) · [Português](../../docs/pt-BR/README.md)

**AI に解決策の改善を頼む前に、その前提が正しいかを問い直してもらおう。**

Markdown ファイルひとつで、AI アシスタントやエージェントと一緒に第一原理から考えられます。『The Book of Elon』の巻末にある 69 の指針をもとに、事実と仮説を切り分け、何が制約になっているのか、次に何を検証すべきかを見極めます。

[スキルを読む](../../SKILL.md) · [69 の指針の英語原文](../../SKILL.md#the-69-core-musk-methods) · [テキストをコピーする](https://raw.githubusercontent.com/Dexifin/musk-first-principles/main/SKILL.md)

## 10 秒の内訳

> アプリが回答を返すまでに 10 秒かかります。3 秒に短縮するには、どの高速モデルを買えばいいでしょうか？

**その 10 秒のうち、モデルが使っているのは何秒ですか？**

データ検索に 8 秒、その後の回答生成に 2 秒かかるとします。モデルが一瞬で回答を生成しても、利用者は 8 秒待ちます。モデルを替えるだけでは 3 秒に届きません。

今のモデルのまま、遅いリクエストをひとつ追跡し、検索の重複を調べます。生成に 2 秒かかるなら、検索に使えるのは **1 秒**。回答の質を保ちながら検索を 1 秒以内に収められるか試します。

これが第一原理思考の実践です。時間の内訳を計算するだけで、購入の判断が変わります。

## チャットで試す

[スキル全文](https://raw.githubusercontent.com/Dexifin/musk-first-principles/main/SKILL.md) を ChatGPT、Claude、Gemini、DeepSeek など長い入力に対応した AI アシスタントに貼り付け、好きな言語で質問してください。

> ［目標］のために［手段］を検討しています。何を当たり前だと思い込んでいますか？ 最大の制約は何ですか？ 判断を変えるきっかけになる最小限の実験は何ですか？

## AI エージェントにインストールする

Claude Code、Cursor、Codex、OpenCode など [Skills CLI](https://github.com/vercel-labs/skills) が対応するツールでは、Node.js を用意して次のコマンドを実行し、使うツールを選択します。

```sh
npx skills add Dexifin/musk-first-principles
```

## 出典

Eric Jorgenson 著、[*The Book of Elon: A Guide to Purpose and Success*](https://scribemedia.com/published-books/the-book-of-elon)、初版（2026 年）、335–338 ページ「The 69 Core Musk Methods」。

プロジェクト名は第 18 項に由来します。スキルには書籍の英語表現と掲載順をそのまま収録しました。編者による要約や言い換えが含まれるため、マスク本人の発言と一字一句同じとは限りません。分析手順と例は本プロジェクト独自のものです。
