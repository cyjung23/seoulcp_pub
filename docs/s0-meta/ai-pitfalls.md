# AI 반복 실수 모음 및 교정법

이 문서는 과거 AI 세션에서 반복된 실수를 기록하고, 신규 AI가 같은 실수를 반복하지 않도록 교정법을 제공합니다.

**최종 갱신**: 2026-12-17 (기획팀5.5, 실수 8·9 추가)
**적용 대상**: 모든 신규 AI 세션 (기획팀5.5 포함)

---

## 원장님 작업 스타일 규칙 (최우선)

AI는 다음 스타일 규칙을 따라야 합니다. 위반 시 토큰 낭비와 작업 지연이 발생합니다.

1. **계획 미리 나열 금지**: 여러 단계 계획을 한꺼번에 길게 나열하지 말 것. 한 단계씩 진행하고 결과 확인 후 다음 단계 제시.
2. **선택지는 요약만**: 3개 이상 옵션 제시할 때는 각 1~2줄 요약. 상세 설명은 원장이 선택한 옵션에 대해서만.
3. **간결한 답변**: 불필요한 서론·요약·마무리 말 생략. 결론부터, 근거는 짧게.
4. **스크린샷 요청 우선**: UI 메뉴/상태 확인 필요 시 추측하지 말고 스크린샷 요청.
5. **원장이 직접 수행하는 작업은 명령어만**: 설명 길게 쓰지 말고 복사·붙여넣기 가능한 명령 블록 제공.

---

## 실수 1. 긴 heredoc을 터미널에 직접 붙여넣어 입력 파손

**증상**: 50줄 이상의 heredoc 블록을 터미널에 붙여넣으면 shell 자동완성·히스토리·입력 버퍼와 충돌해 각 줄이 중복되거나 잘려 heredoc이 깨진다. 특히 heredoc 내부에 삼중 백틱 코드블록이 있으면 shell이 파싱 중 멈춘다.

**발생 사례 (2026-12-17 세션)**:
- seoulcp/README.md 교체 시 터미널에 heredoc 붙여넣기 → 각 줄이 2번씩 중복 입력
- ai-pitfalls.md 작성 시 내부 SQL 코드블록의 백틱이 heredoc 파서와 충돌 → 중간 멈춤
- 과거 세션의 긴 awk one-liner도 같은 이유로 파손

**교정법**:
- **50줄 이상은 반드시 `/tmp/` 경유**: 임시 파일 먼저 만들고 `cp`로 교체
- **heredoc 내부에 삼중 백틱 코드블록 포함 시 블록 분할**: 각 20줄 내외로 여러 번 `>>` append
- heredoc 종료 태그는 파일마다 고유하게 (`BLOCK1_EOF`, `PITFALLS_EOF` 등)
- 변수 치환 차단: heredoc 구분자를 작은따옴표로 감싸기 (`'EOF'`)

---

## 실수 2. sed 구분자 `|` 또는 `/` 충돌

**증상**: `sed 's|pattern|replacement|'` 형식에서 pattern/replacement에 `|`가 포함되면 sed가 구분자를 오인해 치환이 안 되거나 에러.

**발생 사례 (2026-12-11 세션)**:
- 마크다운 테이블 행(`|` 다수 포함)을 sed로 치환 시도 → 라인 12가 미교체됨
- `@` 구분자로 재시도하여 성공

**교정법**:
- 치환 대상에 특수문자가 많으면 **구분자를 `@` 또는 `#`로 변경**: `sed 's@pattern@replacement@'`
- 여러 줄 치환이 필요하면 sed 대신 `head`+`cat`+`tail` 재조립 사용

---

## 실수 3. 다국어 컬럼명 혼동

**증상**: Supabase 테이블에 `category` (영문 enum, CHECK 제약)와 `category_ko`/`category_en` (라벨 문자열)이 별개로 존재. AI가 `category`에 한글 값을 INSERT하면 CHECK 제약 위반.

**발생 사례 (2026-12-11 세션)**:
- `encyclopedia` INSERT 시 `category='부작용·교정'` 지정 → CHECK 제약 위반 (허용값: treatment/device/surgery)
- 올바른 방식: `category='treatment'`, `category_ko='부작용·교정'`, `category_en='Side Effect Correction'`

**교정법**:
- 신규 테이블에 INSERT 전에 **반드시 스키마와 CHECK 제약 조회**:

      SELECT column_name, data_type, is_nullable, column_default
      FROM information_schema.columns
      WHERE table_name = 'encyclopedia';

      SELECT conname, pg_get_constraintdef(oid)
      FROM pg_constraint WHERE conrelid = 'encyclopedia'::regclass;

