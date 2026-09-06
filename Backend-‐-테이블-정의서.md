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
| user_id| int | x | PK | --- |
| 닉네임 | string | x | --- | --- |

<img width="406" height="254" alt="image" src="https://github.com/user-attachments/assets/a0149519-71ec-4060-bbc8-d7d4c2529af9" />


속성 | 물리명 | 추천 타입 | 이유
-- | -- | -- | --
사용자id | user_id | BIGINT | 정수형 식별자. 참조하는 FK도 동일 타입 사용
닉네임 | nickname | VARCHAR(30) | 최대 30글자로 가정. 기획의 길이 제한에 맞춰 조정
이메일 | email | VARCHAR(254) | 이메일 주소를 저장하는 문자열
상태 | status | VARCHAR(20) | ACTIVE, SUSPENDED, WITHDRAWN 같은 상태 코드
프로필이미지 | profile_image_url | TEXT | 이미지 파일 자체가 아닌 URL 저장. 긴 주소도 수용
가입일 | created_at | TIMESTAMPTZ | 가입한 날짜와 시각 저장
수정일 | updated_at | TIMESTAMPTZ | 마지막으로 수정한 날짜와 시각 저장
