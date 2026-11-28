# 설비 상태 테이블

설비의 하루 센서 평균과 정비 이력을 담는다.

---

## 빠른 참고

**업무 맥락**: 정기PM(예방 정비)은 설비마다 약 90일 주기다. PM을 건너뛴 설비는 진동이 서서히 오른다(평소 약 2.1 mm/s). 센서 값은 설비의 하루 평균이라 로트와 직접 이어지지 않고, 설비 번호와 날짜로 연결한다.

**기본 필터**: 없음.

---

## 주요 테이블

### equipment_daily
**위치**: `data/equipment_daily.parquet` (view `equipment_daily`)
**설명**: 설비 × 하루 = 1행
**기본 키**: `equip_id` + `sensor_date`
**갱신**: 없음(정적), 공휴일 뺀 평일 370일

| 컬럼 | 타입 | 설명 | 메모 |
|---|---|---|---|
| **equip_id** | VARCHAR | 설비 번호 | → `equipment` |
| **sensor_date** | DATE | 일자 | 주말·공휴일 없음 |
| **vibration** | DOUBLE | 진동(mm/s) | 중앙값 2.11, 최대 5.13 |
| avg_temp | DOUBLE | 평균 온도(℃) | 평소 약 72 |
| power_kwh | DOUBLE | 전력 사용량(kWh) | |

**관계**: `process_runs`와 `equip_id` + `run_date = sensor_date`로 이어진다. 공정이 주말·공휴일이면 짝이 없다(약 27%).

---

### maintenance_logs
**위치**: `data/maintenance_logs.parquet` (view `maintenance_logs`)
**설명**: 정비 1건 = 1행
**기본 키**: `log_id`

| 컬럼 | 타입 | 설명 | 메모 |
|---|---|---|---|
| **log_id** | VARCHAR | 정비 번호 | |
| **equip_id** | VARCHAR | 설비 번호 | → `equipment` |
| **log_date** | DATE | 정비일 | 주말일 수 있음 |
| **log_type** | VARCHAR | 정비 유형 | 정기PM · 긴급수리 |
| **downtime_h** | DOUBLE | 가동 중단 시간(시간) | |

---

## 예시 쿼리

### 설비별 월평균 진동
```sql
SELECT equip_id, strftime(sensor_date, '%Y-%m') AS month, ROUND(AVG(vibration), 2) AS avg_vibration
FROM equipment_daily
GROUP BY ALL
ORDER BY equip_id, month
```

### 설비별 정기PM 간격(일)
```sql
SELECT equip_id, log_date,
       log_date - LAG(log_date) OVER (PARTITION BY equip_id ORDER BY log_date) AS days_since_prev_pm
FROM maintenance_logs
WHERE log_type = '정기PM'
ORDER BY days_since_prev_pm DESC NULLS LAST
```