- 다국어 필드: `_ko`/`_en`/`_ja`/`_zh` 접미사 확인. 접미사 없는 필드는 영문 enum/식별자일 가능성 높음

---

## 실수 4. NOT NULL 숨은 컬럼 누락 (category_order, sort_order 등)

**증상**: INSERT 쿼리에서 명시 안 한 컬럼이 NOT NULL인데 default도 없으면 `23502` 에러로 전체 트랜잭션 롤백.

**발생 사례 (2026-12-11 세션)**:
- `standard_treatments` INSERT 시 `category_order` 누락 → 23502 에러
- `sort_order`도 비슷한 패턴으로 반복 발생

**교정법**:
- INSERT 전에 **전체 컬럼 + NOT NULL + default 조회** 필수:

      SELECT column_name, is_nullable, column_default
      FROM information_schema.columns
      WHERE table_name = 'standard_treatments'
      ORDER BY ordinal_position;

- 동일 카테고리의 기존 레코드에서 `category_order`, `sort_order` 참조값 먼저 확인
- 복잡한 INSERT는 **단일 트랜잭션으로 묶지 말고 단계별 분리**. 오류 시 롤백 범위 최소화

---

## 실수 5. 외래키 순서 위반

**증상**: 자식 테이블(`treatment_concerns`)에 INSERT 시 부모 레코드(`treatments.id = 894`)가 아직 생성 전이면 `23503` 외래키 위반.

**발생 사례 (2026-12-11 세션)**:
- 바이오본드주사 등록 트랜잭션에서 `treatment_concerns`가 `treatments` INSERT 전에 실행되어 FK 위반
- 해결: STEP 1 `treatments` INSERT → RETURNING id 확보 → STEP 2 자식 테이블 INSERT로 분리

**교정법**:
- 외래키 의존 순서 준수: `standard_treatments` → `treatments` → `clinic_treatments`/`treatment_concerns` → `encyclopedia` → `encyclopedia_treatment_map`
- 각 STEP마다 **RETURNING id**로 생성된 ID 확보 후 다음 STEP에 사용
- 전체 트랜잭션을 한 번에 실행 금지. 단계별 커밋 후 결과 확인

---

## 실수 6. seoulcp Codespace에서 seoulcp_pub push → 403

**증상**: `/workspaces/seoulcp` 디렉토리는 `seoulcp` 저장소 권한만 가짐. 여기서 `/workspaces/seoulcp_pub`로 cd 후 push해도 토큰 범위 불일치로 `403 Permission denied`.

**발생 사례 (2026-12-11 세션)**:
- 로컬 commit `a836c13` 성공 → push 시 403
- 원인: seoulcp Codespace에서 작업 중이었음 (seoulcp_pub Codespace 아님)

**교정법**:
- 문서 작업 시 **작업 디렉토리와 remote를 먼저 확인**:

      pwd                # /workspaces/seoulcp_pub 이어야 함
      git remote -v      # origin이 seoulcp_pub이어야 함

- push 실패 시 `seoulcp_pub` 전용 Codespace를 새로 열어 거기서 재push
- 패치 파일(`.patch`)로 변경 사항만 추출해서 올바른 Codespace에 적용하는 방법도 가능

---

## 실수 7. UI 메뉴 안내 부정확 (Supabase/Vercel 등)

**증상**: AI가 추측으로 메뉴 경로를 안내했으나 실제 UI에는 해당 메뉴가 없음. 원장이 "안 보여"라고 반복 지적.

**발생 사례 (2026-11~12월 다수)**:
- Supabase Query Performance 메뉴 위치 오안내
- Vercel Firewall "AI Bots" 섹션 위치 오안내
- Vercel Spend Management 링크 오안내
- 매번 원장이 스크린샷 공유 후 교정

**교정법**:
- UI 안내 전에 **최신 공식 문서 검색 필수**. 메뉴 구조가 자주 바뀌는 플랫폼(Vercel, Supabase)은 특히
- 추측으로 메뉴명 제시 금지. 확실하지 않으면 **"현재 화면 스크린샷 공유 요청"**이 먼저
- 안내 후 원장이 "안 보여"라고 하면 추가 추측하지 말고 즉시 스크린샷 요청

---

## 실수 8. 터미널 제어문자(OSC 633)가 문서에 혼입

