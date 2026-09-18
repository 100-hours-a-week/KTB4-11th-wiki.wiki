# 단계 6: 표준화된 도구 통합 및 외부 API 활용 설계

## 1. 결론 요약

StockSpoon 서비스에서는 MCP를 도입하지 않고, LLM의 Tool Calling과 애플리케이션 내부의 표준화된 Tool Interface를 이용한다.

| 항목 | 결정                                            |
|---|-----------------------------------------------|
| Tool 통합 방식 | LLM Tool Calling + 내부 Tool Interface          |
| Tool 수 | 3개                                            |
| Market Tool | QuantHarness 구조 기반                            |
| News Tool | 한국경제 RSS 기반                                   |
| Knowledge Graph Tool | Neo4j + GraphRAG                              |
| Event 처리 | Embedding 기반 News Clustering                  |
| LLM | Tool Calling 및 Structured Output 지원 상용 LLM API |
| 시장 데이터 저장 | Time-Series DB                                |
| Graph 데이터 | Neo4j                                         |
| 장애 처리 | Timeout, Retry, Rate Limit, Fallback          |

---

## 2. 외부 시스템 상호작용 지점

### 2-1. 외부 호출 대상

| 대상 | 인터페이스 | 호출 목적 | 호출 주체 |
|---|---|---|---|
| Market Data API | WebSocket | OHLCV 및 종목 데이터 수집 | Market Data Collector |
| 한국경제 RSS | RSS | 최신 경제·기업 뉴스 수집 | News Collector |
| LLM API | API | Tool 선택, Event 추출, 투자 판단, 보고서 생성 | LLM Harness |
| Embedding Model | 내부 모델 | News Event Clustering | Event Pipeline |
| Time-Series DB | SQL | 분봉·일봉 시장 데이터 조회 | Market Search Tool |
| Neo4j | Bolt / Driver | Knowledge Graph 저장·조회 | Knowledge Graph Tool |

LLM이 Market API나 Neo4j에 직접 접근하지 않는다.

```text
LLM
 ↓
Tool
 ↓
Adapter / Repository
 ↓
External API / DB
```

---

## 3. 도구·서비스 통합 아키텍처

```mermaid
flowchart TD

    U[User / Weekly Trigger] --> L[LLM Harness]

    L --> M[Market Search Tool]
    L --> N[News Search Tool]
    L --> K[Knowledge Graph Tool]

    M --> MR[Market Repository]
    MR --> TS[(Time-Series DB)]
    MR --> MA[Market Data API]

    N --> NR[News Repository]
    NR --> RSS[한국경제 RSS]
    NR --> PG[(PostgreSQL)]

    K --> GR[Graph Repository / GraphRAG]
    GR --> NG[(Neo4j)]

    L --> API[Commercial LLM API]
    L --> D[Portfolio / Risk / Report]
```

각 Tool은 내부 Adapter를 이용해 실제 데이터 소스에 접근한다.

```text
market_search()
    ↓
MarketRepository
    ↓
Time-Series DB
    ↓
QuantHarness 계산
    ↓
Market Context
```

```text
news_search()
    ↓
NewsRepository
    ↓
저장된 RSS News
    ↓
News Context
```

```text
knowledge_graph_search()
    ↓
GraphRepository
    ↓
Neo4j GraphRAG
    ↓
Graph Context
```


---

## 4. MCP 도입 여부

### 4-1. MVP에서 MCP를 사용하지 않는 이유

| 근거 | 설명 |
|---|---|
| Tool 수가 적음 | Market, News, Knowledge Graph 3개로 제한되어 있음 |
| 하나의 LLM만 사용 | 여러 Agent나 외부 AI Client가 Tool을 공유하지 않음 |
| Tool Schema가 고정 | 런타임 Tool Discovery 필요성이 낮음 |
| 대부분 내부 데이터 | TSDB, News DB, Neo4j 등 팀이 직접 관리 |
| 추가 네트워크 계층 불필요 | MCP Server를 추가하면 호출 경로와 장애 지점이 증가 |
| 구현 복잡도 | MCP Server 운영보다 직접 Tool Calling이 구현·디버깅에 단순 |

