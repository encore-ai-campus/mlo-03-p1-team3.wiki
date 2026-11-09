# MariaDB에 저장되는 과정

업무 데이터(회원·계좌·원장·카드 결제·대출)는 모두 MariaDB master에 저장되고 replica로 복제됩니다.

```text
브라우저 → Nginx → HAProxy → FastAPI → (세션 확인) → 한 트랜잭션 → COMMIT → MariaDB master → replica
```

## 1. 요청이 들어오면

1. 브라우저가 세션 쿠키(`podobank_session`)와 함께 요청을 보냅니다.
2. Nginx와 HAProxy를 지나 FastAPI 두 대 중 한 곳이 받습니다.
3. FastAPI가 쿠키의 토큰을 SHA-256으로 해시해 `sessions` 테이블에서 살아 있는 세션을 찾고, 고객·직원 권한을 확인합니다. 세션은 서버 메모리가 아닌 DB에 있어서 어느 FastAPI가 받아도 같은 세션으로 인식됩니다.

## 2. 돈이 움직이는 요청 (입금·출금·송금·카드 결제·대출)

모두 같은 함수(`run_money`)를 거쳐 **하나의 트랜잭션**으로 처리합니다.

```text
BEGIN
  ① 계좌 행 잠금        SELECT … FOR UPDATE   (송금은 두 계좌를 ID가 작은 쪽부터)
  ② 검증                금액 상한, 일일 송금 한도, 잔액
  ③ 잔액 변경           UPDATE accounts SET balance = balance ± 금액 (잔액 ≥ 0 조건)
  ④ 원장 기록           INSERT ledger_entries (transaction_id, entry_type, amount, balance_after)
  ⑤ (카드 결제)         INSERT card_payments (card_id, merchant_id, transaction_id, amount)
COMMIT
→ 커밋된 뒤에만 이벤트를 MongoDB에 기록 (MongoDB 저장 과정 참고)
```

- 중간에 하나라도 실패하면 전체가 롤백되어 잔액과 원장이 어긋나지 않습니다.
- 송금은 보내는 쪽 `transfer_out`(−), 받는 쪽 `transfer_in`(+) 두 줄을 **같은 `transaction_id`**로 남깁니다.
- 잠금 대기는 3초이고, 교착이 나면 한 번 다시 시도합니다. 그래도 안 되면 "다른 거래를 처리 중"(409)으로 응답합니다.

## 3. 요청별 저장 위치

| 사용자 행동 | 저장되는 테이블 |
|---|---|
| 회원가입 | `users` + `accounts`(계좌번호 생성) + `cards`(카드번호 생성) 한 번에 |
| 로그인 / 로그아웃 | `sessions` 생성 / 종료 시각·사유 기록, 실패 시 `users.failed_login_count` 증가 |
| 입금 / 출금 | `accounts.balance` 변경 + `ledger_entries`(`deposit`/`withdrawal`) |
| 송금 | 두 계좌 `balance` 변경 + `ledger_entries` 두 줄(`transfer_out`/`transfer_in`) |
| 카드 결제 | `accounts.balance` 변경 + `ledger_entries`(`card_payment`) + `card_payments` |
| 대출 신청 | `loan_applications`(`pending`) |
| 대출 승인 | 신청 상태 `repaying`, 원금 입금 `ledger_entries`(`loan_disbursement`), `loan_repayments` 회차 생성 |
| 대출 거절 | 신청 상태 `rejected` |
| 대출 상환 (배치) | `loan_repayments` 상태 갱신, `ledger_entries`(`loan_repayment`) |

## 4. 저장된 뒤 확인

- 일 마감 대사 배치(`python -m app.jobs.reconcile`)가 계좌별 원장 합계와 잔액이 같은지 확인합니다.
- 자세한 검증 방법은 [데이터 품질](Data-Quality) 페이지를 참고하세요.
