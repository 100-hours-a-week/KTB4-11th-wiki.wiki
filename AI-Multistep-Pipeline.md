# 단계 4: 멀티스텝 AI/파이프라인 구현 검토

## 1. 실행 방식

본 서비스는 국내 주식 데이터를 기반으로 시장 정보와 뉴스 이벤트를 분석하고, 하나의 LLM이 여러 분석 도구를 선택적으로 호출하여 포트폴리오 생성·수정, 리스크 관리, 매수·매도 판단 보조 및 투자 보고서 작성을 수행하는 서비스이다.

데이터 종류별로 전문화된 도구를 분리하고, 하나의 LLM이 사용자의 요청과 현재 분석 단계에 따라 필요한 도구를 선택하여 호출하는 **Tool-based LLM Harness 구조**를 사용한다.

전체 서비스는 크게 두 종류의 파이프라인으로 나눈다.

```text
1. 데이터 수집·가공 파이프라인
   Market Data / News / Event
          ↓
   계산·클러스터링·Graph 저장

2. LLM 의사결정 파이프라인
   사용자 요청 / 주간 분석 Trigger
          ↓
        LLM Harness
          ↓
   필요한 Tool 선택 및 호출
          ↓
   Portfolio / Risk / Report 생성
```

데이터 수집 단계에서는 시장 데이터와 뉴스 데이터를 사전에 저장·가공한다. 이후 LLM이 실제 의사결정을 수행할 때 원본 데이터를 모두 프롬프트에 전달하지 않고, 각 Tool을 통해 필요한 정보만 조회한다.

### 1-1. Market 데이터 처리

Market Search Tool은 QuantHarness의 구조를 참고하여 구성한다.

주가 OHLCV 데이터와 기술적 분석에 필요한 시계열 데이터를 이용하여 RSI, MACD, ROC, Stochastic Oscillator, Williams %R 등의 기술적 지표를 계산하고, 캔들 차트 및 지지·저항 추세선 정보를 생성한다.

```text
OHLCV
      ↓
Market Search Tool
      ↓
┌─────────────────────┐
│ Technical Indicator │
│ Chart Pattern       │
│ Trend Line          │
└─────────────────────┘
      ↓
Market Context
```

LLM이 RSI나 MACD 값을 직접 계산하지 않고 Tool이 정량적으로 계산한 결과를 반환한다. LLM은 반환된 데이터를 해석하고 다른 정보와 결합하는 역할만 수행한다.

### 1-2. 뉴스 데이터 처리

News Search Tool은 RSS를 이용해 한국경제 뉴스를 수집한다.

```text
한국경제 RSS
     ↓
기사 수집
     ↓
제목 / 본문 / 작성시간
     ↓
News Search Tool
     ↓
최근 뉴스 검색
```

LLM은 종목이나 기업에 대한 최근 정보가 필요한 경우 News Search Tool을 호출하여 최신 뉴스 원문 또는 요약 정보를 확인한다.

### 1-3. Knowledge Graph 처리

Knowledge Graph Tool은 뉴스의 단순 검색보다 기업·이벤트·협력 관계를 조회하기 위해 사용한다.

수집한 뉴스는 먼저 embedding 기반 clustering을 수행하여 동일하거나 유사한 사건을 하나의 Event Cluster로 묶는다.

```text
News
 ↓
Embedding
 ↓
Event Clustering
 ↓
Event Cluster
```

이후 Event Cluster에서 대표 뉴스 및 주요 정보를 추출하고 LLM이 기업, 이벤트, 제품, 산업 등의 Entity와 Relationship을 구조화한다.

Knowledge Graph Tool이 Neo4j GraphRAG를 이용해 기업과 이벤트 사이의 관계를 검색한다.

```text
LLM
 ↓
Knowledge Graph Tool
 ↓
Neo4j GraphRAG
 ↓
관련 Event / Company / Product
 ↓
LLM
```

### 1-4. 최종 의사결정

Market Search, News Search, Knowledge Graph Tool에서 얻은 정보를 기반으로 하나의 LLM이 최종 판단을 수행한다.

```text
Market Context
      +
Recent News
      +
Knowledge Graph Context
      +
Current Portfolio
      ↓
     LLM
      ↓
Portfolio 생성 / 수정
Risk 관리
매수·매도 판단 보조
손절·익절 기준 생성
투자 보고서 작성
```

