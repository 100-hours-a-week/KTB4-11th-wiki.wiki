## 인증 

- 인증 방식: 토큰 인증
- 토큰 종류: Access Token, Refresh Token
- 토큰 형식: 두 토큰 모두 JWT  
- 토큰 전달 방식
  - Access Token: Authorization: Bearer {access_token}
  - Refresh Token: 브라우저가 Cookie 헤더로 자동 전송
- 토큰 브라우저 저장 방식
  - Access Token 저장 위치: localStorage(or 쿠키)
  - Refresh Token 저장 위치: HttpOnly 쿠키

최초 로그인 이후 API들은 모두 Access Token 필요.
### 선택 근거



