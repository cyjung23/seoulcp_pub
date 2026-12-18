# S2-06: 버전별 변경 사항 (활성)

**최종 갱신:** 2026-12-18
**범위:** v2.18 (2026-04-19) ~ 현재
**아카이브:** [v2.0 ~ v2.17 보기](./s2-06-changelog-archive-v2.0-v2.17.md)
**전체 인덱스:** [버전 인덱스 보기](./s2-06-changelog-index.md)

---

## v2.42 (2026-12-18) — OPS-006 종결 + DEC-059 백업 위치 정정 + SEO-005 ID 중복 정리

### OPS-006 종결 + Firewall 규칙 정비 ✅
- 구 중국 AS 규칙 3개 삭제. 통합 규칙명 `Challenge China ASN traffic` → `Challenge abusive ASN traffic`
- AS402944(Andelis, 추정) 추가: IP 205.164.33.131이 Allowed 20.4k 중 15.1k (Chrome 위장 UA, 09:00~13:30)
- Supabase 최근 24h: Success Rate 99.2%, Postgres Errors 0, Healthy
- 상세: [incident-006](../s8-operations/incidents/incident-006-ai-crawler-rule-disabled-2026-12.md), [vercel-firewall-rules-policy.md](../s8-operations/vercel-firewall-rules-policy.md)

### DEC-059: DB 백업 위치 seoulcp(Private) 확정 ✅
- 실제 백업은 2026-04-07부터 `seoulcp/db-backup/`에 커밋 (246건). seoulcp_pub 노출 이력 없음
- README·s3-03·s1-03·s7-03·ai-onboarding·s5-06의 seoulcp_pub 기술 정정. 과거 changelog 기록은 당시 기록으로 보존
- 상세: ../s5-decisions/s5-07-dec055-064.md (DEC-059)

### SEO-005 ID 중복 정리 ✅
- Naver Analytics 설치(2026-04-01) → SEO-014 (s3-01·s3-09). SEO-005는 301 리다이렉트만 가리킴

### 재발 방지
- ai-pitfalls 실수 9에 사례 추가 (grep에 `-`로 시작하는 문구 전달 → invalid option)

## v2.41 (2026-12-18) — DATA-016 에스비피부과의원 홈페이지·영문명 정정

### DATA-016 (clinic 389 에스비피부과의원) ✅
- 요청: 병원 홈페이지 관리업체(헤리티지디엑스) 이메일 요청. 구 홈페이지 링크 정정
- clinics.website: http://www.ijinmi.co.kr/index.asp → https://www.sbskin.kr/ (신규 사이트의 병원명·전화·주소가 DB와 일치함을 확인)
- clinics.name_en: "에스비 Dermatology Clinic" → "SB Dermatology Clinic" (원장 승인, DATA-005 방향 C)
- 단일 컬럼이라 4언어 화면에 공통 반영 (ISR 최대 1시간)
- 상세: [clinic-389-sb-skin.md](../s8-operations/clinics/clinic-389-sb-skin.md)

## v2.40 (2026-12-17) — 문서 정합성 정리 (기획팀5.5 인수 첫 작업)

### DEC-058: 메인 도메인 seoulcp.com 유지 (DEC-056 번복) ✅
- seoulclinicpick.com 메인 전환 계획(DEC-056, 2026-10-14) 취소. SEO 개선 효과가 크지 않다고 판단
- SEO-012 → 🚫 취소. seoulclinicpick.com → seoulcp.com 301(SEO-005) 유지
- README·s7-03 인수인계서의 DEC-056 반대 방향 기술 오류 정정 (5곳)
- 상세: ../s5-decisions/s5-07-dec055-064.md (DEC-058)

### 터미널 제어문자(OSC 633) 오염 제거 ✅
- s4-06-summary-table.md, s2-06-changelog.md 1행에 VS Code 터미널 제어문자 혼입 → 제거
- 재발 방지: ai-pitfalls.md "실수 8" 등록

### 문서 중복·오류 정리 ✅
- PERF-001 ID 중복: 11-05 ISR 건 → PERF-003 (s4-06·changelog·s7-03·incident-002). 04-21 wiki 건은 PERF-001 유지
- MON-003 중복 행 통합 → ✅ 완료 (v2.21 실행 기록)
- DATA-014·v2.37 CASE-005 링크: 삭제된 cases/ → clinics/clinic-2840-kleam-myeongdong.md
- v2.39에 잘못 들어간 DATA-015 블록 → v2.38로 이동. OPS-006 다운그레이드 날짜 오기(12-17 → 12-11) 정정
- s5-06 DEC 요약표에 DEC-045~058 추가, DEC-057 결번 처리
- README·s7-03: "Codespace 하나" → 저장소별 Codespace 분리 운영으로 정정
- 미해결: WO-040 (Supabase explicit-grant, 마감 2026-10-30) 대응 여부 미확인 → 별도 확인
- 재발 방지: ai-pitfalls.md "실수 9" 등록

## v2.39 (2026-12-17)

### OPS-006: Block AI crawlers 비활성화 → oai-searchbot 재공격 ✅
- Vercel Firewall `Block AI crawlers` 규칙이 토글 OFF 상태에서 oai-searchbot 6.7K/24h 통과
- Supabase Success Rate 100%→85.1%, Postgres Errors 182건, DB Backup 실패 (fa3ed8c)
- 조치: 토글 ON 복구, Supabase Restart, 백업 재실행 성공
- 근본 원인(가설): 2026-12-11 Hobby 다운그레이드 시 Custom Rules 한도(3개) 초과분 자동 비활성화 추정
- 상세: ../s8-operations/incidents/incident-006-ai-crawler-rule-disabled-2026-12.md

### Firewall Rules 통합 ✅
- 중국 AS 3개 규칙 → `Challenge China ASN traffic` 1개로 통합 (`AS Number Is any of 135377, 4837, 4134`)
- 활성 Custom Rules: 4개 → 2개 (Hobby 3개 한도 여유 1개 확보)
- 2026-12-18 이후: 비활성 3개 규칙 삭제 예정

### 다운그레이드 일정 재조정 ✅
- 기존: 2027-01-07 (OPS-005 2026-12-07 기준)
- 변경: **2027-01-19 (월)** (OPS-006 2026-12-16 기준 rolling 30-day + 평일 버퍼)
- 상세: ../s8-operations/vercel-downgrade-policy.md

### 신규 정책 문서 ✅
- `s8-operations/vercel-firewall-rules-policy.md` — Hobby 3개 한도, 주간 점검
- `s8-operations/vercel-downgrade-policy.md` — Rolling window, D-day 절차


---

## v2.38 (2026-12-11) — DATA-015 참의원 바이오본드주사 신규 시술 등록

### DATA-015 (참의원 clinic 6, 신규 독점 시술) ✅
- 요청: 병원 측 직접 요청. 참의원 홈페이지(cclinic.kr/bio-bond-injection/) 신규 시술 반영. DATA-006(결절제거주사) 이후 2번째 참의원 독점 시술 등록.
- 시술 개요: 과증식된 섬유화 조직을 분해하는 비수술·비스테로이드 주사 시술. 얼굴·이중턱·이마·눈꺼풀 섬유화, 지방흡입·수술·시술 후 남은 섬유화 조직 개선. 5~10분, 마취·회복기간 불필요, 6~7일 간격 반복 시술.
- DB 반영:
  - standard_treatments INSERT 1건 — id 4dae0c2d-a54f-4804-9901-47edb8ba5253, 카테고리 부작용·교정, category_order 9, sort_order 12 (결절제거주사 11 다음). name_ko 바이오본드주사 / name_en Bio-Bond Injection / name_ja バイオボンド注射 / name_zh 生物键注射(임시).
  - treatments INSERT 1건 — id 894, standard_treatment_id FK 연결.
  - clinic_treatments INSERT 1건 — id 39196 (clinic_id 6, priority 12, price_krw NULL, price_note "상담 시 안내").
  - concerns INSERT 4건 — id 197 지방흡입 후 섬유화 / 198 얼굴 라인 섬유화 / 199 이마 섬유화 / 200 눈꺼풀 섬유화. 4개 언어 ko/en/ja/zh 전체 작성, concern_group 부작용·교정.
  - clinic_concerns INSERT 4건 — id 21623~21626 (clinic 6 ↔ 신규 4건, source bio-bond-injection-2026-12-17). 기존 3건(28 이중턱, 152 수술 후 유착, 177 섬유화 조직)은 이미 매핑되어 재사용.
  - treatment_concerns INSERT 7건 — treatment 894 ↔ concern (177, 152, 28, 197, 198, 199, 200). 기존 3 + 신규 4.
  - encyclopedia INSERT 1건 — id 167, slug bio-bond-injection, category treatment(CHECK 제약: treatment/device/surgery 중 하나). 4개 언어 title/summary/overview/mechanism/effects/duration/recovery/side_effects/price_range/target_audience 전체 작성. related_concerns ARRAY[177,152,28,197,198,199,200], search_keywords 12개.
  - encyclopedia_treatment_map INSERT 1건 — id bea51db8-3381-40a3-8b15-9d044dfd026c (match_type exact, confidence 1.0).
