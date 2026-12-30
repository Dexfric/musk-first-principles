# Elon Musks Denken in ersten Prinzipien

[English](../../README.md) · [简体中文](../../docs/zh-CN/README.md) · [繁體中文](../../docs/zh-TW/README.md) · [日本語](../../docs/ja/README.md) · [한국어](../../docs/ko/README.md) · [Español](../../docs/es/README.md) · [Français](../../docs/fr/README.md) · **Deutsch** · [Português](../../docs/pt-BR/README.md)

**Bevor du die KI eine Lösung optimieren lässt, lass sie die Grundannahme prüfen.**

Eine einzige Markdown-Datei für KI-Assistenten und Agenten. Anhand von 69 Leitsätzen aus *The Book of Elon* hilft sie dir, Fakten von Annahmen zu trennen, den entscheidenden Engpass zu finden und den nächsten Test zu planen.

[Anleitung lesen](../../SKILL.md) · [Alle 69 Leitsätze auf Englisch](../../SKILL.md#the-69-core-musk-methods) · [Text kopieren](https://raw.githubusercontent.com/Dexifin/musk-first-principles/main/SKILL.md)

## Das Zehn-Sekunden-Problem

> Unsere App braucht 10 Sekunden für eine Antwort. Wir wollen auf 3 Sekunden kommen. Welches schnellere Modell sollten wir kaufen?

**Wie viele der 10 Sekunden braucht das Modell selbst?**

Angenommen, die App ruft 8 Sekunden lang Daten ab und erzeugt danach in 2 Sekunden die Antwort. Selbst wenn das Modell sofort antwortet, bleiben 8 Sekunden Wartezeit. Ein Modellwechsel allein reicht also nie aus.

Behalte das Modell vorerst bei. Verfolge eine langsame Anfrage und suche nach doppelten Abfragen. Braucht die Antwortgenerierung 2 Sekunden, bleibt für den Datenabruf **1 Sekunde**. Prüfe, ob das bei gleichbleibender Antwortqualität möglich ist.

So funktioniert das Denken in ersten Prinzipien. Eine einfache Rechnung verändert die Kaufentscheidung.

## Im Chat ausprobieren

Füge den [vollständigen Text](https://raw.githubusercontent.com/Dexifin/musk-first-principles/main/SKILL.md) in ChatGPT, Claude, Gemini, DeepSeek oder einen anderen Assistenten ein, der lange Eingaben unterstützt. Stelle deine Frage in deiner bevorzugten Sprache.

> Ich erwäge [Lösung], um [Ziel] zu erreichen. Was setze ich ungeprüft voraus? Welche Einschränkung ist entscheidend? Welcher möglichst kleine Versuch könnte meine Meinung ändern?

## Für KI-Agenten installieren

Für Claude Code, Cursor, Codex, OpenCode und weitere von der [Skills CLI](https://github.com/vercel-labs/skills) unterstützte Agenten installierst du Node.js, führst den folgenden Befehl aus und wählst deinen Agenten aus.

```sh
npx skills add Dexifin/musk-first-principles
```

## Quelle

Eric Jorgenson, [*The Book of Elon: A Guide to Purpose and Success*](https://scribemedia.com/published-books/the-book-of-elon), erste Auflage (2026), S. 335–338, „The 69 Core Musk Methods“.

Der Projektname geht auf Leitsatz 18 zurück. Die Datei bewahrt den englischen Wortlaut und die Reihenfolge des Buchs. Die Redaktion hat Musks Gedanken gekürzt oder umformuliert. Die Leitsätze können daher von seinen genauen Worten abweichen. Das Vorgehen und das Beispiel wurden für dieses Projekt entwickelt.