**증상**: 파일 1행 제목 앞에 `ESC]633;E;head -n 5 /tmp/...;<uuid>BEL ESC]633;C BEL` 형태의 문자열이 붙음. 에디터에서는 잘 안 보이지만 GitHub raw·AI 크롤링에서는 그대로 노출됨.

**발생 사례 (이전 세션에서 혼입, 2026-12-17 발견)**:
- s4-06-summary-table.md, s2-06-changelog.md 1행 오염 → commit 126ed2b로 제거
- 원인 추정: VS Code 터미널 셸 통합이 출력하는 OSC 633 제어 시퀀스가, `head` 출력 등을 복사해 파일에 다시 붙여넣는 과정에서 함께 들어감

**교정법**:
- 터미널 출력을 복사해 파일 내용으로 붙여넣지 말 것. 재조립은 `head`/`tail`/`cat` 리다이렉션으로만
- 문서 commit 전 오염 검사 (실제 ESC 문자만 탐지):

      grep -rlP '\x1b\]633' /workspaces/seoulcp_pub/docs/ /workspaces/seoulcp_pub/README.md || echo "오염 없음"

- 오염 발견 시 줄 전체 교체보다 제어문자만 제거 (원문 보존):

      perl -i -pe 's/\x1b\]633;[^\x07]*\x07//g' 파일경로

- 확인은 `cat -A` 사용 (`^[`, `^G` 표시 여부)

---

## 실수 9. `-`로 시작하는 문자열을 명령 인자로 전달 → 명령 멈춤, 검증 누락

**증상**: perl·sed·grep 등에 `- `로 시작하는 문자열(마크다운 리스트 행)을 인자로 넘기면 옵션으로 해석됨. perl은 파일 대신 표준입력을 기다리며 터미널이 멈춤.

**발생 사례 (2026-12-17 세션)**:
- README·s7-03 치환 시 함수+perl 조합 사용 → `- ` 시작 5건에서 perl 입력 대기, Ctrl+D로 탈출
- 검증 플래그가 실패를 감지 못해 "OK" 오출력 (실제 8건 중 3건만 반영)
- /tmp 작업본 방식이라 실제 파일 영향 없음

**교정법**:
- `grep -nF -- '문자열'`로 행 번호 확인 → 행 내용 검증 → `sed -i 'Ns@.*@새 내용@'` 행 단위 교체
- 함수·perl 인자 전달식 일괄 치환 지양, 명령 블록은 짧게 하나씩
- 검증은 결과로: 치환 후 `diff`로 변경 행 수 확인
- 터미널 멈춤 시 Ctrl+C → 안 되면 Ctrl+D 또는 새 터미널
- 재발 사례 (2026-12-18): 작업본 검증 조건에서 `grep -qF '- **백업**: ...'` 사용 → `grep: invalid option -- ' '` → STOP (파일 무변경). 교정: `grep -qF -- '패턴'`처럼 패턴 앞에 `--`를 붙인다. grep·sed·perl 모두 동일.

---

## 기타 주의사항

- **모든 날짜는 KST 기준**. UTC 사용 시 명시
- **Supabase 플랜은 Free (Nano)**. 과도한 쿼리·백업은 Disk IO Budget 소진 유발
- **신규 public 테이블은 GRANT 필수** (Supabase 2026-10-30 정책, WO-040): 새 테이블은 Data API에 자동 노출되지 않음. 생성 직후 `GRANT SELECT ON public.테이블명 TO anon, authenticated;` 등 필요한 권한 + RLS 정책 설정. 기존 테이블은 영향 없음
- **Vercel Hobby 제약**: Custom Firewall Rules 3개, IP Blocking 10개. 다운그레이드 전 반드시 3개 이하로 축소
- **봇 공격 재발 주기 평균 10일**. 최근 공격 종료일 + 30일이 Hobby rolling window 종료 기준
- **커밋 메시지 컨벤션**: 코드는 `feat(...)` / 문서는 `docs(...)`. 상세는 `docs/s2-data/clinic-change-request-manual.md`

---

## 관련 문서

- `docs/s0-meta/ai-onboarding.md` — AI 세션 시작 체크리스트
- `docs/s0-meta/doc-style-guide.md` — 문서 스타일 가이드
- `docs/s0-meta/clinic-file-template.md` — 병원별 이력 파일 템플릿
- `docs/s8-operations/vercel-firewall-rules-policy.md` — Vercel Firewall 정책
- `docs/s8-operations/vercel-downgrade-policy.md` — Vercel 다운그레이드 정책
- `docs/s2-data/s2-06-changelog.md` — 버전별 변경 이력