- 결정사항:
  - A-a: 결절제거주사와 동일 카테고리(부작용·교정) + sort_order 12.
  - B-a'(수정안): 기존 concerns 3건 재활용 + 신규 4건만 신설 (원안 B-a 6건 신설 → 중복 회피).
  - C-b: ja/zh 1차 번역 포함(zh 生物键注射 임시, 원장 확인 필요).
  - D-a: clinic_treatments.price_krw NULL (price_note "상담 시 안내").
  - E-a: encyclopedia 4언어 전체 본문 작성 (결절제거주사 165는 스켈레톤이지만 바이오본드는 완전 작성).
- 실행 중 발견 사항 (문서 저장소 운영 참고):
  - standard_treatments.category_order NOT NULL 컬럼 누락 발견(1차 INSERT 실패) → 부작용·교정 카테고리는 9 사용.
  - encyclopedia.category CHECK 제약 발견(treatment/device/surgery만 허용) → 부작용·교정이 아닌 treatment 사용. category_ko 필드와 혼동 주의.
  - treatment_concerns.treatment_id FK 대상은 clinic_treatments가 아닌 treatments 테이블(1차 INSERT 실패로 확정). DATA-006에서도 동일 구조였음을 재확인.
- 결절제거주사(DATA-006)와의 구분: 결절제거주사는 필러·부스터 결절·흉살 대상, 바이오본드주사는 과증식된 섬유화 조직 대상. 1차 소스에서 명확히 분리된 시술.
- 상세: [clinic-6-cham.md](../s8-operations/clinics/clinic-6-cham.md)

## v2.37 (2026-11-13) — PERF-003 ISR 상향 + OPS-002 중국 AS 봇 재공격 대응 + OPS-003 Vercel Pro 전환 + CASE-005 클림의원 명동점 정정

### PERF-003 (구 PERF-001, 성능 개선, 2026-11-05) ✅
- `src/app/[locale]/clinics/[id]/page.tsx` ISR `revalidate` 60초 → 3600초(1시간) 상향. Supabase "Disk IO Budget 소진 임박" 경고(2026-11-05) 1차 대응. 2,700+ clinic × 4개 언어 ISR 재생성으로 IO 과부하 완화 목적.
- commit `4cd3777` (seoulcp main). 다른 페이지(wiki, home, clinics 목록)는 기존 3600~21600초 유지, search만 60초 유지.
- 결과: 5일 후(11-10) Disk IO 경고 재발하여 부분 효과만 확인. 근본 원인은 OPS-002(봇 재공격)로 판명.

### OPS-002 (중국 AS 봇 재공격, 2026-11-10 ~ 11-12) ✅
- 증상: Supabase STATUS Unhealthy, API Gateway Success Rate 98.3% → 15.2% 폭락, Vercel Functions Timeout 9%.
- 원인: 중국계 클라우드 3사 (UCLOUD HK AS 135377 / China Unicom AS 4837 / China Telecom AS 4134) 봇 집중 공격.
- 조치: Vercel Firewall에 Challenge 규칙 3개 신설 (AS 단위). Challenge 선택 근거는 중국어 페이지 유지 정책과 양립 (실사용자는 JS 챌린지 통과, 봇만 차단).
- 결과: Supabase 자체 회복(Restart 불필요). 조치 후 1시간 내 Success Rate 15.2% → 100%.
- 상세: [incidents/incident-002-china-bot-reattack-2026-11.md](../s8-operations/incidents/incident-002-china-bot-reattack-2026-11.md)

### OPS-003 (Vercel Hobby 한도 초과 → Pro 전환, 2026-11-13) ✅
- 증상: seoulcp.com "This deployment is temporarily paused" 전면 접속 불가.
- 원인: OPS-002 봇 공격 후폭풍으로 Vercel Hobby Fluid Provisioned Memory 월간 한도 초과. 12-13까지 자동 Paused 상태.
- 조치: Vercel Pro 업그레이드 ($20/월). Spend Management Budget $20 + Pause On + Alert 50%/75%/100% 자동 설정. 과금 100% 차단 안전장치 확보.
- 다운그레이드 예정: 2026-12-10경 Hobby 복귀 (평시 트래픽 20~30명/일 기준 Hobby 충분).
- 상세: [incidents/incident-003-vercel-hobby-limit-2026-11.md](../s8-operations/incidents/incident-003-vercel-hobby-limit-2026-11.md)

### DATA-014 (CASE-005, 2026-11-13) ✅
- 요청자: VENTRIX Co. (ventrixcorp@gmail.com), 2026-11-13 처리.
- `clinics` UPDATE (id 2840, 클림의원 명동점): name_ko "클림의원명동점" → "클림의원 명동점" (띄어쓰기 정정, 홍대점 표기와 일관화), name_en "클림 Clinic명동점" → "Kleam Clinic Myeongdong" (네트워크 공식 영문 표기, clinic 32 홍대점 "Kleam Clinic Hongdae"와 일관), phone NULL → "02-773-5786", operating_hours NULL → "월~금 09:30~20:30, 토·일 09:00~18:00". name_en_source="official_request_2026-11-13".
- 접근: clinic_id 유지, 요청 항목만 독립 정정 (DATA-005 정책). 클림 네트워크 홍대점(clinic 32)과 FK/연계 없이 독립 관리 (CASE-003 셀린 선례).
- clinics 테이블 name_ja·name_zh 컬럼 부재 재확인 (CASE-004에서도 동일).
- 상세: [clinics/clinic-2840-kleam-myeongdong.md](../s8-operations/clinics/clinic-2840-kleam-myeongdong.md)

### FIX-004 (ja/zh name_en 폴백 전역 버그, 📋 대기)
- v2.36 등록, 미착수 상태 유지. 수정 대상 `src/app/[locale]/clinics/[id]/page.tsx` locale별 컬럼 선택 로직 (FIX-003 동종 버그).

---

## v2.36 (2026-11-03) — CASE-003 셀린의원 홍대점 신규 등록 + CASE-004 닥터파마니의원 전환 + FIX-004 + OPS-001

### DATA-010 (CASE-003, 신규 등록) — 셀린의원 홍대점 (clinic_id 2899)
- 요청자: 셀린의원 홍대점 운영사. 2026-10-30 처리.
- `clinics` INSERT 1건 (id 2899): 서울특별시 마포구 양화로 162, 좋은사람들빌딩 15층 / 1800-6156 / https://hongdae.cellinclinic.com / 평일 10:00~20:00, 토·일·공휴일 10:00~17:00 / 한국어·영어·일본어·중국어 / 좌표 37.556431, 126.9238845 (modoodoc hospital/86419 기반).
- `standard_treatments` INSERT 2건: 볼뉴머(`041bec93-7311-4883-afb6-71cf3e569b9e`, 리프팅 시술, sort_order 16) / 색소치료(`174317f1-0256-48d5-b2ec-cd3c0ac02a95`, 피부질환, sort_order 6). name_ja·name_zh 포함(볼뉴머 "沃纽美" 간체 정정 포함).
- `clinic_treatments` INSERT 18건 (id 39105~39122): Petit 4종, Lifting 6종(볼뉴머 포함), Skin/Body 8종.
- 본점·명동점과는 별개 clinic으로 등록 (네트워크의원 정책: 지점은 독립 clinic으로 간주).
- doctors(이송 원장)·description은 DB 저장, UI 미노출(정책).

### DATA-011·012·013 (CASE-004, 전환) — 닥터파마니의원 (구 메이린청담, clinic_id 485)
- 요청자: GeoWise(marketing@geowise.co.kr). 2026-11-03 처리. 2023년 개설신고증명서상 명칭 변경 완료 → scp DB 후행 반영.
- 접근 B 채택 (clinic_id 485 유지, 명칭·홈페이지·시술·장비 전면 교체). 메이린 네트워크 탈퇴 후 "Revitalization Center" (항노화·웰니스 특화)로 완전 리뉴얼.
- **DATA-011** `clinics` UPDATE (id 485): name_ko '닥터파마니의원' / name_en 'Dr.PARMANI CLINIC' / website https://drparmani.com / operating_hours '월화수금 10:00-19:00, 토 10:00-16:00, 목·일·공휴일 휴진' / specialties ["항노화","피부항노화","리프팅","안티에이징","웰니스"] / doctors [{"info":"박현준 원장"}] / description 전면 재작성 (메이린 흔적 제거) / name_en_source 'official_request_2026-11-03'.
- **DATA-012** `clinic_treatments`: 기존 3건(id 18355·18356·18357 리프팅·리쥬란·secret) DELETE → 72건 INSERT (id 39123~39194). 3개 프로그램(Revitalization / Skin Revitalization / Signature Membership) 전면 반영. standard_treatments 신규 "피부재생" 카테고리 1개 신설(결정 J).
- **DATA-013** `clinic_devices`: 56건 반영. 기존 devices 재사용 17건(Genesis 중복 정리: id 164 → id 169 일원화) + devices INSERT 신규 39건. devices 신규 카테고리 3개 신설: "항노화 진단" / "항노화 치료" / "피부재생". manufacturer 필드는 홈페이지 확인 가능한 범위 내 채움(결정 S-b).
- maylincheongdam.com → drparmani.com 리디렉션 없음 (요청사항). 메이린 네트워크 타 지점(1170·1995·875)과의 연결 없음 확인.

