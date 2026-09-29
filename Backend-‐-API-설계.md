**API 설계 문서(작성중)**    
https://docs.google.com/spreadsheets/d/1x2RqgSykrsg1HIUVcOl_iW0Jb47wEJDRtrIyESRVHeE/edit?gid=2138787152#gid=2138787152
이거 참고하셔요! 위키는 수정 안되었습니다!!

**작성 계획**   
~~1. api 도출~~   
~~2. HTTP Method 지정~~   
~~3. URI 할당~~   
~~4. Request & Response~~   
5. 예외 상황 400, 500 응답 작성

**진행 중인 작업**
- URI 검토 보류
- 요청, 응답 형식 지정하고 그 뒤에 수행 예정

---
# 사용자

| API | HTTP Method | URI |
|---|---|---|
| OAuth 로그인 | POST | /api/v1/auth/login |
| 로그아웃 | POST | /api/v1/auth/logout |
| 내 정보 조회 | GET | /api/v1/users/{user_id}|
| 내 정보 수정 | PUT | /api/v1/users/{user_id}|
| 회원 탈퇴 | DELETE | /api/v1/users/{user_id} |

### 요청body & 응답message

#### `OAuth 로그인`
- 요청
```
{
  "provider": "kakao",
  "authorization_code": "카카오에서_발급받은_인가_코드",
  "state": "로그인_시작_시_발급한_검증값"
}
```
- 200
```
{
  "message": "success",
  "user_id": 1,
  "access_token": "스톡스푼_액세스_토큰",
  "token_type": "Bearer",
  "expires_in": 1800,
  "onboarding_required": true
}
```
**검토 필요**

---    
#### `로그아웃`
- 요청
```
없음
```
- 200
```
{
  "message": "success"
}
```
**검토 필요**

---
#### `내 정보 조회`
- 요청
```
GET
```
- 200
```
{
  "user_id":1,
  "nickname":"스톡스푼",
  "email":"test@gmail.com",
  "profile_image":null,
}
```
**email 필요한지 마이페이지 화면에서 보여주긴 하는데 그 외엔 사용되지 않음**

- 404 
> 사용자를 찾을 수 없을 경우.
```
{
  "message": "사용자를 찾을 수 없습니다.",
  "code": "USER_NOT_FOUND"
}
```

---
#### `내 정보 수정`
- 요청
```
{
  "nickname": "스톡스푼",
  "profile_image": null,
}
```
- 200
```
{
  "message":"success"
}
```

---
#### `회원 탈퇴`
- 요청
```
DELETE
```
- 200
```
{
  "message": "delete_success",
}
```

---
# 계좌

| API | HTTP Method | URI |
|---|---|---|
| 계좌 생성 | POST | /api/v1/users/{user_id}/accounts |
| 계좌 목록 조회 | GET | /api/v1/users/{user_id}/accounts |
| 계좌 정보 조회 | GET | /api/v1/users/{user_id}/accounts/{account_id} |
| 계좌 이름 수정 | PUT | /api/v1/users/{user_id}/accounts/{account_id} |
| 계좌 삭제 | DELETE | /api/v1/users/{user_id}/accounts/{account_id} |
| 보유 종목 조회 | GET | /api/v1/users/{user_id}/accounts/{account_id}/holdings |

**계좌 삭제 규칙 확정 필요, soft, hard 또는 상태 관리**

### 요청body & 응답message
#### `계좌생성`
- 요청
```
{
  "initial_capital" : 10000000,
  "account_name" : "기본계좌"
}
```
- 201
```
{
  "message": "success",
  "account_id": 1,
  "account_name": "기본계좌",
  "initial_capital": 10000000,
}
```

---
#### `계좌 목록 조회`
- 요청
```
GET
```

- 200
```
{
  "message": "success",
  "accounts": [
    {
      "account_id": 1,
      "account_name": "기본계좌",
      "is_duel_account": false,
      "cash_balance": 500000
    },
    {
      "account_id": 2,
      "account_name": "투자계좌",
      "is_duel_account": false,
      "cash_balance": 300000
    }
  ]
}
```

---
#### `계좌 정보 조회`
- 요청
```
GET
```
- 200
```
{
  "message": "success",
  "account_id": 1,
  "account_name": "기본 계좌",
  "is_duel_account": false,
  "initial_capital": 10000000,
  "cash_balance": 5000000
  "is_active": true,
  "holdings_market_value": 6000000,
  "total_assets": 11000000,
  "cumulative_return_percent": 10.0,
  "executed_trade_count": 4
}
```

