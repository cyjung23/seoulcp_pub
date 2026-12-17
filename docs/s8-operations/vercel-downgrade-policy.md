# Vercel Pro → Hobby 다운그레이드 정책

**작성일**: 2026-12-17 (OPS-003/006 교훈 반영)
**적용 범위**: seoulcp 프로젝트

## 핵심 원칙

### 1. 다운그레이드는 즉시 적용 (결제 주기 종료 시 아님)

Vercel Pro → Hobby 다운그레이드는 **즉시 적용**되며 미사용 기간은 프로레이션 환불됨. 과거 "결제 주기 종료 시 전환" 가정은 틀렸음.

출처: https://community.vercel.com/t/my-pro-plan-downgrade/11440

### 2. Hobby는 Rolling 30-Day Window

Hobby 플랜은 **최근 30일 누적 사용량**으로 한도 판정. Pro 기간 중의 사용량도 포함됨.

**결과**: 다운그레이드 직전 30일 내에 봇 공격·트래픽 급증이 있었다면, 다운그레이드 직후 Pause 발생.

### 3. 안전 기준: 마지막 공격일 + 30일 + 평일 버퍼

최근 봇 공격이 rolling window에서 완전히 빠진 후 다운그레이드.

**계산**: `마지막 공격 종료일 + 30일 + 1~3일 평일 버퍼`

## 공격 이력 테이블

| 사건 | 공격 종료일 | Rolling window 종료 |
|---|---|---|
| OPS-002 중국 봇 | 2026-11-12 | 2026-12-12 |
| OPS-004 claudebot 1차 | 2026-11-20 | 2026-12-20 |
| oai-searchbot 차단 | 2026-11-28 | 2026-12-28 |
| OPS-005 claudebot 2차 | 2026-12-07 | 2027-01-06 |
| **OPS-006 oai-searchbot 재공격** | **2026-12-17** | **2027-01-16** |

**현재 기준 다운그레이드 D-day**: 2027-01-19 (월, 평일 버퍼 포함)

## D-2 체크리스트 (다운그레이드 2일 전)

- [ ] Vercel Firewall Rules 활성 **3개 이하** 확인 (Hobby 한도)
- [ ] Block AI crawlers 토글 ON 확인
- [ ] Bot Management AI Bots: Deny 확인
- [ ] 최근 7일 신규 봇 공격 없음 확인 (Firewall Overview "Past 7 Days")
- [ ] Supabase Success Rate 95%+ 지속 확인
- [ ] 신규 공격 발생 시 → D-day 재조정 (`공격 종료일 + 30일 + 평일 버퍼`)

## D-day 실행 절차

1. **오전 10~11시 KST** 실행 (이상 발생 시 대응 시간 확보)
2. Vercel Dashboard → Settings → Billing → Plan → Downgrade to Hobby
3. 다운그레이드 직후 Firewall → Rules에서 모든 활성 규칙 **토글 ON 재확인** (자동 비활성화 발생 시 즉시 ON 복구)
4. 30분 모니터링: Deployments 페이지에서 "Paused" 상태 발생 여부
5. 24시간 집중 모니터링: Supabase Success Rate, Firewall 차단 수치

## 롤백 기준 (Pro 재업그레이드)

다음 중 하나라도 발생 시 즉시 Pro 재업그레이드:

- Deployments Paused 상태 발생
- Supabase Unhealthy
- Firewall Rules 자동 비활성화 발생 후 복구해도 재발
- 신규 봇 공격 발생

## 운영 실수 재발 방지

OPS-003(2026-11-13) 당시 "12-10경 다운그레이드" 결정이 잘못된 전제(결제 주기 종료 시 전환) + rolling window 미인지로 2일 다운 유발. OPS-006(2026-12-16)은 Custom Rules 자동 비활성화로 oai-searchbot 재공격 유발.

**원칙**:
- 날짜 기반이 아닌 **사용량·공격 이력 기반**으로 결정
- 공식 문서 확인 없는 추측 금지
- 다운그레이드 후 24~48h 집중 모니터링 필수

## 관련 문서

- `vercel-firewall-rules-policy.md`
- `incidents/incident-003-vercel-hobby-limit-2026-11.md`
- `incidents/incident-006-ai-crawler-rule-disabled-2026-12.md`