### FIX-004 (전역 버그, 신규 티켓)
- 증상: ja/zh 페이지에서 `standard_treatments.name_ja·name_zh`가 존재함에도 시술명·카테고리가 영문(name_en)으로 폴백.
- 영향: 2,000+ clinic 페이지의 ja/zh 전체. 셀린 본점(id 1) 교차검증으로 확정 (ISR 캐시 이슈 아님).
- 수정 대상: `src/app/[locale]/clinics/[id]/page.tsx` locale별 컬럼 선택 로직. FIX-003(진료시간)과 동종 버그.
- 상태: 티켓 등록만, 수정은 별도 진행.

### OPS-001 (운영 사건, 2026-10-26 ~ 10-30)
- Vercel Hobby Plan 무료 한도 초과(Fluid Active CPU 205%, Memory 126%)로 seoulcp.com 접속 불가.
- 원인: Bytespider 등 봇 어뷰즈 (Singapore sin1, 10/28 중국 Urumqi 98명 세션 2초). ISR revalidate=60 캐시 miss 반복이 비용 폭증 가속.
- Supabase Unhealthy (API Gateway 611건 실패, Success Rate 0.2%) 동반 발생.
- 조치: Vercel Firewall Bot Protection(Challenge) + AI Bots 토글 On, Supabase Restart. 복구 확인 (Success Rate 38%, STATUS Healthy).
- 상세: `docs/s8-operations/incidents/incident-001-vercel-supabase-2026-10.md`.
- 후속(별도 티켓): PERF-003 ISR revalidate 60→3600 상향 검토, middleware RATE_LIMIT_MAX 300→30~60 조정 검토.

### 보류·후속
- FIX-004 수정 (ja/zh name_en 폴백 전역 버그).
- DEC-056 Phase 1 (seoulclinicpick.com 브랜치 분리 전환) 착수.
- 볼뉴머·색소치료 외 신규 standard_treatments 다국어명 품질 검수(zh 간체 통일).

---

## v2.35 (2026-10-13) — DATA-009 라리성형외과 추가 반영 + i18n 진료시간 치환 수정

- **DATA-009 (clinic 1494, CASE-002 2차 참조)**: VENTRIX Co. 요청으로 진료시간·의료진 4명·한국어 소개 UPDATE, 수술 항목 8건 INSERT, standard_treatments 신규 3건(트임복원·쌍꺼풀없애기·토안교정, 눈성형). doctors·description은 UI 정책상 DB 저장만.
- **i18n 수정**: `src/app/[locale]/clinics/[id]/page.tsx` `translateHours()` 치환 맵을 배열 구조로 변경하여 긴 토큰(공휴일·요일명) 우선순위 명시. en/ja/zh 페이지의 "일요일·공휴일" 깨짐 해소. commit `4c5764c`.
- **보류/후속**: clinics.description_en 컬럼 신규(영문 소개 저장용), 영문 요일 공백 삽입("MonTueThuFri" → "Mon Tue Thu Fri"), 번역 맵 누락 토큰("점심"·"없음"), legacy clinic_treatments standard_treatment_id NULL 백필.

---

## v2.34 (2026-10-10) — ISR 캐싱 적용 (Log Ingestion·Disk IO 부하 감소)

- **배경**: Supabase Disk IO Budget 경고 3회 수신(9/25, 10/6, 10/10), Log Ingestion 2.63 GB로 Free Plan 1 GB 한도 263% 초과(2027년 과금 시작).
- **진단**: `/clinics/[id]` 페이지 1회 로드당 Supabase 쿼리 7~13개 발생. `clinic_treatments`·`clinic_devices`가 generateMetadata와 getData에서 중복 호출. pg_stat_statements 13일간 2,009,114회(일평균 154,500회).
- **원인**: `src/app/[locale]/clinics/[id]/page.tsx`에 `export const dynamic = "force-dynamic"` 설정으로 모든 요청마다 DB 조회.
- **해결**: `force-dynamic` 제거 → `revalidate = 60` (ISR 60초 캐싱).
- **변경**: `src/app/[locale]/clinics/[id]/page.tsx` (+1/-1), commit `7d32353`.
- **검증**: clinic 6/1494/2898 교차 테스트 데이터 섞임 없음.
- **남은 이슈**: 24시간 후 Disk IO·Log Ingestion 지표 재확인. 효과 미달 시 wiki/concerns/treatments에도 동일 조치. devices 중복(울쎄라 id 1·154, 실펌X id 90·159) 정리 별도 티켓.

---

## v2.33 (2026-10-10) — DATA-008 물방울성형외과 신규 입점

- **대상**: clinic 2898 신규 등록 (CASE-001 참조, s8-04-onboarding-log).
- **처리**: clinics INSERT (서초구 강남대로 557 성한빌딩 8층, +82-2-511-7333, 좌표 37.5114921, 127.0206624 — OSM Nominatim 공식 노드), clinic_treatments 20종, clinic_devices 7종, clinic_concerns 14종.
- **부가**: devices 테이블에 `소프라노 티타늄`(id 182) 신규 추가.
- **참고**: 동명이원 존재(강남구 논현동 미혜빌딩 modoodoc 6739) — 중복검증 시 상호+전화+주소 교차확인 필요.

---

## v2.32 (2026-10-06) — DATA-007 라리성형외과의원 정보 정정

- **대상**: clinic 1494 (CASE-002 참조, s8-04-onboarding-log).
- **요청**: VENTRIX Co. (ventrixcorp@gmail.com) 주소 이전·연락처·영문 상호 정정.
- **처리**: 주소 → 서초구 강남대로 621 K-TOWER 8층, phone → +82-2-547-7552, name_en → Laree Plastic Surgery, 좌표 → 37.5171318, 127.0188786 (goodoc JSON-LD).

---

## v2.31 (2026-10-01) — Rate Limit 임계값 상향 (429 체감 문제 해결)

- **배경**: SCP 사이트에서 몇 번 클릭만에 "Too Many Requests" 발생 → 신규 방문자 이탈·SEO 크롤러 영향 우려.
- **진단**: `src/middleware.ts` 자체 rate limit (SEC-001, v2.19). `RATE_LIMIT_MAX = 60` 과소(Next.js 페이지 1회 로드가 25~70 요청), `BLOCK_DURATION = 5분` 과도, 인메모리 Map은 서버리스에서 인스턴스별 분리로 부정확.
- **해결**: `RATE_LIMIT_MAX` 60→300, `RATE_LIMIT_BLOCK_DURATION` 5분→1분. `RATE_LIMIT_WINDOW`(1분)는 유지.
- **변경**: `src/middleware.ts` (+2/-2), commit `b334435`.
- **보류**: 봇 화이트리스트·Vercel WAF 이관(Option B).

---

## v2.30 (2026-09-17) — 검색 정규화 개선 + 카테고리 수정 + 404 리디렉션

### 배경
- 병원명 검색 이슈: `참의원` 검색 시 참의원만 나와야 하는데 `참`이 포함된 7개 병원이 모두 노출됨.
- 시술 카테고리 오류: `문신제거`가 `피부관리`로 잘못 분류됨 (레이저 시술이므로 `색소치료`가 적합).
- Google Search Console 404: 67개 URL 중 시술 관련 3개(`/treatments/사각턱`, `/treatments/리프팅수술`, `/treatments/차가지방이식`)가 실제 404 반환.
- 참의원 태그 요청: 시술 목록에 `결절제거주사`가 있으나 상단 태그 영역에 없음. 유착제거주사와 눈지방제거주사 사이에 배치 필요.

### 진단
- `search_clinics_normalized` 함수가 접미사(의원, 클리닉 등) 정규화만 수행하여, 어근이 1글자(예: `참`)인 경우 부분 일치가 광범위한 오탐 유발.
- `standard_treatments` 테이블에서 `문신제거`(id `f958c8f9-...`)의 `category_ko`가 `피부관리`(order 13)로 저장됨.
- 사각턱, 리프팅수술은 이름이 변경(`사각턱축소`, `안면거상술`)되면서 기존 URL 미대응.
- 차가지방이식은 코드/DB/문서 어디에도 없는 URL (외부 유입 또는 과거 크롤링 잔재).
- `clinic_specialties` 테이블에 `sort_order` 컬럼 없음. 조회 코드에 `ORDER BY` 절도 없어 물리적 저장 순서로 반환됨.

### 해결

**1. 병원명 검색 정규화 개선** (Supabase RPC)
- `search_clinics_normalized(q text)` 재정의: 어근이 1글자이고 원래 검색어에 접미사가 있는 경우(예: `참의원`) `name_ko` 완전 일치만 허용, 그 외에는 기존 부분 일치 유지.
- 다른 필드(`name_en`, `address_ko`, `district_ko`)는 부분 일치 유지하되, 1글자 어근+접미사 케이스에서는 제외하여 오탐 방지.

**2. 문신제거 카테고리 수정** (Supabase)
- `standard_treatments`: `category_ko` → `색소치료`, `category_en` → `Pigmentation`, `category_order` → 10.
- `treatments` (id 163): `category_ko` → `색소치료`.
- 색소치료 카테고리 시술 수: 8 → 9.

**3. 404 URL 301 리디렉션** (`next.config.ts`)
- `/:locale/treatments/사각턱` → `/:locale/treatments/사각턱축소`
- `/:locale/treatments/리프팅수술` → `/:locale/treatments/안면거상술`
- 4개 로케일(ko/en/ja/zh) 모두 처리. URL 인코딩된 값으로 `source` 작성 (한글 매칭 실패 이슈 해결).
- 차가지방이식은 실존 이력 없어 방치.

