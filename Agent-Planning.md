## 동작에 사용되는 데이터

### 시장 분석 에이전트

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

### 뉴스 분석 에이전트

### 공시 분석 에이전트

### 재무재표 분석 에이전트

기업의 재무 상태와 밸류에이션을 평가한다.
재무제표는 이미 정형 데이터이므로 지표 계산은 코드가 수행하며,
LLM은 섹터 내 상대 위치와 항목 간 관계를 해석한다.

**1단계 — 원천 데이터 조회**

| 도구 | 파라미터 | 반환 |
|---|---|---|
| `get_financial_statements` | symbol, period | 재무상태표, 손익계산서 (분기/연간) |
| `get_financial_ratios` | symbol | 수익성·안정성·성장성·활동성 비율 |
| `get_consensus` | symbol | 추정 실적, 목표주가, 투자의견 |
| `get_sector_peers` | symbol | 동종 업계 종목 목록 및 지표 |

**2단계 — 파생 지표 계산 (코드)**

| 구분 | 지표 | 산식 |
|---|---|---|
| 밸류에이션 | PER | 시가총액 / 지배주주순이익(TTM) |
| | PBR | 시가총액 / 자본총계 |
| | PSR | 시가총액 / 매출액(TTM) |
| | EV/EBITDA | (시총 + 순차입금) / EBITDA |
| 수익성 | ROE | 순이익 / 자본총계 |
| | ROA | 순이익 / 자산총계 |
| | 영업이익률 | 영업이익 / 매출액 |
| 안정성 | 부채비율 | 부채총계 / 자본총계 |
| | 유동비율 | 유동자산 / 유동부채 |
| | 이자보상배율 | 영업이익 / 이자비용 |
| 성장성 | 매출 성장률 | YoY, 3년 CAGR |
| | 영업이익 성장률 | YoY, 3년 CAGR |
| | EPS 성장률 | YoY, 3년 CAGR |
| 이벤트 | 실적 서프라이즈 | (실제 영업이익 − 컨센서스) / \|컨센서스\| |
| | 발표 후 경과일 | 현재일 − 실적발표일 |

**3단계 — 섹터 내 순위 정규화**

절대값은 업종 간 비교가 불가능하므로 섹터 내 백분위 순위로 변환한다.
은행 PBR 0.4와 바이오 PBR 8은 절대값 비교가 무의미하다.

```python
df["per_rank"] = df.groupby("sector")["per"].rank(pct=True)
df["roe_rank"] = df.groupby("sector")["roe"].rank(pct=True)
```

**데이터 정합성 규칙 (Point-in-Time)**

| 항목 | 규칙 | 근거 |
|---|---|---|
| 재무제표 사용 시점 | 공시 접수일(`rcept_dt`) 이후에만 참조 | 분기보고서는 분기 종료 후 45일 이내 제출. 미제출 기간에 참조 시 look-ahead |
| 정정 공시 | 발표 시점의 값을 사용, 정정 이력은 별도 보존 | 최종 확정치를 과거 시점에 적용하면 미래 정보 유입 |
| TTM 계산 | 발표된 분기만 누적 | 미발표 분기 추정 금지 |
| 컨센서스 | 실적 발표 직전 시점의 값 고정 | 발표 후 갱신된 컨센서스로 서프라이즈 계산 시 순환 참조 |
| 결측 처리 | 섹터 중앙값 대입 금지, `null` 유지 | 결측 자체가 정보 (신규 상장, 관리종목 등) |

**갱신 주기**

재무제표는 분기 단위로 갱신되므로 사이클마다 재조회하지 않는다.

| 데이터 | 갱신 시점 |
|---|---|
| 재무제표·비율 | 분기 공시 접수 시 |
| 컨센서스 | 주 1회 |
| 밸류에이션 (PER/PBR 등) | 일 1회 (주가 변동 반영) |
| 섹터 순위 | 일 1회 |

## 동작 결과

### 시장 분석 에이전트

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

### 뉴스 분석 에이전트

### 공시 분석 에이전트

### 재무재표 분석 에이전트

