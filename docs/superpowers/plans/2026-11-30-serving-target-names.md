# fmkorea 서빙 판정에서 영입 대상 이름의 힘 줄이기 · #556 재검토 구현 계획

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** fmkorea 글을 화면에 남기는 판정에서 영입 대상 · 링크 선수 이름이 다른 구단 근황 글을 끌어오지 않게 하고, #556 이 뺀 아스날 경기 글 (`88e35b0a`) 을 되살린다.

**Architecture:** `run._serving_kept` 의 이름 갈래를 1군 (squad · manager) 이름과 나머지 확정 이름으로 가른다.
1군 이름은 지금처럼 인정하고, 나머지 이름은 그 글에 표시하는 이적 단계가 있을 때만 인정한다.
연결 집합 SQL (`LINKED_HASHES_SQL`) 도 같은 기준으로 바꾸고, 보관 선수가 주역인 글은 「표시 단계가 있거나 요약에 아스날이 있을 때」 인정한다.

**Tech Stack:** Python 3.11 · SQLAlchemy · pytest (sqlite 메모리 DB)

**Spec:** 별도 설계 문서 없음 · 결정은 2026-11-15 · 11-30 세션의 사용자 결정 (아래 「결정」 절) 과 운영 DB 실측이다 · 검토 원자료는 세션 메모리 `review-2w-2026-11-15`

## 배경

2주 수집 검토 (2026-11-15) 에서 홈 「선수 · 팀 뉴스」 · 가십에 아스날 낱말이 없는 카드 66장을 읽었고, 그중 40장이 다른 구단 글이었다.

- **원인** — fmkorea 글은 제목에 확정 선수 한국어 이름이 있으면 남는다 · 이 목록 (`PlayerStore.confirmed_ko_names`) 은 84명이고 1군 41명 말고도 영입 대상 · 링크 선수 37명이 섞여 있다
- **예** — 「맨유 복귀 임박한 마커스 래시포드」 · 「웨스트햄, 스콧 파커 감독 선임」 (알렉스 스콧과 성이 겹침) · 「첼시 알론소 감독, 홈 패배로 인한 허니문 종료와 위기」
- **#556 (2026-10-21)** — 보관 선수 연결은 표시 단계가 있을 때만 인정하게 바꿨다 · 그 뒤 「이삭의 사례는 페널티킥을 얻으려면 선수들이 일부러 넘어져야 한다는 뜻일까?」 (`88e35b0a` · 요약 「아스날과 리버풀의 경기 중 팀버가 이삭의 유니폼을 잡아당긴 장면…」) 이 빠졌다 · 주역은 보관 선수 이삭 · 팀버는 언급 · 단계 `other`

## 결정 (사용자)

| 항목 | 결정 |
| --- | --- |
| ③ (가) 다른 구단 글 (2026-11-15) | B · 규칙을 고친다 · 먼저 재서 보여 준다 |
| ③ (나) `88e35b0a` (2026-11-15) | 「아스날 글이 빠진 것」 · #556 규칙 재검토 |
| 규칙 (2026-11-30) | V3 · 1군 이름은 그대로 · 영입 대상 이름은 표시 단계가 있을 때만 · 보관 선수 주역 글은 표시 단계 또는 요약에 아스날 |

## 작업 원칙 (Karpathy 4원칙 · CLAUDE.md 「행동 가이드라인」)

구현 · 리뷰는 CLAUDE.md 의 4원칙을 지킨다.
특히 아래 둘은 이 계획에서 리뷰가 Important 로 다룬다.

- **요청 밖 변경 금지** — Files 목록 밖 파일을 고치지 않는다 · 수집 단계 fmkorea 필터 (84명) 와 명단 정리 (떠난 선수가 squad 로 남은 일) 는 이 계획 밖이다
- **근거 없는 단정 금지** — 숫자와 사실은 실행한 명령이나 읽은 파일에 닿아야 한다 · 닿지 않으면 「추정」 이라고 쓴다