**4. 참의원 태그 추가 및 순서 조정** (Supabase)
- `clinic_specialties`에 `결절제거주사` 추가 (`Nodule Removal Injection`).
- 전체 6개 재삽입으로 순서 확정: 지방이식제거주사 → 유착제거주사 → 결절제거주사 → 눈지방제거주사 → 지방파괴주사 → 지방이식/지방흡입 부작용치료.
- 사유: `clinic_specialties` 테이블에 정렬 컬럼 없음, 조회 코드에 `ORDER BY` 없음. 물리적 저장 순서 제어 위해 전체 삭제 후 순차 재삽입.

### 검증
- `search_clinics_normalized('참의원')` → `참의원`만 1건 반환 ✅
- `search_clinics_normalized('참')` → 7개 병원 반환 (부분 일치 유지) ✅
- `search_clinics_normalized('밴스성형외과')` → 20건 (LIMIT) 반환 ✅
- `search_clinics_normalized('미드나잇클리닉')` → `미드나잇의원` 반환 ✅
- 문신제거: https://seoulcp.com/ko/clinics/2886 페이지에서 `색소치료` 카테고리 노출 확인.
- 리디렉션: `curl -sI https://seoulcp.com/ko/treatments/사각턱` → HTTP 308, Location `/ko/treatments/사각턱축소` ✅
- 리디렉션: `curl -sI https://seoulcp.com/ko/treatments/리프팅수술` → HTTP 308, Location `/ko/treatments/안면거상술` ✅
- 참의원 태그: https://seoulcp.com/ko/clinics/6 페이지에서 6개 태그 원하는 순서로 노출 확인.

### 변경 파일
- Supabase: `search_clinics_normalized` 함수, `standard_treatments`(1건), `treatments`(1건), `clinic_specialties`(참의원 관련 6건).
- seoulcp: `next.config.ts` (+16 / -1) — commit d7e0ebd (원본 a6e47c5).

### 남은 이슈
- Google Search Console 404 재크롤링 대기 (수일~수주 소요).
- `clinic_specialties` 정렬 컬럼(`sort_order`) 추가 및 조회 코드 `ORDER BY` 적용은 향후 다른 병원 요청 시 리팩토링 고려 (현재는 케이스별 재삽입으로 충분).
- 유형 A 404(clinic 페이지 5건)는 실제 200 응답 확인됨. GSC URL 검사로 색인 재요청 완료. 근본 원인은 v2.29 사고 시점 크롤러가 오류 응답 수신했을 가능성.

### 관련 문서
- 없음 (신규 s8 문서 미작성. 필요 시 후속 세션에서 s8-06 검색 정책 문서 검토).
## v2.29 (2026-09-16) — Database Unhealthy 사고 대응 및 근본 수정 (ClinicsFilter Supabase 클라이언트)

### 배경
- 사용자 신고: 홈페이지 상단 검색창 미작동, 메뉴 클릭 반응 없음.
- Supabase Dashboard 확인: Database Status = **Unhealthy**, API 성공률 1.2% (1,014건 중 945건 실패), CONNECT_TIMEOUT 5011ms.
- 발생 시점: v2.28 배포 후 약 하루 경과 시점.

### 진단
- DB 리소스 자체는 정상 (CPU 39%, RAM 44%, Disk 4%) → 리소스 부족이 아닌 **Connection Pool 고갈**로 판정.
- 원인 코드 특정: `src/app/[locale]/clinics/ClinicsFilter.tsx` (v2.27에서 신규 도입한 클라이언트 컴포넌트).
  * 문제 패턴: `import { createClient } from "@supabase/supabase-js"` + `const supabase = createClient(URL, KEY)` 모듈 스코프 호출.
  * 다른 클라이언트 컴포넌트들은 모두 `@/lib/supabase-browser` 헬퍼(`createBrowserClient` 기반) 사용 중이었음.
  * raw `createClient`는 auth 스토리지를 공유하지 않아 브라우저 세션마다 새 GoTrueClient 인스턴스 생성 → 커넥션 누적.
- 브라우저 콘솔 증거: "Multiple GoTrueClient instances detected in the same browser context" 경고 관측.

### 응급 조치
- Supabase Dashboard → Project Settings → General → **Restart project** 실행.
- 재시작 후 약 1-2분 내 Database Status = Healthy 복귀, 사이트 접속 정상화.
- Connection pool size는 임시로 15 → 30 조정 (효과 미미하여 최종 조치는 코드 수정으로 진행).

### 근본 수정 (commit f350f5d)
- `ClinicsFilter.tsx` 수정:
  * `@supabase/supabase-js` 직접 import 제거
  * `@/lib/supabase-browser` 헬퍼 사용으로 전환
  * 다른 클라이언트 컴포넌트와 동일 패턴으로 통일
- 변경 범위: `src/app/[locale]/clinics/ClinicsFilter.tsx` (+2 / -5)

### 검증
- Vercel 배포 완료 후 브라우저 콘솔: "Multiple GoTrueClient instances detected" 경고 사라짐 ✅
- Supabase Dashboard (배포 후 약 30분): Status = Healthy, API 성공률 1.2% → **85.2%**, Connections 10/60 안정 ✅
- Critical 경고 2건 해소: "Data API error rate is persistently high", "Database not usable" ✅
- 응답 시간: 홈 ~600ms, clinics ~600ms, search ~1,400ms (정상 범위 복귀).

### 남은 이슈
- 다른 서버 컴포넌트 9곳도 `createClient(URL, KEY)` 직접 호출 중 (서버 컴포넌트라 오늘 사고의 직접 원인은 아니지만, `supabase-server.ts` 헬퍼로 통일 필요).
- `supabase-browser.ts` 헬퍼를 진정한 싱글톤 패턴으로 개선 검토.
- Advisor 잔여 경고: RLS references user metadata (다수), Security Definer View (`v_popular_treatments`, 이미 mv로 대체됨 → 삭제 대상), Auth RLS Initialization Plan.

### 교훈
- **클라이언트 컴포넌트에서 Supabase 클라이언트 생성은 반드시 `@/lib/supabase-browser` 헬퍼 경유**.
- 신규 클라이언트 컴포넌트 배포 시 브라우저 콘솔의 GoTrueClient 경고 확인을 배포 후 필수 체크리스트에 포함.
- Connection Pool 고갈은 CPU/Memory 지표로는 감지되지 않음 → API 성공률·Connections 카운트를 우선 모니터링.

## v2.28 (2026-09-15) — 검색 동의어 시스템 도입 (search_keywords 컬럼)

### 배경
- 사용자가 "이마지방제거주사"로 검색 시 결과 없음. 실제 등록된 표준 시술명은 "이마지방이식제거주사".
- 부분 문자열 매칭(ILIKE) 방식의 한계로, 중간에 "이식" 문자열이 끼어 매칭 실패.
- 원장 임상 판단: 두 표현 모두 이마 지방이식 후 과생착된 지방을 제거하려는 동일 의도, 동일 약물로 치료 → 별도 시술이 아닌 동의어로 처리 적절.

### 진단
- 검색 함수 `search_treatments_normalized`, `search_encyclopedia_normalized`는 공백만 정규화한 ILIKE 매칭.
- 표준 시술명과 소비자 검색 표현 간 어휘 차이를 흡수할 매커니즘 부재.

### 해결
- `standard_treatments`, `encyclopedia`에 `search_keywords text[]` 컬럼 추가.
- GIN 인덱스 2개 신규 생성 (`idx_standard_treatments_search_keywords`, `idx_encyclopedia_search_keywords`).
- 검색 함수 2개 재정의:
  * `search_treatments_normalized`: `treatments` LEFT JOIN `standard_treatments`로 확장, 표준 시술의 키워드까지 매칭.
  * `search_encyclopedia_normalized`: `encyclopedia.search_keywords` 배열 매칭 OR 조건 추가.
- 이마지방이식제거주사에 동의어 8개 최초 등록:
  * 한글 6: 이마지방제거주사, 이마지방빼는주사, 이마지방녹이는주사, 이마지방분해주사, 이마지방파괴주사, 이마지방융해주사
  * 영문 2: forehead fat removal, forehead fat dissolving injection

### 검증
- SQL: `search_treatments_normalized('이마지방제거주사')` → id=888 매칭 ✅
- SQL: `search_encyclopedia_normalized('이마지방제거주사')` → id=160 매칭 ✅
- 프로덕션 실사이트: `이마지방제거주사`, `이마 지방 제거 주사` 검색 모두 이마지방이식제거주사 정상 노출 ✅
- 기존 검색어(`이마지방`, `이마 지방`)는 회귀 없음 ✅

### 관련 문서
- 운영 가이드: [s8-05 검색 동의어 시스템](../s8-operations/s8-05-search-synonyms.md)

### 남은 이슈
- 다른 시술의 동의어는 소비자 검색 로그(결과 없음 케이스) 기반으로 추가 예정.
- 원장 전문 영역의 유사 시술(볼/턱/애교 등 지방이식제거주사)은 현 시점에서 소비자 검색 표현이 확인되지 않아 확장 보류.

## v2.27 (2026-09-05) - 검색 페이지 429 (Too Many Requests) 근본 해결

### 배경
v2.26 배포 후 검색 페이지에서 1분 내 반복 요청 시 "Too Many Requests" 에러 간헐 발생. 실사용자 검색 경험 저해 우려로 별도 세션에서 해결.

