# OPS-006: Block AI crawlers 비활성화 → oai-searchbot 재공격

## 사건 개요
- **발견**: 2026-12-17 07:29 KST (GitHub Actions DB Backup 실패 알림)
- **실제 영향 기간**: 2026-12-16 21:00 ~ 2026-12-17 09:00 KST
- **분류**: 운영 사고 (방어 설정 공백)

## 직접 원인
Vercel Firewall Rule `Block AI crawlers` 토글 OFF 상태 → oai-searchbot 6,700건/24h 통과 → Supabase Nano 과부하.

## 근본 원인 (가설)
2026-12-11 Hobby 다운그레이드 시 Vercel이 Custom Rules 한도(3개) 초과분 1개를 자동 비활성화한 것으로 추정. Audit Log 7일 창에서 비활성화 이벤트 미발견 (창 밖 또는 시스템 자동 조작은 로그 안 남을 수 있음).

## 피해
- Supabase Success Rate: 100% → 85.1%
- Postgres Errors: 182건
- API Gateway Errors: 4,245건
- DB Backup workflow 실패 (fa3ed8c)
- 사이트 다운 없음 (Pause 전에 발견)

## 조치 (2026-12-17)
1. Block AI crawlers 토글 ON 복구
2. Firewall Rules 통합: 중국 AS 3개 → `Challenge China ASN traffic` 1개 (`AS Number Is any of 135377, 4837, 4134`)
3. 활성 Custom Rules 4개 → 2개 (Hobby 3개 한도 여유 1개 확보)
4. Supabase Settings → Restart project
5. GitHub Actions DB Backup 재실행 → 성공
6. 복구 확인: Success Rate 95.1%, Rules 적중 정상

## 후속 작업
- ✅ 2026-12-18: 비활성 중국 AS 규칙 3개 삭제 완료
- 신규 정책 문서: vercel-firewall-rules-policy.md, vercel-downgrade-policy.md
- 다운그레이드 일정 재조정: **2027-01-19** (12-16 공격일 + 30일 + 평일 버퍼)

## 종결 (2026-12-18)
- 비활성 중국 AS 규칙 3개(UCLOUD HK, AS 4837, China Telecom) 삭제 + Publish 완료
- 통합 규칙 이름 변경: `Challenge China ASN traffic` → `Challenge abusive ASN traffic`, AS402944(Andelis, 추정) 추가 (별건: 2026-12-18 Andelis IP 205.164.33.131 대량 요청)
- 활성 Custom Rules 2개 유지: Challenge abusive ASN traffic, Block AI crawlers
- 관찰 결과 (Supabase 최근 24h): Success Rate 99.2%, Postgres Errors 0, 상태 Healthy (CPU 5%, Disk 4%)
- API Gateway Errors 1,346/175,053 (약 0.8%) — Andelis 봇 집중 시간대(09:00~13:30)와 일치, DB 영향 없음 (추정)
- 상태: OPS-006 종결
