---
name: my-production-data
description: "반도체 후공정 생산·품질 데이터(data/*.parquet, DuckDB) 분석 스킬. 로트·설비·공정 이력·시험 결과·센서·정비 테이블의 뜻, 지표 계산, 쿼리 패턴을 담는다. 이 폴더 데이터로 (1) 시험 fail률·재시험 집계, (2) 로트·공정·설비별 품질 비교, (3) 설비 센서·정비 이력 확인을 하거나, 이 데이터에 대해 SQL을 쓸 때 사용한다."
---

# 생산·품질 데이터 분석

반도체 후공정 공장의 **합성 데이터**(수업용)다. 제품 네 종류(M-100 ~ M-400)를 로트 단위로 증착 → 식각 → 본딩 → 패키징 네 공정에 통과시키고, 시험 네 가지(외관 · 치수 · 전기특성 · X-ray)를 한다.

- 기간: 2024-07-01 ~ 2025-12-31
- 컬럼 뜻과 회사 규칙의 원문: `docs/데이터_사전.md`
- 테이블 관계도: `erd.html`

## SQL 문법: DuckDB

- **어디서 돌리나**: MCP `edata9-data`의 `query` 도구(읽기 전용, SELECT · WITH 한 문장). 테이블은 `data/<이름>.parquet`이 같은 이름의 view로 잡혀 있다 — `FROM test_results`처럼 이름만 쓴다.
- **안전한 나눗셈**: `a / NULLIF(b, 0)`. 정수끼리 나누면 소수가 나오므로 비율은 `100.0 * a / NULLIF(b, 0)`.
- **조건부 집계**: `COUNT(*) FILTER (WHERE result = 'fail')`
- **날짜**: `strftime(d, '%Y-%m')`(월 문자열), `date_trunc('month', d)`, `d + 2`(날짜 + 일수), `d2 - d1`(일수 차), `dayofweek(d)`(0 = 일요일, 6 = 토요일)
- **그룹**: `GROUP BY ALL`을 쓸 수 있다.
- **마지막 값**: `arg_max(result, attempt)` — 가장 큰 attempt의 result.
- **쓰면 안 되는 단어**: 읽기 전용 검사가 `create · set · load · call · copy · update · delete` 등이 들어간 SQL을 막는다(작은따옴표 안 문자열은 괜찮다).

---

## 엔티티 구분

**"로트"** = `lots` 한 행. 한 번에 투입한 제품 묶음(`lot_id`). 투입 수량 `qty_in`(800 ~ 1,200개).

**"설비"** = `equipment` 한 행(`equip_id`, EQ01 ~ EQ60). 공정마다 15대: EQ01–15 증착, EQ16–30 식각, EQ31–45 본딩, EQ46–60 패키징.

**"시험"이라는 말은 세 가지로 갈린다 — 무엇을 세는지 먼저 정한다:**
- **시험 1건**: 로트 × 시험 항목의 한 번 시도 = `test_results` 한 행(`test_id`)
- **로트 × 항목**: 재시험을 하면 같은 로트·항목에 행이 두 개(attempt 1, 2)
- **로트**: 시험 항목 4개를 묶은 단위

**관계** (데이터로 값이 이어지는 것을 확인함):
- `lots` 1 : 1~4 `process_runs` (`lot_id`) — 로트당 공정 4단계, 기간 끝 로트는 덜 있음
- `lots` 1 : 0~6 `test_results` (`lot_id`) — 항목 4개 × 시도 1~2회
- `equipment` 1 : N `process_runs` · `equipment_daily` · `maintenance_logs` (`equip_id`)
- `process_runs` → `equipment_daily`: `equip_id` + `run_date = sensor_date` (공정의 약 73%만 이어짐)

자세한 것: `references/entities.md`

---

## 용어

| 용어 | 뜻 | 메모 |
|---|---|---|
| 첫 시도 | `attempt = 1` | 사전의 fail률은 보통 이것 기준 |
| 재시험 | `attempt = 2` | 첫 시험 2일 뒤. 첫 시도가 fail인 건에만 있음(전부 하지는 않음) |
| fail / pass | `result` 값 | fail일 때만 `defect_type`이 있고 `defect_qty > 0` |
| 정기PM | 예방 정비(`log_type = '정기PM'`) | 설비마다 약 90일 주기 |
| 긴급수리 | `log_type = '긴급수리'` | |
| 투입일 | `lots.start_date` | 공정은 투입일 +0(증착) · +1(식각) · +2(본딩) · +3(패키징)일, 첫 시험은 +5~6일 |

---

## 기본 필터

