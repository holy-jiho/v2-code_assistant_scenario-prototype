# 기술 실현 가능성 리서치

> 조사일: 2026-04-06
> 목적: 프로토타입 화면이 보여주는 기능이 실제로 구현 가능한지 검증

---

## 요약

| 영역 | 결론 | 비고 |
|------|------|------|
| Provider Usage API (B2) | **가능** | Anthropic·OpenAI·Cursor 모두 Usage/Cost API 제공 |
| Claude Code 정책 push (D3) | **가능** | Server-managed settings (Public Beta) 이미 존재 |
| Per-user 사용량 추적 (B1, E2) | **가능** | Anthropic Claude Code Analytics API, OpenAI user_id 지원 |
| 팀 예산/한도 (B3) | **가능** | Gateway DynamoDB 집계 + Provider API 보완 |
| 도구별 가시성 (B4) | **부분 가능** | Gateway 경유만 가능. Claude Code는 CCR 프록시 또는 Claude Code Analytics API로 우회 |
| PII 필터링 (C2) | **UI만 가능** | 실제 DLP 파이프라인 미구축. Pitch에서도 Not Doing |
| 감사 로그 (C5) | **부분 가능** | Langfuse 로그 존재. 5년 보관·AI 기본법 범위는 미확정 |
| 키 관리 (C4) | **가능** | Cycle 3 Pitch 2 설계 + Provider별 키 라이프사이클 |
| 플랜 티어 감지 (B2) | **불가** | 어떤 Provider도 플랜 정보를 API로 노출하지 않음 |

---

## 1. Provider Usage/Cost API

### Anthropic

| 항목 | 내용 |
|------|------|
| Usage API | `/v1/organizations/usage_report/messages` — 토큰, 모델, 워크스페이스, 키별 |
| Cost API | `/v1/organizations/cost_report` — 일별 USD |
| Claude Code 전용 | `/v1/organizations/usage_report/claude_code` — 사용자별 비용·생산성 |
| 인증 | Admin API key (`sk-ant-admin...`), 조직 관리자만 발급 가능 |
| 데이터 지연 | ~5분 |
| 시간 단위 | 1분 / 1시간 / 1일 버킷 |
| 플랜 정보 | **미제공** — `/v1/organizations/me`는 org 이름·ID만 반환 |

**프로토타입 영향**: B2 화면에서 "현재 API 사용량 기반 Max 전환 추천"은 가능. 단, "현재 어떤 플랜인지" 자동 감지는 불가 → 사용자 입력 또는 관리자 설정 필요.

