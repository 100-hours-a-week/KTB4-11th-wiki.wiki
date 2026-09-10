# 단계 4: 멀티스텝 AI/파이프라인 설계

> 상태: **확정 구조 + 구현 상세는 후속 설계**

## 목적

StockSpoon은 동일 시장 분석을 사용자마다 반복하지 않는다. 공통 시장 분석 결과를 한 번 만들고, 사용자별 단계에서는 선호도와 계좌 제약만 적용한다. 이 분리는 비용을 통제하고 판단 근거를 재사용하기 위한 구조다.

## 전체 흐름

```mermaid
flowchart LR
  A["KIS 시장 데이터"] --> B["공통 분석·예측\n주 1회 / 3개월"]
  B --> C["관점별 점수·종합 점수·confidence"]
  C --> D["elbow cut\n후보 10~20개"]
  D --> E[("주간 후보군 DB")]
  E --> F["사용자 가중치 0~1"]
  F --> G["사용자별 리랭킹"]
  G --> H["매수 가능 금액·종목별 상한 검증"]
  H --> I["모의 주문"]
  E --> J["후보군 이탈 보유 종목"]
  J --> K["Risk Management + Manager\n매도 가격·주문"]
```

## 단계별 책임

| 단계 | 주체 | 산출물 |
| --- | --- | --- |
| 수집 | 코드 | 기준 시각이 포함된 KIS 시장 데이터 |
| 공통 분석 | 모델·코드 | 종목별 관점 점수, 종합 점수, confidence, 3개월 예측 근거 |
| 후보 선정 | 코드 | 결합 점수의 elbow cut을 통과한 10~20개 후보 |
| 개인화 | 코드 | 사용자 가중치가 적용된 후보 순위 |
| 배분 | 코드 | 매수 가능한 종목·금액·잔여 현금 |
| 매도 | Risk Management Team + Manager | 후보군 이탈 보유 종목의 매도 가격과 주문 |

## 공통 분석 의사코드

```python
def run_weekly_common_analysis(as_of):
    universe = load_kis_universe(as_of)
    analyses = analyze_and_forecast(universe, horizon="3_months")
    scored = score_with_confidence(analyses)
    candidates = elbow_cut(scored, min_items=10, max_items=20)
    save_candidate_set(as_of, candidates)
    return candidates
```

## 사용자별 구성 의사코드

```python
def build_user_portfolio(candidate_set, preferences, account):
    ranked = rerank(candidate_set, weights=preferences)  # 각 값 0~1
    targets = allocate_affordable_positions(ranked, account.cash)
    return buy_available_positions(targets, account)
```

매수할 수 없는 종목은 건너뛰고 다음 종목을 검토한다. 남은 현금은 점수가 높은 순서대로 추가 매수 가능 여부를 확인하고, 끝까지 남으면 현금으로 보유한다.

## 주문 일정

- 일요일: 리밸런싱 판단
- 월요일 장 개시: 새 포트폴리오 주문 시작
- 주문 실패: 다음 거래일 재시도 및 주문가 상·하한 범위 축소
- 해당 주 마지막 정규장: 체결을 끝까지 시도
- 매도 가격이 손절 하한을 넘거나 매수 가격이 상한을 넘으면 시장가 전환

## 모델 평가 상태

예측 모델은 TimesFM 3.0, Chronos-2, Kronos를 같은 기준으로 평가한 뒤 결정한다. 특정 모델·성능 수치·실행 시간은 아직 확정하지 않는다.
