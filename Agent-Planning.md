### 동작에 사용되는 데이터

#### 시장 분석 에이전트

에이전트는 데이터를 직접 보유하지 않고 도구(Tool)를 호출해 조회한다.
지표 계산은 전부 코드가 수행하며, LLM은 조회 결과의 해석만 담당한다.

**1단계 — 가격·거래량 조회**

| 도구 | 파라미터 | 반환 |
|---|---|---|
| `get_ohlcv` | symbol, timeframe, count | 시가·고가·저가·종가·거래량·거래대금 |

조회 범위

| 시간축 | 봉 수 | 커버 기간 |
|---|---|---|
| 15분봉 | 400 | 약 10거래일 |
| 일봉 | 120 | 약 6개월 |
| 주봉 | 60 | 약 1년 2개월 |

**2단계 — 지표 선택**

전체 지표 풀에서 에이전트가 최대 8개를 선택한다.
선택 이유를 함께 출력하며, 모멘텀·추세·변동성·거래량·수급 5개 축을 각각 최소 1개씩 포함해야 한다.

| 축 | 지표 풀 | 계산 주체 |
|---|---|---|
| 모멘텀 | RSI, Stochastic, CCI, Williams %R, ROC, MFI | TA-Lib |
| 추세 | MACD, ADX, DMI, SMA/EMA(5·20·60·120), Aroon | TA-Lib |
| 변동성 | Bollinger Bands, ATR, Keltner, 표준편차 | TA-Lib |
| 거래량 | OBV, VWMA, VR, A/D Line, Chaikin | TA-Lib |
| 일목균형표 | 전환선, 기준선, 구름 위치·두께, 후행스팬 | 자체 구현 |
| 수급 | 외국인·기관 순매수 비율, 5일 누적, 공매도 비중, 신용잔고율 | 증권사 API |
| 패턴 | TA-Lib CDL 61종 집계 (강세/약세 개수) | TA-Lib |

**3단계 — 선택된 지표 조회**

| 도구 | 파라미터 | 반환 |
|---|---|---|
| `get_indicator_report` | symbol, indicator, timeframe | 지표 시계열 + 최근 값 |
| `get_ichimoku` | symbol, timeframe | 5개 선의 상대 위치 (현재가 대비 비율) |
| `get_investor_flow` | symbol, days | 투자자별 순매수, 프로그램 매매 |
| `get_short_credit` | symbol, days | 공매도 비중, 신용잔고, 대차잔고 |

**데이터 정합성 규칙**

| 항목 | 규칙 | 근거 |
|---|---|---|
| 수급 데이터 | 장 마감 후 확정치만 사용 | 장중 잠정치로 당일 판단 시 look-ahead |
| 후행스팬 | `shift(26)` 사용, `shift(-26)` 금지 | 음수 shift는 미래 참조 |
| 지표 값 | 현재가 대비 비율로 정규화 | 종목 간 가격 스케일 통일 |
| 수급 값 | 거래량 대비 비율로 정규화 | 절대 주식 수는 시총에 비례 |

**뉴스 분석 에이전트**

**공시 분석 에이전트**

### 동작 결과

### 구조도

```mermaid
flowchart LR
  db[(Database)]
  agent1((Agent))
  agent2((Analyst))
  navernews(Naver News)
```