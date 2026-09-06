# 테이블 정의서
| [ERD 주소](https://www.erdcloud.com/d/EykAQZYYSxMsni3ve)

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