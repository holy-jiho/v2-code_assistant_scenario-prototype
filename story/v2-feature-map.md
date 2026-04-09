# v2 기능 매핑 + 한국 시장 맥락

> 노션 원본: [부록 — v2 기능 매핑, 스케치 연결, 한국 시장 맥락](https://www.notion.so/337a0be0969d81f2a47ae06fb3283f07)
> PO 관점 해석 초안. 추후 별도 정리 예정.

---

## v2 Gateway 기능 매핑 (초안)

**지금 풀 수 있는 것**: A-1(첫 API), B-1(대시보드), B-3(키 분리), C-1(가시성), C-2(예산 한도), C-4(온보딩), C-6(프로젝트 비용)

**다음 Pitch 후보**: A-2(비용 경고), A-3a/3b(모델/플랜 비교), B-2(모델 스위칭), B-5(토큰 추적), B-6(키 로테이션), B-7(사용 제한 스위칭), C-7(플랜 자동 전환), C-8(결제 요청→승인), C-9(플랜 비용 효율), C-11(오프보딩), C-13(감사 추적), C-14(비상 해제)

**나중에**: A-4(기술 절벽), A-5(CLI/IDE 진입), A-6(보안 리뷰), B-4(BYOK), B-8(에이전트 권한), C-10(도구 전환), C-12(외주 접근)

---

## 원우님 3/27 스케치와의 연결

```
API로 시작 → Plan 구매 → 모델 스위칭 → 사용량 확인/비교 → 다른 도구 확장
```

| 여정 단계 | 대응 페인포인트 | 가장 관련 높은 그룹 |
|----------|---------------|-------------------|
| API로 시작 | API 키 관리 혼란, 대시보드 피로 | A (진입), B (관리) |
| Plan 구매 | 불투명한 과금, 예측 불가 비용, ⭐ 플랜 비교 | A (놀람), C (통제) |
| 모델 스위칭 | 도구별 다른 과금 단위, ⭐ 사용 제한 | B (최적화) |
| 사용량 확인 | 가시성 부재, 70% 낭비, ⭐ 기복 패턴 | B (분석), C (모니터링) |
| 다른 도구 확장 | 멀티 도구 관리 부재, 🔍 접근 해지 | B (일상), C (거버넌스) |

---

## 한국 시장 특수 맥락

### AI 기본법 (2026.01.22 시행)
- 고영향 AI 위험 평가 의무
- 운영 기록 5년 보관 의무
- 한국 AI 스타트업의 2%만 법 시행 전 준비 완료

### 삼성 ChatGPT 사건
- 2023년 직원이 20일 내 3건의 소스코드를 ChatGPT에 업로드
- 이후 자체 AI 코딩 에이전트 "Cline"을 내부망에서 구축
- SK텔레콤도 외부 도구 보안 우려 표명
- "외부 차단 → 자체 구축" 패턴이 한국 대기업에서 확산 중

### 개인정보보호법(PIPA)
- Cursor/Claude Code 사용 시 소스코드가 미국 서버로 전송 → 역외 이전 동의 필요
- 2026.04 Anthropic 소스코드 51만 줄 유출이 한국 보안 매체에 대대적 보도

---

## 시장 데이터 출처

**시장 리서치**: Panto AI Statistics, Market Clarity, Stack Overflow 2025 Survey, Hashnode, Second Talent, DX Survey, Builder.io, Sacra, TrueFoundry, Braintrust, Zylo, a16z, TechCrunch, Vantage

**보안 사례**: Legit Security (CamoLeak), Lakera, The Hacker News, Dark Reading, MintMCP, Kaspersky

**비용 사례**: Flexprice, Syntax.ai, HackerNews, Vantage

**한국 시장**: Cooley (AI Basic Act), KoreaTechDesk, ZDNet Korea, 보안뉴스, SK DEVOCEAN

**접근 관리**: Scalekit (오프보딩), Stitchflow (SCIM), Cursor Forum (감사 로그)

**렛서 내부**: R&D 프로토타입, 시장 가설, 로드맵 비전, Cycle 2 방향성, 플랫폼 사고, 현규님 단편선
