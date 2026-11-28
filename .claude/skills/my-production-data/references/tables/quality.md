# 품질 테이블

로트마다 시험 네 항목의 결과를 담는다.

---

## 빠른 참고

**업무 맥락**: 첫 시험은 투입 5~6일 뒤, 재시험은 첫 시험 2일 뒤. 첫 시도가 fail인 건 중 일부만 재시험한다.

**"시험 건수"가 갈리는 것**: 행(시도) / 로트 × 항목 / 로트. 먼저 정한다.

**기본 필터**: 없음. 지표는 정의서의 거르기·제외를 따른다.

---

## 주요 테이블

### test_results
**위치**: `data/test_results.parquet` (view `test_results`)
**설명**: 로트 × 시험 항목 × 시도 1회 = 1행
**기본 키**: `test_id` (`lot_id` + `test_item` + `attempt`도 유일)
**갱신**: 없음(정적), 2024-07-06 ~ 2025-12-31

| 컬럼 | 타입 | 설명 | 메모 |
|---|---|---|---|
| **test_id** | VARCHAR | 시험 번호 | |
| **lot_id** | VARCHAR | 로트 번호 | → `lots` |
| **test_item** | VARCHAR | 시험 항목 | 외관 · 치수 · 전기특성 · X-ray |
| **attempt** | INTEGER | 시도 차수 | 1 = 첫 시험, 2 = 재시험. **세기 전에 반드시 정한다** |
| **test_date** | DATE | 시험일 | 주말일 수 있음 |
| **result** | VARCHAR | 결과 | pass · fail |
| **defect_type** | VARCHAR | 불량 유형 | fail일 때만. 항목마다 2종 |
| **defect_qty** | INTEGER | 불량 수량 | pass는 0, fail은 8 ~ 71 |

**항목별 불량 유형**: 외관(스크래치 · 이물), 치수(두께편차 · 선폭편차), 전기특성(누설전류 · 단선), X-ray(보이드 · 접합불량)

**관계**: `lot_id` → `lots`. `process_runs`와는 직접 이어지지 않는다(둘 다 `lots`의 자식).

---

## 지표

| 지표 | 정의서 | 메모 |
|---|---|---|
| 첫 시도 fail률 | `metrics/첫시도_fail률.json` | 숫자는 정의서 SQL로 |

---

## 예시 쿼리

### 첫 시도만 세기
```sql
SELECT COUNT(*) FILTER (WHERE result = 'fail') AS fails, COUNT(*) AS tests
FROM test_results
WHERE attempt = 1
  AND test_date BETWEEN DATE '2025-12-01' AND DATE '2025-12-31'
```

### 로트 × 항목마다 최종 결과 한 줄
```sql
SELECT lot_id, test_item,
       MIN(test_date) AS first_test_date,
       arg_max(result, attempt) AS final_result,
       MAX(attempt) AS attempts
FROM test_results
GROUP BY lot_id, test_item
```

---

## 주의

1. **재시험을 섞어 센다**: attempt를 안 보면 재시험한 로트·항목을 두 번 센다.
   - 틀림: `SELECT COUNT(*) FROM test_results WHERE result = 'fail'`
   - 맞음: `... WHERE attempt = 1 AND result = 'fail'` (첫 시도) 또는 최종 결과 한 줄을 만든 뒤 센다
