# ERD

```mermaid
erDiagram
    accounts {
        bigint id PK
        bigint user_id FK,UK
        varchar account_number UK
        bigint balance
        datetime created_at
    }
    cards {
        bigint id PK
        bigint account_id FK,UK
        char card_number UK
        datetime created_at
    }
    card_payments {
        bigint id PK
        bigint card_id FK
        bigint merchant_id FK
        char transaction_id
        bigint amount
        datetime created_at
    }
    kakao_signups {
        bigint id PK
        char token_hash UK
        varchar kakao_subject
        varchar name
        datetime created_at
        datetime expires_at
    }
    ledger_entries {
        bigint id PK
        char transaction_id
        bigint account_id FK
        varchar entry_type
        bigint amount
        bigint balance_after
        datetime created_at
    }
    loan_applications {
        bigint id PK
        bigint user_id FK
        bigint product_id FK
        varchar product_code
        bigint principal_amount
        smallint term_months
        bigint monthly_installment
        varchar status
        bigint reviewed_by FK
        datetime reviewed_at
        datetime approved_at
        datetime created_at
    }
    loan_products {
        bigint id PK
        varchar code UK
        varchar name
        bigint min_amount
        bigint max_amount
        bigint amount_step
        longtext term_options
    }
    loan_repayments {
        bigint id PK
        bigint loan_application_id FK
        smallint installment_number
        date due_date
        bigint amount
        varchar status
        datetime processed_at
        datetime paid_at
    }
    merchants {
        bigint id PK
        varchar name
        varchar category
        varchar region
        decimal lat
        decimal lng
    }
    schema_migrations {
        varchar version PK
        datetime applied_at
    }
    sessions {
        bigint id PK
        char token_hash UK
        bigint user_id FK
        char device_id
        varchar client
        varchar user_agent
        varchar login_method
        datetime created_at
        datetime last_seen_at
        datetime ended_at
        varchar end_reason
    }
    users {
        bigint id PK
        varchar kakao_subject UK
        varchar phone_number UK
        varchar password_hash
        varchar name
        smallint birth_year
        varchar gender
        varchar marital_status
        tinyint is_employed
        varchar role
        smallint failed_login_count
        datetime locked_until
        datetime created_at
    }
    users ||--o| accounts : "user_id"
    loan_products ||--o{ loan_applications : "product_id"
    users |o--o{ loan_applications : "reviewed_by"
    users ||--o{ loan_applications : "user_id"
    loan_applications ||--o{ loan_repayments : "loan_application_id"
    accounts ||--o{ ledger_entries : "account_id"
    accounts ||--o| cards : "account_id"
    users ||--o{ sessions : "user_id"
    cards ||--o{ card_payments : "card_id"
    merchants ||--o{ card_payments : "merchant_id"
```

MariaDB(`podobank` 업무 DB)의 업무 테이블 11개와 마이그레이션 이력 테이블 1개(`schema_migrations`)입니다. 위 ERD에 12개가 모두 나옵니다. 정의는 `backend/migrations/0001_init.sql`에 있습니다.

## 관계

| 관계 | 설명 |
|---|---|
| users 1 : N sessions | 한 회원이 여러 기기에서 로그인한 세션 |
| users 1 : 1 accounts | 회원당 계좌 1개 |
| accounts 1 : 1 cards | 계좌당 체크카드 1장 |
| accounts 1 : N ledger_entries | 계좌의 거래 원장 |
| cards 1 : N card_payments | 카드 결제 내역 |
| merchants 1 : N card_payments | 가맹점별 결제 |
| users 1 : N loan_applications | 회원의 대출 신청 (직원이 심사하면 `reviewed_by`가 직원 회원을 가리킴) |
| loan_products 1 : N loan_applications | 상품별 신청 |
| loan_applications 1 : N loan_repayments | 대출의 상환 회차 |

## 테이블

### users — 회원

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT PK | 회원 ID |
| kakao_subject | VARCHAR(64) | 카카오 식별자 (고유, 없을 수 있음) |
| phone_number | VARCHAR(15) | 전화번호 (고유) |
| password_hash | VARCHAR(255) | 비밀번호 해시 (원문 저장 안 함) |
| name | VARCHAR(50) | 이름 |
| birth_year | SMALLINT | 출생 연도 (1900 이상) |
| gender | VARCHAR(10) | `male` / `female` |
| marital_status | VARCHAR(10) | `single` / `married` |
| is_employed | BOOLEAN | 재직 여부 |
| role | VARCHAR(20) | `customer` / `bank_employee` (기본 customer) |
| failed_login_count | SMALLINT | 로그인 연속 실패 횟수 |
| locked_until | DATETIME | 로그인 잠금 해제 시각 |
| created_at | DATETIME | 가입 시각 |