모든 Tool을 항상 호출하지는 않는다.

본 구조는 고정적인 순차 Chain보다는 **LLM이 상황에 따라 필요한 Tool을 선택하는 Agentic Multi-step Pipeline**에 해당한다.

---

## 2. 파이프라인 다이어그램

### 2-1. LLM Harness 실행 흐름

```mermaid
flowchart TD

    A[주간 분석 Trigger / 사용자 요청] --> B[LLM Harness]

    B --> C{필요한 정보 판단}

    C -->|시장 상태 필요| D[Market Search Tool]
    C -->|최신 뉴스 필요| E[News Search Tool]
    C -->|관계 정보 필요| F[Knowledge Graph Tool]

    D --> D1[(Market Time-Series DB)]
    D1 --> D2[Technical Indicator 계산]
    D1 --> D3[Pattern / Trend 분석]
    D2 --> B
    D3 --> B

    E --> E1[한국경제 RSS]
    E1 --> E2[News 검색 / 조회]
    E2 --> B

    F --> F1[(Neo4j)]
    F1 --> F2[GraphRAG Retrieval]
    F2 --> B

    B --> G[정보 종합 및 판단]

    G --> H[종목 선정]
    H --> I[포트폴리오 생성 / 수정]
    I --> J[Risk 분석]
    J --> K[매수·매도 / 손절·익절 계획]
    K --> L[투자 보고서 작성]

    L --> M[Structured Result]
```

### 2-2. Knowledge Graph 생성 흐름

```mermaid
flowchart LR

    A[한국경제 뉴스] --> B[Embedding]
    B --> C[Event Clustering]

    C --> D[대표 Article 선정]

    D --> E[LLM Event Extraction]

    E --> F[Entity Resolution]
    E --> G[Relationship Extraction]

    F --> H[(Neo4j)]
    G --> H

    H --> I[GraphRAG Index / Graph Context]

    I --> J[Knowledge Graph Tool]
```

### 2-3. Market Search 데이터 흐름

```mermaid
flowchart LR

    A[Market API] --> B[OHLCV 수집]
    B --> C[(Time-Series DB)]

    C --> D[Market Search Tool]

    D --> E[Indicator 계산]
    D --> F[Pattern 분석]
    D --> G[Trend 분석]

    E --> H[Market Context]
    F --> H
    G --> H
```

### 단계별 역할

| # | 단계 | 역할 | 사용 기술 / 도구 | 실패 시 |
|---:|---|---|---|---|
| 1 | `market_data_ingest` | OHLCV 및 시장 시계열 데이터 수집 | 증권 API, TSDB | Retry 후 이전 데이터 유지 |
| 2 | `news_ingest` | 한국경제 RSS에서 기사 수집 | RSS | Retry, 실패 기사 기록 |
| 3 | `event_clustering` | 비슷한 뉴스 기사를 동일 Event 후보로 그룹화 | Embedding, AWS 기반 Clustering 구조 | 개별 Article 상태 유지 |
| 4 | `knowledge_graph_build` | Event에서 Entity·Relationship 추출 후 Graph 저장 | LLM, Neo4j | 추출 실패 Event 재처리 |
| 5 | `market_search` | 기술지표·Pattern·Trend 정보 조회 | QuantHarness 기반 Tool | 오류 결과 제외 |
| 6 | `news_search` | 기업·종목·기간에 해당하는 최근 뉴스 조회 | RSS 저장소 | 결과 없음 반환 |
| 7 | `graph_search` | 기업·Event·Product 등의 관계 검색 | Neo4j GraphRAG | 검색 결과 없음 반환 |
| 8 | `decision` | Tool 결과를 종합하여 투자 판단 생성 | LLM | 재호출 / 결과 검증 |
| 9 | `portfolio` | 종목 선정 결과를 바탕으로 포트폴리오 생성·수정 | LLM | 기존 포트폴리오 유지 |
| 10 | `risk` | 종목별·포트폴리오 수준의 위험 판단 | LLM + 정량 데이터 | 제약 위반 시 재계산 |
| 11 | `report` | 분석 근거와 판단 결과를 자연어 보고서로 생성 | LLM | Structured Result로 대체 |

---

## 3. 사용한 모델·도구·프레임워크

