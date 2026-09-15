# 배경 (Background)

## **프로젝트 목표** 
카카오 OAuth를 통해 별도의 회원가입 없이 사용자를 인증하고, 인증이 필요한 기능을 본인만 이용할 수 있도록 접근 권한을 제어한다.

### **핵심 결과**
- OAuth 로그인 인증 토큰 발급
- 로그아웃 인증 토큰 철회
- 회원 탈퇴
- 내 정보 수정
- 내 정보 조회
- 전체 유저 조회

### 문제 정의
- 올바른 인증: 서비스는 유효한 인증 토큰으로만 접근 가능하다.
- 다른 사용자 정보 접근: 사용자는 다른 사용자 정보를 조회할 수 없다.
- 일반 사용자 권한 제어: 일반 사용자는 전체 유저 목록을 조회할 수 없다.

### 관련자료
- BE ERD : https://www.erdcloud.com/d/EykAQZYYSxMsni3ve
- BE API : https://docs.google.com/spreadsheets/d/1x2RqgSykrsg1HIUVcOl_iW0Jb47wEJDRtrIyESRVHeE/edit?gid=2138787152#gid=2138787152
- 화면설계서: https://www.figma.com/design/4yC3yRoHHnxtcAYRXWymPr/StockSpoon-1.0.0--%EC%A0%9C%EC%B6%9C%EC%9A%A9-?node-id=7223-21707&p=f&t=oez3KZ3ILISAJ7ka-0

# 목표가 아닌 것 (Non-goals) (Optional)
- **회원 가입 기능:** 별도의 회원가입 기능을 지원하지 않고 오직 카카오 OAuth 로그인을 통한 접근만 허용한다.
- **본인인증 수행:** 카카오 로그인 시 본인 인증은 수행하지 않는다.
- **개인정보 제공 범위:** 카카오 OAuth를 통해 다음 기본 정보만을 제공받는다.
    - 회원 고유 식별자(ID)
    - 닉네임
    - 프로필 사진

# 설계 및 기술 자료 (Architecture and Technical Documentation)

## API 명세

### KaKao 로그인 API
- 경로: POST (base url)/api/v1/auth/login
- 인증: 미인증 사용자 허용
- 상세
  - 요청


<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>
카카오 로그인 | POST | /api/v1/auth/login |   | {  "provider": "kakao",  "authorization_code": "카카오에서_발급받은_인가_코드",  "state": "로그인_시작_시_발급한_검증값"} | 카카오 OAuth 인증을 통해 사용자를 확인하고 스톡스푼 인증 토큰을 발급한다.
-- | -- | -- | -- | -- | --







<!--EndFragment-->
</body>
</html>

## DB 스키마 (ERD)


### 주요 테이블
(users, OAuth)

### 테이블 관계
1:1 


### API 명세




## 사용 기술 (Technology Stack)
- **Backend:** Java / Spring Boot
- **Database:** MySQL (or PostgreSQL)
- **Cache:** Redis (여러 사용자가 공통 요청 할 데이터 등)
- **OAuth:** KaKao Oauth

