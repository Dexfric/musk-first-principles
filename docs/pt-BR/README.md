# O raciocínio de Elon Musk a partir dos primeiros princípios

[English](../../README.md) · [简体中文](../../docs/zh-CN/README.md) · [繁體中文](../../docs/zh-TW/README.md) · [日本語](../../docs/ja/README.md) · [한국어](../../docs/ko/README.md) · [Español](../../docs/es/README.md) · [Français](../../docs/fr/README.md) · [Deutsch](../../docs/de/README.md) · **Português**

**Antes de pedir à IA que otimize uma solução, peça que ela questione a premissa.**

Um único arquivo Markdown para assistentes e agentes de IA. Com base em 69 máximas de *The Book of Elon*, ele ajuda você a separar fatos de suposições, identificar a verdadeira limitação e decidir o que testar em seguida.

[Ler as instruções](../../SKILL.md) · [Ver as 69 máximas em inglês](../../SKILL.md#the-69-core-musk-methods) · [Copiar o texto](https://raw.githubusercontent.com/Dexifin/musk-first-principles/main/SKILL.md)

## O problema dos dez segundos

> Nosso aplicativo leva 10 segundos para responder. Queremos reduzir esse tempo para 3 segundos. Qual modelo mais rápido devemos comprar?

**Desses 10 segundos, quantos o modelo realmente usa?**

Imagine que o aplicativo leve 8 segundos para buscar os dados e depois 2 para gerar a resposta. Mesmo que o modelo responda na hora, o usuário ainda vai esperar 8 segundos. Só trocar de modelo nunca será suficiente.

Mantenha o modelo atual. Acompanhe uma solicitação lenta e procure consultas duplicadas. Se a geração leva 2 segundos, sobra **1 segundo** para buscar os dados. Teste se é possível atingir essa meta sem perder qualidade na resposta.

É assim que se raciocina a partir dos primeiros princípios. Uma conta simples muda a decisão de compra.

## Experimente no chat

Cole o [texto completo](https://raw.githubusercontent.com/Dexifin/musk-first-principles/main/SKILL.md) no ChatGPT, Claude, Gemini, DeepSeek ou em outro assistente que aceite instruções longas. Faça sua pergunta no idioma que preferir.

> Estou pensando em usar [solução] para atingir [objetivo]. O que estou tomando como certo? Qual restrição pesa mais? Qual é o menor experimento que poderia me fazer mudar de ideia?

## Instale em um agente de IA

Para usar com Claude Code, Cursor, Codex, OpenCode ou outro agente compatível com a [Skills CLI](https://github.com/vercel-labs/skills), instale o Node.js, execute o comando abaixo e escolha seu agente.

```sh
npx skills add Dexifin/musk-first-principles
```

## Fonte

Eric Jorgenson, [*The Book of Elon: A Guide to Purpose and Success*](https://scribemedia.com/published-books/the-book-of-elon), primeira edição (2026), pp. 335–338, “The 69 Core Musk Methods”.

O nome do projeto vem da máxima 18. O arquivo preserva a redação em inglês e a ordem do livro. Os editores resumiram ou parafrasearam as ideias de Musk, por isso as máximas podem diferir de suas palavras exatas. O método de análise e o exemplo foram criados para este projeto.
