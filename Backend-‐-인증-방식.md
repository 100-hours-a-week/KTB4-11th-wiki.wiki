## 인증 

- 인증 방식: 토큰 인증
- 토큰 종류: Access Token, Refresh Token
- 토큰 형식: 두 토큰 모두 JWT  
- 토큰 전달 방식
  - Access Token: 브라우저가 Cookie 헤더로 자동 전송
  - Refresh Token: 브라우저가 Cookie 헤더로 자동 전송
- 토큰 브라우저 저장 방식
  - Access Token 저장 위치: HttpOnly 쿠키
  - Refresh Token 저장 위치: HttpOnly 쿠키

최초 로그인 이후 API들은 모두 Access Token 필요.

> 카카오 로그인을 제외한 모든 서비스 API는 인증이 필요하며, 클라이언트는 요청마다 JWT Access Token을 Authorization: Bearer 헤더로 전달한다. 서버는 토큰의 서명과 만료 시간을 검증하고, 토큰에서 추출한 사용자 식별자를 기준으로 리소스 접근 권한을 확인한다.

### 선택 근거


---
#### 변경이력
- 수정시간 
  - 오후 2:28 2026-09-16
- 수정내용
  - FE에서 SSR 랜더링 방식사용, Access 토큰 Bearer 방식과 호환X, 따라서 HttpOnly 쿠키 방식으로 변경
  - HttpOnly 쿠키 방식으로 변경하며 전송 방식도 쿠키 헤더로 변경

쿠키의 인증정보를 백엔드가 읽도록 해야함.