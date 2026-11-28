# 생산 테이블

로트가 어떤 공정을 어느 설비에서 거쳤는지 담는다.

---

## 빠른 참고

**업무 맥락**: 로트는 투입일에 증착을 시작해 하루에 한 공정씩 식각 · 본딩 · 패키징을 거친다. 공정마다 같은 종류 설비 15대 중 하나로 배정된다.

**기본 필터**: 없음.

---

## 주요 테이블

### lots
**위치**: `data/lots.parquet` (view `lots`)
**설명**: 생산 로트 1개 = 1행
**기본 키**: `lot_id`
**갱신**: 없음(정적), 2024-07-01 ~ 2025-12-31

| 컬럼 | 타입 | 설명 | 메모 |
|---|---|---|---|
| **lot_id** | VARCHAR | 로트 번호 | |
| **product** | VARCHAR | 제품 | M-100 · M-200 · M-300 · M-400 |
| **start_date** | DATE | 투입일 | 공휴일 뺀 평일만 |
| **qty_in** | INTEGER | 투입 수량(개) | 800 ~ 1,200 |

**관계**: `process_runs`, `test_results`의 부모(`lot_id`)

---

### process_runs
**위치**: `data/process_runs.parquet` (view `process_runs`)
**설명**: 로트 × 공정 단계 1건 = 1행
**기본 키**: `run_id` (`lot_id` + `step`도 유일)

| 컬럼 | 타입 | 설명 | 메모 |
|---|---|---|---|
| **run_id** | VARCHAR | 공정 이력 번호 | |
| **lot_id** | VARCHAR | 로트 번호 | → `lots` |
| **step** | VARCHAR | 공정 | 증착 · 식각 · 본딩 · 패키징 |
| **equip_id** | VARCHAR | 그 공정에서 쓴 설비 | → `equipment` |
| **run_date** | DATE | 공정 일자 | 투입일 + 0/1/2/3일. 주말일 수 있음 |
| qty_in | INTEGER | 투입 수량 | `lots.qty_in`과 같음 |

---

### equipment
**위치**: `data/equipment.parquet` (view `equipment`)
**설명**: 설비 1대 = 1행
**기본 키**: `equip_id`

| 컬럼 | 타입 | 설명 | 메모 |
|---|---|---|---|
| **equip_id** | VARCHAR | 설비 번호 | EQ01 ~ EQ60 |
| **equip_type** | VARCHAR | 설비 종류 = 공정 이름 | 종류마다 15대 |
| **line** | VARCHAR | 라인 | L1 ~ L4 |
| vendor | VARCHAR | 제조사 | A사 · B사 · C사 |
| install_date | DATE | 설치일 | |

---

## 예시 쿼리

### 공정별로 쓰인 설비 수
```sql
SELECT step, COUNT(DISTINCT equip_id) AS equipments, COUNT(*) AS runs
FROM process_runs
GROUP BY step
```

### 로트의 공정 경로 (설비 순서)
```sql
SELECT lot_id, string_agg(equip_id, ' > ' ORDER BY run_date) AS route
FROM process_runs
WHERE lot_id = 'LOT000001'
GROUP BY lot_id
```