```json
{
  "agent": "fundamentals_analyst",
  "symbol": "005930",
  "as_of": "2026-09-02T14:00:00+09:00",
  "fiscal_period": "2026Q2",
  "disclosure_date": "2026-08-14",
  "sector": "Semiconductors",
  "peer_count": 34,

  "by_category": {
    "valuation": {
      "reading": "PER 18.4 (sector pct 68), PBR 1.6 (pct 55), EV/EBITDA 7.2 (pct 41)",
      "signal": -0.2
    },
    "profitability": {
      "reading": "ROE 14.2% (pct 78), operating margin 21.3% (pct 82)",
      "signal": 0.5
    },
    "stability": {
      "reading": "Debt-to-equity 38%, current ratio 2.1, interest coverage 14.7x",
      "signal": 0.6
    },
    "growth": {
      "reading": "Revenue +12.4% YoY, operating income +31.2% YoY, 3Y EPS CAGR 8.1%",
      "signal": 0.7
    },
    "earnings_event": {
      "reading": "Q2 operating income beat consensus by 14.2%, 19 days since announcement",
      "signal": 0.6
    }
  },

  "sector_relative": {
    "valuation_percentile": 0.68,
    "quality_percentile": 0.80,
    "growth_percentile": 0.74,
    "note": "Above-median valuation offset by top-quintile quality and growth"
  },

  "consensus": {
    "analyst_count": 27,
    "target_price": 89000,
    "upside_pct": 16.6,
    "revision_trend_3m": "upward"
  },

  "conflicts": [
    "Valuation is in the expensive tercile while quality and growth are top-quintile — momentum and value factors point in opposite directions",
    "Operating income growth (+31.2%) far exceeds revenue growth (+12.4%), indicating margin expansion that may not be sustainable"
  ],

  "data_quality": {
    "statements_available": true,
    "consensus_available": true,
    "missing_fields": [],
    "staleness_days": 19
  },

  "confidence": 0.72,
  "summary": "Strong profitability and accelerating earnings growth with a healthy balance sheet. Valuation is above the sector median, so the case depends on the post-earnings drift continuing rather than on a valuation discount.",
  "summary_ko": "수익성이 견조하고 이익 성장이 가속 중이며 재무구조도 안정적이다. 다만 밸류에이션이 섹터 중앙값을 상회해, 저평가 매력보다는 실적 발표 후 표류(PEAD) 지속 여부가 관건이다."
}
```

**필드 설계 근거**

| 필드 | 용도 | 소비 주체 |
|---|---|---|
| `signal` | -1~+1 스케일 정규화 값 | 가중 합산 노드 |
| `sector_relative` | 섹터 내 백분위 | 리서처 팀 (동종 대비 논거) |
| `earnings_event` | PEAD 구간 판정 | 트레이더 (이벤트 가점) |
| `consensus.revision_trend_3m` | 추정치 상향/하향 방향 | Bull/Bear 리서처 |
| `conflicts` | 팩터 간 상충 명시 | Bull/Bear 리서처 |
| `data_quality` | 결측·경과일 | 리스크 관리 팀 (신뢰도 하향 판단) |
| `staleness_days` | 최근 공시 후 경과일 | 90일 초과 시 `confidence` 자동 감쇄 |

**제약 사항**

- 에이전트는 매수·매도를 권고하지 않는다. 재무 상태 평가와 시사점만 산출한다.
- 재무 비율을 LLM이 직접 계산하지 않는다. 반드시 도구 호출로 얻는다.
- 절대값 단독 판단을 금지한다. 반드시 섹터 내 상대 위치와 함께 해석한다.
- 미발표 분기를 추정하지 않는다. 결측은 `data_quality.missing_fields`에 기록한다.
- 밸류에이션과 성장성이 상충하는 경우 `conflicts`에 반드시 기록한다.

**저장 정책**

```
캐시 키: {symbol}:fundamentals:{fiscal_period}:{price_date}:{prompt_version}
```

재무제표 기반 항목은 분기 단위, 밸류에이션은 일 단위로 갱신되므로
`fiscal_period`와 `price_date`를 캐시 키에 분리해 포함한다.
분기 공시가 없으면 재분석 없이 밸류에이션만 재계산한다.

## 구조도

