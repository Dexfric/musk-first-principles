# 일론 머스크의 제1원리 사고법

[English](../../README.md) · [简体中文](../../docs/zh-CN/README.md) · [繁體中文](../../docs/zh-TW/README.md) · [日本語](../../docs/ja/README.md) · **한국어** · [Español](../../docs/es/README.md) · [Français](../../docs/fr/README.md) · [Deutsch](../../docs/de/README.md) · [Português](../../docs/pt-BR/README.md)

**AI에게 해결책을 개선해 달라고 하기 전에, 그 해결책의 전제부터 검토해 달라고 해 보세요.**

마크다운 파일 하나로 AI 비서나 에이전트와 함께 제1원리부터 생각할 수 있습니다. 《The Book of Elon》에 실린 69가지 원칙을 바탕으로 사실과 가정을 구분하고, 실제 제약을 찾아 다음에 무엇을 검증할지 결정합니다.

[스킬 읽기](../../SKILL.md) · [69가지 원칙 영어 원문](../../SKILL.md#the-69-core-musk-methods) · [텍스트 복사하기](https://raw.githubusercontent.com/Dexifin/musk-first-principles/main/SKILL.md)

## 10초의 비밀

> 앱에서 답변을 받기까지 10초가 걸립니다. 3초로 줄이려면 어떤 고속 모델을 사야 할까요?

**그 10초 중 모델이 실제로 쓰는 시간은 몇 초인가요?**

자료를 검색하는 데 8초, 이어서 답변을 생성하는 데 2초가 걸린다고 가정해 봅시다. 모델이 즉시 답해도 사용자는 8초를 기다려야 합니다. 모델만 바꿔서는 3초라는 목표를 달성할 수 없습니다.

현재 모델을 유지하고 느린 요청 하나를 추적해 중복 조회가 있는지 확인하세요. 답변 생성에 2초가 걸리면 검색에 쓸 수 있는 시간은 **1초**입니다. 답변 품질을 유지하면서 검색을 1초 안에 끝낼 수 있는지 시험해 보세요.

이것이 제1원리 사고법입니다. 어디에 시간이 드는지 계산하면 구매 결정이 달라집니다.

## 채팅에서 사용하기

[스킬 전문](https://raw.githubusercontent.com/Dexifin/musk-first-principles/main/SKILL.md)을 ChatGPT, Claude, Gemini, DeepSeek 등 긴 입력을 지원하는 AI 비서에 붙여 넣고 편한 언어로 질문하세요.

> [목표]를 위해 [해결책]을 고려하고 있습니다. 제가 당연하게 여기는 가정은 무엇인가요? 가장 큰 제약은 무엇인가요? 제 생각을 바꿀 수 있는 가장 작은 실험은 무엇인가요?

## AI 에이전트에 설치하기

Claude Code, Cursor, Codex, OpenCode 등 [Skills CLI](https://github.com/vercel-labs/skills)가 지원하는 도구를 쓴다면 Node.js를 설치한 뒤 아래 명령을 실행하고 도구를 선택하세요.

```sh
npx skills add Dexifin/musk-first-principles
```

## 출처

Eric Jorgenson, [*The Book of Elon: A Guide to Purpose and Success*](https://scribemedia.com/published-books/the-book-of-elon), 초판(2026), 335–338쪽, “The 69 Core Musk Methods”.

프로젝트 이름은 18번 원칙에서 가져왔습니다. 스킬은 책에 실린 영어 표현과 순서를 유지합니다. 편집자가 머스크의 생각을 요약하거나 바꿔 썼으므로 실제 발언과 토씨까지 일치하지 않을 수 있습니다. 분석 절차와 예시는 이 프로젝트에서 작성했습니다.
