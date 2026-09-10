# API 설계 문서
> 초안이라 검토하면서 달라지는 부분 많을 수 있어요 ㅠㅠ 빨리 완성해보겠습니다

# 1단계. API 별로 분리
> 화면 설계서를 참고하며 분리

## 사용자&마이페이지

- 카카오 로그인
- 내 정보 조회
- 로그아웃
- 회원 탈퇴
- 계좌 목록 조회
- 프로필 수정
- 주문 내역 조회

## 계좌

- 계좌 생성(온보딩)
- 계좌 목록 조회
- 계좌 요약 조회(현금, 평가금, 수익률, 거래 횟수…)
- 보유 종목 목록 조회
- 계좌명 수정
- 계좌 삭제

## 공통

- 코스피 지수 조회 (탭 레벨 좌상단)

## 관심 탭

- 관심 종목 리스트 조회
- 관심 종목 추가/삭제

## 발견 탭

- 실시간 차트 조회

## 검색

- 종목 검색

## 종목 상세페이지

- 차트 데이터 조회
- 호가 조회
- 내 주식 조회

## 매매

- 주문 생성
- 주문 취소

## 대결 공통

- 대결 목록 조회
- 대결 생성(대결명, 기간, 금액 설정, 모델 수)
- 기간별 수익률 비교 조회
- 대결 상세 조회
- 대결 결과 조회
- AI 리포트 조회

## ai 간 대결

- 리서치 팀 에이전트 생성
- 리서치 팀 에이전트 수정
- 리서치 팀 에이전트 삭제
- 트레이딩 에이전트 수
- 리스크 관리 팀 에이전트 생성
- 리스크 관리 팀 에이전트 수정
- 리스크 관리 팀 에이전트 삭제
- 매니저 에이전트 수정
- 최종 에이전트 팀 구조 조회

---

# 2. HTTP Method 및 URI 할당

## 사용자·마이페이지

| API | HTTP Method | URI |
|---|---|---|
| 카카오 로그인 | POST | /api/v1/auth/login |
| 로그아웃 | POST | /api/v1/auth/logout |
| 내 정보 조회 | GET | /api/v1/users/{user_id}|
| 회원 탈퇴 | DELETE | /api/v1/users/{user_id} |
| 프로필 수정 | PUT | /api/v1/users/{user_id}/profile_image |
| 계좌 목록 조회 | GET | /api/v1/users/accounts |
| 주문 내역 조회 | GET | /api/v1/accounts/{account_id}/orders |

- 주문 내역 조회에 user_id가 없어도 되는 이유는 account_id를 통해 사용자를 알 수 있으므로

## 계좌

| API | HTTP Method | URI |
|---|---|---|
| 계좌 생성(온보딩) | POST | /api/v1/users/{user_id}/accounts |
| 계좌 목록 조회 | GET | /api/v1/users/{user_id}/accounts |
| 계좌 요약 조회 | GET | /api/v1/users/{user_id}/accounts/{account_id} |
| 보유 종목 목록 조회 | GET | /api/v1/users/{user_id}/accounts/{account_id}/holdings |
| 계좌명 수정 | PUT | /api/v1/users/{user_id}/accounts/{account_id} |
| 계좌 삭제 | DELETE | /api/v1/users/{user_id}/accounts/{account_id} |

- 계좌 삭제 규칙 생각 필요

## 공통

| API | HTTP Method | URI |
|---|---|---|
| 코스피 지수 조회 | GET | /api/v1/indices/KOSPI |

## 관심 탭

| API | HTTP Method | URI |
|---|---|---|
| 관심 종목 목록 조회 | GET | /api/v1/accounts/{account_id}/watchlist |
| 관심 종목 추가 | POST | /api/v1/accounts/{account_id}/watchlist |
| 관심 종목 삭제 | DELETE | /api/v1/accounts/{account_id}/watchlist/{stock_code} |

## 발견 탭

| API | HTTP Method | URI |
|---|---|---|
| 실시간 차트 조회 | GET | /api/v1/stocks/ranking |

* 검토 필요

## 검색

| API | HTTP Method | URI |
|---|---|---|
| 종목 검색 | GET | /api/v1/stocks/{keyword} |
| 키워드 기록 조회 | GET | /api/v1/users/{user_id}/search-history |
| 키워드 기록 저장 | POST | /api/v1/stocks/search-history |
| 키워드 기록 삭제 | DELETE | /api/v1/stocks/search-history/{search_id} |

종목검색 URI 적절한지 검토 필요

## 종목 상세 페이지

| API | HTTP Method | URI |
|---|---|---|
| 종목 현재가 조회 | GET | /api/v1/stocks/{stock_code}|
| 차트 데이터 조회 | GET | /api/v1/stocks/{stock_code}/candles |
| 호가 조회 | GET | /api/v1/stocks/{stock_code}/orderbook|
| 내 주식 조회 | GET |/api/v1/accounts/{account_id}/holdings/{stock_code} |

- API 재검토 필요

## 매매

| API | HTTP Method | URI |
|---|---|---|
| 주문 생성 | POST | /api/v1/accounts/{account_id}/orders |
| 주문 취소 | POST | /api/v1/accounts/{account_id}/orders/{order_id} |

- 주문 취소에 cancle 붙이는 것이 맞는지? 한번 더 검토해보기

## 대결 공통

| API | HTTP Method | URI |
|---|---|---|
| 대결 목록 조회 | GET | /api/v1/users/{user_id}/competitions |
| 나 vs ai 대결 생성 | POST | /api/v1/users/{user_id}/competitions/user-vs-ai |
| ai 간 대결 생성 | POST | /api/v1/users/{user_id}/competitions/ai-vs-ai |
| 대결 상세 조회 | GET | /api/v1/users/{user_id}/competitions/{competition_id} |
| 대결 결과 조회 | GET | /api/v1/users/{user_id}/competitions/{competition_id}/result |
| AI 리포트 조회 | GET | /api/v1/users/{user_id}/competitions/{competition_id}/report |

## AI 간 대결

| API | HTTP Method | URI |
|---|---|---|
| 트레이딩 에이전트 팀 생성 | POST | /api/v1/users/{user_id}/competitions/{competition_id}/teams |
| 에이전트 생성 | POST | /api/v1/users/{user_id}/competitions/{competition_id}/teams/{team_id}/agent |
| 에이전트 수정 | PUT | /api/v1/users/{user_id}/competitions/{competition_id}/teams/{team_id}/agent/{agent_id} |
| 에이전트 삭제 | DELETE | /api/v1/users/{user_id}/competitions/{competition_id}/teams/{team_id}/agent/{agent_id} |
| 최종 에이전트 팀 구조 조회 | GET | /api/v1/users/{user_id}/competitions/{competition_id}/teams/{team_id} |

- 재검토 필요

## AI 매매 내역?