| 구분 | 선택 | 담당 역할 |
|---|---|---|
| LLM | Tool Calling 지원 LLM | Tool 선택, 정보 종합, Portfolio·Risk·Report 생성 |
| LLM Harness | LangGraph 또는 Tool Calling 기반 Agent Runtime | LLM과 Tool 호출 흐름 관리 | 
| Market Analysis | QuantHarness 구조 | 기술지표, Pattern, Trend 분석 |
| News | RSS | 한국경제 뉴스 수집 |
| News Clustering | Embedding + AWS News Clustering 구조 | 동일 Event 기사 그룹화 |
| Graph DB | Neo4j | Company·Event·Product·Industry 관계 저장 |
| Graph Retrieval | GraphRAG | 관계 기반 Context 검색 |
| Market DB | Time-Series DB | OHLCV 및 분봉·일봉 데이터 저장 |

### 3-1. LLM Harness

본 서비스의 LLM은 정해진 순서대로 모든 Tool을 호출하는 것이 아니라 분석 상태에 따라 필요한 Tool을 선택해야 한다.

따라서 정적인 Pipeline보다 Tool Calling 기반 Harness가 적합하다.

### 3-2. QuantHarness 기반 Market Search Tool

LLM에게 OHLCV 시계열 전체를 전달하면 Context가 커지고 RSI나 MACD 등의 계산에서 오류가 발생할 수 있다.

따라서 정량 계산은 Tool이 담당한다.

```text
LLM 역할
= 기술지표 해석

Tool 역할
= 기술지표 계산
```

Market Search Tool은 다음과 같은 정보를 제공할 수 있다.

```text
RSI
MACD
MACD Signal
MACD Histogram
ROC
Stochastic %K / %D
Williams %R

Candlestick Pattern
Support Trend
Resistance Trend
Trend Direction
```

### 3-3. RSS 기반 News Search Tool

LLM 내부 지식만 이용할 경우 최신 뉴스가 반영되지 않을 수 있기 때문에 외부 데이터 수집이 필요하다.

한국경제 RSS에서 최신 뉴스를 지속적으로 수집하여 특정 기업과 기간에 대한 뉴스만 검색한다.

### 3-4. Event Clustering

같은 Event가 여러 언론 기사에서 반복적으로 보도될 수 있다.

그래서 Embedding 기반 Event Clustering을 먼저 수행하면 다음과 같이 동일 사건을 묶고, 대표 Article을 LLM에 전달하여 Event 구조화를 수행함으로써 중복 LLM 호출과 Token 소비를 줄일 수 있다.

### 3-5. Neo4j

일반적인 관계형 DB에서는 다음과 같은 다단계 관계 조회가 복잡해질 수 있다.

```text
Company
 ↓
Event
 ↓
Counterparty
 ↓
Product
 ↓
Industry
```

Neo4j에서는 Entity와 Relationship을 직접 Graph로 표현할 수 있기 때문에 기업·이벤트·테마·협력 간 연결 관계를 탐색하기 적합하다.

### 3-6. GraphRAG

일반적인 Vector Search는 의미적으로 비슷한 문서를 찾는 데 유리하지만 기업과 사건의 다단계 관계를 명시적으로 탐색하기 어렵다.

GraphRAG에서는 다음과 같은 구조적 관계를 Context로 제공할 수 있다.

```text
Company
→ Event
→ Related Company
→ Product
→ Related Event
```

따라서 LLM은 단일 기사만 해석하는 것이 아니라 해당 Event와 연결된 과거 사건 및 관련 기업까지 확인할 수 있다.

---

## 4. 구현 코드 / 의사코드

### 4-1. Tool Result Model

```python
from pydantic import BaseModel
from typing import Optional


class MarketSearchResult(BaseModel):
    stock_code: str
    current_price: float

    rsi: Optional[float] = None

    macd: Optional[float] = None
    macd_signal: Optional[float] = None
    macd_hist: Optional[float] = None

    roc: Optional[float] = None

    stochastic_k: Optional[float] = None
    stochastic_d: Optional[float] = None

    williams_r: Optional[float] = None

    trend_direction: Optional[str] = None
    support: list[float] = []
    resistance: list[float] = []

    pattern_report: Optional[str] = None
```

```python
class NewsResult(BaseModel):
    article_id: str
    title: str
    content: str
    published_at: str
    company: Optional[str] = None
```