### 진단
- curl 헤더 분석으로 원인 확진:
  - `cache-control: private, no-cache, no-store, max-age=0, must-revalidate`
  - `x-vercel-cache: MISS` (2회 연속)
  - `age: 0`
- **원인**: Next.js App Router에서 `searchParams`(`?q=...`)를 사용하는 페이지는 동적 렌더링으로 자동 판정되어 `export const revalidate = 60` 설정이 무시됨. 1차 시도(module-scope Supabase client + revalidate = 60, 커밋 dafe922)가 효과 없었던 이유.

### 해결 (commit 89da189)
- `unstable_cache`로 5개 RPC 호출을 60초 캐시:
  - 검색어별 캐시 키 자동 분리
  - `tags: ["search"]` 설정으로 향후 명시적 무효화 가능
  - 페이지는 계속 동적 렌더링, DB 호출만 캐시 히트 시 스킵
- 변경 범위: `src/app/[locale]/search/page.tsx` (+31 / -11)

### 검증
- 동일 검색어 30회 연속 요청: 모두 200 OK
- 5개 검색어 무작위 20회 요청: 모두 200 OK
- 응답 시간은 1.2~1.7s로 큰 감소는 없음 (페이지 렌더링 오버헤드가 주 원인, DB 호출은 캐시로 스킵됨)

### 남은 이슈
- 페이지 렌더링 응답 시간 최적화 (별도 백로그)
- DATA-004: 병원명 다국어 필드 정비 (백로그 유지)

## v2.26 (2026-09-04) — 참의원(clinic 6) 신규 시술 등록 + concerns 페이지 clinic count 버그 수정 (DATA-006)

- **신규 시술 등록: 결절제거주사** (참의원 독점, 다른 병원 미보유)
  * `standard_treatments`: uuid 7580690e-480f-4dc4-a3c3-96330d6564f4 (sort_order 11, category '부작용·교정', 4언어 명칭, match_keywords 62개 4언어)
  * `treatments`: id 893 (bridge record)
  * `clinic_treatments`: id 39075 (clinic 6, 280,000원, 1회 28만 / 3회 66만 21%할인, 5cc 이내)
  * `concerns`: 신규 6건 등록 (id 187~192) - 쥬베룩/쥬베룩볼륨/레디어스/스컬트라/스킨부스터/콜라겐부스터 결절 (제품명별 검색자 의도 반영, 4언어)
  * `treatment_concerns`: 10건 매핑 (신규 6 + 기존 4: 유착/울퉁불퉁함/수술후유착/섬유화조직)
  * `encyclopedia`: id 165 (4언어 × 10필드 완전 등록)
  * `encyclopedia_treatment_map`: uuid 42eb580d-… (match_type='exact', confidence=1.00)
- **추가 시술 등록: 지방흡입유착교정 (160cc)**
  * `clinic_treatments`: id 39076 (clinic 6, 180,000원, 160cc / 1회 18만·4회 60만(17%)·8회 105만(27%), 유효 12개월)
  * 80cc 옵션은 이용률 10% 이하로 단일 표기 (160cc 기준)
- **concerns 페이지 clinic count 로직 수정** (근본 버그 해결)
  * 문제: `/concerns/[slug]/page.tsx` 라인 83~97이 `clinic_treatments.treatment_id`(integer)로 조인 → 실제 컬럼은 항상 NULL이라 count가 항상 0
  * 수정: `standard_treatment_id`(uuid) 기반 조인으로 변경, `stdIdToTreatmentId` 매핑 도입해 UI 인터페이스 유지
  * 커밋: seoulcp 4e05c80 (fix(concerns): use standard_treatment_id for clinic count)
  * 효과: 참의원 4개 유착 관련 시술이 `/concerns/adhesion` 등에서 "1개 클리닉"으로 정상 표시
- **clinic_concerns 데이터 보완**: clinic 6 ↔ concerns 148,149,152,177,187~192 (10건, source='manual')
- **매뉴얼 반영**: 개별 요청 처리 절차(commit e31a0dd)의 첫 다중 테이블 신규 시술 등록 사례로 확인

### 추가 개선: 검색 페이지 띄어쓰기 무관 양방향 매칭 (RPC 도입)

**배경**: 참의원 신규 시술 등록 후 검색 노출을 확인하던 중, `스컬트라결절` (공백 없음) 입력 시 concerns id 190 (`스컬트라 결절`)이 매칭되지 않는 문제 발견. DB에 공백을 포함해 저장된 데이터는 총 3,116건 (concerns 115, treatments 81, devices 85, clinics 2,727, encyclopedia 108).

**1차 시도 (커밋 ed33355)** — `pattern1` + `pattern2` 이중 패턴을 클라이언트에서 생성해 `.or()` 필터로 전달. "공백 있는 입력 → 공백 없는 DB" 단방향만 커버. `.ilike()` 필터는 컬럼 함수(REPLACE) 적용이 불가해 반대 방향 미지원.

**2차 근본 해결 (커밋 930ed8a)** — Supabase RPC 함수 5개 도입:
- `search_concerns_normalized(q TEXT)`
- `search_treatments_normalized(q TEXT)`
- `search_devices_normalized(q TEXT)`
- `search_clinics_normalized(q TEXT)`
- `search_encyclopedia_normalized(q TEXT)`

공통 로직: `REPLACE(COALESCE(col, ''), ' ', '') ILIKE '%' || REPLACE(q, ' ', '') || '%'`. `STABLE` 마킹, `LIMIT 20`, 기존 `.select()` 반환 컬럼과 동일 구조 유지. 애플리케이션 코드는 `.from().or()` → `.rpc()` 로 대체 (43줄 삭제, 5줄 추가).

**검증**: 배포 후 5개 케이스 정상 확인 (`스컬트라결절` ↔ `스컬트라 결절` 양방향, `결절제거주사`, `강남`, `울쎄라`).

**남은 이슈**: 검색 페이지에서 간헐적 `too many requests` 발생 → 별도 세션에서 조사 예정.

## v2.25 (2026-08-11) — 병원명 데이터 부채 진단 + 방향 C 보완책 (DATA-005)

- 진단: `name_en`에 한글이 섞인 클리닉 2,627건 확인 (전체 2,727건의 96%). 기계적 변환 규칙(접미사만 번역, 고유명사 방치)이 사이트 전반에 적용된 상태.
- 판단: 스키마 4언어 확장(다국어 title/description 필드 신설)은 기반 데이터 신뢰도 문제로 보류. 방향 C 채택 = 현재 상태 유지, 병원 개별 요청 시에만 정정.
- 보완책 1 시행: `clinics` 테이블에 정정 이력 추적 컬럼 2개 추가.
  * `name_en_source` TEXT (auto | clinic_request | admin)
  * `name_en_corrected_at` TIMESTAMPTZ
  * clinic 2280(엄나구모)에 소급 이력 표시: source='clinic_request', corrected_at=2026-08-11 00:00:25 KST
- 보완책 3 시행: `docs/s2-data/clinic-change-requests.md` 신설 (병원 개별 변경 요청 대장, commit 37f200e).
- 미채택: 보완책 2(정정 표기 가이드라인 문서화) - 요청 빈도 확인 후 필요 시 추가.

## v2.24 (2026-08-11) — 병원 개별 정보 수정 요청 처리 (DATA-003)

- **DATA-003:** 엄나구모성형외과의원(clinic ID 2280) 정보 수정 요청 반영
  - `name_en`: `엄나구모 Plastic Surgery Clinic` → `Umnagumo Plastic Surgery Clinic` (영문 필드 한글 잔존 문제 해결)
  - `phone`: `512-6838` → `02-512-6838` (지역번호 추가)
  - `description`: `가슴확대·재수술 전문` → `가슴확대·가슴재수술` (의료광고 규정상 '전문' 표기 제거 요청)
  - 처리 방식: Supabase SQL Editor에서 단일 UPDATE 실행
  - 검증: curl로 KO/EN/JA 페이지 title 및 description 확인 완료
  - 병원측 회신 발송 완료 (2026-08-11)
- **미해결로 남긴 항목 (DATA-004로 백로그 등재):**
  - 국제 전화번호 표기(`+82-2-512-6838`): 현재 스키마에 언어별 phone 컬럼 없음, 다국어 필드 구조 개선 시 반영 예정
  - 영어/일본어 페이지 title 다국어화: `clinic.description` 컬럼을 title 소스로 재활용하는 구조적 한계. 사이트 전체 스키마 개선 필요 (SEO-013 후보)
  - 병원 제공 다국어 표기(참고용, DATA-004 처리 시 우선 반영):
    - 영어: `Breast Augmentation Korea | Umnagumo Plastic Surgery`
    - 일본어: `韓国 豊胸 | Umnagumo美容整形外科`
- **추가 발견 사항 (스크린샷 확인 중):**
  - clinic 2280의 `Other > 가슴성형` 항목이 다국어 페이지에서 한국어 원본으로 노출됨
  - 원인: `clinic_treatments.id=20223`이 표준 마스터(`treatments`) 미매핑 상태 → `treatment_name`(한글) 원본 사용
  - 사이트 전체 미매핑 clinic_treatments 규모 조사 필요, DATA-004 범위에 포함

## v2.23 (2026-07-04) — 백업 아키텍처 개선

