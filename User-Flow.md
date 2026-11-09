# 실제 사용자 흐름

고객이 화면에서 하는 행동과, 그때 서버에서 일어나는 일입니다. 화면 캡처는 [사용자 매뉴얼](https://github.com/encore-ai-campus/mlo-03-p1-team3/blob/main/docs/user-manual.md)에 있습니다.

## 고객

| 순서 | 사용자가 하는 일 | API | 서버에서 일어나는 일 |
|---|---|---|---|
| 1 | 회원가입 (전화번호 또는 카카오) | `POST /api/v1/auth/signup`, `/auth/kakao/start·login·signup` | 회원·계좌·카드 생성, `signup` 이벤트 |
| 2 | 로그인 | `POST /api/v1/auth/login` | 비밀번호 확인 → 세션 생성 → 세션 쿠키 발급, `login` 이벤트 (5회 실패 시 5분 잠금) |
| 3 | 홈·계좌 확인 | `GET /api/v1/accounts/me`, `/accounts/me/ledger` | 잔액과 거래 내역 조회 |
| 4 | 입금 / 출금 | `POST /api/v1/transactions/deposit`, `/withdrawal` | 잔액 변경 + 원장 기록, 이벤트 |
| 5 | 송금 | `POST /api/v1/transfers/recipient-lookup`, `/transfers` | 받는 사람 이름 확인 → 보내기 → 두 계좌 잔액·원장 기록, `transfer` 이벤트 |
| 6 | 체크카드 결제 | `GET /api/v1/cards/me`, `/merchants`, `POST /cards/payments` | 가맹점 선택 → 잔액 차감 + `card_payments`, 결제·위치 이벤트 |
| 7 | 대출 신청 | `GET /api/v1/loans/products`, `POST /loans/applications`, `GET /loans/me` | 상품·금액·기간 선택 → `pending`으로 저장, `loan_application` 이벤트 |
| 8 | 내 정보 / 로그아웃 | `GET /api/v1/auth/me`, `POST /auth/logout` | 세션 확인 / 세션 종료 |

## 은행 직원

| 순서 | 하는 일 | API | 서버에서 일어나는 일 |
|---|---|---|---|
| 1 | 대기 중인 대출 확인 | `GET /api/v1/admin/loans/pending` | `pending` 신청 목록 |
| 2 | 승인 / 거절 | `POST /api/v1/admin/loans/{id}/approve`, `/reject` | 승인: 원금 입금 + 상환 회차 생성, 거절: 상태만 변경, `loan_review` 이벤트 |

## 시스템이 자동으로 하는 일

- **대출 상환 배치**: 도래한 상환 회차를 처리하고 원장에 기록합니다.
- **일 마감 대사**: 계좌별 원장 합계와 잔액을 비교합니다.
- **상태 확인**: `GET /api/v1/health`가 MariaDB와 MongoDB 상태를 확인하고, HAProxy의 헬스체크도 이 경로를 씁니다.

## 데이터 수집 시뮬레이터

실제 사용자처럼 서비스를 쓰는 가상 사용자(페르소나)를 Playwright 브라우저로 자동 실행해 가입·로그인·입금·송금·카드 결제·대출 신청 데이터를 만듭니다. (`simulator/`)
