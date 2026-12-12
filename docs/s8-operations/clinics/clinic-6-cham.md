# clinic 6 — 참의원

- **등록 상태**: 운영 중
- **홈페이지**: https://seoulcp.com/ko/clinics/6
- **최초 등록**: 일자 미상
- **최근 변경**: 2026-12-11

---

## 이력

### 2026-09-04 — 신규 시술 등록 2건 (DATA-006)
- 요청자: 병원 측 직접 요청
- 작업 1 — 결절제거주사 (참의원 독점): standard_treatments 신규 uuid `7580690e-...`, treatment 893, clinic_treatment 39075, concerns 187~192 신규 6건, treatment_concerns·clinic_concerns 매핑, encyclopedia 165, encyclopedia_treatment_map 등록 (4개 언어)
- 작업 2 — 지방흡입유착교정 (160cc, 바디용): clinic_treatment id 39076
- 동시 수정(코드): concerns/[slug]/page.tsx의 treatment_id NULL 조인 버그를 standard_treatment_id 기반으로 수정 (seoulcp commit 4e05c80)
- 동시 수정(검색 개선): 띄어쓰기 무관 양방향 매칭 — Supabase RPC 5개 신설(search_concerns/treatments/devices/clinics/encyclopedia_normalized), `.from().or()`→`.rpc()` 전환 (seoulcp commit ed33355→930ed8a)
- 비고: 매뉴얼(e31a0dd) 첫 신규 시술 등록 적용 사례
- 상세: [changelog](../../s2-data/s2-06-changelog.md)

### 2026-12-11 — 바이오본드주사 신규 등록 (DATA-015)
- 요청자: 병원 측 직접 요청 (cclinic.kr 홈페이지 업데이트 반영)
- 신규 시술: 바이오본드주사 (Bio-Bond Injection / バイオボンド注射 / 生物键注射*)
- 적응증: 얼굴·이중턱·이마·눈꺼풀의 과증식된 섬유화 조직, 지방흡입·수술·시술 후 남은 섬유화 조직
- 특징: 비스테로이드, 5~10분, 마취·회복기간 불필요, 6~7일 간격 반복 시술
- DB 반영 (참의원 clinic_id=6, 독점 시술):
  - `standard_treatments` id `4dae0c2d-a54f-4804-9901-47edb8ba5253` (부작용·교정, sort_order 12, category_order 9)
  - `treatments` id 894 (FK → standard_treatment)
  - `clinic_treatments` id 39196 (가격 NULL, price_note "상담 시 안내")
  - `concerns` 신규 4건: id 197 지방흡입 후 섬유화 / 198 얼굴 라인 섬유화 / 199 이마 섬유화 / 200 눈꺼풀 섬유화
  - `clinic_concerns` 신규 4건: id 21623~21626 (concern 197~200, source `bio-bond-injection-2026-12-11`)
  - `treatment_concerns` 7건: 894 ↔ (177 섬유화 조직, 152 수술 후 유착, 28 이중턱, 197~200 신규 4건) — 기존 3 + 신규 4
  - `encyclopedia` id 167 (slug `bio-bond-injection`, 4개 언어 title/summary/overview/mechanism/effects/duration/recovery/side_effects/price_range/target_audience 전체 작성, related_concerns·search_keywords 포함)
  - `encyclopedia_treatment_map` id `bea51db8-3381-40a3-8b15-9d044dfd026c` (exact, 1.0)
- 다국어: 결정 C-b (zh 임시 번역 `生物键注射`, 원장 확인 필요)
- concerns 재활용: 결정 B-a' (기존 3건 177/152/28 활용 + 신규 4건만 신설). 참의원-기존 3건은 이미 매핑됨
- 결절제거주사(DATA-006)와의 구분: 결절제거주사는 필러·부스터 결절·흉살 대상, 바이오본드주사는 과증식 섬유화 조직 대상. 1차 소스에서 명확히 분리된 시술
- 상세: [changelog v2.38](../../s2-data/s2-06-changelog.md)