---
#### `계좌 이름 수정`
- 요청
```
{
  "account_id": 2,
  "account_name": "투자계좌"
}
```
- 200
```
{
  "message": "success",
  "account_id": 2,
  "account_name": "투자계좌"
}
```
**header 인증하면 요청에서 id를 따로 안해도 되는듯 자세한 건 header 공부 필요**

#### `계좌 삭제`
- 요청
```
DELETE
```
- 200
```
{
  "message": "delete_success"
}
```

#### `보유 종목 조회`
- 요청
```
GET
```
- 200
```
{
  "message": "success",
  "account_id": 2,
  "holdings": [
    {
      "stock_code": "005930",
      "stock_name": "삼성전자",
      "quantity": 10,
      "total_cost_basis": 1000000,
      "average_purchase_price": 100000,
      "current_price": 200000,
      "total_value": 2000000,
      "unrealized_pnl": 1000000,
      "return_percent": 100.0
    },
    {
      "stock_code": "000660",
      "stock_name": "SK하이닉스",
      "quantity": 1,
      "total_cost_basis": 1000000,
      "average_purchase_price": 1000000,
      "current_price": 2000000,
      "total_value": 2000000,
      "unrealized_pnl": 1000000,
      "return_percent": 100.0
    },
  ]
}
```

---
# 관심종목

| API | HTTP Method | URI |
|---|---|---|
| 관심 목록 조회 | GET | /api/v1/accounts/{account_id}/watchlist |
| 관심 종목 추가 | POST | /api/v1/accounts/{account_id}/watchlist |
| 관심 종목 삭제 | DELETE | /api/v1/accounts/{account_id}/watchlist/{stock_code} |

### 요청body & 응답message

#### `관심 목록 조회`
- 요청
```
GET
```
- 200
```
{
  "message": "success",
  "account_id": 1,
  "watchlists": [
    {
      "stock_code": "005930",
      "stock_name": "삼성전자",
      "sector": "반도체",
      "current_price": 200000,
      "price_change_percent": 10.0
    },
    {
      "stock_code": "000660",
      "stock_name": "SK하이닉스",
      "sector": "반도체",
      "current_price": 2000000,
      "price_change_percent": 10.0
    }
  ]
}
```

#### `관심 종목 추가`
- 요청
```
{
  "account_id": 1,
  "stock_code": "000660"
}
```
- 201
```
{
  "message": "success",
  "account_id": 1,
  "stock_code": "000660"
}
```

#### `관심 종목 삭제`
- 요청
```
DELETE
```
- 200
```
{
  "message": "delete_success",
}
```

--- 
# 종목 랭킹

| API | HTTP Method | URI |
|---|---|---|
| 실시간 차트 랭킹 조회 | GET | /api/v1/stocks/ranking/{ranking_type} |

### 요청body & 응답message
#### 실시간 차트 랭킹 조회
- 요청
```
GET
```
- 200
```
{
  "message": "success",
  "ranking_type": "volume",
  "limit": 10,
  "has_more": true,
  "stocks": [
    {
      "rank": 1,
      "stock_code": "005930",
      "stock_name": "삼성전자",
      "industry_name": "반도체",
      "current_price": 200000,
      "price_change_percent": 10.0,
      "volume": 15000000
    },
    {
     ...생략
    }
  ]
}
```
**has_more는 더보기 버튼 활성화 되었는지를 의미**   
**`GET /api/v1/stocks/ranking/volume?limit=10` 처럼 limit 사용**

---
# 검색

| API | HTTP Method | URI |
|---|---|---|
| 종목 검색 | GET | /api/v1/stocks?keyword={keyword} |
| 키워드 기록 조회 | GET | /api/v1/users/{user_id}/search-history |
| 키워드 기록 저장 | POST | /api/v1/stocks/search-history |
| 키워드 기록 삭제 | DELETE | /api/v1/stocks/search-history/{search_id} |

* 종목검색 URI 이해

### 요청body & 응답message
#### 종목 검색
- 요청
```
GET
```
- 200
```
{
  "message":"success",
  "keyword": "삼성전자",
  "total_count": 1,
  "stocks": [
    {
      "stock_code": "005930",
      "stock_name": "삼성전자",
      "market": "KOSPI",
      "industry_name": "반도체",
      "current_price": 74000,
      "price_change_percent": 1.5
    }
  ]
}
```