---

## 5. 상용 LLM API 사용

현재 LLM은 직접 학습·서빙하기보다 **상용 LLM API를 사용하는 구조**를 우선 적용한다.

필요 조건은 다음과 같다.

```text
Tool Calling
Structured Output
긴 Context 지원
한국어 처리
낮은 응답 지연
안정적인 API
```

LLM API가 담당하는 작업은 크게 두 종류다.

```text
1. Knowledge Graph 생성
   Event / Entity / Relation Extraction

2. Harness Decision
   Tool 선택
   Portfolio 생성·수정
   Risk 판단
   Report 작성
```

기술지표 계산이나 Clustering은 LLM에 맡기지 않는다.

---

## 6. API 모델과 자체 모델 비교

| 구분 | 상용 API | 자체 모델 |
|---|---|---|
| 초기 구축 비용 | 낮음 | 높음 |
| GPU 필요 | 없음 | 필요 |
| 운영 부담 | 낮음 | 높음 |
| Scaling | 공급자가 처리 | 직접 구성 필요 |
| 모델 업데이트 | 자동 | 직접 관리 |
| Tool Calling | 지원 모델 사용 가능 | 직접 구현·검증 |
| 비용 구조 | Token 기반 | GPU 시간 기반 |
| 데이터 통제 | 외부 전송 발생 | 내부 처리 가능 |
| 장애 통제 | 공급자 의존 | 자체 통제 |
| MVP 적합성 | 높음 | 상대적으로 낮음 |

현재 서비스는 일주일 단위 분석과 Event Extraction이 중심이므로 지속적으로 GPU 인스턴스를 유지하는 것보다 API 호출량에 따라 비용을 지불하는 방식이 초기 단계에서는 적합하다.

---

## 7. 비용 관리

```text
LLM 비용
=
입력 Token × Input 단가
+
출력 Token × Output 단가
```

| 단계 | 비용 요인 |
|---|---|
| Event Extraction | Cluster 대표 기사 Token |
| Graph Relationship Extraction | Event Context Token |
| LLM Tool Orchestration | Tool 결과 Context |
| Portfolio Decision | 종목별 분석 Context |
| Report | Portfolio 결과 + 분석 근거 |
| Embedding | 뉴스 기사 Token |

Market Search Tool 결과 역시 필요한 값만 반환하도록 제한한다.

```text
OHLC 수천 개 ❌

RSI
MACD
Trend
Pattern
Support / Resistance
등의 분석 결과 ⭕
```

---

## 8. 장기 확장 계획

현재는:

```text
LLM
 ├ Market Search
 ├ News Search
 └ Knowledge Graph Search
```

세 Tool만 제공한다.

향후에는 다음과 같은 Tool을 추가할 수 있다.

```text
Financial Statement Tool
Macro Data Tool
Backtest Tool
```

---

## 9. 최종 통합 구조

```mermaid
flowchart TD

    U[User / Weekly Trigger]

    U --> H[LLM Harness]

    H --> MS[Market Search Tool]
    H --> NS[News Search Tool]
    H --> KS[Knowledge Graph Tool]

    MS --> QS[QuantHarness]
    QS --> TS[(Time-Series DB)]
    TS --> MA[Market Data API]

    NS --> PG[(News DB)]
    PG --> RSS[한국경제 RSS]

    KS --> GR[GraphRAG]
    GR --> Neo[(Neo4j)]

    RSS --> EMB[Embedding]
    EMB --> CL[Event Clustering]
    CL --> EXT[LLM Event / Relation Extraction]
    EXT --> Neo

    H --> LLM[Commercial LLM API]

    H --> OUT[Portfolio / Risk / Report]

    CACHE[(Redis Cache)] --- MS
    CACHE --- NS
    CACHE --- KS
```