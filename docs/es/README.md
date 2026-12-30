# El razonamiento de Elon Musk desde los primeros principios

[English](../../README.md) · [简体中文](../../docs/zh-CN/README.md) · [繁體中文](../../docs/zh-TW/README.md) · [日本語](../../docs/ja/README.md) · [한국어](../../docs/ko/README.md) · **Español** · [Français](../../docs/fr/README.md) · [Deutsch](../../docs/de/README.md) · [Português](../../docs/pt-BR/README.md)

**Antes de pedirle a la IA que optimice una solución, pídele que cuestione la premisa.**

Un solo archivo Markdown para asistentes y agentes de IA. A partir de 69 máximas de *The Book of Elon*, te ayuda a separar los hechos de las suposiciones, identificar el verdadero límite y decidir qué probar a continuación.

[Leer la guía](../../SKILL.md) · [Ver las 69 máximas en inglés](../../SKILL.md#the-69-core-musk-methods) · [Copiar el texto](https://raw.githubusercontent.com/Dexifin/musk-first-principles/main/SKILL.md)

## El problema de los diez segundos

> Nuestra aplicación tarda 10 segundos en responder. Queremos bajar a 3. ¿Qué modelo más rápido deberíamos comprar?

**¿Cuántos de esos 10 segundos consume realmente el modelo?**

Supongamos que la aplicación tarda 8 segundos en recuperar los datos y luego 2 en generar la respuesta. Aunque el modelo respondiera al instante, el usuario esperaría 8 segundos. Cambiar solo el modelo nunca bastará.

Conserva el modelo actual. Sigue el recorrido de una petición lenta y busca consultas duplicadas. Si la generación tarda 2 segundos, queda **1 segundo** para recuperar los datos. Comprueba si puedes conseguirlo sin perder calidad en la respuesta.

Así se razona desde los primeros principios. Una cuenta sencilla cambia la decisión de compra.

## Pruébalo en un chat

Pega el [texto completo](https://raw.githubusercontent.com/Dexifin/musk-first-principles/main/SKILL.md) en ChatGPT, Claude, Gemini, DeepSeek u otro asistente que acepte instrucciones largas. Añade tu pregunta en el idioma que prefieras.

> Estoy considerando [solución] para conseguir [objetivo]. ¿Qué estoy dando por hecho? ¿Qué restricción pesa más? ¿Cuál es el experimento más pequeño que podría hacerme cambiar de opinión?

## Instalación para agentes de IA

Si usas Claude Code, Cursor, Codex, OpenCode u otro agente compatible con [Skills CLI](https://github.com/vercel-labs/skills), instala Node.js, ejecuta este comando y elige tu agente.

```sh
npx skills add Dexifin/musk-first-principles
```

## Fuente

Eric Jorgenson, [*The Book of Elon: A Guide to Purpose and Success*](https://scribemedia.com/published-books/the-book-of-elon), primera edición (2026), pp. 335–338, «The 69 Core Musk Methods».

El nombre del proyecto procede de la máxima 18. Se conservan la redacción inglesa y el orden del libro. Los editores resumieron o parafrasearon las ideas de Musk, por lo que cada máxima puede diferir de sus palabras exactas. El método de análisis y el ejemplo son propios del proyecto.
