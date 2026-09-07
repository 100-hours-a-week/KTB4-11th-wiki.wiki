# 테이블 정의서
> 각 테이블의 상세 정의를 표나 문장 형태로 작성합니다. 테이블별로 설명, 컬럼 목록 (데이터 타입, 제약조건 포함), PK/FK 여부, 기능적 역할 등을 명시하세요. 예를 들어 Order 테이블 정의에는 "주문 정보를 저장하는 테이블로, user_id는 사용자 테이블을 참조하는 FK. 한 주문은 여러 상품을 가질 수 있어 OrderItem 테이블과 연결됨" 등의 설명을 기술합니다. 이때 컬럼의 데이터 타입 선택 근거도 필요하면 언급합니다 (예: 금액은 DECIMAL 사용 - 부동소수점 오차 방지).

[ERD Cloud주소](https://www.erdcloud.com/d/EykAQZYYSxMsni3ve)

>> DB PostgreSQL 사용 예상, JSON 처리를 지원하고 mvcc방식(원본은 두고 새 ROW 생성하고 원본삭제)으로 정합성 등 acid 강점이 있어 증권 데이터 무결성이 중요한 모의투자 프로그램 주제에 적합하다고 판단하였습니다.

## 1. 사용자 도메인

### `users`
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

### `user_OAuth`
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
## 2. 계좌·매매 도메인

### `account`

모의 투자를 진행할 계좌 테이블로, 한 사용자가 여러 투자 계좌를 가질 수 있어 users 테이블과 연결됨
각 계좌는 사용자 또는 AI 중 하나의 주체가 전액 운용.

| 컬럼 | 타입 | Null | Key | 설명 |
| --- | --- | --- | --- | --- |
| account_id | BIGINT | x | PK | 계좌 식별자 |
| user_id | BIGINT | x | FK | 계좌 소유 사용자 식별자 |
| account_name | VARCHAR(20) | o | — | 사용자가 지정한 계좌명 |
| initial_capital | DECIMAL(9,0) | x | — | 계좌 개설 시 초기자금 |
| is_active | BOOLEAN | x | — | 계좌 활성 여부 |
| is_duel_account | BOOLEAN | x | — | 대결 전용 계좌 여부 |
| created_at | TIMESTAMP | x | — | 계좌 개설일시 |
| is_ai_managed | BOOLEAN | x | — | TRUE이면 AI 운용, FALSE이면 사용자 운용 |
| cash_balance | DECIMAL(18,0) | x | — | 계좌의 현재 현금 잔액 |

금액은 부동소수점 오차를 방지하기 위해 DECIMAL을 사용한다.
초기자금은 최대 1억 원을 담을 수 있는 DECIMAL(9,0)을 사용하고,
현금 잔액은 투자 성과로 증가할 수 있으므로 더 넓은 범위를 사용한다.
현금이 없는 경우에는 NULL이 아니라 0을 저장한다.

### `orders`
사용자 또는 AI의 매수·매도 주문 정보를 저장하는 테이블.
account_id, stock_code를 통해 어느 계좌가 어느 종목을 주문하였는지 구분하도록 FK를 가짐.
부분체결을 제공하지 않으므로 주문 한 건에는 체결 정보가 없거나 한 건만 연결.

| 컬럼 | 타입 | Null | Key | 설명 |
| --- | --- | --- | --- | --- |
| order_id | BIGINT | x | PK | 주문 식별자 |
| stock_code | VARCHAR(10) | x | FK | 주문 대상 종목코드 |
| account_id | BIGINT | x | FK | 주문을 요청한 계좌 식별자 |
| order_side | VARCHAR(6) | x | — | 매수·매도 구분 |
| order_type | VARCHAR(6) | x | — | 지정가·시장가 등 주문 유형 |
| limit_price | DECIMAL(18,0) | o | — | 지정가격. 시장가 주문은 NULL |
| quantity | BIGINT | x | — | 주문수량 |
| order_status | VARCHAR(20) | x | — | 대기·체결·취소 등 주문 상태 |
| reserved_cash | DECIMAL(18,0) | x | — | 매수 주문을 위해 확보한 현금 |
| created_at | TIMESTAMPTZ | x | — | 주문일시 |

지정가 주문은 limit_price가 반드시 있어야 하며, 시장가 주문은 NULL로 저장한다.
reserved_cash는 매도 주문의 경우 0으로 저장한다.


### `executions`
주문의 실제 체결 결과를 저장하는 테이블이므로 orders 테이블과 연결되어 order_id를 FK로 가짐.
order_id는 주문 테이블을 참조하는 FK이며, 실제 체결이 발생한 경우에만 생성.

| 컬럼 | 타입 | Null | Key | 설명 |
| --- | --- | --- | --- | --- |
| execution_id | BIGINT | x | PK | 체결 식별자 |
| order_id | BIGINT | x | FK | 체결된 주문의 식별자 |
| execution_price | DECIMAL(18,0) | o | --- | 실제 체결된 주당 가격 |
| execution_quantity | BIGINT | o | --- | 실제 체결수량. 전량 체결이므로 주문수량과 동일 |
| realized__pnl | DECIMAL(18,1) | o | --- | 매도 시 실현손익금. 이익은 양수, 손실은 음수이며 매수는 NULL |
| realized_return_percent | DECIMAL(12,1) | o | --- | 매도 시 실현손익률. 퍼센트 단위로 저장하며 매수는 NULL |
| created_at | TIMESTAMPTZ | o | --- | 체결일시 |

### `holding`
계좌별 종목 보유 현황을 저장하며 (account_id, stock_code)를 복합 PK로 사용해 같은 계좌의 동일 종목 보유 정보를 한 행으로 관리.

| 컬럼 | 타입 | Null | Key | 설명 | 
| --- | --- | --- | --- | --- |
| stock_code | VARCHAR(6)| x | PK, FK | --- |
| portfolio_id | BIGINT| x | PK, FK | --- |
| quantity | BIGINT | x | --- | --- |
| average_purchase_price | DECIMAL(18,0) | x | --- | --- |


--- 
## 3. 시장·종목 도메인

### `stocks`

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

종목코드는 앞자리 0과 문자형 코드를 보존하기 위해 VARCHAR로 저장한다.
시장경고코드는 API 원본 코드를 저장하고 화면 표시 시 이름으로 변환한다.
거래 가능 여부가 NULL인 종목을 거래 가능한 종목으로 취급하지 않는다.
is_tradable이 NULL인 경우 거래 가능한 상태로 간주하지 않는다.

### `search_history`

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

### `watchlist_items`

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
## 4. 투자 대결 도메인

### competition

투자 대결의 기본 조건과 진행 상태를 저장하는 테이블이다.
여러 AI가 전략별 성과를 비교하는 대결과 사용자·AI 간 대결을 구분한다.
참가자마다 전용 계좌를 사용하며, 동일한 초기자금과 기간을 기준으로 성과를 비교한다.

user_id는 users.user_id를 참조한다.
winner_participant_id는 competition_participants.participant_id를 참조하여
대결의 최종 승자를 나타낸다.

| 컬럼 | 타입 | Null | Key | 설명 |
| --- | --- | --- | --- | --- |
| competition_id | BIGINT | x | PK | 대결 식별자 |
| user_id | BIGINT | x | FK | 대결에 연결된 사용자 식별자 |
| competition_type | VARCHAR(20) | x | — | AI 간 대결 또는 사용자·AI 대결 구분 |
| competition_name | VARCHAR(20) | o | — | 대결명 |
| initial_capital | DECIMAL(9,0) | x | — | 참가자별 동일하게 부여하는 초기자금 |
| start_at | TIMESTAMP | x | — | 대결 시작일시 |
| end_at | TIMESTAMP | x | — | 대결 종료일시 |
| status | VARCHAR(20) | x | — | 대결 진행 상태. 진행중·종료됨 구분 |
| winner_participant_id | BIGINT | x | FK | 최종 승자의 참가자 식별자 |

초기자금은 원 단위 금액으로 관리하며 DECIMAL(9,0)을 사용한다.
최대 1억 원 제한은 데이터 타입과 별도로 CHECK 제약조건 등으로 적용해야 한다.
승자는 반드시 해당 대결에 속한 참가자여야 한다.

### competition_participants

대결에 참가하는 사용자 또는 AI와 참가 계좌를 연결하는 테이블이다.
competition_id는 competition.competition_id를,
account_id는 accounts.account_id를 참조한다.

대결 전체의 승자 정보는 competition에 저장하고,
참가자별 최종자산·수익률·순위는 이 테이블에 저장한다.

| 컬럼 | 타입 | Null | Key | 설명 |
| --- | --- | --- | --- | --- |
| participant_id | BIGINT | x | PK | 참가자 식별자 |
| competition_id | BIGINT | x | FK | 참가한 대결 식별자 |
| account_id | BIGINT | x | FK | 참가자가 사용하는 대결 전용 계좌 |
| management_type | VARCHAR(8) | x | — | 참가자의 매매주체. ai, user 구분 |
| final_asset_value | DECIMAL(18,0) | x | — | 대결 종료 기준 현금과 보유종목 평가금액의 합계 |
| final_return_percent | DECIMAL(12,2) | x | — | 초기자금 대비 최종수익률(%) |
| final_rank | INT | x | — | 대결 종료 후 확정된 참가자 순위 |

최종자산은 투자 성과로 초기자금을 초과할 수 있으므로 DECIMAL(18,0)을 사용한다.
최종수익률은 소수점 아래 2자리까지 저장하며, 12.34는 12.34%를 의미한다.
손실이 발생한 경우 수익률을 음수로 저장한다.

management_type은 참가 계좌의 is_ai_managed와 일치하도록 관리한다.

### competition_daily_performances

대결 참가자별 하루 단위 평가자산과 누적수익률을 저장하는 테이블이다.
participant_id는 competition_participants.participant_id를 참조한다.
대결 기간 동안 참가자들의 성과를 비교하는 그래프에 활용한다.

| 컬럼 | 타입 | Null | Key | 설명 |
| --- | --- | --- | --- | --- |
| record_date | DATE | x | PK | 성과 평가 기준날짜 |
| participant_id | BIGINT | x | PK, FK | 성과를 기록한 참가자 식별자 |
| asset_value | DECIMAL(18,0) | x | — | 기준 시점의 현금과 보유종목 평가금액의 합계 |
| cumulative_return_percent | DECIMAL(12,2) | x | — | 대결 초기자금 대비 누적수익률(%) |

(participant_id, record_date)를 복합 PK로 사용하여
동일 참가자의 같은 날짜 기록이 중복되지 않도록 한다.

기준날짜는 시간 정보가 필요하지 않으므로 DATE를 사용한다.
평가자산은 원 단위로, 누적수익률은 소수점 아래 2자리까지 저장한다.
누적수익률은 전일 대비 수익률이 아니라 대결 시작금액 대비 수익률이다.

대결 중 추가 입출금이 없다는 전제에서 계산식은 다음과 같다.

누적수익률(%) = (평가자산 - 초기자금) / 초기자금 × 100

모든 참가자는 동일한 기준 시점과 가격 기준으로 평가한다.
평가가 완료된 날짜에 기록을 생성하며, 미수집 값을 임의로 0으로 저장하지 않는다.

--- 
## 5. AI 에이전트 도메인