#### 키워드 기록 조회
- 요청
```
GET
```
- 200
```
{
  "message":"success",
  "search_history": [
    {
      "search_id": 1,
      "keyword": "삼성전자",
      "created_at": "2026-09-10T11:00:00+09:00"
    },
    {
      "search_id": 2,
      "keyword": "카카오테크",
      "created_at": "2026-09-10T10:30:00+09:00"
    }
  ]
}
```

#### 키워드 기록 저장
- 요청
```
{
  "user_id": 1,
  "keyword": "삼성전자"
}
```
- 201
```
{
  "message":"success",
  "user_id": 1,
  "search_id": 1
  "keyword": "삼성전자"
  "created_at": "2026-09-10T10:30:00+09:00"
}
```

#### 키워드 기록 삭제
- 요청
```
DELETE
```
- 200
```
{
  "message": "delete_success"
}
```

---
# 종목 상세 페이지

| API | HTTP Method | URI |
|---|---|---|
| 종목 현재가 조회 | GET | /api/v1/stocks/{stock_code}|
| 차트 데이터 조회 | GET | /api/v1/stocks/{stock_code}/candles?range={range} |
| 호가 조회 | GET | /api/v1/stocks/{stock_code}/orderbook|
| 내 주식 조회 | GET | /api/v1/accounts/{account_id}/holdings/{stock_code} |


### 요청body & 응답message
#### `종목 현재가 조회`
- 요청 
```
GET
```
- 200
```
{
  "message": "success",
  "stock_code": "035420",
  "stock_name": "NAVER",
  "current_price": 221500,
  "price_change": -2000,
  "price_change_percent": -0.89,
  "open_price": 223000,
  "high_price": 224000,
  "low_price": 220500,
  "volume": 1250000,
  "fetched_at": "2026-09-11T14:30:00+09:00"
}
```
* 응답 검토 필요

---
#### `차트 데이터 조회`
- 요청 
```
GET
```
- 200
```
{
  "message": "success",
  "stock_code": "035420",
  "range": "3m",
  "interval": "1d",
  "adjusted": false,
  "candles": [
    {
      "timestamp": "2026-09-10T00:00:00+09:00",
      "open": 222000,
      "high": 225000,
      "low": 221000,
      "close": 223500,
      "volume": 1100000
    },
    {
      "timestamp": "2026-09-11T00:00:00+09:00",
      "open": 223000,
      "high": 224000,
      "low": 220500,
      "close": 221500,
      "volume": 1250000
    }
  ],
  "fetched_at": "2026-09-11T14:30:00+09:00"
}
```
**URI, 응답 검토 필요**

---
#### `호가 조회`
- 요청 
```
GET
```
- 200
```
{
  "message": "success",
  "stock_code": "035420",
  "current_price": 221500,
  "market_state": "regular",
  "asks": [
    {
      "price": 222000,
      "quantity": 211772
    },
    {
      "price": 222500,
      "quantity": 133732
    }
  ],
  "bids": [
    {
      "price": 221500,
      "quantity": 62898
    },
    {
      "price": 221000,
      "quantity": 50518
    }
  ],
  "total_ask_quantity": 1589730,
  "total_bid_quantity": 586470,
  "quote_time": "14:30:00",
  "fetched_at": "2026-09-11T14:30:01+09:00"
}
```
**응답 검토 필요**

---
#### `내 주식 조회`
- 요청 
```
GET
```
- 200
```
{
  "message": "success",
  "account_id": 1,
  "stock_code": "035420",
  "stock_name": "NAVER",
  "is_held": true,
  "quantity": 4,
  "total_cost_basis": 892000,
  "average_purchase_price": 223000,
  "current_price": 221500,
  "total_value": 886000,
  "unrealized_pnl": -6000,
  "return_percent": -0.6726,
  "fetched_at": "2026-09-11T14:30:00+09:00"
}
```
**응답 검토 필요**

---
# 매매

| API | HTTP Method | URI |
|---|---|---|
| 주문 조회 | GET | /api/v1/accounts/{account_id}/orders |
| 주문 생성 | POST | /api/v1/accounts/{account_id}/orders |
| 주문 취소 | PATCH | /api/v1/accounts/{account_id}/orders/{order_id} |