### BACKUP-003: Supabase DB 백업 방식 전환
- **변경 전**: GitHub Actions Artifact (90일 자동 삭제, raw URL 접근 불가)
- **변경 후**: `seoulcp_pub/db-backup/` 디렉토리에 직접 커밋 (영구 보존, raw URL 접근 가능)
- **산출물**: `db-backup/data.sql`, `db-backup/schema.sql`
- **최근 조치**:
  - 워크플로 #84 race condition 해결
  - 임시 테이블 `_backup_data002_descriptions` 정리 → 백업 48줄 감소
  - Supabase Egress 사용량 39% (정상 범위)

### DEC-055: 백업 아키텍처 공식 채택
- 저장소 이원화 확정: `seoulcp`(Private, 소스코드) / `seoulcp_pub`(Public, 표준문서 + DB덤프)
- 상세: `docs/s3-completed/s3-03-backup.md`, `docs/s5-decisions/s5-07-dec055-064.md`

---

## v2.22 (2026-06-14) — clinics.description HTML 엔티티 데이터 위생

### 진단 (오늘 작업의 시작점)
- GA4 page_title에서 `L&#x27;MEDIQUE`(르메디크의원, id=1297), `&AMP;`(포레나의원, id=2122) 등 HTML 엔티티 노출 발견
- 1차 가설: 사이트 렌더링 버그 → 검증 결과 **사이트는 정상** (React 표준 HTML 인코딩, 브라우저·검색엔진 모두 디코딩 정상)
- 2차 발견: DB clinics.description 컬럼에 크롤링 시 미디코딩 HTML 엔티티 17건 잔류 (데이터 위생 차원 정리 필요)

### DATA-002: clinics.description HTML 엔티티 일괄 정리
- **백업**: `_backup_data002_descriptions` 테이블 생성 (정정 대상 19건 보존, 약 1주 후 삭제 예정)
- **1차 일괄 replace (16건)**: `&amp;`(7) → `&`, `&#8211;`(7) → `–`, `&#x27;`(1) → `'`, `&gt;`(1) → `>` 등 8종 엔티티 처리
- **2차 수동 복원 (1건)**: id=2220 연세봄빛피부과 — 한글이 통째로 수치 엔티티(`&#50672;` 등)로 저장됨 → `연세봄빛피부과 - 연세대출신 피부과전문의` 수동 복원
- **3차 누락 보강 (1건)**: id=1297 르메디크의원 — 1차 정규식이 `&#x27;` 미커버 → `L'MEDIQUE` 추가 정정
- **4차 `&middot;` 보강 (2건)**: id=2490 노엘의원(`노엘의원·성형외과`), id=2629 리엔장성형외과의원(`리엔장성형외과·피부과의원`)
- **최종 검증**: `&[a-zA-Z#]+;` 패턴 0건, `&#[0-9]+;` 0건, `&#x[0-9a-fA-F]+;` 0건 확인
- **총 정정**: 19건 (clinics.description)

### GA4 표시 이슈 (코드 수정 불필요)
- `<title>L&#x27;MEDIQUE</title>` 형태의 HTML 엔티티 출력은 **React/Next.js 표준 XSS 방지 인코딩**
- 브라우저 표시(`L'MEDIQUE`)·SEO 인덱싱(구글/네이버 모두 디코딩)·사용자 경험 모두 정상
- GA4 gtag.js가 `document.title`(디코딩 값) 대신 `<title>` raw 텍스트를 수집하는 측정 방식 특성
- **결론**: 사이트 코드 문제 아님, GA4 보고서 가독성만 영향 → 종료

### 후속 작업 등록
- (옵션) WO-041: 크롤러/import 파이프라인에 HTML 엔티티 디코딩 단계 추가 (he 또는 html-entities) — WO-035 빈 클리닉 자동 보강 시 동반 적용 권장
- _backup_data002_descriptions 약 1주 후 DROP

## v2.21 (2026-05-01) — GSC 404/Soft 404 대응 + i18n 정체성 정렬 + 빈 클리닉 noindex

### 진단 (오늘 작업의 시작점)
- GSC "페이지 색인 생성" 점검: 404 10건, Soft 404 2건, 서버 오류(5xx) 21건, 리디렉션 1187건, 크롤링됨-색인 안 됨 115건 확인
- 5xx 21건: Vercel Logs 분석 결과 모두 일시적 오류로 자연 해소 완료 (URL 검사로 1375 등 정상 색인 확인)
- 403 응답: Vercel Middleware에서 Bytespider 등 악성봇 차단 정상 동작 (SEC-001)
- 4/27~4/28 발생한 5xx는 일시적 함수 오류로 추정, 코드 변경 없이 GSC 유효성 검사로 종결 예정

### DATA-001: 클리닉 2225/2226 오염 데이터 정리
- 윤병일성형외과의원(2225), 강남우태하피부과의원(2226)의 website 필드에 가비아 errdoc URL이 저장되어 있던 문제
- 크롤링 시점에 클리닉 홈페이지가 이미 죽어있어, 가비아의 404 안내 페이지를 크롤링한 결과가 그대로 DB에 저장됨
- description 필드에도 "404 Not Found" 텍스트가 들어가 있었음
- Supabase UPDATE로 두 클리닉의 website, description NULL 처리
- Soft 404 분류 원인 1차 차단

### SEO-007: CONCERN_SLUG_MAP 오타 수정
- "넓은 광대/볼살" → "wide-cheekbonescheeks" (오타) → "wide-cheekbones-cheeks" (수정)
- DB의 정상 slug `wide-cheekbones-cheeks`와 매핑 일치
- 영향 URL: /ko/concerns/넓은 광대/볼살, /en/concerns/넓은 광대/볼살, /concerns/넓은 광대/볼살 (404 → 정상)
- **커밋**: 22bae85

### SEO-008: 심술보 → jowl-sagging 슬러그 분리
- concerns 테이블에 marionette-lines slug가 두 행(id=60 입가 처짐, id=162 심술보)에 중복 존재 → 의미 분리 필요
- 의학적 분류 결정 (참클리닉 원장 자문):
  - 입가 처짐 (id=60) = marionette-lines (입가의 깊은 주름)
  - 심술보 (id=162) = jowl-sagging (턱선 처짐)
  - mouth-corner-sagging 케이스는 심술보로 통합
- DB UPDATE: id=162의 slug, name_en, name_ja, name_zh 변경
  - slug: marionette-lines → jowl-sagging
  - name_en: Marionette Lines → Jowl Sagging
  - name_ja: マリオネットライン → ブルドッグライン
  - name_zh: 木偶纹 → 嘴边肉下垂
- CONCERN_SLUG_MAP에서 "심술보" 매핑도 jowl-sagging으로 변경
- **커밋**: 69c7cf9

### SEO-009: defaultLocale ko → en 변경 (SCP 정체성 정렬)
- src/i18n/routing.ts: defaultLocale "ko" → "en"
- 사유: SCP는 해외 사용자 대상 플랫폼이며 영어가 표준 페이지 (한국어 페이지는 크롤링 자료가 한글이라 먼저 만든 것)
- 영향: 브라우저 언어가 ko/en/ja/zh 외인 사용자(예: 프랑스어, 독일어) → 한국어 대신 영어로 fallback
- 미들웨어 prefix 자동 보정 로직도 함께 추가했으나 Next.js 16 middleware deprecation 영향으로 작동하지 않음 → WO-033으로 이월
- **커밋**: 5ff5212

### SEO-010: 빈 클리닉 자동 noindex 처리
- 배경: 2,727개 클리닉 중 787개(약 29%)가 시술·장비 모두 0개 → Soft 404 잠재 위험
- 원인: 클리닉 홈페이지 크롤링 시 데이터가 부실하거나 형식이 적절하지 않은 케이스 다수
- 구현: src/app/[locale]/clinics/[id]/page.tsx의 generateMetadata 함수에서 clinic_treatments, clinic_devices count 쿼리(head: true)로 빠르게 확인
- 둘 다 0이면 `robots: { index: false, follow: false }` 추가 → 검색엔진 자동 제외
- 정상 클리닉(시술/장비 보유)은 기존 동작 유지 (curl 검증으로 확인)
- 데이터 보강 시 자동으로 다시 인덱싱 가능 (DB 변경 없음, 코드만 수정)
- 검증: clinic 2226 → `<meta name="robots" content="noindex, nofollow"/>` 출력 확인, clinic 1375(정상) → robots 메타 없음
- **커밋**: 6ee6624

### SEO-011: zh.json 번역 누락 수정 (2026-05-02 후속 패치)
- 발견 경위: Vercel Function Logs에서 MISSING_MESSAGE 에러 3건 발견 (실제 iPhone Safari 사용자 발생, 02:04 UTC)
  - `Error: MISSING_MESSAGE: home (zh)` 2건
  - `Error: MISSING_MESSAGE: common.siteName (zh)` 1건
- 원인: zh.json이 ko/en/ja와 완전히 다른 키 구조를 가지고 있었음
  - zh.json에만 있던 legacy 키: `disclaimer.*`, `footer.partner/terms/privacy`, `common.loading/showMore/back/relatedClinics` 등
  - ko/en/ja 표준에 있는 `common.siteName`, `common.siteDescription`, `common.footer`, `common.contact`, `home.title`, `home.description` 모두 누락
  - generateMetadata에서 zh 페이지 렌더 시 SSR 500 발생
