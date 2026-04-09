# Fragment Map — 시나리오 ↔ SOT Fragment 매핑

> Fragment 원본: `letsur-platform-sot/02_fragments/` (PR #18에 071-090 포함)
> narrative.md와 scenarios.md에서 추출한 참조를 통합한다.

## 시나리오별 매핑

| 시나리오 | 상황 | Fragment | 핵심 메시지 |
|---------|------|----------|------------|
| A1 | 비개발자 인프라 장벽 | 071 | 진입 장벽의 실체는 AI 이해가 아니라 개발 인프라 접근 |
| A2 | 첫 성공 경험 부재 | 088, 087 | 첫 경험이 실패로 설계됨 / 두려움이 채택의 벽 |
| A3 | 매니저 도입 근거 부재 | 075, 090 | 개인 생산성 ≠ 조직 속도 / 혼란→표준화 성숙 단계 |
| B1 | 개인 비용 불투명 | 073 | 비용을 모르면 위축 또는 폭발 |
| B2 | 플랜 최적화 불가 | 074 | 플랜 최적화는 사람이 할 수 있는 수준을 넘었다 |
| B3 | 팀 예산/한도 | 021, 046 | 한도 = 신뢰 신호 / 도구 없이 수동 거버넌스 |
| B4 | 도구별 가시성 부재 | 076 | 멀티도구 FinOps 파편화 |
| C1 | Shadow AI | 077 | 98% 조직에서 비승인 AI 사용 |
| C2 | 입출력 민감 정보 | — | (fragment 미생성 — 입출력 보안) |
| C3 | 거버넌스 균형 | 086, 063 | 거버넌스 과잉이 진입 차단 / 조기 거버넌스는 비용 |
| C4 | 키 맥락 소멸 | 089, 045 | 키 맥락 소멸 → 삭제 불가 / 키 유출 시 혼란 |
| C5 | 감사/컴플라이언스 | 077 | Shadow AI + AI 기본법 규제 대응 |
| D1 | 정책 자동 적용 | 083 | 코드 변경 없이 해결 가능한데 방치됨 |
| D2 | 프롬프트 Registry | 082 | 도메인 지식이 프롬프트에 하드코딩 |
| D3 | 도구별 정책 | — | (fragment 미생성 — 도구별 정책) |
| E1 | ROI 리포트 | — | (fragment 미생성 — ROI 리포팅) |
| E2 | 리더보드/가시성 | 087 | 가시성과 감시 사이의 긴장 |

## 전체 Fragment 인덱스

narrative.md의 Fragments 참조 테이블에서 추출.

| # | slug | 역할 | 고충 # |
|---|------|------|--------|
| 021 | limits-as-trust-signal | 한도 = 신뢰 신호 | #14 보강 |
| 025 | lab-vs-enterprise-persona | 쓸 수 있는 것 vs 통제할 수 있는 것 | 배경 |
| 045 | davian-key-leak-and-provider-console-chaos | 키 유출 시 벌어지는 일 | #16 보강 |
| 046 | customers-build-governance-without-tools | 도구 없이 수동 거버넌스 | #14 보강 |
| 063 | premature-governance-is-cost | 조기 거버넌스는 비용 | — |
| 071 | nondev-barrier-is-infrastructure-not-ai | 인프라 장벽 | #1 |
| 072 | nondev-is-mainstream-now | 비개발자가 주류 | 배경 |
| 073 | cost-invisibility-chills-or-explodes | 비용 불투명 | #5 |
| 074 | plan-optimization-beyond-human | 플랜 최적화 불가 | #6 |
| 075 | individual-productivity-not-org-speed | 개인≠조직 속도 | #12 |
| 076 | multi-tool-finops-gap | 멀티도구 FinOps 파편화 | #13 |
| 077 | shadow-ai-makes-governance-mandatory | Shadow AI | #14 (부재 측) |
| 078 | vibe-coding-only-makes-happy-path | 근본 원인 | — |
| 079 | 76pct-structural-not-individual | 구조적 필연 | — |
| 080 | pilot-purgatory-97pct | 기술 절벽 정량 | #9 |
| 081 | same-scaffolding-rebuilt-every-time | 스캐폴딩 부재 | #4 |
| 082 | domain-knowledge-hardcoded-in-prompts | 도메인 지식 하드코딩 | #15 |
| 083 | fixable-without-code-change-but-neglected | 코드 변경 없이 해결 가능 | 왜 이 제품인가 |
| 084 | vibe-system-only-usable-by-builder | Builder만 쓸 수 있는 시스템 | #11 |
| 085 | depth-enough-width-missing | 깊이는 충분, 너비 부족 | 근본 원인 |
| 086 | over-governance-blocks-entry | 거버넌스 과잉 | #14 (과잉 측) |
| 087 | fear-blocks-adoption-not-just-skill | 두려움이 채택의 벽 | #3 |
| 088 | first-failure-not-first-success | 첫 실패 | #2 |
| 089 | cant-delete-keys-context-lost | 키 맥락 소멸 | #16 |
| 090 | org-maturity-stages-chaos-to-standard | 조직 성숙 단계 | 왜 이 제품인가 |

## Fragment 미생성 항목

> 고충 7(Time Limit), 8(모델/도구 선택), 10(신뢰), 17(ROI), 18(도입 딜레마), 19(온보딩 자동화), 20(플랜 판단 근거)은 fragment 미생성.
> 시나리오 C2(입출력 보안), D3(도구별 정책), E1(ROI 리포팅)도 fragment 미생성.
> 필요 시 /extract 스킬로 fragment화 가능.
