# v2-scenario-prototype

## 프로젝트 목적
렛서 v2 플랫폼의 "Vibe Coders & Managers" 시나리오(A~E)를 HTML/CSS 프로토타입으로 구현한다.
Pitch 때 아이디어 + 구현체의 대략적인 생김새를 보여주는 것이 목표.

## 구조
- `story/` — Story 레이어. SOT(letsur-platform-sot) fragment 참조 + 디자인 판단 기록
- `prototype/` — Code 레이어. 17개 HTML/CSS 정적 화면

## Story 원본
시나리오/fragment/raw 자료는 `letsur-platform-sot`에 존재 (PR #18).
이 프로젝트의 story/는 참조만 한다 — 복제하지 않는다.

## 기술 컨벤션
- Tailwind CSS CDN (`<script src="https://cdn.tailwindcss.com">`) — 빌드 스텝 없음
- 데이터는 모두 하드코딩 플레이스홀더 (한국어 B2B 맥락)
- 차트는 CSS-only 또는 인라인 SVG
- 각 HTML 파일은 독립적으로 브라우저에서 열 수 있어야 함

## 화면 네이밍
`{시나리오번호}-{영문 slug}.html` (예: B1-personal-usage.html)

## 시나리오 목록
- A: 진입과 온보딩 (A1~A3)
- B: 비용과 플랜 (B1~B4)
- C: 보안과 거버넌스 (C1~C5)
- D: 조직 규칙과 도구 (D1~D3)
- E: 가시성과 효과 측정 (E1~E2)

## 관련 자료
- SOT: `../letsur-platform-sot/`
- Notion 시나리오: https://www.notion.so/337a0be0969d803db7fdd79ff4e632cd
- Notion 유저스토리: https://www.notion.so/333a0be0969d808c9612cfaaab0add79
- Problem Board: https://www.notion.so/334a0be0969d80a388fcd3527f3f2f0b
- PR #18: https://github.com/letsur-dev/letsur-platform-sot/pull/18