## 가정과 확인

| 가정 | 확인 방법 · 결과 |
| --- | --- |
| 새 규칙은 지금보다 다른 구단 글 46건을 빼고 `88e35b0a` 1건을 넣는다 | 2026-11-30 VM `5c37a6f` 에서 제품 함수로 읽기 전용 측정 · fmkorea 서빙 대상 795 · 지금 526 남음 → 481 · 뺀 46건 제목은 모두 다른 구단 근황 (첼시 알론소 · 래시포드 · 알바레스 · 레앙 · 아센시오 등) |
| 측정에 쓴 「지금 규칙」 이 실제 SQL 과 같다 | 연결 집합을 파이썬으로 다시 짠 결과가 `LINKED_HASHES_SQL` 결과와 같다 (1,406 = 1,406) |
| 1군 = `category IN ('squad', 'manager')` | 운영 확정 선수 = squad 40 · manager 1 · director 6 · external 37 · 수집 범위 판정의 이름 재료 (`PlayerStore.scope_roster`) 와 같은 정의 |
| director 를 1군에 넣지 않아도 아스날 글이 빠지지 않는다 | director 6명 중 「하비에르 알론소」 는 첼시 감독 사비 알론소다 (명단 오등재) · 넣으면 첼시 글이 되살아난다 · 측정에서 뺀 46건에 베르타 · 이크발 등 구단 직원 글은 없다 |
| 「요약에 아스날」 예외를 이름 갈래에도 걸면 다른 구단 글이 들어온다 | 측정 V2 · 「벤트너가 회상하는 유벤투스 시절」 (`bc101dc6`) · 「사비 알론소의 첼시, 10년 전 콘테와 같은 시험대」 (`abe08026`) 가 함께 남는다 · 그래서 예외는 보관 선수 연결에만 건다 |
| 예외가 앞으로 들일 글은 대부분 아스날 글이다 | 보관 선수 주역 · 단계 없음 · 요약에 아스날인 글은 서빙 입력 전체 소스에서 15건 · 「아스날, 리버풀전 VAR 판정 논란 속 1-0 승리」 등 대부분 제목부터 아스날 기사 · 예외는 `abe08026` 하나 (지금도 남아 있는 글) |
| 2주 검토 66장 중 지금 남은 fmkorea 틀린 글 36장 가운데 32장이 빠지고 맞는 글 4장은 남는다 | 66장 표 (세션 메모리) 의 해시를 측정 결과에 대 봄 · 남는 틀린 글 4장은 떠난 선수 (제주스 · 은케티아) 가 squad 로 남은 명단 문제 |
| 이 계획의 코드를 운영 데이터에 돌리면 측정 V3 와 같다 | 2026-11-30 브랜치 `run.py` 를 VM 에서 읽기 전용으로 실행 · fmkorea 남김 526 → 481 · 새로 남는 글 `88e35b0a` 하나 · 빠짐 46 · fmkorea 밖 행 수 같음 · 연결 집합 1,406 → 1,369 |
| 판정에 쓰는 요약은 렌더 입력 행에 있다 | `SERVING_SELECT_SQL` 이 `summary_ko` 를 읽는다 · SQL 쪽은 `articles.summary_ko` 를 직접 본다 |

## 더 단순한 꼴과 버린 이유

| 더 단순한 꼴 | 버린 이유 |
| --- | --- |
| 이름 목록을 1군 41명으로만 줄인다 (영입 대상 이름은 아예 안 본다) | 영입 대상의 이적 기사 (제목에 아스날이 없는 「프레스네다, 이적 협상」 꼴) 가 빠진다 · 단계가 붙은 글은 남겨야 한다 |
| #556 을 되돌린다 (보관 선수는 단계 없이도 인정) | 10-21 에 확인한 다른 구단 글 4건 (비니시우스 세비야전 분석 등) 이 되살아난다 |
| 「요약에 아스날」 예외를 모든 갈래에 건다 (V2) | 다른 구단 글 2건이 함께 남는다 (위 가정 표) |
| 40장을 손으로 숨긴다 | 같은 꼴의 글이 다시 들어오면 또 생긴다 · 사용자가 B 를 골랐다 |

