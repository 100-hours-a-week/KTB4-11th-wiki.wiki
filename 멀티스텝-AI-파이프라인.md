# 멀티스텝 AI 파이프라인 설계

## 목차

1. [왜 멀티스텝이 필요한가](#1-왜-멀티스텝이-필요한가)
2. [파이프라인 다이어그램](#2-파이프라인-다이어그램)
3. [단계별 역할](#3-단계별-역할)
4. [모델·도구·프레임워크 선택](#4-모델도구프레임워크-선택)
5. [의사코드](#5-의사코드)
6. [병목 식별과 대응](#6-병목-식별과-대응)
7. [기대 효과와 서비스 요구와의 관련성](#7-기대-효과와-서비스-요구와의-관련성)

---

# 1. 왜 멀티스텝이 필요한가

## 1-1) 단일 호출로는 답이 나오지 않는 문제

StockSpoon이 사용자에게 제공해야 하는 것은 "이 종목을 사라"가 아니라 **"AI가 왜 그렇게 판단했는지"** 다. 그런데 이 질문에 답하려면 성격이 전혀 다른 판단이 순차적으로 필요하다.

| 질문 | 성격 | 필요한 것 |
| --- | --- | --- |
| 이 종목의 지표는 무엇을 말하는가 | 개별 종목 해석 | 정성 판단 |
| 여러 종목 중 무엇이 더 매력적인가 | **횡단면 비교** | 정량 서열화 |
| 상위 종목에 얼마나 배분할 것인가 | **제약 만족 문제** | 산술 최적화 |
| 내 계좌 금액으로는 몇 주인가 | 계좌별 계산 | 결정론적 연산 |
| 어느 가격에 사고 언제 팔 것인가 | 체결 전략 | 정성 판단 + 예측 분포 |

**한 번의 LLM 호출로 이 다섯 가지를 동시에 처리하면 각각이 부실해진다.** 특히 3~4번은 산술 제약을 만족해야 하는 문제라 LLM이 처리하면 오류가 발생하고 재현되지 않는다.

## 1-2) 세 종류의 연산을 분리해야 한다

우리 파이프라인에는 성격이 다른 세 가지 연산이 섞여 있다.

```
[결정론적 계산]  지표 · 팩터 · 비중 배분 · 제약 검증
[확률적 예측]    미래 수익률 분포
[정성적 판단]    해석 · 논증 · 체결 전략
```

이 셋을 한 덩어리로 두면 **어느 단계에서 문제가 생겼는지 추적할 수 없다.** 수익률이 나쁠 때 지표 계산이 틀렸는지, 예측이 빗나갔는지, 판단이 잘못됐는지 구분해야 개선이 가능하다.

## 1-3) 비용 구조가 단계 분리를 요구한다

전 종목에 모든 단계를 적용하면 LLM 호출이 폭증한다. 단계를 나누면 **각 단계에서 후보를 줄여가며 진행**할 수 있다.

```
유니버스 100종목
   ↓ 트리거 감지 (코드)
변화 감지 15종목      ← 여기부터 LLM
   ↓ 분석 · 순위 산출
상위 10~20종목
   ↓ 모델 포트폴리오
편입 5~10종목        ← 여기부터 사용자별
```

**깔때기 구조가 곧 비용 통제 장치다.**

---

# 2. 파이프라인 다이어그램

```mermaid
flowchart TB
    MKT(["시장 데이터"])
    NEWS(["뉴스 · 공시"])
    FIN(["재무제표"])

    subgraph S1["1단계 · 수집 · 계산 · Code"]
        direction LR
        C1["OHLCV · 수급 수집"]
        C2["지표 · 일목 계산"]
        C3["팩터 스코어 산출"]
        C4["트리거 감지"]
    end

    subgraph S2["2단계 · 예측 · TimesFM 3.0"]
        T1["60분봉 · 일봉<br/>다변량 입력"]
        T2["Multi-horizon Forecast<br/>1D / 3D / 5D / 10D"]
        T3["Quantile<br/>q10 ~ q90"]
    end

    subgraph S3["3단계 · 분석 · LLM · 병렬"]
        direction LR
        A1["Chart Agent"]
        A2["Financial Agent"]
        A3["News Agent"]
        A4["Disclosure Agent"]
    end

    subgraph S4["4단계 · 종합 · Code"]
        R1["가중치 합산"]
        R2["종합 Score · 순위"]
        R3["TOP 10~20"]
    end

    subgraph S5["5단계 · 포트폴리오"]
        P1["모델 포트폴리오 · Code<br/>전 사용자 공통"]
        P2["계좌 배분 · Code<br/>사용자별"]
    end

    subgraph S6["6단계 · 실행"]
        E1["Risk Agent · LLM<br/>진입 · 익절 · 손절"]
        E2["Manager Agent · LLM"]
        E3["하드 제약 검증 · Code"]
        E4["주문"]
    end

    MKT --> C1 --> C2 --> C3 --> C4
    MKT --> T1 --> T2 --> T3
    NEWS --> A3
    NEWS --> A4
    FIN --> A2

    C4 -->|"변화 감지 종목만"| S3
    C3 --> A1
    T3 --> A1
    T3 --> E1

    S3 --> R1 --> R2 --> R3
    R3 --> P1 --> P2 --> E1 --> E2 --> E3 --> E4

    classDef code fill:#E0F2F1,stroke:#00897B,stroke-width:2px,color:#004D40
    classDef model fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B
    classDef llm fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    classDef ext fill:#F5F5F5,stroke:#9E9E9E,stroke-width:2px,color:#424242

    class C1,C2,C3,C4,R1,R2,R3,P1,P2,E3 code
    class T1,T2,T3 model
    class A1,A2,A3,A4,E1,E2 llm
    class MKT,NEWS,FIN,E4 ext
```

**색상 규칙**

| 색 | 의미 |
| --- | --- |
| 청록 | 결정론적 코드 연산 |
| 파랑 | 시계열 예측 모델 |
| 주황 | LLM 판단 |

> [!IMPORTANT]
> **주황(LLM)이 파이프라인 양 끝에 오지 않는다.**
> 앞은 코드 계산이 감싸고, 뒤는 코드 검증이 막는다. LLM은 중간에서 해석과 판단만 담당한다.

---

# 3. 단계별 역할

## 3-1) 1단계 — 수집 · 계산

| 항목 | 내용 |
| --- | --- |
| 입력 | 증권사 API, DART, 뉴스 API |
| 처리 | OHLCV·수급 수집 → TA-Lib 지표 계산 → 일목균형표 계산 → 팩터 스코어 산출 |
| 출력 | `quant_signal` (팩터별 -1~1 정규화 점수) |
| LLM | 사용하지 않음 |

**트리거 감지**가 이 단계의 마지막이다. 직전 사이클 대비 유의미한 변화가 있는 종목만 다음 단계로 넘긴다.

```python
def has_material_change(prev, curr) -> bool:
    return any([
        crossed(prev["macd_hist"], curr["macd_hist"], 0),
        crossed(prev["rsi"], curr["rsi"], [30, 70]),
        curr["price_vs_ma20"] * prev["price_vs_ma20"] < 0,
        curr["volume_ratio"] > 3.0,
        curr["has_new_disclosure"],
        abs(curr["change_rate"] - prev["change_rate"]) > 2.0,
    ])
```

> [!NOTE]
> **트리거 조건 자체가 매매 근거가 된다.**
> "MACD 골든크로스와 거래량 급증이 동시에 발생해 분석했다"는 서술이 가능해진다.

## 3-2) 2단계 — 예측

| 항목 | 내용 |
| --- | --- |
| 입력 | 60분봉·일봉의 OHLCV + 수급 + 지표 (다변량) |
| 처리 | TimesFM 3.0 제로샷 추론 |
| 출력 | 1D/3D/5D/10D 수익률 분포 (q10~q90) |
| 학습 | 하지 않음 (제로샷) |

**예측 대상을 가격이 아니라 수익률로 잡는다.** 종목 간 스케일 차이를 제거하고, Risk Agent가 그대로 손익 판단에 쓸 수 있기 때문이다.

```
5일 예측 예시
  q10 = -2.8%   하방 위험
  q50 = +4.1%   중앙 기댓값
  q90 = +8.2%   상방 여력
```

## 3-3) 3단계 — 분석 (LLM, 병렬)

네 개 Agent가 **서로의 결과를 필요로 하지 않으므로 병렬 실행**한다.

| Agent | 입력 | 출력 |
| --- | --- | --- |
| Chart | 지표·일목·수급 + forecast_result | 해석, 신호 충돌, 시간축 정합성 |
| Financial | 재무비율, 섹터 순위, 실적 서프라이즈 | 해석, 섹터 상대 평가 |
| News | 검색된 관련 기사 | 감성, 중요도, 카테고리 |
| Disclosure | 공시 목록 + 유사 과거 사례 | 영향도, 유형 |

> [!IMPORTANT]
> **분석 Agent는 매수·매도를 권고하지 않는다.**
> 결론을 내리면 4단계의 횡단면 비교가 왜곡된다. 관찰과 해석만 산출한다.
>
> **숫자도 생성하지 않는다.** 정량 점수는 1단계에서 코드가 이미 만들었으므로, Agent는 참조 ID로 가리키기만 한다.

## 3-4) 4단계 — 종합 (코드)

분석 결과와 정량 시그널을 가중 합산해 종합 점수를 만들고 순위를 매긴다.

```python
WEIGHTS = {
    "momentum": 0.15, "quality": 0.15, "value": 0.10, "low_vol": 0.05,
    "flow": 0.15, "event": 0.15,
    "forecast": 0.10, "news": 0.05,
    "ichimoku": 0.05, "pattern": 0.05,
}
```

**가중치는 증거 강도 순으로 배정한다.** 학술적으로 검증된 팩터에 높게, 휴리스틱에 낮게 준다.

## 3-5) 5단계 — 포트폴리오

**공유 계층과 사용자별 계층이 여기서 갈린다.**

```
모델 포트폴리오 (전 사용자 공통, 1회)
        ↓
계좌 배분 (사용자마다, 코드 연산)
```

비중 배분은 제약 만족 문제이므로 코드가 처리한다.

```python
raw = {s: score[s] / vol[s] for s in picks}      # 변동성 역가중
raw = apply_correlation_penalty(raw)              # 상관 높은 쌍 감점
target = normalize(raw, equity_budget=0.80)       # 현금 20% 확보
target = apply_turnover_band(target, current, band=0.03)  # 미세 조정 억제
```

> [!NOTE]
> **회전율 밴드가 없으면 매 사이클 미세 조정이 발생해 거래비용에 잠식된다.**
> 목표 13.2% vs 현재 12.0%처럼 차이가 밴드 안이면 매매하지 않는다.

## 3-6) 6단계 — 실행

| 단계 | 주체 | 역할 |
| --- | --- | --- |
| Risk Agent | LLM | forecast의 q10/q50/q90을 받아 진입가·익절·손절·보유기간 판단 |
| Manager Agent | LLM | 전체 결정 승인 |
| 하드 제약 검증 | **Code** | 종목당 비중 상한, 섹터 집중도, 현금 비중 등 강제 |

> [!IMPORTANT]
> **Manager가 승인해도 코드 검증을 통과하지 못하면 실행되지 않는다.**
> AI가 예상 밖의 판단을 내려도 계좌를 보호하는 마지막 방어선이다.

---

# 4. 모델·도구·프레임워크 선택

## 4-1) 선택 목록

| 구분 | 선택 | 선택 이유 | 기대 효과 |
| --- | --- | --- | --- |
| 오케스트레이션 | **LangGraph** | 조건부 분기와 상태 관리가 필요. 단순 체인으로는 트리거 분기·실패 폴백을 표현하기 어려움 | 각 노드의 입출력이 State로 명시되어 디버깅·재현이 가능 |
| 시계열 예측 | **TimesFM 3.0** | 다변량·공변량을 제로샷으로 지원. 학습 데이터가 부족한 상황에서 사전학습 지식을 활용 | 학습 없이 분위수 예측 확보. Risk Agent가 손절선 근거로 사용 |
| 지표 계산 | **TA-Lib** | C 구현으로 빠르고 검증됨 | LLM이 파생 지표를 추론할 때 발생하는 오보고 방지 |
| 뉴스 분석 | **Qwen (오픈 웨이트)** | 정형 JSON 출력 작업이라 경량 모델로 충분 | 고빈도 호출 구간의 비용 절감 |
| 판단 계층 LLM | **상용 API (v1)** | 다단계 논증에는 상위 모델 필요 | v3에서 오픈 웨이트로 전환 예정 |
| 벡터 검색 | **pgvector** | PostgreSQL을 이미 사용 중 | 별도 벡터 DB 도입 없이 유사 사건 검색 |
| 백테스트 | **Qlib** | Exchange Simulator에 수수료·거래세·상하한가 반영 | 전략 유효성 검증 (실시간 경로와 분리) |
| 성과 리포트 | **QuantStats** | 일별 수익률만 넣으면 Sharpe·MDD 산출 | 성과 화면 구성 |

## 4-2) LangGraph를 선택한 이유

단순 순차 체인이 아니라 **조건부 분기가 필요**하다.

```
트리거 없음        → 분석 건너뜀
분석 실패          → 해당 종목 관망 처리, 사이클은 계속
forecast 없음      → 나머지 근거로 진행
제약 위반          → 주문 거부, 사유 기록
```

LangGraph의 State 기반 구조는 각 노드가 무엇을 읽고 무엇을 쓰는지 명시되므로, **어느 단계에서 값이 오염됐는지 추적할 수 있다.**

## 4-3) TimesFM 3.0 사용 시 주의사항

> [!WARNING]
> **공개 가중치가 비상업·비프로덕션 라이선스다.**
> TimesFM 저장소의 소스 코드는 Apache 2.0이지만, TimesFM 3.0 사전학습 가중치는 `timesfm-non-commercial-license-v1.0`으로 배포되어 연구·평가 목적으로 제한된다.
>
> 본 프로젝트는 학습·평가 목적이므로 사용 가능하나, **서비스 상용화 시 라이선스 재검토 또는 Chronos-2 등 대체 모델 전환이 필요하다.** 이를 위해 예측 모듈을 어댑터로 감싸 교체 가능하게 설계했다.

**다변량이 항상 유리하지는 않다.** 교차 채널 모델링은 상관이 약하거나 불안정할 때 채널 독립 방식보다 못할 수 있으므로, 아래 ablation으로 검증한다.

| 실험 | 입력 |
| --- | --- |
| A | 종가만 (univariate) |
| B | + OHLCV |
| C | + 수급 |
| D | + 기술지표 |
| E | + 캘린더 공변량 (요일, 장 시작, 실적발표 예정일) |

> [!NOTE]
> **기술지표는 OHLCV에서 파생된 값**이므로 넣어서 실제로 좋아지는지 확인이 필요하다.
> C까지만 개선되고 D에서 나빠질 가능성이 있다.

## 4-4) 시간축 선택

| 우선순위 | 시간축 | 근거 |
| --- | --- | --- |
| 1 | 일봉 | 스윙 전략의 기준 시간축 |
| 2 | 60분봉 | 진입 시점 보조 |
| 3 | 15분봉 | **필수 입력으로 가정하지 않음** |

15분봉은 정보량을 늘리지만 마이크로구조 노이즈와 오버나이트 갭 처리 부담도 함께 늘린다. **ablation을 통해 성능 향상이 확인될 때만 채택한다.**

```
A. 일봉만
B. 60분봉 + 일봉
C. 15분봉 + 60분봉 + 일봉
```

---

# 5. 의사코드

## 5-1) 전체 파이프라인

```python
async def run_cycle():
    cycle_id = start_cycle()

    # ── 1단계: 수집 · 계산 (코드) ──────────────────
    universe = screen_universe()              # 하드 필터 + 거래대금 상위
    universe |= get_event_candidates()        # 실적·공시 발생 종목
    universe |= get_current_holdings()        # 매도 판단용

    curr_features = compute_features(universe)
    save_quant_signals(cycle_id, curr_features)

    changed = [s for s in universe
               if has_material_change(prev_features.get(s), curr_features[s])]
    prev_features = curr_features             # 메모리 갱신, DB 저장 안 함

    if not changed:
        return end_cycle(cycle_id, status="no_change")

    # ── 2단계: 예측 (TimesFM) ─────────────────────
    forecasts = {s: forecast(s) for s in changed}

    # ── 3단계: 분석 (LLM, 병렬) ───────────────────
    analyses = await asyncio.gather(*[
        analyze_stock(s, cycle_id, forecasts[s]) for s in changed
    ])

    # ── 4단계: 종합 (코드) ────────────────────────
    scores = compute_composite_scores(analyses, curr_features, forecasts)
    ranked = sorted(scores, key=lambda x: x.total_score, reverse=True)
    top = ranked[:20]

    # ── 5단계: 모델 포트폴리오 (코드, 공유) ────────
    model_portfolio = build_model_portfolio(top, top_n=10)
    save_model_portfolio(cycle_id, model_portfolio)

    # ── 5~6단계: 사용자별 ─────────────────────────
    accounts = await backend.get_accounts()
    for account in accounts:
        targets = allocate_to_account(model_portfolio, account)
        plan = await risk_agent(targets, forecasts, account)
        decision = await manager_agent(plan, account)
        validated = validate_hard_rules(decision, account)

        if validated.is_approved:
            await backend.submit_orders(cycle_id, account.id, validated.orders)
        save_decision(cycle_id, account.id, decision, validated)

    end_cycle(cycle_id, status="completed")
```

## 5-2) 예측 모듈

```python
def forecast(stock_code: str, as_of: datetime) -> ForecastResult:
    # 다변량 target + 공변량 구성
    target = load_returns(stock_code, ["60min", "1day"], as_of)   # (2, ctx)

    past_only = np.vstack([
        load_ohlcv_features(stock_code, as_of),      # OHLV 정규화
        load_investor_flow(stock_code, as_of),       # 외국인·기관·개인
        load_indicators(stock_code, as_of),          # RSI·MACD·ATR·일목
    ])

    past_future = np.vstack([
        calendar_features(as_of, horizon),           # 요일·장 시작·휴장
        days_to_earnings(stock_code, as_of, horizon),
    ])

    out = forecaster.predict(
        contexts=[target],
        horizon=10,
        past_only_covariates=[past_only],
        past_future_covariates=[past_future],
        return_quantiles=True,
    )

    return ForecastResult(
        horizons={1: out[0], 3: out[2], 5: out[4], 10: out[9]},
        quantiles=["q10","q20","q50","q80","q90"],
    )
```

> [!WARNING]
> **`past_future_covariates`에 수급을 넣으면 안 된다.**
> 미래 수급은 알 수 없으므로 반드시 `past_only`에 넣는다. 측정된 결과를 future-known으로 분류하면 정보가 직접 누출된다.

## 5-3) 분석 Agent

```python
async def chart_agent(stock_code, cycle_id, forecast, as_of):
    ctx = {
        "indicators": db.get_indicators(stock_code, as_of),
        "ichimoku":   db.get_ichimoku(stock_code, as_of),
        "flow":       db.get_investor_flow(stock_code, as_of),
        "forecast":   forecast.summary(),
        "timeframes": ["1day", "60min"],
    }

    result = await llm.complete(
        prompt=CHART_PROMPT.format(**ctx),
        schema=ChartAnalysisSchema,
        tier="quick",
    )

    if is_neutral_collapse(result):    # signal≈0, 판단 회피 감지
        log_warning("neutral_collapse", stock_code)

    save_chart_analysis(cycle_id, stock_code, result)
    return result
```

**프롬프트 구성**

```
당신은 기술적 분석가다. 아래 데이터를 해석하라.

[지표]
{indicators}

[일목균형표] 현재가 대비 상대 위치
{ichimoku}

[수급] 거래량 대비 비율
{flow}

[예측 분포] TimesFM 산출
5일 수익률 q10 {q10} / q50 {q50} / q90 {q90}

[제약]
- 매수·매도를 권고하지 마라. 관찰과 해석만 제시하라.
- 지표 값을 직접 계산하지 마라. 제공된 값만 사용하라.
- 신호가 서로 모순되면 conflicts에 반드시 기록하라.
- 이 판단이 무효가 되는 조건을 invalidation에 명시하라.

[출력] 아래 JSON 스키마로만 응답하라.
{schema}
```

## 5-4) Risk Agent

```python
async def risk_agent(targets, forecasts, account):
    plans = []
    for t in targets:
        f = forecasts[t.stock_code]

        ctx = {
            "target_amount":  t.target_amount,
            "current_amount": t.current_amount,
            "delta":          t.delta_amount,
            "expected_return": f.q50(5),
            "downside_risk":   f.q10(5),
            "upside":          f.q90(5),
            "current_price":   get_current_price(t.stock_code),
        }

        result = await llm.complete(
            prompt=RISK_PROMPT.format(**ctx),
            schema=ExecutionPlanSchema,
            tier="deep",
        )
        plans.append(result)

    return plans
```

**Risk Agent가 forecast를 직접 받는 이유**

```
Chart Signal   = 투자 매력도 (상대적)
Forecast       = q10 -2.8% / q50 +4.1% / q90 +8.2% (절대적)
```

손절선을 정하려면 후자가 필요하다. Chart Agent를 거쳐 요약된 값이 아니라 **원본 분위수**를 그대로 받아야 한다.

## 5-5) 하드 제약 검증

```python
def validate_hard_rules(decision, account) -> ValidationResult:
    if decision.action == "BUY":
        new_weight = account.weight(decision.stock_code) + decision.weight
        if new_weight > 0.20:
            return reject("position_limit")
        if account.sector_weight(decision.sector) + decision.weight > 0.30:
            return reject("sector_concentration")
        if account.cash_ratio - decision.weight < 0.20:
            return reject("cash_reserve")
        if market_regime() == "risk_off":
            return reject("market_regime")

    if abs(decision.change_rate) >= 29.5:
        return reject("price_limit")       # 상하한가 체결 불가

    return approve(decision)
```

---

# 6. 병목 식별과 대응

| 병목 | 원인 | 대응 |
| --- | --- | --- |
| **분석 4종 순차 실행** | 종목당 4회 × 종목 수만큼 순차 호출 시 수 분 소요 | `asyncio.gather`로 Agent 간·종목 간 병렬화 |
| **전 종목 LLM 투입** | 대부분의 종목이 무변화 구간 | 트리거 감지로 대상 축소 |
| **사용자별 LLM 호출** | Risk·Manager가 계좌 수에 비례 | 종목별 가격 판단을 공유 계층으로 올리는 방안 검토 |
| **TimesFM 추론 지연** | 종목마다 모델 호출 | 배치 추론(`predict_batch`)으로 묶어서 처리 |
| **프롬프트 반복 삽입** | 분석 결과가 후속 노드마다 재삽입 | 공통 프리픽스를 앞에 배치해 프롬프트 캐싱 적중 |
| **JSON 파싱 실패** | 스키마 미준수 시 재시도로 지연 | Structured Outputs 적용 |

## 6-1) 병렬화 가능 구간

| 구간 | 병렬 가능 | 사유 |
| --- | --- | --- |
| 분석 Agent 4종 | ✅ | 서로 의존하지 않음 |
| 종목 간 처리 | ✅ | 독립적 |
| TimesFM 추론 | ✅ | 배치 처리 |
| 계좌 간 처리 | ✅ | 독립적 |
| Risk → Manager | ❌ | 단계 의존 |
| 순위 산출 | ❌ | 전 종목 결과가 모여야 함 |

## 6-2) 실패 처리

**어느 단계가 실패해도 사이클 전체가 멈추지 않는다.**

```python
async def analyze_stock(stock_code, cycle_id, forecast):
    results = await asyncio.gather(
        chart_agent(...), financial_agent(...),
        news_agent(...), disclosure_agent(...),
        return_exceptions=True,
    )
    valid = [r for r in results if not isinstance(r, Exception)]

    if len(valid) == 0:
        return None            # 이 종목만 제외, 사이클은 계속

    return combine(valid)      # 일부만 성공해도 진행
```

> [!IMPORTANT]
> **판단이 불가능하면 관망한다.**
> 재시도로 억지 매매를 유도하지 않는다. 근거가 부족한 상태의 거래보다 거래하지 않는 것이 낫다.

---

# 7. 기대 효과와 서비스 요구와의 관련성

## 7-1) 서비스 요구와의 대응

| 서비스 요구 | 파이프라인 단계 | 대응 방식 |
| --- | --- | --- |
| **AI 판단 근거를 보여준다** | 3단계 분석 결과 저장 | 각 Agent의 해석·충돌·반증조건을 화면에 노출 |
| **왜 이 종목인가** | 4단계 종합 점수 | 팩터별 기여도와 증거 등급을 함께 표시 |
| **얼마나 오를 것 같은가** | 2단계 예측 분포 | 팬차트로 불확실성을 시각화 |
| **언제 팔아야 하는가** | 6단계 Risk Agent | q10/q90 기반 손절·익절 근거 제시 |
| **내 계좌에 맞는 금액** | 5단계 계좌 배분 | 코드 계산이므로 재현 가능하고 설명 가능 |

## 7-2) 멀티스텝 구조의 이점

**추적 가능성**

각 단계의 산출물이 DB에 저장되므로, 결과가 나빴을 때 어느 단계의 문제인지 분리해서 확인할 수 있다.

```
예측이 빗나갔나?        → forecast vs 실현 수익률 비교
해석이 잘못됐나?        → 분석 텍스트와 실제 데이터 대조
순위가 틀렸나?          → RankIC 측정
배분이 문제였나?        → 회전율·거래비용 분석
```

**단계별 개선 가능**

파이프라인이 나뉘어 있으므로 한 단계만 교체해도 나머지가 동작한다. TimesFM을 Chronos-2로 바꾸거나, 분석 Agent를 추가해도 다른 단계는 수정하지 않는다.

**비용 통제**

깔때기 구조 덕분에 비싼 연산이 뒤로 갈수록 적은 대상에만 적용된다.

```
코드 계산     100종목  (비용 0)
LLM 분석       15종목  (경량 모델)
포트폴리오     10종목  (코드)
Risk 판단      5~10종목 (상위 모델)
```

**품질 저하 없는 최적화**

토론 라운드나 근거 길이를 줄이지 않고도 트리거·병렬화·캐싱만으로 비용과 지연을 개선할 수 있다. 사용자에게 보이는 산출물의 품질은 유지된다.

## 7-3) 멀티스텝이 필요 없었다면

가정해보면 이렇게 된다.

```
"삼성전자를 살까요?" → LLM 1회 호출 → "네, 사세요"
```

- 왜 삼성전자인지, 다른 종목 대비 어떤지 알 수 없다
- 얼마나 사야 하는지 답이 없다
- 손절선을 정할 근거가 없다
- 실패 시 원인을 추적할 수 없다
- 종목이 늘면 비용이 선형 증가한다

**우리 서비스의 가치가 "판단 근거의 관찰"인 이상, 근거를 만들어내는 각 단계를 분리하는 것은 선택이 아니라 필수다.**

---

## 검증 계획

| 항목 | 측정 방법 |
| --- | --- |
| 단계별 소요 시간 | 각 노드의 latency 기록 |
| 병렬화 효과 | 순차 실행 대비 사이클 소요 시간 비교 |
| 트리거 발생률 | 전 종목 대비 분석 대상 비율 |
| 예측 캘리브레이션 | q10~q90 구간의 실제 커버리지 |
| 다변량 효과 | ablation A~E 비교 |
| 시간축 효과 | ablation A~C 비교 |
| 순위 품질 | RankIC, ICIR |
| 실패 격리 | 일부 Agent 실패 시 사이클 완주 여부 |