```python
class GraphEvent(BaseModel):
    event_id: str
    event_type: str

    company: Optional[str] = None
    counterparty: Optional[str] = None
    product: Optional[str] = None

    summary: str
    related_event_ids: list[str] = []
```

### 4-2. Harness State

```python
class HarnessState(BaseModel):

    # Request
    user_query: str

    # Target
    stock_codes: list[str] = []

    # Tool results
    market_context: dict = {}
    news_context: dict = {}
    graph_context: dict = {}

    # Decision
    selected_stocks: list[str] = []

    # Portfolio
    portfolio_plan: dict = {}

    # Risk
    risk_plan: dict = {}

    # Report
    report: Optional[str] = None

    # Trace
    tool_trace: list[str] = []
```

### 4-3. Market Search Tool

```python
@tool
def market_search(
    stock_code: str,
    period: str = "3mo"
) -> dict:

    candles = market_repository.get_candles(
        stock_code=stock_code,
        period=period,
    )

    indicators = calculate_indicators(candles)

    trend = calculate_trend(candles)

    pattern = analyze_pattern(candles)

    return {
        "stock_code": stock_code,

        "rsi": indicators.rsi,

        "macd": indicators.macd,
        "macd_signal": indicators.macd_signal,
        "macd_hist": indicators.macd_hist,

        "roc": indicators.roc,

        "stochastic_k": indicators.stochastic_k,
        "stochastic_d": indicators.stochastic_d,

        "williams_r": indicators.williams_r,

        "trend_direction": trend.direction,
        "support": trend.support,
        "resistance": trend.resistance,

        "pattern_report": pattern.report,
    }
```

LLM이 직접 RSI 또는 MACD를 계산하지 않고 Tool 내부의 deterministic function을 이용한다.

### 4-4. News Search Tool

```python
@tool
def news_search(
    company: str,
    from_date: str,
    to_date: str,
    limit: int = 20,
) -> list[dict]:

    articles = news_repository.search(
        company=company,
        from_date=from_date,
        to_date=to_date,
        limit=limit,
    )

    return [
        {
            "article_id": a.id,
            "title": a.title,
            "content": a.content,
            "published_at": a.published_at,
        }
        for a in articles
    ]
```

### 4-5. Event Clustering

```python
def cluster_news(articles):

    embeddings = embedding_model.embed(
        [article.content for article in articles]
    )

    clusters = event_clusterer.fit_predict(
        embeddings
    )

    return group_by_cluster(
        articles,
        clusters,
    )
```

각 Cluster에서는 대표 Article을 선택한다.

```python
def select_representative_article(cluster):

    centroid = calculate_centroid(
        cluster.embeddings
    )

    return min(
        cluster.articles,
        key=lambda article:
            cosine_distance(
                article.embedding,
                centroid,
            ),
    )
```

### 4-6. Knowledge Graph 생성

```python
EVENT_EXTRACTION_PROMPT = """
다음 뉴스는 하나의 사건을 설명한다.

기사:
{article}

아래 Schema에 맞게 사건을 구조화한다.

event_type
company
counterparty
theme
partnership
summary

기사에 없는 사실은 생성하지 않는다.
"""
```

```python
async def extract_event(article):

    prompt = EVENT_EXTRACTION_PROMPT.format(
        article=article.content
    )

    result = await llm.with_structured_output(
        EventSchema
    ).ainvoke(prompt)

    return result
```

Neo4j 저장:

```python
def save_event_to_graph(event):

    query = """
    MERGE (e:Event {id: $event_id})

    SET e.type = $event_type,
        e.summary = $summary

    MERGE (c:Company {name: $company})

    MERGE (c)-[:PARTICIPATES_IN]->(e)
    """

    neo4j.run(
        query,
        event.model_dump()
    )
```

### 4-7. Knowledge Graph Tool

LLM에 unrestricted Cypher를 직접 생성하게 하지 않고, 정해진 Graph Search Tool을 제공한다.

```python
@tool
def knowledge_graph_search(
    company: str,
    days: int = 90,
    depth: int = 2,
):

    return graph_repository.search_company_context(
        company=company,
        days=days,
        depth=min(depth, 2),
    )
```

내부에서는 parameterized Cypher를 사용한다.

```cypher
MATCH (c:Company)-[:PARTICIPATES_IN]->(e:Event)
WHERE c.name = $company
RETURN
    e.id,
    e.type,
    e.summary,
    e.occurred_at
ORDER BY e.occurred_at DESC
LIMIT $limit
```