## Global Constraints

- 파이썬은 워크트리의 3.11 가상환경으로 돌린다 (`uv run --project . --extra dev pytest`)
- 전체 테스트 기준 = 1,985 통과 · 89 skip (DB 없이 · `2986445` · 2026-11-30)
- 1군 = `players.status = 'confirmed' AND category IN ('squad', 'manager')`
- 표시 단계 = `transfer_stage.STAGE_ENUMS` (배지 · #556 과 같은 목록)
- 「요약에 아스날」 = `summary_ko` 에 `아스날` · `아스널` · `arsenal` (대소문자 무시) 중 하나
- fmkorea 밖 소스의 서빙은 바꾸지 않는다 · DB 는 바꾸지 않는다 (렌더 입력만 거른다)

## Review Focus

- **1군 이름과 성이 겹치는 영입 대상** — 1군 쪽 판정이 먼저라 단계를 묻지 않는다 (Task 1 시험)
- **영입 대상 이름 + 표시 단계** — 단계가 있으면 남는다 (Task 1 시험)
- **영입 대상 이름 + 제목에 아스날** — 구단 키워드 갈래가 먼저라 단계 없이도 남는다 (Task 1 시험)
- **보관 선수 주역 + 단계 없음 + 요약에 아스날 없음** — #556 처럼 빠진다 (Task 1 시험)
- **확정 영입 대상이 주역인 글 + 단계 없음 + 요약에 아스날** — 예외는 보관 선수에만이라 빠진다 (Task 1 시험)
- **영입 대상 목록이 빔** — `is_arsenal_relevant` 는 빈 목록을 「필터 없음」 으로 읽어 참을 돌려준다 · 목록이 비면 영입 대상 갈래를 묻지 않는다 (Task 1 시험 · 구현 중 변이 시험으로 찾음)

## 알고 두는 한계 (고치지 않음)

- **떠난 선수가 squad 로 남은 일** — 제주스 · 은케티아 근황 글 4장은 남는다 (명단 정리 안건)
- **director 에 섞인 「하비에르 알론소」** — 1군에 넣지 않아 지금은 영향이 없다 · 명단 정리 안건
- **「알론소의 첼시」 (`abe08026`)** — 보관 선수 주역 · 요약에 아스날이라 지금처럼 남는다 · 뜻으로만 `88e35b0a` 와 갈린다
- **수집 단계 fmkorea 필터** — 여전히 84명으로 받는다 · 화면에서만 거른다

---

### Task 1: 서빙 판정을 1군 이름과 영입 대상 이름으로 가르기

**Files:**
- Modify: `src/bullet_in/storage/players.py` (`squad_ko_names` 추가)
- Modify: `src/bullet_in/run.py` (`LINKED_HASHES_SQL` · `_serving_kept` · `serving_rows` · `publish` 호출 · 주석)
- Modify: `src/bullet_in/confirm_player.py` (`_render` 호출)
- Modify: `docs/runbook/2026-07-19-enrich-only-pass.md` · `docs/runbook/2026-08-28-rendering-the-home-page-before-you-deploy-it.md` · `docs/runbook/2026-08-29-spelling-dictionary-expansion.md` (`serving_rows` 스니펫에 `squad_names` · 최종 리뷰에서 추가 · 안 고치면 붙여 넣는 순간 `TypeError`)
- Test: `tests/test_run_cliff_alert.py` (sqlite 스키마에 `category` · `summary_ko` · 새 시험)

**Interfaces:**
- Produces: `PlayerStore.squad_ko_names() -> set[str]` · `serving_rows(rows, *, relevance_terms, player_names, squad_names, linked=None, since=...)`
- `_serving_kept(row, terms, names, surnames, linked, target_names=(), target_surnames=())`

- [ ] **Step 1: 실패하는 시험을 쓴다**

`serving_rows` 시험 (이름 갈래) — `squad_names` 를 넘긴다.

```python
V3_NAMES = {"칼빈 디오망데", "얀 디오망데", "마커스 래시포드"}
SQUAD = {"칼빈 디오망데"}                 # 1군 — 나머지 둘은 영입 대상 쪽

def test_target_name_without_a_stage_is_dropped():
    assert _keep([_staged("맨유 복귀 임박한 마커스 래시포드", "other")]) == []

def test_target_name_with_a_displayable_stage_is_kept():
    assert _keep([_staged("마커스 래시포드, 이적 협상 진전", "negotiating")]) == ["t1"]
```

- 1군 이름은 단계 없이 남는다 · 제목에 아스날이 있으면 영입 대상 이름이어도 남는다
- 연결 SQL — 확정 external 주역 + 단계 `other` → 빠짐 · `interest` → 남음 · 확정 squad 주역 + `other` → 남음
- 연결 SQL — 보관 주역 + 단계 `other` + 요약 「아스날과 리버풀의 경기 중…」 → 남음 · 요약에 아스날 없음 → 빠짐
- 연결 SQL — 확정 external 주역 + 단계 `other` + 요약에 아스날 → 빠짐 (예외는 보관 선수에만)

- [ ] **Step 2: 시험이 실패하는 것을 본다**

Run: `uv run --project . --extra dev pytest -q tests/test_run_cliff_alert.py`
Expected: 새 시험 FAIL (`squad_names` 인자 없음 · SQL 이 `category` · `summary_ko` 를 안 봄)

- [ ] **Step 3: 구현한다**

- `PlayerStore.squad_ko_names()` — `status='confirmed' AND category IN ('squad','manager') AND ko_name IS NOT NULL`
- `LINKED_HASHES_SQL` — 확정은 `category IN ('squad','manager')` 이거나 표시 단계 · 보관은 아스날 링크 기록이 있고 (표시 단계 이거나 요약에 아스날)
- `serving_rows` — 1군 성 = `roster_surnames(squad)` · 영입 대상 = `player_names - squad` · 영입 대상 성 = `roster_surnames(대상)`
- `_serving_kept` — 지금 네 갈래 (1군 이름 · 1군 성 · 연결) 다음에 영입 대상 이름 · 성 갈래 · 걸리면 표시 단계일 때만 남김 · 제목 마스킹은 지금과 같은 것을 쓴다
- `publish` · `confirm_player._render` — `squad_names=PlayerStore(engine).squad_ko_names()` 를 넘긴다

- [ ] **Step 4: 시험이 통과하는 것을 본다**

Run: `uv run --project . --extra dev pytest -q`
Expected: 전체 통과 (기준 1,985 + 새 시험)

- [ ] **Step 5: 커밋한다**

```bash
git add src/bullet_in/storage/players.py src/bullet_in/run.py src/bullet_in/confirm_player.py tests/test_run_cliff_alert.py docs/superpowers/plans/2026-11-30-serving-target-names.md
git commit
```

### Task 2: 배포 확인 (머지 뒤 · 세션이 한다)

**Files:**
- 바꾸는 파일 없음 · 확인 대상 렌더 로그 「fmkorea 무관 글 서빙 제외」 (`src/bullet_in/run.py` `publish`) · 배포본 `article/` 상세 페이지

- [ ] VM 커밋 · judge 「반영 완료」
- [ ] 렌더 로그 「fmkorea 무관 글 서빙 제외 N건」 이 지금보다 약 46 늘었는지 (추정 · 그사이 새 글에 따라 달라진다)
- [ ] 배포본에서 `88e35b0a` 상세 페이지가 있고 `bb9f25cb` · `0775abee` 가 없는지