- 사용처 검증: legacy 키들은 src/ 하위에서 0건 참조 확인 (안전하게 제거 가능)
- 해결: zh.json을 ko/en/ja와 동일한 3섹션 표준 구조(nav + common + home)로 재작성
- 검증: 배포 후 iPhone Safari UA로 https://seoulcp.com/zh 접속 → HTTP 200 + `<title>按困扰搜索首尔美容诊所...| Seoul Clinic Pick</title>` 정상 출력
- **5/1 진단 일부 정정**: GSC 5xx 21건을 "일시적 → 자연 해결"로 결론냈으나, 실제로는 zh 사용자 접속 시 재현되던 버그였음. zh 트래픽이 적어 산발적으로 보였을 뿐. 본 수정으로 근본 원인 제거됨.
- **커밋**: d3e449a (rebase 후 해시, 원래 b203f33)
- 백업: /tmp/zh-backup.json (Codespaces 세션 한정)

### WO-039: 404 처리 통합 — 다국어 not-found + LEGACY_SLUG_MAP + middleware 일원화 (2026-05-07)
- 발견 경위: GA4 5/6 데이터에서 `404: This page could not be found.` (Next.js 기본 영문 페이지) page_title 다수 발생
- 진단:
  - **결함 A** — `next.config.ts`의 `redirects()` 블록이 모든 locale-less URL을 308로 `/ko/`에 강제 (SCP 표준 `defaultLocale=en`과 불일치, 한글 slug 영문 변환 무력화)
  - **결함 B** — middleware의 concern 한글 → 영문 slug 변환이 SEO-009 자동 리다이렉트 **뒤**에 있어, locale-less 한글 URL은 변환 없이 통과
  - **결함 C** — 5/1 SEO-007/008로 변경된 구 영문 slug(`wide-cheekbonescheeks`, `mouth-corner-sagging`) 백링크가 무매핑 → 404
  - **결함 D** — `src/app/[locale]/not-found.tsx` 부재 → 모든 locale에서 Next.js 기본 영문 404 노출 (GA4 page_title의 정체)
- 해결:
  - **A**: `next.config.ts`의 `redirects()` 제거, locale-less URL 처리는 middleware로 일원화 (`Accept-Language` 헤더 감지로 ko/en 분기)
  - **B**: middleware 순서 재정렬 — concern slug 정규화(한글 → 영문 + LEGACY 매핑)를 locale 자동 리다이렉트 **앞**으로 이동
  - **C**: `src/lib/legacy-slug-map.ts` 신규, `wide-cheekbonescheeks → wide-cheekbones-cheeks`, `mouth-corner-sagging → jowl-sagging` 매핑 (※ `marionette-lines`는 "입가 주름" 정식 slug로 유지)
  - **D**: `src/app/[locale]/not-found.tsx` 신규 (다국어 title/description, robots noindex, 홈/검색/concerns 링크), `messages/{ko,en,ja,zh}.json`에 `notFound` 섹션 추가
- 검증 (Chrome UA, Accept-Language ko/en):
  - `/concerns/심술보` (ko) → 301 → `/ko/concerns/jowl-sagging` → 200 ✅
  - `/concerns/심술보` (en) → 301 → `/en/concerns/jowl-sagging` → 200 ✅
  - `/en/concerns/wide-cheekbonescheeks` → 301 → `/en/concerns/wide-cheekbones-cheeks` ✅
  - `/en/concerns/mouth-corner-sagging` → 301 → `/en/concerns/jowl-sagging` ✅
  - 존재하지 않는 ko slug → `<title>페이지를 찾을 수 없습니다 | 서울클리닉픽</title>` ✅
  - 존재하지 않는 zh slug → `<title>未找到页面 | 서울클리닉픽</title>` ✅
  - 존재하지 않는 en slug → `<title>Page Not Found | Seoul Clinic Pick</title>` ✅
- **5/1 진단 보강**: SEO-009 추가 시점에 next.config.ts redirects()와 middleware의 locale 강제 리다이렉트가 중복되어 한글 백링크가 모두 깨졌던 것이 GA4 5/6 404의 주 원인. 본 수정으로 외부 백링크/북마크 보호 완료.
- **잔존 마이너 이슈**: 비-ko locale 404 페이지의 title 접미사가 layout default(서울클리닉픽)로 표시됨 — 우선순위 낮음, 별도 작업으로 분리
- **커밋**: 9504a62 (1차: middleware + LEGACY + not-found + i18n 키), eb09a1d (2차: next.config redirects 제거 + not-found metadata)
- 파일: `src/middleware.ts`, `src/lib/legacy-slug-map.ts`(신규), `src/app/[locale]/not-found.tsx`(신규), `messages/{ko,en,ja,zh}.json`, `next.config.ts`

### 403 응답 점검 (5/2 오전)
- 10:41~10:49 시간대 403 응답 3건 모두 동일 User-Agent: Bytespider (ByteDance 크롤러)
- SEC-001 BLOCKED_BOTS 리스트에 의한 정상 차단 — 조치 불필요
- 일반 사용자 오탐 사례 없음

### MON-003: GEO 추세 비교 (1주차 4/18~4/24 vs 2주차 4/25~5/1)

#### GA4 트래픽 소스 (2주차)
- Direct 165, Organic Search 57, Referral 3, Unassigned 3, Organic Social 1 — **합계 229 세션**
- 1주차 ~50 세션 대비 **+358% 폭증**
- Organic Search 31 → 57 (**+84%**) — MON-002 30% 성장 목표 초과 달성 ✅
- Organic Search 참여율 84.2% (47/57이 주요 이벤트 발생) — 매우 양호
- ⚠️ Direct 165는 참여율 26%로 낮음 — 봇 트래픽 혼입 가능성, 추가 조사 필요

#### GA4 GEO (활성 사용자 기준)
- 1주차: 한국 29, 일본 3, 포르투갈 3, 미국 3 (총 4개국)
- 2주차: 미국 **85** (1위), 한국 55, 프랑스 12, 캐나다 11, 독일 10, 사우디 6, 일본 3 외 신규 11개국 (총 **22개국**)
- **미국 28배 증가** (3 → 85): SCP 핵심 타겟인 해외 사용자 침투 시작
- 신규 GEO 출현: 프랑스, 캐나다, 독일, 사우디, 네덜란드, 호주, 홍콩, 아일랜드, 영국, 브라질, 핀란드, 조지아, 이탈리아, 뉴질랜드, 폴란드, 러시아, 싱가포르 등
- defaultLocale=en 변경(5/1) 직전 시점인데도 영어권 트래픽 압도적 → 5/1 변경 효과는 MON-004(5/8~5/9 예정)에 누적 측정

#### GSC 국가별 클릭/노출 (2주차)
- 한국 클릭 15 / 노출 1,409 (평균 순위 20.6) — 검색 클릭 중심
- 일본 클릭 2 / 노출 86 (50.4)
- 미국 클릭 0 / 노출 213 (39.0) — 노출 누적 중, 클릭 미발생
- 태국 109, 싱가포르 105, 홍콩 77, 중국 49 등 영어/중국어권 노출 누적 중 (평균 순위 32~85위로 낮아 클릭 미전환)
- **GA4 vs GSC 괴리**: 미국 GA4 85명인데 GSC 클릭 0 — 미국 트래픽은 검색 외 경로(Direct, 외부 링크 등)로 유입

#### GSC 페이지 인덱싱 분포 (다국어)
- 노출 누적: ko 1,409 / en 213+ / ja 86 / zh 49
- 클릭 발생 페이지: ko/clinics 7건, zh/clinics 1건 (zh 첫 클릭 ✅), en/clinics·en/treatments·ja/clinics·ja/wiki 각 1~2건
- 4/25 시점 거의 0이던 ja/zh 인덱싱 의미 있게 진척

#### GSC 일별 추세 (이상 신호)
- 4/25: 클릭 4 / 노출 467
- 4/26: 클릭 5 / 노출 814
- 4/27: 클릭 5 / 노출 788
- 4/28: 클릭 3 / 노출 223
- 4/29: 클릭 0 / 노출 37
- 4/30: 클릭 0 / 노출 19
- 5/1: 클릭 0 / 노출 21
- ⚠️ **4/29부터 노출 -97% 급감** (814 → 19~37): zh 렌더링 버그(MISSING_MESSAGE)로 zh 페이지 5xx 빈발 → Google 크롤 빈도 자동 감소 가능성 매우 높음. 5/2 zh.json 수정(SEO-011)으로 근본 원인 제거됐으므로 5/3~5/5 회복 추이 관찰 필요

#### MON-002 대비 핵심 변화
- ✅ Organic Search +84% (목표 30% 초과 달성)
- ✅ GEO 다양화 (4개국 → 22개국)
- ✅ 미국 트래픽 28배 증가 (해외 침투 시작)
- ⚠️ Reddit Referral 110 → 3 (단기 마케팅 효과 종료, 마케팅1팀과 재포스팅 주기 협의 필요)
- ⚠️ GSC 노출 4/29~ 급감 (zh 버그 인과 의심, 5/2 수정 후 회복 관찰)
- ⚠️ Direct 165 정체 불명 (봇 혼입 가능성)

#### 후속 액션
- **MON-004 예약 (5/8~5/9)**: zh.json 수정 + defaultLocale=en 변경 효과 누적 측정
- **노출 급감 모니터링 (5/3~5/5)**: GSC 일별 노출 회복 안 되면 별도 조사
- **Direct 165 출처 점검**: GA4 Direct 필터링 → 페이지·시간대로 봇 vs 사용자 구분
- **마케팅1팀 협업**: Reddit 재포스팅 주기(예: 격주) 협의

