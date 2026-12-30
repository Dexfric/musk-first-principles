# Elon Musk’s First Principles

A decision-making skill for Codex. Use it to challenge a requirement, estimate what is physically possible, and design a small test before committing resources.

[Read the skill](SKILL.md) · [Browse all 69 maxims](SKILL.md#the-69-core-musk-methods) · [View the book](https://scribemedia.com/published-books/the-book-of-elon)

## Try it

> $musk-first-principles We need to ship 80 units per hour. Assembly can handle 100, inspection handles 60, and packing handles 90. Should we buy another assembly line?

**Keep the current assembly line.** If every unit passes through all three stages, the line can ship at most 60 units per hour. Adding assembly capacity leaves that limit unchanged.

**Test inspection first.** At one inspection station, 60 units per hour allows 60 seconds per unit. Reaching 80 requires 45 seconds. Time a representative batch. Separate handling time from required checks. If a new fixture saves 15 seconds per unit while maintaining inspection quality, trial it for a full shift. Otherwise, evaluate parallel inspection capacity.

This example applies the bottleneck principle (#34) and the order of operations in #21. The numbers are illustrative.

## Install in Codex

For a fresh installation, run this in your terminal.

```sh
mkdir -p "$HOME/.codex/skills"
git clone https://github.com/Dexifin/musk-first-principles.git "$HOME/.codex/skills/musk-first-principles"
```

Invoke `$musk-first-principles` with a decision, or ask for a specific maxim by number.

## Where it comes from

Eric Jorgenson’s *The Book of Elon: A Guide to Purpose and Success* (first edition, 2026) includes a section titled **The 69 Core Musk Methods** on pp. 335–338. The skill takes its name from #18.

> Reason from fundamentals, not from what others are doing.

The book describes these maxims as edited or paraphrased. The skill preserves their English wording and order. The decision workflow and worked example are independent adaptations.
