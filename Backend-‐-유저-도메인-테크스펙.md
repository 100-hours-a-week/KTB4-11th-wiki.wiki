# 배경 (Background)

## **프로젝트 목표** 
카카오 OAuth를 통해 별도의 회원가입 없이 사용자를 인증하고, 회원 정보 수정과 계좌·투자 데이터 관리 등 개인 식별과 인증이 필요한 기능을 본인만 이용할 수 있도록 접근 권한을 제어한다.

### **핵심 결과**
- OAuth 로그인 인증 토큰 발급
- 로그아웃 인증 토큰 철회
- 회원탈퇴
- 내 정보 수정
- 내 정보 조회
- 전체 유저 조회

### **문제 정의**

### **가설**

### 관련자료
- BE ERD : https://www.erdcloud.com/d/EykAQZYYSxMsni3ve
- BE API : https://docs.google.com/spreadsheets/d/1x2RqgSykrsg1HIUVcOl_iW0Jb47wEJDRtrIyESRVHeE/edit?gid=2138787152#gid=2138787152
- 화면설계서: https://www.figma.com/design/4yC3yRoHHnxtcAYRXWymPr/StockSpoon-1.0.0--%EC%A0%9C%EC%B6%9C%EC%9A%A9-?node-id=7223-21707&p=f&t=oez3KZ3ILISAJ7ka-0
---

# 목표가 아닌 것 (Non-goals) (Optional)
- **회원 가입 기능:** 별도의 회원가입 기능을 지원하지 않고 오직 카카오 OAuth 로그인을 통한 접근만 허용한다.
- **본인인증 수행:** 카카오 로그인 시 본인 인증은 수행하지 않는다.
- **개인정보 제공 범위:** 카카오 OAuth를 통해 다음 기본 정보만을 제공받는다.
    - 회원 고유 식별자(ID)
    - 닉네임
    - 프로필 사진

# 설계 및 기술 자료 (Architecture and Technical Documentation)

# 사용 기술 (Optional)

