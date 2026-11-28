# 엔티티

## 로트
- **뜻**: 한 번에 투입해 함께 만드는 제품 묶음
- **테이블**: `lots` (2,882행)
- **ID**: `lot_id` (`LOT000001` ~ `LOT002882`)
- **속성**: `product`(M-100 ~ M-400), `start_date`(투입일, 공휴일 뺀 평일), `qty_in`(800 ~ 1,200, 100 단위)
- **관계**: 공정 이력 `process_runs` 1~4건, 시험 `test_results` 0~6건

## 설비
- **뜻**: 공정 하나를 맡는 장비 한 대
- **테이블**: `equipment` (60행)
- **ID**: `equip_id` (`EQ01` ~ `EQ60`)
- **속성**: `equip_type`(= 공정 이름, 종류마다 15대), `line`(L1 ~ L3는 공정마다 4대, L4는 3대), `vendor`, `install_date`
- **관계**: `process_runs`(그 설비를 거친 공정), `equipment_daily`(하루 센서 평균, 설비마다 370일), `maintenance_logs`(정비 5 ~ 8건)

## 공정 이력
- **뜻**: 로트 하나가 공정 한 단계를 거친 기록
- **테이블**: `process_runs` (11,504행)
- **ID**: `run_id`. `lot_id` + `step`도 유일
- **관계**: `lot_id` → `lots`, `equip_id` → `equipment`. `step`은 언제나 그 설비의 `equip_type`과 같다
- **메모**: `qty_in`은 로트의 `qty_in`과 모든 행이 같다(공정 중 감소 기록 없음)

## 시험
- **뜻**: 로트의 시험 항목 하나를 한 번 시도한 기록
- **테이블**: `test_results` (11,840행)
- **ID**: `test_id`. `lot_id` + `test_item` + `attempt`도 유일
- **단위 구분**: 시험 1건(행) / 로트 × 항목(재시험이면 2행) / 로트(항목 4개). 질문이 어느 단위인지 먼저 정한다

## 관계를 확인한 방법
각 관계는 이름이 같아서가 아니라, 자식 쪽 값이 부모 테이블에 모두 있는지(고아 0건)와 부모 하나에 붙는 자식 수를 조회해 확인했다.

| 부모 → 자식 | 키 | 고아 | 부모당 자식 |
|---|---|---:|---|
| `lots` → `process_runs` | `lot_id` | 0 | 1 ~ 4 |
| `lots` → `test_results` | `lot_id` | 0 | 0 ~ 6 (16개 로트는 0) |
| `equipment` → `process_runs` | `equip_id` | 0 | 168 ~ 223 |
| `equipment` → `equipment_daily` | `equip_id` | 0 | 370 |
| `equipment` → `maintenance_logs` | `equip_id` | 0 | 5 ~ 8 |
| `process_runs` → `equipment_daily` | `equip_id` + `run_date = sensor_date` | 3,049건은 짝 없음 | 0 ~ 1 |

`process_runs`와 `test_results`는 서로 직접 이어지는 키가 없다. 둘 다 `lots`의 자식이다.