```mermaid
flowchart LR
    subgraph SRC[" "]
        direction TB
        S1["📈 <b>Market</b><br/>OHLCV · 지표 · 일목"]
        S2["💰 <b>Flow</b><br/>외국인 · 기관 · 공매도"]
        S3["📰 <b>News</b><br/>뉴스 · 감성"]
        S4["📊 <b>Fundamentals</b><br/>재무제표 · 컨센서스"]
    end

    subgraph RESEARCH["Researcher Team"]
        direction TB
        BULL["📈 <b>Bullish</b>"]
        DISC(["Discussion"])
        BEAR["📉 <b>Bearish</b>"]
        BULL --- DISC --- BEAR
    end

    TRADER["👤 <b>Trader</b><br/>결정 신호 · 근거 리포트"]

    subgraph RISK["Risk Management Team"]
        direction TB
        K1["🔴 Aggressive"]
        K2["⚪ Neutral"]
        K3["🔵 Conservative"]
    end

    MGR["🎯 <b>Manager</b><br/>최종 확정"]
    EXEC["💵 <b>Execution</b><br/>가상 주문"]

    SRC ==> RESEARCH
    BULL ==>|"Buy Evidence"| TRADER
    BEAR ==>|"Sell Evidence"| TRADER
    TRADER ==>|"Transaction Proposal"| RISK
    RISK ==> MGR
    MGR ==>|"Decision"| EXEC

    classDef src fill:#FFF8E1,stroke:#FFA000,stroke-width:2px,color:#E65100
    classDef bull fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B5E20
    classDef bear fill:#FFEBEE,stroke:#E53935,stroke-width:2px,color:#B71C1C
    classDef disc fill:#FFF,stroke:#BDBDBD,stroke-width:1px,color:#616161
    classDef trader fill:#F3E5F5,stroke:#8E24AA,stroke-width:2px,color:#4A148C
    classDef risk fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px,color:#0D47A1
    classDef mgr fill:#E8EAF6,stroke:#3949AB,stroke-width:2px,color:#1A237E
    classDef exec fill:#1E88E5,stroke:#1565C0,stroke-width:2px,color:#FFF

    class S1,S2,S3,S4 src
    class BULL bull
    class BEAR bear
    class DISC disc
    class TRADER trader
    class K1,K2,K3 risk
    class MGR mgr
    class EXEC exec

    style SRC fill:none,stroke:none
    style RESEARCH fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px,color:#E65100
    style RISK fill:#FFF,stroke:#1E88E5,stroke-width:2px,color:#0D47A1
```

### 시장 분석

```mermaid
flowchart LR
    DB[("Database")]

    OBS["가격 · 거래량<br/>관찰"]
    SEL["지표 선택<br/>최대 8개"]
    INT["해석"]
    REP["JSON 리포트"]

    DB --> OBS --> SEL
    SEL -.->|"도구 호출<br/>as_of 필터"| DB
    DB -.->|"지표 리포트"| INT
    SEL --> INT --> REP --> DB

    classDef llm fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    classDef store fill:#FCE4EC,stroke:#C2185B,stroke-width:3px,color:#880E4F

    class OBS,SEL,INT,REP llm
    class DB store
```

### 데이터 수집

```mermaid
flowchart LR
    KIS(["증권사 API"])
    DART(["DART"])
    NEWS(["뉴스 API"])

    OHLCV["OHLCV · 지표 계산"]
    FLOW["수급 집계"]
    FIN["재무 · PIT 필터"]
    TEXT["뉴스 · 공시 정제"]

    DB[("Database")]

    KIS --> OHLCV --> DB
    KIS --> FLOW --> DB
    KIS --> FIN
    DART --> FIN --> DB
    NEWS --> TEXT
    DART --> TEXT --> DB

    classDef source fill:#E8EAF6,stroke:#3F51B5,stroke-width:2px,color:#1A237E
    classDef code fill:#E0F2F1,stroke:#00897B,stroke-width:2px,color:#004D40
    classDef store fill:#FCE4EC,stroke:#C2185B,stroke-width:3px,color:#880E4F

    class KIS,DART,NEWS source
    class OHLCV,FLOW,FIN,TEXT code
    class DB store
```
