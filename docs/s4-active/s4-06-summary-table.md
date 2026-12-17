]633;E;head -n 5 /tmp/s4-06.backup2.md;9a330de6-4ee7-402a-bc98-44f36734681d]633;C]633;E;head -n 5 /tmp/s4-06.backup.md;05fb77dd-4a17-435c-a8d3-ba1b6222969b]633;C# 작업 현황 요약 (Summary Table)
> 최종 업데이트: 2026-12-17

| ID | 작업명 | 상태 | 비고 |
|----|--------|------|------|
| DATA-015 | 참의원(clinic 6) 바이오본드주사 신규 시술 등록 (DATA-006 이후 2번째 독점 시술) | ✅ 완료 | v2.38. 병원 홈페이지(cclinic.kr) 업데이트 반영. 과증식 섬유화 조직 분해 비수술·비스테로이드 주사. standard_treatments 신규 uuid 4dae0c2d (부작용·교정, sort 12), treatments 894, clinic_treatment 39196, concerns 신규 4건(197~200 지방흡입후/얼굴라인/이마/눈꺼풀 섬유화), clinic_concerns 신규 4건(기존 3건 177·152·28 재활용), treatment_concerns 7건, encyclopedia 167 (slug bio-bond-injection, 4언어 전체 작성), encyclopedia_treatment_map 등록. 다국어 ja/zh 1차 번역 포함(zh 원장 확인 필요). 결절제거주사(DATA-006)와 적응증 구분: 결절·흉살 vs 과증식 섬유화. 상세: docs/s8-operations/clinics/clinic-6-cham.md |
| OPS-006 | Vercel Firewall "Block AI crawlers" 비활성화 → oai-searchbot 재공격 (2026-12-16~17) | ✅ 완료 | v2.39. Block AI crawlers 토글 OFF 상태에서 oai-searchbot 6.7K/24h 통과 → Supabase Success Rate 100%→85.1%, Postgres Errors 182건, API Gateway Errors 4,245건, DB Backup 실패(fa3ed8c). 근본 원인(가설): 2026-12-11 Hobby 다운그레이드 시 Custom Rules 3개 한도 초과분 자동 비활성화. 조치: 토글 ON 복구, Firewall Rules 통합(중국 AS 3개→1개 `Challenge China ASN traffic`), 활성 Rules 4→2개, Supabase Restart, 백업 재실행 성공, 복구 Success Rate 95.1%. 다운그레이드 일정 재조정: 2027-01-19. 상세: docs/s8-operations/incidents/incident-006-ai-crawler-rule-disabled-2026-12.md |
| OPS-003 | Vercel Hobby Fluid Memory 한도 초과 → Pro 전환 + Spend Management 안전장치 (2026-11-13) | ✅ 완료 | v2.37. OPS-002 봇 공격 후폭풍으로 Hobby Fluid Memory 월 한도 초과, Deployments Paused. Vercel Pro 업그레이드($20/월) 즉시 복구. Spend Management Budget $20 + Pause On + Alert 50%/75%/100% 설정으로 과금 100% 차단. 다운그레이드 재조정: 2027-01-19 (OPS-006 rolling window 기준, 상세는 vercel-downgrade-policy.md). 상세: docs/s8-operations/incidents/incident-003-vercel-hobby-limit-2026-11.md |
| OPS-002 | 중국 AS 봇 재공격 대응 (Vercel Firewall AS 단위 Challenge 3건) (2026-11-10~12) | ✅ 완료 | v2.37. UCLOUD HK(AS 135377)/China Unicom(AS 4837)/China Telecom(AS 4134) 봇 집중 공격으로 Supabase Unhealthy + API Gateway Success Rate 98.3%→15.2% 폭락, Vercel Functions Timeout 9%. Firewall Challenge 규칙 3개 신설(AS 단위, 중국어 페이지 유지 정책과 양립). Supabase 자체 회복(Restart 불필요). 조치 후 1시간 내 Success Rate 15.2%→100%. 상세: docs/s8-operations/incidents/incident-002-china-bot-reattack-2026-11.md |
| DATA-014 | 클림의원 명동점(clinic 2840, CASE-005) 정보 정정 | ✅ 완료 | v2.37. VENTRIX 요청. name_ko "클림의원명동점"→"클림의원 명동점"(띄어쓰기 정정, 홍대점 일관), name_en "클림 Clinic명동점"→"Kleam Clinic Myeongdong"(네트워크 공식 표기, clinic 32 "Kleam Clinic Hongdae"와 일관), phone NULL→"02-773-5786", operating_hours NULL→"월~금 09:30~20:30, 토·일 09:00~18:00". 홍대점(32)과 FK/연계 없이 독립 관리(CASE-003 선례). clinics 테이블 name_ja·name_zh 컬럼 부재 재확인. 상세: docs/s8-operations/cases/case-005-kleam-clinic-myeongdong.md |
| PERF-001 | clinic 상세 페이지 ISR revalidate 60→3600 상향 (Supabase Disk IO 1차 대응) | ✅ 완료 | v2.37. Supabase "Disk IO Budget 소진 임박" 경고(2026-11-05) 1차 대응. 2,700+ clinic × 4언어 ISR 재생성 부하 완화 목적. src/app/[locale]/clinics/[id]/page.tsx revalidate 60→3600초. seoulcp commit 4cd3777 (2026-11-05). 결과: 5일 후 재발, 근본 원인은 OPS-002 봇 공격으로 판명. 부분 효과만 확인 |
| OPS-001 | Vercel/Supabase 무료 한도 초과·봇 어뷰즈 사건 (2026-10-26~30) | ✅ 완료 | v2.36. Vercel Hobby CPU 205% 초과로 seoulcp.com 접속 불가, Supabase Unhealthy 동반. Bytespider·중국 Urumqi 봇 어뷰즈 원인. Firewall Bot Protection(Challenge) + AI Bots On, Supabase Restart로 복구. 상세: docs/s8-operations/incidents/incident-001-vercel-supabase-2026-10.md. 후속: PERF-001 ISR revalidate 상향 |
| FIX-004 | ja/zh 페이지 standard_treatments 다국어명 name_en 폴백 전역 버그 | 📋 대기 | v2.36 티켓 등록. 증상: name_ja·name_zh 존재해도 영문 표기. 영향: 2,000+ clinic ja/zh 페이지. 수정 대상: src/app/[locale]/clinics/[id]/page.tsx locale별 컬럼 선택 로직. FIX-003(진료시간)과 동종 버그 |
| DATA-013 | 닥터파마니의원(clinic 485) clinic_devices 56건 반영 + devices 신규 39건·카테고리 3개 | ✅ 완료 | v2.36. 기존 devices 재사용 17건(Genesis id 164→169 중복 정리) + 신규 INSERT 39건. 신규 카테고리: 항노화 진단·항노화 치료·피부재생. manufacturer 가능 범위 내 채움 (결정 S-b, T-a, U-OK) |
| DATA-012 | 닥터파마니의원(clinic 485) clinic_treatments 전면 교체 (3→72건) + standard_treatments 신규 "피부재생" 카테고리 | ✅ 완료 | v2.36. 기존 3건(18355·18356·18357) DELETE → 72건 INSERT (id 39123~39194). 3개 프로그램(Revitalization/Skin Revitalization/Signature Membership) 반영. standard_treatments 신규 카테고리 "피부재생" 신설 (결정 J) |
| DATA-011 | 닥터파마니의원 (구 메이린청담, clinic 485) 전환 — 접근 B (clinic_id 유지, 전면 교체) | ✅ 완료 | v2.36 (CASE-004). GeoWise 요청, 2023년 개설신고증명서 명칭 변경 후행 반영. clinics UPDATE: name_ko '닥터파마니의원', website drparmani.com, specialties ["항노화","피부항노화","리프팅","안티에이징","웰니스"], operating_hours·doctors·description 전면 교체. 메이린 네트워크 탈퇴, 타 지점(1170·1995·875) 연결 없음 확인. maylincheongdam.com 리디렉션 없음 |
| DATA-010 | 셀린의원 홍대점(clinic 2899) 신규 등록 + standard_treatments 신규 2건 (볼뉴머·색소치료) | ✅ 완료 | v2.36 (CASE-003). 셀린 홍대점 운영사 요청. clinics INSERT 1건(마포구 양화로 162, 1800-6156, 평일 10-20시, 좌표 modoodoc 기반). standard_treatments 2건 신설(ja/zh 포함, 볼뉴머 zh 간체 '沃纽美'로 정정). clinic_treatments 18건 INSERT (id 39105~39122). 네트워크의원 정책: 본점·명동점과 별개 clinic 등록 |
| DATA-006 | 참의원(clinic 6) 신규 시술 등록 + concerns clinic count 버그 수정 | ✅ 완료 | 결절제거주사(독점 신규, standard uuid 7580690e-…, treatment 893, clinic_treatment 39075, concerns 187~192 신규 6건, encyclopedia 165, 4언어) + 지방흡입유착교정(160cc, clinic_treatment 39076) 등록. concerns/[slug]/page.tsx의 treatment_id NULL 조인 버그를 standard_treatment_id 기반으로 수정 (seoulcp 4e05c80). clinic_concerns 10건 매핑. 매뉴얼(e31a0dd) 첫 신규 시술 등록 적용 사례. 검색 페이지 띄어쓰기 무관 양방향 매칭 개선: Supabase RPC 5개 신설(search_concerns/treatments/devices/clinics/encyclopedia_normalized), 검색 페이지를 `.from().or()`→`.rpc()`로 전환(seoulcp ed33355→930ed8a) (2026-09-04) |
| DATA-005 | 병원명 데이터 부채 진단 + 방향 C 채택 | ✅ 완료 | name_en 한글 혼재 2,627/2,727건(96%) 진단, 4언어 스키마 확장 보류, 개별 요청 시만 정정하는 방향 C 채택. 보완책 1(clinics.name_en_source·name_en_corrected_at 컬럼 신설, clinic 2280 소급 기록) + 보완책 3(clinic-change-requests.md 신설, commit 37f200e) 시행. v2.25 changelog 반영 (commit bab8839, 2026-08-11) |
| DATA-003 | 엄나구모성형외과의원(clinic 2280) 개별 정보 수정 요청 처리 | ✅ 완료 | name_en/phone/description 3건 UPDATE, curl 검증 완료, 병원 회신 발송 (2026-08-11) |
| DATA-004 | 사이트 전체 다국어 필드 구조 개선 + 미매핑 clinic_treatments 다국어화 | 📋 대기 | (1) clinics 언어별 title/description 컬럼 신설 (SEO-013 후보), (2) 언어별 phone 컬럼 검토, (3) 표준 마스터 미매핑 clinic_treatments 규모 조사 및 처리 (엄나구모 20223 가슴성형 등) |
| BACKUP-003 | Supabase DB 백업 `db-backup/` 직접 커밋 방식 전환 | ✅ 완료 | Artifact 방식 → seoulcp_pub 직접 커밋으로 전환, 워크플로 #84 race condition 해결, 임시 테이블 _backup_data002_descriptions 정리 (48줄 감소), Egress 39%, DEC-055 (2026-07-04) |
| DATA-002 | clinics.description HTML 엔티티 정리 | ✅ 완료 | 19건 정정 (8종 엔티티 일괄 + 한글 수치 엔티티 수동 복원), 백업 _backup_data002_descriptions, GA4 표시 이슈는 React 표준 인코딩으로 사이트 영향 없음 (2026-06-14) |
| WO-039 | 404 처리 통합 (다국어 not-found + LEGACY_SLUG_MAP + middleware 일원화) | ✅ 완료 | next.config redirects 제거, 한글/구영문 slug 백링크 보호, 4언어 404 페이지, commits 9504a62/eb09a1d (2026-05-07) |
| SEO-011 | zh.json 번역 누락 수정 | ✅ 완료 | MISSING_MESSAGE (home/common.siteName) 해결, ko/en/ja 표준 구조로 재작성, commit d3e449a (2026-05-02) |
| SEO-010 | 빈 클리닉 자동 noindex 처리 | ✅ 완료 | 시술·장비 0개 클리닉 787개 영향, commit 6ee6624 |
| SEO-009 | defaultLocale ko → en 변경 | ✅ 완료 | SCP 정체성 정렬 (해외 사용자 표준), commit 5ff5212 |
| SEO-008 | 심술보 → jowl-sagging 슬러그 분리 | ✅ 완료 | concerns DB UPDATE + commit 69c7cf9 |
| SEO-007 | CONCERN_SLUG_MAP 오타 수정 | ✅ 완료 | wide-cheekbones-cheeks, commit 22bae85 |
| DATA-001 | 클리닉 2225/2226 오염 데이터 정리 | ✅ 완료 | website/description NULL 처리 (가비아 errdoc URL 제거) |
| MON-003 | GEO 추세 비교 (2주차) | 📋 5/2 예정 | GA4 + GSC 데이터 비교 |
| WO-033 | middleware → proxy.ts 마이그레이션 | 📋 대기 | Next.js 16 deprecation 대응 + locale prefix 자동보정 |
| WO-034 | GSC 유효성 검사 트리거 + 모니터링 | 📋 대기 | 5xx/404/Soft 404 정리 확인, MON-003과 함께 진행 |
| WO-035 | 빈 클리닉 데이터 자동 보강 | 📋 대기 | 네이버 플레이스 + 심평원 API 활용 |
| WO-040 | Supabase Data API explicit-grant 정책 대응 | 📋 대기 | 2026-10-30 강제 적용 전 완료, Security Advisor 점검 + 신규 테이블 GRANT 템플릿 SOP화 |
| WO-037 | changelog 분리 + 인수인계 효율화 | 📋 대기 | 활성/아카이브 분리 + 인덱스 신설 |
| SEO-006 | Organization JSON-LD (브랜드 인식 강화) | ✅ 완료 | layout.tsx에 구조화 데이터 추가, commit 0f12fcf |
| SEO-005 | seoulclinicpick.com → seoulcp.com 301 리다이렉트 | ✅ 완료 | Vercel + 가비아 DNS |
| DX-001 | VS Code CSS 경고 비활성화 | ✅ 완료 | Tailwind v4 @theme 호환, commit e8c6f92 |
| SEC-001 | 크롤링 방어 (robots.txt + Rate Limiting) | ✅ 완료 | 2026-04-21 |
| PERF-001 | wiki DB 쿼리 병렬화 (Promise.all) | ✅ 완료 | 2026-04-21 |
| MON-001 | Naver/Google 인덱싱 확인 | ✅ 2차 완료 | Google 4언어 정상, Naver /ko/ 집중 전략 전환 |
| MON-002 | GEO 효과 분석 | ✅ 1차 완료 | 6개국 유입, Reddit 포스팅 효과 확인 |
| WO-031 | 관리자 대시보드 pending 뱃지 | ✅ 완료 | 가입승인/수정요청 건수 표시, commit f0f97d5 |
| MKT-001 | 외부 마케팅 포스팅 | ⏳ 진행중 | Reddit(영어), Medium(영어+일본어), note.com(일본어) |
| MON-003 | GEO 추세 비교 (2주 후) | 📋 대기 | 5/2 예정 |
| WO-030 | 로고 디자인 + 파비콘 적용 | ⏳ 진행중 | 파비콘 완료, 로고 산출물 진행중 |
| PERF-002 | 서버 측 페이지네이션 | 📋 대기 | 유입량 증가 시 검토 |
| SEO-004 | Baidu 站长平台 등록 | 🔒 보류 | 해외 등록 일시 중단, 재개 시 진행 |
| WO-028-B | Partner 페이지 일본어 | 🔒 보류 | 9파일 120개소, 일본인 파트너 유입 시 진행 |
| WO-018 | unmatched 재매칭 | 🔒 보류 | — |
| WO-017-v2 | 아이콘 재진행 | 🔒 보류 | — |
| WO-019 | Naver body 인덱싱 | 🔒 보류 | — |
| WO-020 | mojibake 수정 | 🔒 보류 | — |
| WO-029-SEO | HTML hreflang 4언어 + 인덱싱 요청 | ✅ 완료 | 9개 페이지 alternates |
| SEO-003 | Bing Webmaster Tools 등록 | ✅ 완료 | GSC import, sitemap 제출 |
| WO-029 | 중국어(zh) 사이트 확장 Phase 1~6 | ✅ 완료 | v2.15 |
| WO-028 | 일본어 사이트 확장 Phase 1~6 | ✅ 완료 | v2.13~v2.14 |
| WO-027 | 시술 URL 영문 slug 전환 | ✅ 완료 | v2.11 |
| WO-026 | 메인 페이지 디자인 개선 | ✅ 완료 | v2.10 |
| WO-025 | Beauty Member Phase 1~3 | ✅ 완료 | v2.9 |
| WO-024 | 병원 파트너 회원제 Phase 1+2 | ✅ 완료 | v2.8 |
| WO-023 | 구글맵 연동 | ✅ 완료 | v2.5 |
| SEO-012 | seoulclinicpick.com 메인 전환 (브랜치 분리 접근) | ⏳ Phase 1 착수 | DEC-056 참조. main 브랜치(seoulcp.com) freeze + scp-new 브랜치(seoulclinicpick.com) 신규 운영. Vercel 프로젝트 2개 분리, DB 공유. Phase 1 환경 구축 → Phase 2 색인 모니터링(2~3개월) → Phase 3 점진 리디렉션 → Phase 4 통합 복귀 (2026-10-14 착수) |
