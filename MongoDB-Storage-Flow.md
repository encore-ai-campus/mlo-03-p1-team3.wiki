# MongoDB에 저장되는 과정

MongoDB에는 업무 결과가 아니라 **"사용자가 무엇을 했는지"** 이벤트를 저장합니다. 업무 데이터(MariaDB)와 분리해 행동 패턴·이상거래 분석에 씁니다.

```text
MariaDB COMMIT 성공 → 이벤트 생성 → events.log 파일 기록 + MongoDB 저장
```

## 1. 이벤트가 만들어지는 순서

1. 요청을 처리하는 동안 `record()`가 이벤트를 만들어 트랜잭션에 모아 둡니다.
2. **MariaDB가 커밋에 성공한 뒤에만** 모은 이벤트를 내보냅니다. 롤백되면 이벤트를 버립니다.
3. 이벤트를 `events.log` 파일에 한 줄(JSON 1개)로 쓰고, MongoDB `events_bronze` 컬렉션에 저장합니다.
4. 이벤트 저장이 실패해도 이미 커밋된 거래는 성공으로 응답하고, 경고 로그만 남깁니다.
5. 업무 오류로 롤백된 요청은 실패 이벤트(`outcome: failure`)를 따로 남깁니다.

## 2. 이벤트 모양

| 필드 | 설명 |
|---|---|
| `event_id` | 이벤트 고유 ID (UUID) — 고유 인덱스로 중복 방지 |
| `event_type` | 종류 (아래 표) |
| `occurred_at` | 발생 시각 (KST) |
| `source` | 발생 위치 (`api`, 배치는 `batch`) |
| `outcome` / `reason` | 성공·실패 / 이유 (`completed`, `invalid_credentials` 등) |
| `duration_ms` | 요청 처리 시간 |
| `request_id` | 요청 추적 ID (로그와 연결) |
| `instance` | 어느 FastAPI 서버에서 났는지 (api-1 / api-2) |
| `properties` | 종류별 부가 정보 |

개인정보(이름, 전화번호, 계좌번호, 카드번호, 금액 등)는 이벤트에 넣을 수 없도록 막고, 금액은 구간(`under_10k` … `over_1m`)으로만 남깁니다.

## 3. 이벤트 종류

| event_type | 언제 |
|---|---|
| `signup` | 회원가입 성공·실패 (전화번호 중복 등) |
| `login` | 로그인 성공·실패 |
| `deposit` / `withdrawal` | 입금 / 출금 |
| `transfer` | 송금 |
| `card_payment` | 카드 결제 (금액 구간, 지역, 업종) |
| `card_payment_location` | 카드 결제 위치(지역·위·경도·업종). **MongoDB `card_payment_locations` 컬렉션에만** 저장 |
| `loan_application` | 대출 신청 |
| `loan_review` | 직원의 대출 승인·거절 |
| `loan_repayment` | 대출 상환 처리 |
| `reconciliation` | 일 마감 대사 결과 |

## 4. 컬렉션

| 컬렉션 | 내용 |
|---|---|
| `events_bronze` | 위 이벤트 전체 (`events.log`에도 같은 내용 기록) |
| `card_payment_locations` | 카드 결제 위치 이벤트 |

두 컬렉션 모두 `event_id`에 고유 인덱스가 있어 같은 이벤트가 두 번 들어와도 하나만 남습니다.
