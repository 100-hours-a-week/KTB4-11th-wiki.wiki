# 테이블 정의서
| [ERD 주소](https://www.erdcloud.com/d/EykAQZYYSxMsni3ve)   참고사항: 각 테이블의 상세 정의를 표나 문장 형태로 작성합니다. 테이블별로 설명, 컬럼 목록 (데이터 타입, 제약조건 포함), PK/FK 여부, 기능적 역할 등을 명시하세요. 예를 들어 Order 테이블 정의에는 "주문 정보를 저장하는 테이블로, user_id는 사용자 테이블을 참조하는 FK. 한 주문은 여러 상품을 가질 수 있어 OrderItem 테이블과 연결됨" 등의 설명을 기술합니다. 이때 컬럼의 데이터 타입 선택 근거도 필요하면 언급합니다 (예: 금액은 DECIMAL 사용 - 부동소수점 오차 방지).
## DB
PostgreSQL 사용 예상
모의투자 프로그램 주제이므로 JSON 처리를 지원하고 데이터 정합성에 강점이 있는 PostgreSQL이 적합하다고 판단하였습니다.
PostgreSQL은 mvcc방식(원본은 두고 새 ROW 생성하고 원본삭제) 등 acid 강점.

## ERD 작성

### users

| 컬럼 | 타입 | Null | Key | 설명 |
| --- | --- | --- | --- | --- |
| user_id| BIGINT| x | PK | --- |
| 닉네임 | VARCHAR(8)| x | --- | --- |
| 닉네임 | VARCHAR(8)| x | --- | --- |
| 닉네임 | VARCHAR(8)| x | --- | --- |
| 닉네임 | VARCHAR(8)| x | --- | --- |
| 닉네임 | VARCHAR(8)| x | --- | --- |
| 닉네임 | VARCHAR(8)| x | --- | --- |
| 닉네임 | VARCHAR(8)| x | --- | --- |
| 닉네임 | VARCHAR(8)| x | --- | --- |
| 닉네임 | VARCHAR(8)| x | --- | --- |