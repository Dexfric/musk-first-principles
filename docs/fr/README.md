# Les premiers principes selon Elon Musk

[English](../../README.md) · [简体中文](../../docs/zh-CN/README.md) · [繁體中文](../../docs/zh-TW/README.md) · [日本語](../../docs/ja/README.md) · [한국어](../../docs/ko/README.md) · [Español](../../docs/es/README.md) · **Français** · [Deutsch](../../docs/de/README.md) · [Português](../../docs/pt-BR/README.md)

**Avant de demander à l’IA d’optimiser une solution, invitez-la à en questionner le point de départ.**

Un seul fichier Markdown pour les assistants et agents d’IA. À partir des 69 maximes de *The Book of Elon*, il vous aide à distinguer les faits des hypothèses, à repérer la contrainte décisive et à choisir le prochain test.

[Lire les instructions](../../SKILL.md) · [Voir les 69 maximes en anglais](../../SKILL.md#the-69-core-musk-methods) · [Copier le texte brut](https://raw.githubusercontent.com/Dexifin/musk-first-principles/main/SKILL.md)

## Le problème des dix secondes

> Notre application met 10 secondes à répondre. Nous voulons passer à 3. Quel modèle plus rapide devrions-nous acheter ?

**Sur ces 10 secondes, combien le modèle en utilise-t-il vraiment ?**

Supposons que l’application mette 8 secondes à récupérer les données, puis 2 à générer la réponse. Même avec un modèle instantané, l’utilisateur attendrait 8 secondes. Changer uniquement de modèle ne suffira jamais.

Gardez le modèle actuel. Suivez le parcours d’une requête lente et cherchez les appels en double. Si la génération prend 2 secondes, il reste **1 seconde** pour récupérer les données. Vérifiez si vous pouvez tenir ce délai sans dégrader la qualité de la réponse.

Voilà comment raisonner à partir des premiers principes. Un simple calcul change la décision d’achat.

## Essayer dans une conversation

Collez le [texte intégral](https://raw.githubusercontent.com/Dexifin/musk-first-principles/main/SKILL.md) dans ChatGPT, Claude, Gemini, DeepSeek ou tout autre assistant acceptant des consignes longues. Posez ensuite votre question dans la langue de votre choix.

> J’envisage [solution] pour atteindre [objectif]. Qu’est-ce que je tiens pour acquis ? Quelle contrainte pèse le plus ? Quelle expérience minimale pourrait me faire changer d’avis ?

## Installer pour un agent d’IA

Pour Claude Code, Cursor, Codex, OpenCode ou tout autre agent compatible avec [Skills CLI](https://github.com/vercel-labs/skills), installez Node.js, exécutez la commande suivante et choisissez votre agent.

```sh
npx skills add Dexifin/musk-first-principles
```

## Source

Eric Jorgenson, [*The Book of Elon: A Guide to Purpose and Success*](https://scribemedia.com/published-books/the-book-of-elon), première édition (2026), p. 335–338, « The 69 Core Musk Methods ».

Le nom du projet vient de la maxime nº 18. Le fichier reprend le texte anglais et l’ordre du livre. La rédaction a condensé ou reformulé les idées de Musk. Les maximes peuvent donc différer de ses propos exacts. La démarche et l’exemple ont été conçus pour ce projet.
