# Prototype 작업 컨텍스트

## 역할
이 폴더는 "Vibe Coders & Managers" 시나리오의 **HTML/CSS 정적 목업**을 구현하는 공간이다.
Pitch 발표에서 "이런 화면이 필요하다"를 보여주는 것이 목표.

## 기술 컨벤션

### 스택
- **Tailwind CSS CDN**: `<script src="https://cdn.tailwindcss.com"></script>`
- **빌드 없음**: 모든 HTML 파일은 브라우저에서 직접 열 수 있어야 함
- **한국어 UI**: 메뉴, 라벨, 플레이스홀더 데이터 모두 한국어

### 공통 레이아웃
모든 화면은 동일한 플랫폼 셸을 공유:
- **탑 네비**: 로고 + "Letsur Platform" + Space 선택 (Acme Corp) + 사용자 메뉴
- **사이드바**: Dashboard / AI Gateway (Assets, Keys, Usage) / Security / Settings
- **콘텐츠**: 시나리오별 메인 화면
- **Breadcrumb**: Home > 시나리오 그룹 > 화면명

### 데이터
- 모두 하드코딩 플레이스홀더
- 이름: "김개발", "박영업", "이매니저" 등 한국어 B2B 맥락
- 금액: "$42.50", "₩58,000" 등 현실적 수치
- 조직: "Acme Corp" (Space 이름)

### 차트
- CSS-only 바 차트 (div + width percentage)
- 인라인 SVG (간단한 라인/도넛)
- 복잡한 차트 라이브러리 사용 금지

### 색상 시스템
- Primary: `#2563EB` (blue-600) — 주요 액션, 활성 상태
- Success: `#16A34A` (green-600) — 정상, 완료
- Warning: `#F59E0B` (amber-500) — 주의, 임계값 접근
- Danger: `#DC2626` (red-600) — 에러, 초과
- Neutral: `#6B7280` (gray-500) — 비활성, 보조 텍스트
- Background: `#F9FAFB` (gray-50) — 페이지 배경
- Surface: `#FFFFFF` — 카드, 패널 배경

### 네비게이션
- `index.html`: 전체 화면 갤러리 (시나리오별 그룹)
- 각 화면 하단: Previous / Next 링크 (같은 시나리오 그룹 내)
- Breadcrumb으로 현재 위치 표시

## 화면 목록 (17개)

### A. 진입과 온보딩
- `A-onboarding/A1-install-guide.html` — 설치 단계별 위저드
- `A-onboarding/A2-first-success.html` — 첫 성공 레시피 카드
- `A-onboarding/A3-pilot-dashboard.html` — 파일럿 프로그램 대시보드

### B. 비용과 플랜
- `B-cost-plan/B1-personal-usage.html` — 개인 사용량 실시간 조회
- `B-cost-plan/B2-plan-recommend.html` — 사용 패턴 기반 플랜 추천
- `B-cost-plan/B3-team-budget.html` — 팀 예산 대시보드 + 한도 설정
- `B-cost-plan/B4-tool-visibility.html` — 도구별 사용량 가시성

### C. 보안과 거버넌스
- `C-security/C1-org-path.html` — 조직 경로 vs 개인 구독 비교
- `C-security/C2-data-filter.html` — 민감 정보 필터링 설정
- `C-security/C3-staged-governance.html` — 단계적 거버넌스 티어
- `C-security/C4-key-context.html` — 키 맥락 추적 + 만료 관리
- `C-security/C5-audit-compliance.html` — 감사 로그 + 컴플라이언스

### D. 조직 규칙과 도구
- `D-org-rules/D1-policy-auto.html` — 보안 정책 자동 적용
- `D-org-rules/D2-prompt-registry.html` — 프롬프트 Registry
- `D-org-rules/D3-tool-policy.html` — 도구별 정책 적용

### E. 가시성과 효과 측정
- `E-visibility/E1-roi-report.html` — ROI 리포트
- `E-visibility/E2-leaderboard.html` — 사용량 리더보드

## Story 참조 (반드시 읽을 것)

화면 수정/추가 전에 story/ 폴더를 읽고 맥락을 파악한다:
- `../story/narrative.md` — 20개 고충 전문 + 근본 원인 (화면의 "왜")
- `../story/scenarios.md` — A~E 시나리오 정의 (화면이 충족해야 할 "필요 역량")
- `../story/personas-and-user-stories.md` — 3 페르소나 + 27 유저 스토리 (화면의 사용자)
- `../story/design-decisions.md` — 레이아웃/UI 판단 근거
- `../story/fragments-map.md` — 화면 ↔ SOT Fragment 매핑
- `../story/technical-feasibility.md` — Provider API·Claude Code 정책 기술 검증 결과

## 기술 검증 결과 (technical-feasibility.md 참조)

| 화면 | 기술 가능 여부 | 비고 |
|------|--------------|------|
| B2 | **가능** (조건부) | Provider Usage API 존재. 단, 플랜 티어 자동 감지 불가 → "현재 플랜 선택" UI 필요 |
| D3 | **가능** | Claude Code Server-managed settings (Public Beta)로 정책 push 실현 가능 |
| B4 | **부분 가능** | Gateway 트래픽 + Claude Code Analytics API. 실시간은 CCR 프록시 |
| C5 | **부분 가능** | Langfuse 로그 존재. AI 기본법 보관 범위 미확정 |
| C2 | **UI만 가능** | DLP 파이프라인 미구축 (Pitch Not Doing) |

## 알려진 수정 필요 사항

이전 세션 검토 결과, 5개 화면이 story와 불일치:

| 화면 | 문제 | 참조 |
|------|------|------|
| B2 | "자동 분석" 신뢰성 표현 부족 — Fragment 074 핵심("플랜 최적화는 사람이 할 수 있는 수준을 넘었다") 미반영. Provider 플랜 한계 보완 경로 없음. **기술 검증: Provider API 존재하나 플랜 티어 자동 감지 불가 → "현재 플랜" 선택 드롭다운 추가 필요** | scenarios.md B2, technical-feasibility.md |
| C3 | "과잉 거버넌스" 경고 누락 — Fragment 086("거버넌스가 과하면 아무도 안 쓴다")의 역방향 표현이 없음. 현재 티어 선택만 있고 위험 경고 없음 | narrative.md #14 |
| C5 | Shadow AI 연결 약함 — Fragment 077과의 연결이 단순 체크리스트 수준. AI 기본법 구체적 조항 미반영. **기술 검증: "운영 기록" 범위 미확정 → "규제 요건 검토 중" 표시 필요** | v2-feature-map.md 한국 시장, technical-feasibility.md |
| D3 | 정책 "배포 경로" 흐름 부족 — 중앙→도구 push 경로가 불명확. **기술 검증: Server-managed settings로 해결됨. 배포 경로를 구체화 가능 (Admin Console → 자동 fetch)** | scenarios.md D3, technical-feasibility.md |
| E1 | 절감액 계산 근거 미명시 — "시간 절감 × 인건비" 공식이 화면에 보이지 않음 | narrative.md #17 |

## 전체 17개 화면 상태

- 12개: Story와 일치 (OK)
- 5개: 수정 필요 (위 테이블)
- 공통 레이아웃(topnav, sidebar, breadcrumb, page-nav): 완성됨