### 후속 작업 등록
- WO-033: middleware.ts → proxy.ts 마이그레이션 (Next.js 16 deprecation 대응) + locale prefix 자동보정 디버깅
- WO-034: GSC 유효성 검사 트리거 및 모니터링 (5xx/404/Soft 404 정리 확인, 5/2 MON-003과 함께 처리)
- WO-035: 외부 API 기반 빈 클리닉 데이터 자동 보강 (네이버 플레이스 + 건강보험심사평가원 API 등)
- WO-037: changelog 분리 + 인수인계 효율화 (옵션 A: 활성/아카이브 분리 + 인덱스 신설 + 자동 롤오버 규칙)

### 자연 정리 항목 (별도 조치 없음)
- /ja/treatments/시크릿: standard_treatments 테이블에 "시크릿" 관련 데이터 자체가 없어 매핑 불가, 외부 죽은 링크로 추정 → GSC가 시간 지나면 자연 정리
- locale prefix 누락 URL (/concerns/입가 처짐 등 3건): 미들웨어 자동 보정이 작동 안 했으나, 한국 브라우저 사용자는 next-intl 자동 감지로 정상 페이지 도달, GSC 자연 정리 예상

---

## v2.20 (2026-04-25) — SEO 브랜드 강화 + 도메인 리다이렉트 + 모니터링 2차

### SEO-005: seoulclinicpick.com 301 리다이렉트
- seoulclinicpick.com 도메인 구매 (가비아)
- Vercel 도메인 설정: seoulclinicpick.com + www.seoulclinicpick.com → seoulcp.com 301 리다이렉트
- 가비아 DNS: A @ → 76.76.21.21 (Vercel), CNAME www → cname.vercel-dns.com
- 목적: Google 검색에서 "seoul clinic pick" 입력 시 브랜드 인식 강화
- Cloudflare 미사용 확인 → 기술스택에서 Cloudflare 삭제

### SEO-006: Organization JSON-LD 추가
- src/app/layout.tsx `<head>`에 JSON-LD 구조화 데이터 삽입
- @type: Organization, name: "Seoul Clinic Pick"
- alternateName: ["서울클리닉픽", "SeoulClinicPick", "SCP", "seoulcp"]
- sameAs: [seoulclinicpick.com, YouTube, Naver 블로그]
- Google이 "Seoul Clinic Pick"을 브랜드명으로 인식하도록 유도
- **커밋**: 0f12fcf

### DX-001: VS Code CSS 경고 비활성화

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- .vscode/settings.json 생성: css.validate=false, unknownAtRules=ignore

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- Tailwind CSS v4 `@theme inline` 문법에 대한 VS Code 노란색 경고 해소

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- **커밋**: e8c6f92

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유


### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
### MON-001: Naver/Google 인덱싱 2차 확인 (4/25)

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- **Google 인덱싱 (정상)**

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
  - /ja/: 인덱싱 확인 (wiki/agnes, wiki/facelift, wiki/rejuran, treatments 등)

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
  - /zh/: 인덱싱 확인 (메인, wiki/ellanse, wiki/warts, wiki/juvelook, treatments 등)

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
  - /en/: 인덱싱 확인 (treatments, wiki/facelift, treatments/agnes 등)

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
  - /ko/: 인덱싱 확인 (clinics 다수 노출)

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
  - → Google 4개 언어 모두 정상 인덱싱

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- **Naver 인덱싱**

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
  - /ko/: 인덱싱 확인 (site:seoulcp.com 결과 존재)

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
  - /ja/: 0건 (미인덱싱)

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
  - /zh/: 0건 (미인덱싱)

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
  - → Naver는 한국어 콘텐츠 중심 검색엔진, 외국어 페이지 인덱싱 우선순위 극히 낮음

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- **전략 전환**: Naver는 /ko/ 인덱싱에 집중, /ja/·/zh/는 Google/Bing에서 관리

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유


### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
### MON-002: GEO 효과 분석 (4/18~4/25)

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- **국가별 사용자 (4/18~4/24, 7일)**

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
  - South Korea: 29명 (72.5%), 참여율 90.3%

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
  - Japan: 3명, Portugal: 3명, United States: 3명

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
  - Canada: 1명, Saudi Arabia: 1명

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
  - → 6개국에서 유입 발생, 다국어 SEO 작동 확인

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- **트래픽 채널**

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
  - Organic Search: 31세션 (62%), 참여율 90.3% — 핵심 채널

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
  - Unassigned: 10세션 (참여 시간 92.4초, 봇/크롤러 혼재 추정)

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
  - Direct: 8세션, Referral: 1세션

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- **Reddit 포스팅 효과 (4/24 포스팅, r/KoreaSeoulBeauty 28,121구독자)**

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
  - 4/24: 미국 1명 → 4/25: 미국 10명 (신규 9명) — 즉시 유입 효과 확인

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
  - 단, 참여율 20%, 주요 이벤트 0건 — Reddit 특성상 탐색 후 이탈 패턴

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- **판단**: 서비스 출시 초기로 트래픽 규모 작음 (일평균 ~7세션), GEO 효과 확정은 이르나 다국어 인덱싱 + 해외 유입 발생은 긍정 신호

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- **다음 확인**: MON-003 (5/2) — 2주 후 동일 데이터 추세 비교

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유


### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
## v2.19 (2026-04-20) — WO-030 파비콘 교체 + OG이미지 업데이트

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유


### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
### 파비콘 교체

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- 기존 동적 생성(icon.tsx, apple-icon.tsx) 삭제 → 정적 파비콘으로 전환

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- SCP 3색 파비콘 적용: S(#4AE0FF) C(#FF5CAE) P(#A0E85A), 배경 #1E272E

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- 적용 파일: favicon.ico, favicon-16x16.png, favicon-32x32.png, apple-touch-icon.png, android-chrome-192x192.png, android-chrome-512x512.png

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- site.webmanifest 생성: name "Seoul Clinic Pick", short_name "SCP", theme_color/background_color #1E272E

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- layout.tsx에 icons + manifest 메타데이터 추가

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유


### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
### OG이미지 업데이트

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- opengraph-image.tsx: 밝은 배경 → 다크 배경(#1E272E) + SCP 3색 로고 + 태그라인

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- SNS 공유 시 새 브랜드 디자인 반영

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유


### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
### 디자인 리포트

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- 마케팅1팀과 협업: 통합 디자인 리포트 v3 작성 (색상 확정, 파비콘 스펙, 산출물 체크리스트)

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- 로고 색상 확정: 현재 사이트 색상 유지, 다크 배경 단일 전략

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- 파비콘 스펙 확정: SCP 3글자, Black(900), 비율 0.50, 자간 -0.06em

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유


### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
## v2.18 (2026-04-19) — Bing Webmaster Tools 등록 + Baidu 보류

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유


### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
### Bing Webmaster Tools

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- Google Search Console import 방식으로 cclinic.kr + seoulcp.com 동시 등록

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- Microsoft 계정 → GSC idcharm23 계정 연동, 별도 사이트 인증 불필요

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- seoulcp.com/sitemap.xml 제출 완료 (ko/en/ja/zh 4개 언어, 12,600+ URL)

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- cclinic.kr/sitemap.xml 제출 완료 (영문사이트 포함)

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- Bing 검색엔진 + Microsoft Copilot + Edge 브라우저 노출 기대

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유


### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
### Baidu 站长平台 (보류)

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- 해외 사용자 등록 페이지(passport.baidu.com/v2/?reg&overseas=1) 일시 중단

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- 재개 시기 미정, 재개 확인 후 등록 진행 예정

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- GFW 테스트 완료: seoulcp.com 중국 5개 도시에서 접속 가능 확인 (Beijing, Shenzhen, Inner Mongolia, Heilongjiang, Yunnan)

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유


### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
### 일본 검색엔진 현황

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- Google Japan 82% + Yahoo! Japan 9% (Google 엔진 사용) → GSC 등록으로 커버

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- Bing Japan 8~9% → Bing Webmaster Tools 등록 완료

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
- 일본 검색엔진 3사 전체 커버 완료

### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유


### WO-031: 관리자 대시보드 pending 건수 뱃지
- 병원회원 가입 승인 요청(clinic_accounts status=pending) 건수 표시
- 병원 정보 수정 요청(clinic_submissions status=pending) 건수 표시
- Promise.all로 두 테이블 병렬 조회
- 건수 1 이상 시 빨간색 깜빡이는 뱃지 (text-red-500 animate-pulse)
- 건수 0이면 뱃지 미표시
- 참의원 병원계정으로 테스트 완료
- **커밋**: f0f97d5

### MKT-001: 외부 마케팅 포스팅 (마케팅1팀 협업)
- Reddit r/KoreaSeoulBeauty (영어, 4/24) — 포스팅 12시간 내 미국 신규 9명 유입
- Medium @seoulclinicpick (영어 + 일본어) — 글로벌 타겟
- note.com seoulclinicpick (일본어, 4/25) — 일본 사용자 타겟
- Vercel Hobby 플랜 한도 확인: 일일 ~1,300~2,100명까지 무료 운영 가능, 현재 일평균 7세션으로 여유
