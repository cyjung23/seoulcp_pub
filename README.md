# SeoulClinicPick (SCP) 표준보고서

서울 소재 미용/성형 클리닉 정보를 다국어(한/영/일/중)로 제공하는 웹서비스의 프로젝트 문서 저장소입니다.

- 서비스: https://seoulcp.com
- 기술스택: Next.js 16, Supabase, Vercel, Cloudflare
- 타겟: 한국 미용시술에 관심 있는 외국인
- 지원 언어: 한국어, English, 日本語, 中文(简体)

---

## AI 어시스턴트 필독 (새 세션 시작 시)

이 README는 진입점일 뿐입니다. 상세는 아래 두 파일을 반드시 먼저 읽습니다.

1. **[docs/s0-meta/ai-onboarding.md](./docs/s0-meta/ai-onboarding.md)** — 1분/5분 파악 체크리스트, 작업 흐름, 템플릿
2. **[docs/s0-meta/ai-pitfalls.md](./docs/s0-meta/ai-pitfalls.md)** — 과거 AI 반복 실수 모음과 교정법 (실수 재발 방지)

문서 섹션별 안내는 아래 "문서 구조" 표 참조. 세션 체크리스트는 [docs/s0-meta/ai-onboarding.md](./docs/s0-meta/ai-onboarding.md).

---

## 저장소 구조 및 작업 방식

### 저장소 이원화

| 저장소 | 공개 | 내용 |
|---|---|---|
| `cyjung23/seoulcp` | Private | 서비스 소스코드 + DB 덤프(`db-backup/`) |
| `cyjung23/seoulcp_pub` | Public | 표준문서(`docs/`) |

**원칙**: 표준문서는 `seoulcp_pub`에만 저장한다. DB 백업은 개인정보 보호를 위해 `seoulcp`(Private)에만 둔다 (DEC-059).

### 작업 환경

원장님은 저장소별로 Codespace를 분리해 터미널만 사용한다 (2026-12-17 확인).

- seoulcp Codespace: `/workspaces/seoulcp/` — 소스코드 (Private)
- seoulcp_pub Codespace: `/workspaces/seoulcp_pub/` — 표준문서 저장소 (Public)

**중요**: 문서 수정 작업은 반드시 `/workspaces/seoulcp_pub/`에서 수행하고 해당 저장소로 push한다. `seoulcp` Codespace 권한으로 `seoulcp_pub`에 push 시도하면 403 에러가 발생한다.

### AI가 지켜야 할 규칙 (필수)

1. **파일 생성/수정은 heredoc 명령으로만 제공**: `cat > /workspaces/seoulcp_pub/docs/... << 'SCP_EOF' ... SCP_EOF` 형식. 원장님은 이 명령을 터미널에 붙여넣기만 한다.
2. **파일 경로는 절대경로 사용**: `/workspaces/seoulcp_pub/docs/...` 형식.
3. **긴 파일 수정 시 3단계 안전 방식**: 원본을 `/tmp/`에 백업 → 임시 블록을 `/tmp/`에 생성 → `sed`/`head`+`cat`+`tail`로 재조립. 긴 heredoc을 터미널에 직접 붙여넣으면 입력이 중복되어 파손된다. 50줄 이상은 반드시 `/tmp/` 경유.
4. **git 명령은 별도로 제공**: 파일 작업 후 `cd /workspaces/seoulcp_pub && git add ... && git commit -m "..." && git push` 명령을 따로 안내.
5. **sed 구분자 주의**: 치환 대상에 `|`, `/`가 포함되면 구분자 `|`가 아니라 `@` 또는 `#` 사용.
6. **계획 미리 나열 금지**: 한 번에 하나씩 진행. 여러 선택지는 요약만. 원장님이 요청한 작업 스타일.

### 운영 긴급 대응 (장애·공격 발생 시)

| 상황 | 참조 문서 |
|---|---|
| Vercel Firewall 규칙 변경·점검 | [docs/s8-operations/vercel-firewall-rules-policy.md](./docs/s8-operations/vercel-firewall-rules-policy.md) |
| Vercel Pro→Hobby 다운그레이드 판단 | [docs/s8-operations/vercel-downgrade-policy.md](./docs/s8-operations/vercel-downgrade-policy.md) |
| 과거 사건 기록 (OPS-001~006) | `docs/s8-operations/incidents/incident-00N-*.md` |
| 봇 공격 대응 이력 | OPS-002(중국 AS), OPS-004(claudebot), OPS-005(claudebot 2차), OPS-006(oai-searchbot) |

