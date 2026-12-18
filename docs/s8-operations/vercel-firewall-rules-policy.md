# Vercel Firewall Rules 운영 정책

**작성일**: 2026-12-17 (OPS-006 교훈 반영)
**최종 갱신**: 2026-12-18 (규칙명 변경·AS402944 추가, OPS-006 구 규칙 3개 삭제 완료)
**적용 범위**: seoulcp 프로젝트 Vercel Firewall

## 플랜별 Custom Rules 한도 (Vercel 공식)

| 항목 | Hobby | Pro |
|---|---|---|
| Custom Firewall Rules | **3개** | 40개 |
| IP Blocking | 10개 | 40개 |
| IP Bypass Rules | 0개 | 10개 |

출처: https://vercel.com/docs/vercel-firewall/vercel-waf/usage-and-pricing

## 현재 활성 규칙 (2개)

1. **Challenge abusive ASN traffic** (Challenge) — 2026-12-18 이름 변경 (구 Challenge China ASN traffic)
   - Condition: `AS Number Is any of 135377, 4837, 4134, 402944`
   - 대상: UCLOUD HK, China Unicom, China Telecom, Andelis (AS402944, 2026-12-18 추가)
   - 배경: OPS-002 (2026-11-10~12 중국 AS 봇 재공격). 2026-12-18 Andelis IP 205.164.33.131이 Allowed 20.4k 중 15.1k (Chrome 위장 UA) → AS 추가. ASN은 요청 수 일치 기반 추정

2. **Block AI crawlers** (Deny)
   - Condition: `User Agent Contains OAI-SearchBot OR ChatGPT-User OR GPTBot OR ClaudeBot OR anthropic-ai OR PerplexityBot OR Meta-ExternalAgent`
   - 배경: 2026-11-28 oai-searchbot 10K/day 차단 + 2026-12-07 claudebot 추가

## 주간 점검 체크리스트 (매주 월요일)

- [ ] Rules 목록 2개 전부 토글 ON 확인
- [ ] Bot Management → AI Bots: Deny 유지 확인
- [ ] Firewall → Overview "Past 7 Days": Challenged/Denied 수치 비정상 변화 없음
- [ ] Supabase 24h Total Requests: 평상시(~15K/일) 수준 유지
- [ ] Supabase Success Rate: 95%+ 유지

## 신규 규칙 추가 시 사전 확인

1. 현재 활성 규칙 수 확인 (`Custom Rules X active`)
2. Hobby 플랜 사용 중이면 **3개 이하 유지** 필수
3. 3개 초과 시: 기존 규칙 통합 (예: OR 조건 추가) 또는 Pro 유지
4. 추가 후 **Review Changes → Publish** 필수 (Draft 상태로 두지 말 것)

## 다운그레이드 전 사전 조치

Hobby로 다운그레이드 시 Vercel이 한도 초과 Custom Rules를 **자동 비활성화**할 가능성 있음 (OPS-006 근본 원인 가설).

**필수 사전 작업**:
1. 활성 Custom Rules를 **3개 이하로 축소**
2. 초과 규칙은 통합 또는 삭제
3. 다운그레이드 직후 Rules 화면에서 모든 활성 규칙 토글 ON 재확인
4. 다운그레이드 후 24~48시간 Supabase/Vercel 지표 집중 모니터링

## 관련 사건

- OPS-001 (2026-10-26~30): Vercel Hobby 한도 초과 사건
- OPS-002 (2026-11-10~12): 중국 AS 봇 공격
- OPS-003 (2026-11-13): Pro 전환
- OPS-004 (2026-11-19~20): claudebot 1차
- OPS-005 (2026-12-06~07): claudebot 2차
- OPS-006 (2026-12-16~17): Block AI crawlers 비활성화 → oai-searchbot 재공격