### sessions — 로그인 세션

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT PK | |
| token_hash | CHAR(64) | 세션 토큰의 SHA-256 해시 (고유) |
| user_id | BIGINT FK | → users |
| device_id | CHAR(36) | 기기 ID |
| client | VARCHAR(16) | `web` / `ios-app` / `android-app` |
| user_agent | VARCHAR(255) | 접속 환경 |
| login_method | VARCHAR(16) | `password` / `kakao` |
| created_at / last_seen_at | DATETIME | 생성 시각 / 마지막 사용 시각 |
| ended_at | DATETIME | 종료 시각 |
| end_reason | VARCHAR(16) | `logout` / `replaced` / `idle_timeout` / `max_age` |

### kakao_signups — 카카오 가입 진행 중 정보

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT PK | |
| token_hash | CHAR(64) | 가입 진행 토큰의 해시 (고유) |
| kakao_subject | VARCHAR(64) | 카카오 식별자 |
| name | VARCHAR(50) | 카카오에서 받은 이름 |
| created_at / expires_at | DATETIME | 생성 / 만료 시각 (5분) |

카카오 인증은 끝났지만 가입 화면을 마치지 않은 사람의 임시 정보입니다. 가입이 끝나면 지웁니다.

### accounts — 계좌

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT PK | |
| user_id | BIGINT FK | → users (고유: 회원당 1개) |
| account_number | VARCHAR(20) | 계좌번호 (고유) |
| balance | BIGINT | 잔액 (0 이상) |
| created_at | DATETIME | 개설 시각 |

### cards — 체크카드

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT PK | |
| account_id | BIGINT FK | → accounts (고유: 계좌당 1장) |
| card_number | CHAR(16) | 카드번호 (고유) |
| created_at | DATETIME | 발급 시각 |

### merchants — 가맹점

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT PK | |
| name | VARCHAR(100) | 가맹점 이름 |
| category | VARCHAR(20) | 업종 |
| region | VARCHAR(30) | 지역 |
| lat / lng | DECIMAL(9,6) | 위도 / 경도 |

### ledger_entries — 거래 원장

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT PK | |
| transaction_id | CHAR(36) | 거래 ID (송금은 출금·입금 두 줄이 같은 ID) |
| account_id | BIGINT FK | → accounts |
| entry_type | VARCHAR(20) | `deposit` `withdrawal` `transfer_out` `transfer_in` `loan_disbursement` `loan_repayment` `card_payment` |
| amount | BIGINT | 변동 금액 (입금은 +, 출금은 −, 0 불가) |
| balance_after | BIGINT | 거래 직후 잔액 (0 이상) |
| created_at | DATETIME | 거래 시각 |

### card_payments — 카드 결제

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT PK | |
| card_id | BIGINT FK | → cards |
| merchant_id | BIGINT FK | → merchants |
| transaction_id | CHAR(36) | 원장의 거래 ID와 연결 |
| amount | BIGINT | 결제 금액 (0 초과) |
| created_at | DATETIME | 결제 시각 |

### loan_products — 대출 상품

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT PK | |
| code | VARCHAR(16) | 상품 코드 (고유) |
| name | VARCHAR(50) | 상품 이름 |
| min_amount / max_amount | BIGINT | 신청 가능 최소 / 최대 금액 |
| amount_step | BIGINT | 금액 단위 |

### loan_applications — 대출 신청

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT PK | |
| user_id | BIGINT FK | → users (신청자) |
| product_id / product_code | BIGINT FK / VARCHAR | → loan_products, 신청 당시 상품 코드 |
| principal_amount | BIGINT | 대출 원금 (0 초과) |
| term_months | SMALLINT | 기간(개월) |
| monthly_installment | BIGINT | 월 상환액 |
| status | VARCHAR(16) | `pending` `repaying` `rejected` `repaid` |
| reviewed_by | BIGINT FK | → users (심사한 직원) |
| reviewed_at / approved_at | DATETIME | 심사 / 승인 시각 |
| created_at | DATETIME | 신청 시각 |

### loan_repayments — 대출 상환 회차

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT PK | |
| loan_application_id | BIGINT FK | → loan_applications |
| installment_number | SMALLINT | 회차 (대출 신청과 함께 고유) |
| due_date | DATE | 납부 예정일 |
| amount | BIGINT | 상환 금액 (0 초과) |
| status | VARCHAR(16) | `scheduled` `paid` `overdue` |
| processed_at / paid_at | DATETIME | 처리 / 납부 시각 |

### schema_migrations — 마이그레이션 이력

| 컬럼 | 타입 | 설명 |
|---|---|---|
| version | VARCHAR(100) PK | 적용한 마이그레이션 파일 이름 |
| applied_at | DATETIME | 적용 시각 |