### 핵심 계정·환경

- **SCP 관리자**: seoulclinicpick@gmail.com (role: admin, clinic_id: null)
- **병원회원 (참의원)**: idcharm23@gmail.com (role: clinic_staff, clinic_id: 6)
- **Vercel 환경변수** (`.env.local`): `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` — 실제 값은 Vercel Project Settings → Environment Variables
- **Supabase 플랜**: Free (Nano, 2026-12-17 기준). 과도한 요청 시 Supabase Restart는 원인 확정 후.
- **Vercel 플랜**: Pro ($20/월, OPS-006 복구 중). 다운그레이드 D-day: 2027-01-19 (상세는 vercel-downgrade-policy.md).

### 백업

Supabase DB는 매일 KST 09:00에 GitHub Actions(`.github/workflows/backup.yml`)가 `supabase db dump` → `seoulcp/db-backup/`(Private)에 직접 커밋 (roles·schema·data.sql). 상세: `docs/s3-completed/s3-03-backup.md`. 백업 실패 시 https://github.com/cyjung23/seoulcp/actions 에서 Re-run.

**관련 의사결정**: DEC-048 (저장소 이원화), DEC-055 (백업 아키텍처), DEC-059 (백업 위치 seoulcp 확정), DEC-058 (seoulcp.com 메인 유지, DEC-056 번복).

---

## 팀 구성

| 팀 | 역할 |
|---|---|
| 원장 (Chase) | 최종 의사결정권자 — 전체 승인, 시술 콘텐츠 감수 |
| 기획1팀 | 총괄 기획·개발 — 코드 수정, DB 변경, 아키텍처, 배포 |
| 기획2팀 | 보조 기획 — 콘텐츠 초안, 데이터 정리, 번역, 리서치 |
| 마케팅1팀 | 마케팅 자문 — 전략 자문, 고도 분석 |
| 마케팅2팀 | 마케팅 실무 — SEO, 광고, 키워드 리서치, SNS |

의사결정: 코드·DB·아키텍처는 기획1팀, 콘텐츠·번역은 기획2팀, 마케팅 실무는 마케팅2팀이 수행하고 **최종 승인은 원장**.

---

## 문서 구조

| 폴더 | 내용 | 대표 문서 |
|---|---|---|
| `s0-meta/` | AI 온보딩·스타일 가이드·실수 모음 | `ai-onboarding.md`, `ai-pitfalls.md`, `doc-style-guide.md` |
| `s1-master/` | 프로젝트 개요, DB 스키마, 아키텍처 | — |
| `s2-data/` | 데이터 현황, 커버리지, changelog | `s2-06-changelog.md` (최신 버전·변경 이력) |
| `s3-completed/` | 완료 작업 이력 (SEO, i18n, GEO 등) | — |
| `s4-active/` | 진행/보류 작업, 요약표 | `s4-06-summary-table.md` (활성 작업 현황) |
| `s5-decisions/` | 의사결정 로그 (DEC-001~) | — |
| `s6-roadmap/` | 단기/중기/장기 로드맵 | `s6-07-milestones.md` |
| `s7-handover/` | 세션 간 인수인계 문서 | — |
| `s8-operations/` | 운영 가이드, 사건 기록, 병원 이력 | `vercel-firewall-rules-policy.md`, `vercel-downgrade-policy.md`, `clinics/clinic-{ID}-{slug}.md`, `incidents/` |

**현재 상태(최신 버전·활성 작업·사건 이력)는 각 대표 문서에서 직접 확인**한다. README에는 변동 정보를 두지 않는다.

### 병원 요청 처리 (clinic timeline 방식, 2026-11-13~)

1. clinic_id 확인
2. `ls docs/s8-operations/clinics/clinic-{ID}-*.md` 실행
3. 파일 존재 → 하단에 `### YYYY-MM-DD — 제목 (티켓ID)` 섹션 append
4. 파일 없음 → `cp docs/s0-meta/clinic-file-template.md` 복사 후 작성
5. 작업 완료 후 changelog·summary-table에 **포인터 1행**만 추가

상세는 `docs/s0-meta/doc-style-guide.md`.
