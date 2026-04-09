# Story — Vibe Coders & Managers

> 작성일: 2026-03-30 | 최종 수정: 2026-04-06
> 작성: PO파트 (송지호)
> 목적: v2 플랫폼이 풀어야 할 바이브코딩 사용자 문제 구체화 + Pitch 맥락 제공

## 이 폴더의 역할

이 story/는 프로토타입(prototype/)의 **"왜"**를 담는다.
- 왜 이 화면이 필요한가
- 왜 이 사용자가 이 문제를 겪는가
- 왜 지금 이 제품인가

노션 원본을 기반으로 작성하되, **이 폴더만 읽어도 전체 맥락을 파악할 수 있는 수준**을 목표로 한다.

## 문서 구조

| 문서 | 내용 | 노션 원본 |
|------|------|-----------|
| [narrative.md](narrative.md) | 20개 고충 전문 + 근본 원인 + "왜 지금" | [26.04 Story](https://www.notion.so/337a0be0969d8007ba70c490e18f373c) |
| [scenarios.md](scenarios.md) | A~E 시나리오 정의 + 방향 | [26.04 Scenario](https://www.notion.so/337a0be0969d803db7fdd79ff4e632cd) |
| [personas-and-user-stories.md](personas-and-user-stories.md) | 3 페르소나 그룹 + 27 유저 스토리 | [바이브코딩 사용자 시나리오 & 유저 스토리](https://www.notion.so/333a0be0969d808c9612cfaaab0add79) |
| [org-storylines.md](org-storylines.md) | 비개발/개발 조직 사례 스토리 | [비개발 조직](https://www.notion.so/334a0be0969d80628144d2f7a8088b00), [개발 조직](https://www.notion.so/334a0be0969d800d816edfddf083a6a5) |
| [fragments-map.md](fragments-map.md) | 화면 ↔ SOT Fragment 매핑 | narrative.md + scenarios.md에서 추출 |
| [v2-feature-map.md](v2-feature-map.md) | v2 기능 매핑 + 한국 시장 맥락 | [부록](https://www.notion.so/337a0be0969d81f2a47ae06fb3283f07) |
| [design-decisions.md](design-decisions.md) | 프로토타입 디자인 판단 기록 | (자체 생성) |
| [pitches/](pitches/) | A~E Pitch 후보 초안 (5개) | narrative + scenarios에서 도출 |
| [technical-feasibility.md](technical-feasibility.md) | Provider API·Claude Code 정책 기술 검증 | 웹 리서치 (2026-04-06) |
| [guide-integration.md](guide-integration.md) | Cycle 3 유저가이드 위에 v2 시나리오 통합 그림 | Cycle 3 Pitch + UGDP + scenarios.md |

## 읽는 순서

1. **narrative.md** — "무슨 문제인가" (고충 20개의 전체 그림)
2. **personas-and-user-stories.md** — "누가 겪는가" (3그룹 + 27스토리)
3. **scenarios.md** — "어떻게 풀 것인가" (A~E 시나리오)
4. **v2-feature-map.md** — "지금 뭘 할 수 있는가" (기능 매핑)

## 참조

- **SOT**: `../../letsur-platform-sot/` (PR #18에 fragments 071-090)
- **Notion 루트**: [Vibe Coders & Managers](https://www.notion.so/330a0be0969d800ea73be420c045e246)
- **Problem Board**: [Notion](https://www.notion.so/334a0be0969d80a388fcd3527f3f2f0b)
