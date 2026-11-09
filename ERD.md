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

- 업무 테이블 11개와 마이그레이션 이력 테이블(`schema_migrations`) 1개입니다.
- 비밀번호는 해시(`password_hash`)로만 저장하고, 세션 토큰도 해시(`token_hash`)로만 저장합니다.

| 영역 | 테이블 | 설명 | 주요 속성 |
| --- | --- | --- | --- |
| 회원 | `users` | 고객·은행 직원 | id, phone_number, name, role |
| | `sessions` | 로그인 세션 | token_hash, user_id, device_id, end_reason |
| | `kakao_signups` | 카카오 가입 진행 중 임시 정보(5분) | token_hash, kakao_subject, expires_at |
| 계좌 | `accounts` | 계좌(회원당 1개) | user_id, account_number, balance |
| | `ledger_entries` | 거래 원장 | transaction_id, entry_type, amount, balance_after |
| 카드 | `cards` | 체크카드(계좌당 1장) | account_id, card_number |
| | `merchants` | 가맹점 | name, category, region, lat, lng |
| | `card_payments` | 카드 결제 | card_id, merchant_id, transaction_id, amount |
| 대출 | `loan_products` | 대출 상품 | code, min_amount, max_amount, amount_step, term_options |
| | `loan_applications` | 대출 신청 | user_id, product_id, principal_amount, term_months, status |
| | `loan_repayments` | 상환 회차 | loan_application_id, installment_number, due_date, amount, status |
| 운영 | `schema_migrations` | 마이그레이션 이력 | version, applied_at |
