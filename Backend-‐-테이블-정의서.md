# 테이블 정의서
> 각 테이블의 상세 정의를 표나 문장 형태로 작성합니다. 테이블별로 설명, 컬럼 목록 (데이터 타입, 제약조건 포함), PK/FK 여부, 기능적 역할 등을 명시하세요. 예를 들어 Order 테이블 정의에는 "주문 정보를 저장하는 테이블로, user_id는 사용자 테이블을 참조하는 FK. 한 주문은 여러 상품을 가질 수 있어 OrderItem 테이블과 연결됨" 등의 설명을 기술합니다. 이때 컬럼의 데이터 타입 선택 근거도 필요하면 언급합니다 (예: 금액은 DECIMAL 사용 - 부동소수점 오차 방지).

[ERD Cloud주소](https://www.erdcloud.com/d/EykAQZYYSxMsni3ve)

## DB
PostgreSQL 사용 예상
JSON 처리를 지원하고 mvcc방식(원본은 두고 새 ROW 생성하고 원본삭제)으로 정합성 등 acid 강점이 있어 증권 데이터 무결성이 중요한 모의투자 프로그램 주제에 적합하다고 판단하였습니다.

## ERD 작성

### 1. 사용자 도메인

#### users
서비스 사용자의 기본 정보를 저장하는 테이블.
사용자는 여러 모의투자 계좌를 생성할 수 있으며, 투자 대결에 참여할 수 있다.
이메일과 프로필 이미지는 제공되지 않을 수 있으므로 NULL을 허용한다.

| 컬럼 | 타입 | Null | Key | 설명 |
| --- | --- | --- | --- | --- |
| user_id | BIGINT | x | PK | 사용자 식별자 |
| nickname | VARCHAR(8) | x | — | 서비스에서 사용하는 닉네임 |
| email | VARCHAR(254) | o | — | 사용자 이메일 |
| status | VARCHAR(20) | x | — | 서비스 이용 상태. 정상·정지 구분 |
| profile_image_url | TEXT | o | — | 프로필 이미지 URL |
| created_at | TIMESTAMP | x | — | 가입일시 |
| updated_at | TIMESTAMP | o | — | 최종 수정일시. 수정 전에는 NULL |

#### user_OAuth
사용자가 자체 로그인 없이 OAuth인증을 통해 카카오 로그인이 가능하도록 기획
추후 카카오 외 플랫폼을 이용한 로그인도 고려한다면 테이블을 따로 두는 것이 적절하지만 현재는 카카오 로그인만 존재하므로 users 테이블과 1대1 관계로 연결

| 컬럼 | 타입 | Null | Key | 설명 |
| --- | --- | --- | --- | --- |
| Key | BIGINT | x | PK | OAuth 연결 식별자. 현재 ERD 물리명 |
| user_id | BIGINT | x | FK | 연결된 사용자 식별자 |
| provider | VARCHAR(8) | x | — | 로그인 제공자 |
| provider_user_id | VARCHAR(8) | x | — | 로그인 제공자가 발급한 사용자 식별자 |
| created_at | TIMESTAMP | x | — | 연결 생성일시 |

---
### 2. 계좌·매매 도메인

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
사용자 또는 AI의 매수·매도 주문 정보를 저장하는 테이블.
portfolio_id는 포트폴리오 테이블을, stock_code는 주식 종목 테이블을 참조하는 FK이다.
부분체결을 제공하지 않으므로 주문 한 건에는 체결 정보가 없거나 한 건만 연결된다.

| 컬럼 | 타입 | Null | Key | 설명 |
| --- | --- | --- | --- | --- |
| order_id | BIGINT | x | PK | 주문 식별자 |
| portfolio_id | BIGINT | x | FK | 주문을 요청한 포트폴리오 식별자 |
| stock_code | VARCHAR(10) | x | FK | 주문 대상 종목코드 |
| order_side | VARCHAR(6) | o | --- | 매수·매도 구분: buy, sell |
| order_type | VARCHAR(6) | o | --- | 주문 유형: limit, market 등 |
| limit_price | DECIMAL(18,0) | o | --- | 지정가 주문의 희망 단가. 시장가 주문은 NULL |
| quantity | BIGINT | o | --- | 주문한 주식 수량 |
| order__status | VARCHAR(20) | o | --- | 주문 상태: 취소, 대기, 체결 |
| reserved_cash | DECIMAL(18,0) | o | --- | 매수 주문을 위해 확보한 현금 |
| created_at | TIMESTAMPTZ | o | --- | 주문일시 |

금액은 부동소수점 오차를 방지하기 위해 DECIMAL을 사용하며,
지정가격과 매수 주문증거금은 소수점 없는 원 단위로 저장한다.
종목코드는 앞자리 0을 보존하기 위해 문자열로 저장한다.


#### exections
주문의 실제 체결 결과를 저장하는 테이블.
order_id는 주문 테이블을 참조하는 FK이며, 실제 체결이 발생한 경우에만 행을 생성한다.
체결가격·수량과 매도 시 확정된 실현손익을 기록한다.

| 컬럼 | 타입 | Null | Key | 설명 |
| --- | --- | --- | --- | --- |
| execution_id | BIGINT | x | PK | 체결 식별자 |
| order_id | BIGINT | x | FK | 체결된 주문의 식별자 |
| execution_price | DECIMAL(18,0) | o | --- | 실제 체결된 주당 가격 |
| execution_quantity | BIGINT | o | --- | 실제 체결수량. 전량 체결이므로 주문수량과 동일 |
| realized__pnl | DECIMAL(18,2) | o | --- | 매도 시 실현손익금. 이익은 양수, 손실은 음수이며 매수는 NULL |
| realized_return_percent | DECIMAL(12,4) | o | --- | 매도 시 실현손익률. 퍼센트 단위로 저장하며 매수는 NULL |
| created_at | TIMESTAMPTZ | o | --- | 체결일시 |

#### holding
| 컬럼 | 타입 | Null | Key | 설명 | 
| --- | --- | --- | --- | --- |
| stock_code | VARCHAR(6)| x | PK, FK | --- |
| portfolio_id | BIGINT| x | PK, FK | --- |
| quantity | BIGINT | x | --- | --- |
| average_purchase_price | DECIMAL(18,0) | x | --- | --- |


--- 
### 3. 시장·종목 도메인

#### stocks

모의투자 대상 종목의 기본 정보를 저장하는 테이블이다.
한국투자증권 API 등을 통해 종목명, 업종, 소속시장 및 거래 관련 정보를 수집한다.
stock_code를 PK로 사용하며, 주문·보유종목·관심종목 테이블에서 참조한다.

| 컬럼 | 타입 | Null | Key | 설명 |
| --- | --- | --- | --- | --- |
| stock_code | VARCHAR(10) | x | PK | 종목 식별 코드 |
| stock_name | VARCHAR(10) | x | — | 종목명 |
| sector | VARCHAR(50) | o | — | 업종명. 정보가 없으면 NULL |
| is_tradable | BOOLEAN | o | — | 거래 가능 여부. 미확인은 NULL |
| market_code | VARCHAR(10) | x | — | 소속시장 코드 |
| updated_at | TIMESTAMP | x | — | 종목 정보의 최종 갱신일시 |
| created_at | TIMESTAMP | o | — | 상장일. 현재 ERD에서 사용하는 컬럼명 |
| delisted_on | TIMESTAMP | o | — | 상장폐지일. 해당하지 않거나 미확인인 경우 NULL |
| listed_share_count | BIGINT | o | — | 상장주식수. 현재 ERD 한글명은 ‘발행주식수’ |
| is_preferred_stock | BOOLEAN | o | — | 우선주 여부. 미확인 또는 해당 없음은 NULL |
| mrkt_warn_cls_code | VARCHAR(2) | o | — | API 시장경고코드. 미확인은 NULL |

종목코드는 앞자리 0과 문자형 코드를 보존하기 위해 VARCHAR를 사용한다.
상장주식수는 큰 정수 수량을 저장하기 위해 BIGINT를 사용한다.
시장경고코드는 원본 코드를 저장하고 화면 표시 시 해당 이름으로 변환한다.

시장경고와 거래 가능 여부는 별개로 관리한다.
is_tradable이 NULL인 경우 거래 가능한 상태로 간주하지 않는다.
updated_at에는 최초 등록 시에도 종목 정보를 수집한 시각을 기록한다.

#### search_history

사용자별 검색어 이력을 저장하는 테이블이다.
user_id는 users.user_id를 참조하며, 한 사용자에게 여러 검색 이력이 연결된다.
사용자별 최근 검색어 조회에 활용한다.

검색어에는 종목명 일부나 검색 결과가 없는 입력도 포함될 수 있으므로,
종목 테이블에 대한 FK는 두지 않는다.

| 컬럼 | 타입 | Null | Key | 설명 |
| --- | --- | --- | --- | --- |
| search_id | BIGINT | x | PK | 검색 이력 식별자 |
| user_id | BIGINT | x | FK | 검색한 사용자. users.user_id 참조 |
| keyword | VARCHAR(120) | x | — | 사용자가 입력한 검색어 |
| created_at | TIMESTAMPTZ | x | — | 검색일시 |

검색어는 최대 120자까지 저장할 수 있도록 VARCHAR(120)을 사용한다.
검색일시는 시간대를 고려한 시점을 저장하도록 TIMESTAMPTZ를 사용한다.
모든 컬럼에 NOT NULL을 적용한다.

동일 검색어의 중복 저장 여부와 검색 이력 보관 기간은 별도로 확정한다.
빈 문자열이나 공백만 있는 검색어를 막는 검증은 NOT NULL과 별도로 필요하다.

#### watchlist_items

계좌별 관심종목을 저장하는 연결 테이블이다.
한 계좌에 여러 관심종목을 등록할 수 있고,
동일한 종목을 여러 계좌에서 각각 관심종목으로 등록할 수 있다.

account_id는 accounts.account_id를,
stock_code는 stocks.stock_code를 참조한다.

| 컬럼 | 타입 | Null | Key | 설명 |
| --- | --- | --- | --- | --- |
| stock_code | VARCHAR(10) | x | PK, FK | 관심종목 코드. stocks.stock_code 참조 |
| account_id | BIGINT | x | PK, FK | 관심종목을 등록한 계좌. accounts.account_id 참조 |

(account_id, stock_code)를 복합 PK로 사용하여
같은 계좌에 동일한 종목이 중복 등록되지 않도록 한다.
두 컬럼의 타입은 각각 참조 대상 PK와 동일하게 맞춘다.

---
### 4. 투자 대결 도메인

#### competition

#### competition_participants

#### competition_daily_performances

--- 
### 5. AI 에이전트 도메인