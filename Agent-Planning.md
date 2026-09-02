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
| 15분봉 | 260 | 약 10거래일 |
| 1시간봉 | 200 | 약 29거래일 |
| 일봉 | 120 | 약 6개월 |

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

#### 뉴스 분석 에이전트

#### 공시 분석 에이전트

### 동작 결과

#### 시장 분석 에이전트

### 동작 결과

#### 시장 분석 에이전트 출력

```json
{
  "agent": "market_analyst",
  "symbol": "005930",
  "as_of": "2026-09-02T14:00:00+09:00",

  "selected_indicators": ["rsi", "macd", "adx", "boll", "atr",
                          "ichimoku", "foreign_flow", "obv"],
  "selection_rationale": "Expanding ATR indicates a volatility regime, so Bollinger Bands and ATR were included. Foreign net buying was added to check for price-flow divergence.",

  "by_category": {
    "momentum":   { "reading": "RSI 61, upper end of neutral zone",              "signal":  0.3 },
    "trend":      { "reading": "MACD golden cross sustained, ADX 22",            "signal":  0.4 },
    "volatility": { "reading": "ATR +62% vs 20-day average",                     "signal": -0.2 },
    "volume":     { "reading": "OBV rising, price above VWMA",                   "signal":  0.5 },
    "ichimoku":   { "reading": "3.2% above cloud top, cloud thickness 0.8%",     "signal":  0.4 },
    "flow":       { "reading": "Foreign net buying 8.3% over 5 days, institutional net selling", "signal": 0.6 }
  },

  "timeframe_alignment": {
    "1day":  "bullish",
    "1hour": "bullish",
    "15min": "neutral",
    "note":  "Higher timeframes aligned, short-term pullback in progress"
  },

  "conflicts": [
    "ADX 22 indicates weak trend strength — conflicts with bullish MACD signal",
    "Cloud thickness of 0.8% is thin, limiting reliability of support"
  ],

  "regime": "consolidation_with_upward_bias",
  "confidence": 0.55,
  "summary": "Short-term pullback within a daily uptrend. Foreign flow provides support, but weakening trend strength and a thin cloud limit breakout confidence."
}
```

**필드 설계 근거**

| 필드 | 용도 | 소비 주체 |
|---|---|---|
| `signal` | -1~+1 스케일 정규화 값 | 가중 합산 노드 |
| `timeframe_alignment` | 멀티 타임프레임 정합성 | 트레이더 |
| `conflicts` | 신호 간 모순 명시 | Bull/Bear 리서처 |
| `confidence` | 분석 신뢰도 | 리스크 관리 팀 |
| `selection_rationale` | 지표 선택 이유 | 사용자 화면 |
| `summary_ko` | 한국어 요약 | 사용자 화면 |

**제약 사항**

- 에이전트는 매수·매도를 권고하지 않는다. 관찰과 시사점만 산출하며, 투자 판단은 후속 단계에서 이루어진다. 분석가가 결론을 내리면 Bull/Bear 토론이 무의미해진다.
- 지표 값을 LLM이 직접 계산하지 않는다. 반드시 도구 호출로 얻는다.
- 신호가 상충할 경우 `conflicts`에 반드시 기록한다.

**저장 정책**

산출된 JSON은 종목·시각 단위로 DB에 저장한다.
종목 분석 결과는 사용자와 무관하므로 전체 사용자가 공유한다.

```
캐시 키: {symbol}:{timeframe}:{candle_timestamp}:{prompt_version}
```

동일 봉·동일 프롬프트 버전에 대해서는 재분석하지 않는다.

#### 뉴스 분석 에이전트

#### 공시 분석 에이전트

#### 재무재표 분석 에이전트


### 구조도

```mermaid
flowchart LR
  db[(Database)]
  agent1((Agent))
  agent2((Analyst))
  navernews(Naver News)
```