### 요청body & 응답message
#### 주문 조회
- 요청
```
GET
```
- 200
```
{
  "message":"success",
  "account_id": 123,
  "orders": [
    {
      "order_id": 1002,
      "stock_code": "035420",
      "stock_name": "NAVER",
      "order_side": "buy",
      "order_type": "limit",
      "order_status": "pending",
      "quantity": 3,
      "limit_price": 220000,
      "created_at": "2026-09-10T09:41:00+09:00",
      "execution": null,
      "can_cancel": true
    },
  ]
}
```

#### 주문 생성
- 요청
```
{
  "account_id": 2
  "stock_code": "005930",
  "order_side": "buy",
  "order_type": "limit",
  "limit_price": 200000,
  "quantity": 1,
}
```
- 201
```
{
  "message": "success",
  "order_id": 1,
  "account_id": 2,
  "stock_code": "005930",
  "order_side": "buy",
  "order_type": "limit",
  "limit_price": 200000,
  "quantity": 1,
  "order_status": "pending",
  "created_at": "2026-09-10T10:30:00+09:00"
}

```

#### 주문 취소
- 요청
```
{
  "order_id": 1,
  "order_status": "cancelled"
}
```
- 200
```
{
  "message": "success",
  "order_id": 1,
  "order_status": "cancelled"
  "canceled_at": "2026-09-10T10:30:00+09:00"
}

```


# 탭 공통

| API | HTTP Method | URI |
|---|---|---|
| 코스피 지수 조회 | GET | /api/v1/indices/KOSPI |

### 요청body & 응답message
#### 코스피 지수 조회
- 요청
```
GET
```
- 200
```
{
  "message": "success",
  "data": {
    "code": "KOSPI",
    "name": "코스피",
    "value": 2750.35,
    "change": 15.20,
    "changeRate": 0.56,
    "asOf": "2026-09-10T14:30:00+09:00"
  }
}
```

# 대결

| API | HTTP Method | URI |
|---|---|---|
| 대결 목록 조회 | GET | /api/v1/users/{user_id}/competitions |
| 대결 생성 | POST | /api/v1/users/{user_id}/competitions |
| 대결 상세 조회 | GET | /api/v1/users/{user_id}/competitions/{competition_id} |
| 대결 결과 조회 | GET | /api/v1/users/{user_id}/competitions/{competition_id}/result |
| AI 리포트 조회 | GET | /api/v1/users/{user_id}/competitions/{competition_id}/report?participant_id={participant_id} |

### 요청body & 응답message
#### 대결 목록 조회
- 요청
```
GET
```
- 200
```
{
  "message":"success",
  "ongoing_competition_count": 2,
  "competitions": [
    {
      "competition_id": 1,
      "state": "in_progress",
      "competition_name": "반도체 집중",
      "competition_type": "user_vs_ai", 
      "start_date": "2026-09-14",
      "end_date": "2026-10-14",
      "cumulative_return_percent": 6.4,
    },
    {
      "competition_id": 2,
      "state": "in_progress",
      "competition_name": "배당주 장기 투자",
      "competition_type": "user_vs_ai",
      "start_date": "2026-09-14",
      "end_date": "2026-12-14",
      "cumulative_return_percent": -1.2
    }
  ]

}
```
#### 대결 생성
- 요청
```
{
  "competition_name": "반도체 집중",
  "competition_type": "user_vs_ai",
  "start_date": "2026-09-14",
  "end_date": "2026-10-14",
  "initial_capital": 10000000,
  "ai_participant_count": 1
}
```
- 201
```
{
  "message":"success",
  "competition_id":1
}
```

#### 대결 상세 조회
- 요청
```
GET
```
- 200
```
{
  "competition_id": 1,
  "competition_name": "반도체 집중",
  "competition_type": "user_vs_ai",
  "state": "in_progress",
  "start_date": "2026-09-01",
  "end_date": "2026-09-30",
  "participants": [
    {
      "participant_id": 1,
      "is_ai_managed": false,
      "account_id": 1,
      "cumulative_return_percent": 6.4
    },
    {
      "participant_id": 2,
      "is_ai_managed": true,
      "cumulative_return_percent": null 
    }
  ],
  "daily_performances": [
    {
      "date": "2026-09-10",
      "returns": [
        {
          "participant_id": 1,
          "cumulative_return_percent": 4.1
        },
        {
          "participant_id": 2,
          "cumulative_return_percent": null
        }
      ]
    },
    {
      "date": "2026-09-11",
      "returns": [
        {
          "participant_id": 1,
          "cumulative_return_percent": 5.2
        },
        {
          "participant_id": 2,
          "cumulative_return_percent": null
        }
      ]
    }
  ],
  "as_of": "2026-09-12T10:00:00+09:00"
}
```
**participants: AI가 2명·3명이어도 배열로 처리.**   
**daily_performances: 일별 그래프 데이터. ***   

