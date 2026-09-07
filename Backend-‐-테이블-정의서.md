# 테이블 정의서
> 각 테이블의 상세 정의를 표나 문장 형태로 작성합니다. 테이블별로 설명, 컬럼 목록 (데이터 타입, 제약조건 포함), PK/FK 여부, 기능적 역할 등을 명시하세요. 예를 들어 Order 테이블 정의에는 "주문 정보를 저장하는 테이블로, user_id는 사용자 테이블을 참조하는 FK. 한 주문은 여러 상품을 가질 수 있어 OrderItem 테이블과 연결됨" 등의 설명을 기술합니다. 이때 컬럼의 데이터 타입 선택 근거도 필요하면 언급합니다 (예: 금액은 DECIMAL 사용 - 부동소수점 오차 방지).

[ERD Cloud주소](https://www.erdcloud.com/d/EykAQZYYSxMsni3ve)

## DB
PostgreSQL 사용 예상
JSON 처리를 지원하고 mvcc방식(원본은 두고 새 ROW 생성하고 원본삭제)으로 정합성 등 acid 강점이 있어 증권 데이터 무결성이 중요한 모의투자 프로그램 주제에 적합하다고 판단하였습니다.

## ERD 작성

### 1. 사용자 도메인

#### users
계좌 생성, 투자 대결 등을 진행할 가장 기본적인 사용자 계정

| 컬럼 | 타입 | Null | Key | 설명 |
| --- | --- | --- | --- | --- |
| user_id | BIGINT| x | PK | --- |
| nickname | VARCHAR(8)| x | --- | --- |
| email | VARCHAR(254)| x | --- | --- |
| status | VARCHAR(20)| x | --- | --- |
| profile_image_url | TEXT | o | --- | --- |
| created_at | TIMESTAMP | x | --- | --- |
| updated_at | TIMESTAMP | o | --- | --- |

사용자 탈퇴 시 hard delete 되도록 설계하여 deleted_at은 존재하지 않음

#### OAuth
사용자가 자체 로그인 없이 OAuth인증을 통해 카카오 로그인이 가능하도록 기획
추후 카카오 외 플랫폼을 이용한 로그인도 고려한다면 테이블을 따로 두는 것이 적절하지만 현재는 카카오 로그인만 존재하므로 users 테이블과 1대1 관계로 연결

| 컬럼 | 타입 | Null | Key | 설명 |
| --- | --- | --- | --- | --- |
| OAuth_id | BIGINT| x | PK | --- |
| user_id| BIGINT| x | FK | --- |
| provider | VARCHAR(8)| x | --- | --- |
| provider_user_id | VARCHAR(254)| x | --- | --- |
| created_at | TIMESTAMP | x | --- | --- |

---
### 2. 모의투자 도메인

#### account

모의 투자를 진행할 계좌 테이블로, 한 사용자가 여러 투자 계좌를 가질 수 있어 users 테이블과 연결됨

| 컬럼 | 타입 | Null | Key | 설명 |
| --- | --- | --- | --- | --- |
| account_id | BIGINT| x | PK | --- |
| user_id| BIGINT| x | FK | --- |
| account_name | VARCHAR(20)| o | --- | --- |
| initial_capital | DECIMAL(18, 0) | x | --- | --- |
| created_at | TIMESTAMP | x | --- | --- |
| is_active | BOOLEAN | x | --- | --- |
| is_duel_account | BOOLEAN | o | --- | --- |
| ai_allocation_percent| INT | x | --- | --- |

#### portfolio
하나의 계좌에서 AI가 금액을 위임 받아 투자하고 사용자가 직접 투자도 가능해야 하므로 2개의 계좌처럼 동작하는 경우가 필요하므로 account 테이블과 연결됨

| 컬럼 | 타입 | Null | Key | 설명 |
| --- | --- | --- | --- | --- |
| portfolio_id | BIGINT| x | PK | --- |
| account_id | BIGINT| x | FK | --- |
| net_contributed_capital | DECIMAL(18,0) | x | --- | --- |
| management_type | VARCHAR(8) | x | --- | --- |
| cash_balance| DECIMAL(18,0) | x | --- | --- |
| is_active | BOOLEAN | x | --- | --- |

#### orders

#### exections

#### holding
| 컬럼 | 타입 | Null | Key | 설명 |
| --- | --- | --- | --- | --- |
| stock_code | VARCHAR(6)| x | PK, FK | --- |
| portfolio_id | BIGINT| x | PK, FK | --- |
| quantity | BIGINT | x | --- | --- |
| average_purchase_price | DECIMAL(18,0) | x | --- | --- |


--- 
### 3. 시장·종목 도메인