**항상 거를 것은 없다.** 테스트·내부 데이터를 나타내는 열이 없고, 모든 행이 실제 생산 기록이다.

- 지표마다 빼는 것(예: 시험이 다 끝나지 않은 로트)은 그 지표의 정의서 `exclusion`을 따른다. 모든 쿼리에 일괄로 걸지 않는다.

---

## 지표

**지표를 세 달라는 말을 받으면 `metrics/`의 정의서를 먼저 읽고 그 SQL대로 센다. 답의 첫 줄에 따른 정의서 id를 적는다. 정의서가 없는 지표는 세지 말고 정해야 할 가정(분모 · 기간 · 제외)을 먼저 묻는다.** (프로젝트 CLAUDE.md 규칙)

### 첫 시도 fail률 (`first_attempt_fail_rate`)
- **정의서**: `metrics/첫시도_fail률.json` — 숫자는 반드시 이 파일의 `sql`로 낸다
- **뜻**: 그 달 첫 시도 시험 중 fail 비율
- **계산**: 첫 시도 fail 건수 ÷ 첫 시도 시험 건수 × 100 (시험 1건 = 로트 × 항목)
- **기간**: 월, 시험일(`test_date`) 기준
- **제외**: 시험 4개 항목의 첫 시도가 다 있지 않은 로트
- **최소 표본**: 분모 200건

자세한 것과 정의서가 없는 지표: `references/metrics.md`

---

## 데이터 최신성

정적 파일이다(갱신 없음). 모든 날짜 열의 마지막 값이 2025-12-31.

```sql
SELECT MAX(test_date) AS latest_test, (SELECT MAX(start_date) FROM lots) AS latest_lot FROM test_results
```

- 2025-12-29 ~ 31에 투입된 로트는 공정·시험이 데이터 밖으로 넘어가 일부만 있다.
- 강사 원본의 `../domain-data/다음달/`(2026-01까지 늘어난 파일)은 이 폴더 데이터에 들어 있지 않다.

---

## 참고 파일

| 영역 | 파일 | 쓰는 때 |
|---|---|---|
| 엔티티 | `references/entities.md` | 로트 · 설비 · 시험 단위와 관계 |
| 지표 | `references/metrics.md` | 정의서가 있는 지표, 아직 정해야 할 지표 |
| 생산 | `references/tables/production.md` | `lots` · `process_runs` · `equipment` |
| 품질 | `references/tables/quality.md` | `test_results` |
| 설비 상태 | `references/tables/equipment.md` | `equipment_daily` · `maintenance_logs` |

---

## 자주 쓰는 쿼리

### 월별 · 항목별 첫 시도 fail 현황 (탐색용 — 보고 숫자는 정의서 SQL로)
```sql
SELECT strftime(test_date, '%Y-%m') AS month, test_item,
       COUNT(*) FILTER (WHERE result = 'fail') AS fails,
       COUNT(*) AS tests,
       ROUND(100.0 * COUNT(*) FILTER (WHERE result = 'fail') / NULLIF(COUNT(*), 0), 2) AS fail_pct
FROM test_results
WHERE attempt = 1
  AND test_date BETWEEN DATE '2025-12-01' AND DATE '2025-12-31'
GROUP BY ALL
ORDER BY test_item
```

### 첫 시도 fail과 그 재시험을 한 줄로
```sql
WITH first_try AS (SELECT lot_id, test_item, result FROM test_results WHERE attempt = 1),
     retry     AS (SELECT lot_id, test_item, result FROM test_results WHERE attempt = 2)
SELECT COUNT(*) AS first_fails,
       COUNT(r.lot_id) AS retested,
       COUNT(*) FILTER (WHERE r.result = 'pass') AS retest_pass
FROM first_try f LEFT JOIN retry r USING (lot_id, test_item)
WHERE f.result = 'fail'
```

---

## 문제 해결

### 신입이 하는 실수
- **재시험을 섞어 센다**: `test_results`에는 재시험(`attempt = 2`)도 한 행으로 들어 있다. attempt를 보지 않고 `COUNT(*)`나 `SUM(defect_qty)`를 하면 재시험한 로트·항목을 두 번 센다(2025-12: 첫 시도 680건 vs 전체 704건). → 첫 시도만 볼 때는 `WHERE attempt = 1`, 최종 결과를 볼 때는 로트 × 항목마다 `arg_max(result, attempt)`로 한 줄을 만든 뒤 센다. 어느 쪽인지 정하지 않았으면 묻는다.

### 접근
- `query` 도구는 결과의 앞 20행만 보여 준다. 전체 행 수는 결과 첫 줄에 나온다 — 큰 결과는 집계해서 본다.