### 4-8. LLM Tool Binding

```python
tools = [
    market_search,
    news_search,
    knowledge_graph_search,
]

llm_with_tools = llm.bind_tools(tools)
```
### 4-9. Agent 실행

```python
async def run_harness(query):

    state = HarnessState(
        user_query=query
    )

    response = await agent.ainvoke(
        {
            "messages": [
                {
                    "role": "user",
                    "content": query,
                }
            ]
        }
    )

    return response
```

LLM은 필요에 따라 여러 Tool을 연속 호출할 수 있다.

```text
LLM
 ↓
market_search()
 ↓
LLM
 ↓
news_search()
 ↓
LLM
 ↓
knowledge_graph_search()
 ↓
LLM
 ↓
Final Decision
```

Tool 결과가 충분한 경우에는 추가 Tool 호출 없이 종료한다.


---

## 5. 멀티스텝 구조 도입으로 기대되는 이점

### 5-1. 정량 계산을 LLM에서 분리할 수 있음

LLM에게 OHLCV 데이터를 직접 주고 기술지표 계산을 요청하면 계산 오류가 발생할 수 있다.

```text
RSI를 계산해라.
MACD를 계산해라.
지지선을 구해라.
```

와 같은 작업은 Market Search Tool에서 처리한다.

```text
Raw Market Data
       ↓
Deterministic Calculation
       ↓
LLM Interpretation
```

으로 역할을 분리함으로써 동일 데이터에 대해 동일한 Indicator 값을 제공할 수 있고, 계산의 재현성도 높아진다.

### 5-2. 최신성과 관계 정보를 분리할 수 있음

News Search는 최신 기사 조회에 강점이 있고 Knowledge Graph는 누적된 사건과 기업 관계를 탐색하는 데 강점이 있다.

```text
News Search
= 최근에 무슨 일이 있었는가?

Knowledge Graph
= 이 사건이 어떤 기업·제품·과거 Event와 연결되는가?
```

로 역할을 나누어 동일 정보를 두 Tool에 중복 구현하지 않는다.

### 5-3. Token 비용을 줄일 수 있음

전체 시장 데이터와 뉴스 전체를 LLM Prompt에 매번 포함하면 Context가 매우 커진다.

News에서도 Event Clustering을 통해 같은 사건을 보도하는 여러 기사를 묶어 중복 입력을 줄인다.

```text
기사 20개
↓
Event Cluster 1개
↓
대표 기사
↓
LLM
```

구조가 가능하다.

### 5-4. 데이터 근거를 추적할 수 있음

LLM 결과에는 Tool Trace를 함께 저장한다.

이를 통해 LLM이 어떤 정보를 사용하여 판단했는지 확인할 수 있다.

이는 금융 데이터 기반 서비스에서 결과 설명 가능성과 디버깅에 유용하다.

### 5-5. 데이터 유형별 전문 Tool을 유지할 수 있음

시장 데이터 분석 로직을 변경해도 News Search 또는 Graph 구조를 수정할 필요가 없다.

```text
Market Tool 수정
→ Market Tool만 변경

RSS Source 변경
→ News Tool만 변경

Graph Schema 변경
→ Knowledge Graph Tool만 변경
```

각 Tool의 책임이 분리되므로 유지보수가 쉬워진다.

---

## 6. 서비스 요구와의 관련성

| 서비스 요구 | 대응 설계 |
|---|---|
| 다양한 시장 정보를 하나의 판단에 사용 | 단일 LLM이 Market·News·Graph Tool을 필요에 따라 호출 |
| 기술지표 계산 정확성 | QuantHarness 기반 deterministic Tool에서 계산 |
| 최신 뉴스 반영 | 한국경제 RSS 기반 News Search |
| 동일 사건 뉴스 중복 최소화 | Embedding 기반 Event Clustering |
| 기업·사건 간 관계 분석 | Neo4j Knowledge Graph + GraphRAG |
| 포트폴리오 생성 및 수정 | Tool 결과를 종합한 LLM Structured Output |
| 리스크 관리 | Market Context 및 현재 Portfolio 정보를 기반으로 Risk 판단 |
| 판단 근거 제공 | Tool 호출 내역 및 Event Source 기록 |
| 사용자 보고서 제공 | 최종 Structured Result를 자연어 보고서로 변환 |

---

