# Story 작업 컨텍스트

## 역할
이 폴더는 "Vibe Coders & Managers" 시나리오의 **전체 맥락**을 담는다.
노션 원본을 기반으로 "왜 이 제품이 필요한가"를 완결적으로 설명하는 것이 목표.
prototype/ 작업은 별도 프롬프트에서 이 story/를 참조하여 진행한다.

## 원칙
1. **노션 원본이 기반이다.** 모든 내용은 노션 페이지에서 출발한다.
2. **추가 내용은 PO 승인 후에만.** 노션에 없는 해석이나 분석을 추가하려면 반드시 허락을 받는다.
3. **Pitch 맥락을 유지한다.** 이 story는 Pitch 발표 시 "왜 이걸 만들었는가"를 설명하는 데 쓰인다.
4. **구현을 특정하지 않는다.** "뭐가 필요한가"만 정의. 구현 방식은 Maker에게 위임.

## 문서 구조
| 파일 | 역할 |
|------|------|
| narrative.md | 20개 고충 + 근본 원인 + 왜 지금 |
| scenarios.md | A~E 시나리오 정의 (필요 역량 정의) |
| personas-and-user-stories.md | 3 페르소나 + 27 유저 스토리 |
| org-storylines.md | 비개발/개발 조직 사례 스토리 |
| fragments-map.md | 화면 ↔ SOT fragment 매핑 |
| v2-feature-map.md | v2 기능 매핑 + 한국 시장 맥락 |
| design-decisions.md | 프로토타입 디자인 판단 |
| pitches/ | A~E Pitch 후보 초안 (5개) |
| technical-feasibility.md | Provider API·Claude Code 정책 기술 검증 |
| guide-integration.md | Cycle 3 유저가이드 + v2 시나리오 통합 그림 |

## 노션 원본 페이지
- [26.04 Story](https://www.notion.so/337a0be0969d8007ba70c490e18f373c) → narrative.md
- [26.04 Scenario](https://www.notion.so/337a0be0969d803db7fdd79ff4e632cd) → scenarios.md
- [유저 스토리](https://www.notion.so/333a0be0969d808c9612cfaaab0add79) → personas-and-user-stories.md
- [비개발 조직](https://www.notion.so/334a0be0969d80628144d2f7a8088b00) → org-storylines.md
- [개발 조직](https://www.notion.so/334a0be0969d800d816edfddf083a6a5) → org-storylines.md
- [부록](https://www.notion.so/337a0be0969d81f2a47ae06fb3283f07) → v2-feature-map.md

## 페르소나 (3그룹)
| 그룹 | 포함 | 핵심 키워드 |
|------|------|------------|
| A. 개인 바이브코더 | 시민개발자, 주니어, 파운더 | 만들기 |
| B. 전문 개발자 | 시니어, 프리랜서/에이전시 | 만들기 + 운영 + 최적화 |
| C. 조직 관리자 | EM, 팀 리드, CTO, CISO | 관리 + 통제 |

## 근본 원인
"바이브코딩은 해피패스만 만들어준다" — 모르면 요청하지 않고, 요청하지 않으면 생성되지 않는다 (→ 078, 079).

## 시나리오 그룹
| 그룹 | 테마 | 핵심 Fragment |
|------|------|--------------|
| A | 진입과 온보딩 | 071, 087, 088, 075, 090 |
| B | 비용과 플랜 | 073, 074, 021, 046, 076 |
| C | 보안과 거버넌스 | 077, 086, 063, 089, 045 |
| D | 조직 규칙과 도구 | 083, 082 |
| E | 가시성과 효과 측정 | 087 |