#### 대결 결과 조회
- 요청
```
GET
```
- 200
```
{
  "competition_id": 1,
  "competition_name": "8월 반도체 집중",
  "competition_type": "user_vs_ai",
  "state": "completed",
  "start_date": "2026-08-14",
  "end_date": "2026-09-07",
  "winner_participant_ids": [1],
  "participants": [
    {
      "participant_id": 1,
      "is_ai_managed": false,
      "display_name": "나",
      "final_return_percent": 8.2
    },
    {
      "participant_id": 2,
      "is_ai_managed": true,
      "display_name": "AI",
      "final_return_percent": 5.6
    }
  ],
  "daily_performances": [
    {
      "date": "2026-09-07",
      "returns": [
        {
          "participant_id": 1,
          "cumulative_return_percent": 8.2
        },
        {
          "participant_id": 2,
          "cumulative_return_percent": 5.6
        }
      ]
    }
  ],
  "summary": "삼성전자의 상승이 승패에 가장 크게 기여했습니다. AI보다 회전율이 낮았습니다.",
  "reports": [
    {
      "participant_id": 2,
      "state": "ready"
    }
  ]
}
```
* 응답 검토 필요

#### AI 리포트 조회
- 요청
```
GET
```
- 200
```
{
  "competition_id": 1,
  "competition_name": "8월 반도체 집중",
  "competition_type": "user_vs_ai",
  "start_date": "2026-08-14",
  "end_date": "2026-09-07",
  "participant_id": 2,
  "display_name": "AI",
  "state": "ready",
  "market_analyses": [
    {
      "analysis_id": 101,
      "date": "2026-08-25",
      "title": "카카오 데이터센터 화재",
      "summary": "데이터센터 화재에 따른 서비스 장애 영향을 분석했습니다.",
      "reason_state": "ready"
    },
    {
      "analysis_id": 102,
      "date": "2026-08-22",
      "title": "RSI 변동성 주목",
      "summary": "과매수 상태 진입에 따른 가격 변동 가능성을 분석했습니다.",
      "reason_state": "ready"
    }
  ],
  "judgment_summaries": [
    {
      "title": "인플레이션",
      "content": "물가 상승 흐름과 금리 전망이 투자 대상 종목에 미치는 영향을 분석했습니다."
    },
    {
      "title": "투자 트렌드",
      "content": "AI 관련 기업의 투자 확대와 반도체 수요 변화를 중심으로 투자 기회를 검토했습니다."
    }
  ],
  "trades": [
    {
      "order_id": 1001,
      "stock_code": "035720",
      "stock_name": "카카오",
      "order_side": "sell",
      "execution_quantity": 120,
      "execution_price": 40500,
      "executed_at": "2026-08-25T10:12:00+09:00",
      "reason_state": "generating"
    },
    {
      "order_id": 1002,
      "stock_code": "035720",
      "stock_name": "카카오",
      "order_side": "buy",
      "execution_quantity": 30,
      "execution_price": 41500,
      "executed_at": "2026-08-24T09:41:00+09:00",
      "reason_state": "ready"
    }
  ]
}
```
---
# AI
---
# AI 에이전트

| API | HTTP Method | URI |
|---|---|---|
| 트레이딩 에이전트 팀 생성 | POST | /api/v1/users/{user_id}/competitions/{competition_id}/teams |
| 에이전트 생성 | POST | /api/v1/users/{user_id}/competitions/{competition_id}/teams/{team_id}/agent |
| 에이전트 수정 | PUT | /api/v1/users/{user_id}/competitions/{competition_id}/teams/{team_id}/agent/{agent_id} |
| 에이전트 삭제 | DELETE | /api/v1/users/{user_id}/competitions/{competition_id}/teams/{team_id}/agent/{agent_id} |
| 최종 에이전트 팀 구조 조회 | GET | /api/v1/users/{user_id}/competitions/{competition_id}/teams/{team_id} |

# AI 매매 내역
| API | HTTP Method | URI |
|---|---|---|
| AI 매매 근거 상세 조회 | GET | ... |