출처: [Anthropic Usage and Cost API](https://platform.claude.com/docs/en/build-with-claude/usage-cost-api), [Admin API](https://platform.claude.com/docs/en/build-with-claude/administration-api)

### OpenAI

| 항목 | 내용 |
|------|------|
| Usage API | `/v1/organization/usage/completions` 등 7개 엔드포인트 |
| Cost API | `/v1/organization/costs` — 일별 USD |
| Per-user | `user_id` dimension으로 그룹핑/필터링 네이티브 지원 |
| 인증 | Admin API key |
| 시간 단위 | 1분 / 1시간 / 1일 |
| 플랜 정보 | **미제공** — 구독 엔드포인트 deprecated |

출처: [OpenAI Usage API](https://platform.openai.com/docs/api-reference/)

### Google (Vertex AI / Gemini)

| 항목 | 내용 |
|------|------|
| 단일 Usage API | **없음** — Cloud Monitoring + BigQuery Export 조합 필요 |
| 비용 | BigQuery billing export (SKU 레벨) |
| Per-user | IAM principal로 간접 추적 (네이티브 아님) |
| 인증 | Service Account + IAM 역할 |

**프로토타입 영향**: Google은 통합 난이도가 높음. "Connect Tool" 시 별도 설정 안내 필요.

### Cursor

| 항목 | 내용 |
|------|------|
| Spend API | `POST /teams/spend` — 멤버별 사용액 (cents) |
| Usage Events | `POST /teams/usage-events` — 개별 호출 (모델, 토큰, 비용) |
| Daily Usage | `POST /teams/daily-usage-data` — 일별 집계 |
| Per-user | 네이티브 (이름, 이메일, 역할 포함) |
| 인증 | Team admin API key |
| 플랜 정보 | **미제공** — 대시보드에서만 확인 |

출처: [Cursor Admin API](https://cursor.com/docs/account/teams/admin-api), [Analytics API](https://cursor.com/docs/account/teams/analytics-api)

### GitHub Copilot

| 항목 | 내용 |
|------|------|
| Metrics API | `GET /orgs/{org}/copilot/metrics/reports/users-1-day` (GA, 2026.02) |
| Per-user | 개인별 일별/28일 리포트 |
| Per-model | 모델명 포함 |
| 비용 | **미제공** |
| 토큰 | **미제공** |
| 인증 | OAuth/PAT + `read:org` scope |
| 데이터 보관 | 최대 100일 |

출처: [Copilot Usage Metrics](https://docs.github.com/en/copilot/concepts/copilot-usage-metrics/copilot-metrics)

### 통합 가능성 요약

| 기능 | 실현 가능성 | 비고 |
|------|------------|------|
| 통합 토큰 추적 | 높음 | Anthropic, OpenAI, Cursor 제공. Google은 Cloud Monitoring. Copilot 미제공 |
| 통합 비용 추적 | 중-높음 | Anthropic(USD), OpenAI(USD), Cursor(cents). Google은 BigQuery. Copilot 미제공 |
| Per-user 귀속 | 중간 | OpenAI 네이티브 `user_id`, Anthropic은 키 매핑 또는 Claude Code Analytics, Cursor 네이티브, Copilot 리포트 제공 |
| 플랜/티어 감지 | **낮음** | 어떤 Provider도 API로 노출 안 함 → 관리자 수동 설정 필요 |
| 실시간 모니터링 | 중간 | Anthropic/OpenAI 1분 버킷, Google 준실시간, Cursor/Copilot 일별 |

---

## 2. Claude Code 정책 배포 (D3)

### 핵심 발견: Server-managed Settings (Public Beta)

Claude Code는 이미 **외부 정책 push를 지원**한다.

| 배포 방식 | 지원 | 설명 |
|----------|------|------|
| **Server-managed settings** | **Yes** (Public Beta) | Claude.ai Admin Console에서 설정 → Claude Code가 자동 fetch (1시간 폴링) |
| **MDM (Jamf, Kandji, Intune)** | **Yes** | macOS plist / Windows registry로 배포 |
| **파일 기반** | **Yes** | `/Library/Application Support/ClaudeCode/managed-settings.json` (macOS) |
| **Drop-in 디렉토리** | **Yes** | `managed-settings.d/*.json`으로 팀별 정책 분리 가능 |
| **Git 기반** | **Yes** | `.claude/settings.json` 커밋으로 프로젝트별 공유 |
| **MCP 기반** | No | 미지원 (커뮤니티 feature request 존재: #7992) |

### Server-managed Settings 상세

**동작 방식:**
1. 관리자가 Claude.ai Admin Console에서 JSON 설정 작성
2. Claude Code 클라이언트가 시작 시 `api.anthropic.com`에서 fetch
3. 1시간마다 자동 폴링
4. 로컬 캐시 → 오프라인 시에도 최근 설정 적용

**적용 가능 설정:**
- Permissions (allow/deny rules) — 사용자가 재정의 불가
- Hooks (pre/post execution)
- 환경 변수
- Sandbox 설정 (파일시스템/네트워크 격리)
- 사용 가능 모델 제한 (`availableModels`)
- 위험 모드 차단 (`disableBypassPermissionsMode`, `disableAutoMode`)
- MCP 서버 제한 (`allowManagedMcpServersOnly`)
- 조직 공지 (`companyAnnouncements`)

**제약:**
- 조직 내 모든 사용자에게 동일 적용 (그룹별 분리 불가)
- MCP 서버 설정은 `managed-mcp.json`으로 별도 배포 필요
- 서드파티 Provider 사용 시 (Bedrock, Vertex AI) 미작동
- 첫 실행 시 캐시 없으면 짧은 미적용 구간 (→ `forceRemoteSettingsRefresh: true`로 해결)

출처: [Server-managed settings](https://code.claude.com/docs/en/server-managed-settings), [Claude Code settings](https://code.claude.com/docs/en/settings)

### Hooks 시스템 (정책 강제 수단)

29개 이벤트 × 4개 Hook 타입:

| Hook 타입 | 설명 |
|----------|------|
| Command | 셸 명령 실행 |
| HTTP | JSON POST 전송 |
| Prompt | Claude에게 평가 요청 |
| Agent | 서브에이전트 생성 |

**정책 강제에 활용 가능한 주요 이벤트:**
- `PreToolUse` — 도구 호출 전 allow/deny/ask 판정
- `PostToolUse` — 실행 후 컨텍스트 추가
- `PermissionRequest` — 권한 대화 자동 처리

**조직 잠금:**
- `allowManagedHooksOnly: true` → 사용자·프로젝트 Hook 전부 차단, 관리자 Hook만 실행
- `allowedHttpHookUrls` → HTTP Hook 대상 URL 제한

출처: [Hooks reference](https://code.claude.com/docs/en/hooks)

### 프로토타입 D3에 미치는 영향

**기존 Rabbit Hole "Claude Code가 외부 정책 서버를 지원하는가?"의 답: Yes.**

D3 화면 수정 방향:
- "Push Policy" 버튼은 유효함 — Server-managed settings로 실현 가능
- 설정 항목: 허용 디렉토리, 차단 명령, 세션 비용 한도 → 모두 managed settings로 배포 가능
- 단기(Claude Code) / 중장기(멀티도구) 구분 → 단기는 해결됨. 멀티도구는 각 도구별 정책 경로 별도

---

## 3. 화면별 실현 가능성 최종 판정

### 그대로 만들어도 되는 화면 (15개)

| 화면 | 근거 |
|------|------|
| A1~A3 | 온보딩 UI — 기술 의존 없음 |
| B1 | Anthropic/OpenAI Usage API로 실시간 조회 가능 |
| B2 | Usage API 데이터 기반 추천 가능. **단, 플랜 티어 자동 감지 불가 → 사용자 입력 필요** |
| B3 | Gateway 집계 + Provider API 보완 |
| B4 | Gateway 경유 트래픽 가시성 확보. Claude Code는 Analytics API로 보완 |
| C1 | 비교 UI — 기술 의존 없음 |
| C2 | 필터링 설정 UI (실제 DLP는 Not Doing이므로 UI만으로 충분) |
| C3 | 거버넌스 티어 UI — 기술 의존 없음 |
| C4 | Cycle 3 Pitch 2 키 라이프사이클 설계 기반 |
| C5 | Langfuse 로그 기반. AI 기본법 범위는 "검토 중" 표시 |
| D1 | Gateway 정책 자동 적용 — 기존 기능 |
| D2 | 프롬프트 Registry UI — 기술 의존 없음 |
| D3 | **Server-managed settings로 실현 가능** |
| E1 | B1+B3 데이터 집계 기반 |
| E2 | Claude Code Analytics API로 per-user 데이터 확보 가능 |

### 프로토타입에 조건부 표현이 필요한 것 (2개)

| 화면 | 조건 |
|------|------|
| B2 | "현재 플랜" 자동 감지 불가 → "현재 플랜 선택" 드롭다운 또는 관리자 설정 전제 |
| C5 | AI 기본법 "운영 기록" 정확한 범위 미확정 → "규제 요건 검토 중" 표시 |

---

## 4. Pitch Rabbit Holes 해소 상태

| Rabbit Hole | 상태 | 결과 |
|-------------|------|------|
| B2 "Provider별 API 수집이 전제 조건인가?" | **해소** | Anthropic·OpenAI·Cursor 모두 API 제공. Google만 복잡. 전제 조건 충족 |
| B4 "Claude Code /messages를 Gateway가 볼 수 있는가?" | **부분 해소** | Claude Code Analytics API로 사용자별 데이터 확보 가능. 실시간은 CCR 프록시 필요 |
| C5 "운영 기록 5년 보관 범위?" | **미해소** | 법적 해석 필요 — 기술 리서치 범위 밖 |
| D3 "Claude Code가 외부 정책 서버를 지원하는가?" | **해소** | Server-managed settings (Public Beta) 존재. MDM/파일 기반도 가능 |
| D1-D3 경계 "보안 정책과 도구 정책은 같은가?" | **부분 해소** | Claude Code managed settings가 보안+도구 정책 모두 포함. Gateway 정책(D1)과 Claude Code 정책(D3)은 배포 경로가 다름 |
