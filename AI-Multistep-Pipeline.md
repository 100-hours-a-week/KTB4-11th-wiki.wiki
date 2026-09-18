<h2>1. 실행 방식</h2>
<p>본 서비스는 국내 주식 데이터를 기반으로 시장 정보와 뉴스 이벤트를 분석하고, 하나의 LLM이 여러 분석 도구를 선택적으로 호출하여 포트폴리오 생성·수정, 리스크 관리, 매수·매도 판단 보조 및 투자 보고서 작성을 수행하는 서비스이다.</p>
<p>데이터 종류별로 전문화된 도구를 분리하고, 하나의 LLM이 사용자의 요청과 현재 분석 단계에 따라 필요한 도구를 선택하여 호출하는 <strong>Tool-based LLM Harness 구조</strong>를 사용한다.</p>
<p>전체 서비스는 크게 두 종류의 파이프라인으로 나눈다.</p>
<pre><code>1. 데이터 수집·가공 파이프라인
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
</code></pre>
<p>데이터 수집 단계에서는 시장 데이터와 뉴스 데이터를 사전에 저장·가공한다. 이후 LLM이 실제 의사결정을 수행할 때 원본 데이터를 모두 프롬프트에 전달하지 않고, 각 Tool을 통해 필요한 정보만 조회한다.</p>
<h3>1-1. Market 데이터 처리</h3>
<p>Market Search Tool은 QuantHarness의 구조를 참고하여 구성한다.</p>
<p>주가 OHLCV 데이터와 기술적 분석에 필요한 시계열 데이터를 이용하여 RSI, MACD, ROC, Stochastic Oscillator, Williams %R 등의 기술적 지표를 계산하고, 캔들 차트 및 지지·저항 추세선 정보를 생성한다.</p>
<pre><code>OHLCV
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
</code></pre>
<p>LLM이 RSI나 MACD 값을 직접 계산하지 않고 Tool이 정량적으로 계산한 결과를 반환한다. LLM은 반환된 데이터를 해석하고 다른 정보와 결합하는 역할만 수행한다.</p>
<h3>1-2. 뉴스 데이터 처리</h3>
<p>News Search Tool은 RSS를 이용해 한국경제 뉴스를 수집한다.</p>
<pre><code>한국경제 RSS
     ↓
기사 수집
     ↓
제목 / 본문 / 작성시간
     ↓
News Search Tool
     ↓
최근 뉴스 검색
</code></pre>
<p>LLM은 종목이나 기업에 대한 최근 정보가 필요한 경우 News Search Tool을 호출하여 최신 뉴스 원문 또는 요약 정보를 확인한다.</p>
<h3>1-3. Knowledge Graph 처리</h3>
<p>Knowledge Graph Tool은 뉴스의 단순 검색보다 기업·이벤트·협력 관계를 조회하기 위해 사용한다.</p>
<p>수집한 뉴스는 먼저 embedding 기반 clustering을 수행하여 동일하거나 유사한 사건을 하나의 Event Cluster로 묶는다.</p>
<pre><code>News
 ↓
Embedding
 ↓
Event Clustering
 ↓
Event Cluster
</code></pre>
<p>이후 Event Cluster에서 대표 뉴스 및 주요 정보를 추출하고 LLM이 기업, 이벤트, 제품, 산업 등의 Entity와 Relationship을 구조화한다.</p>
<p>Knowledge Graph Tool이 Neo4j GraphRAG를 이용해 기업과 이벤트 사이의 관계를 검색한다.</p>
<pre><code>LLM
 ↓
Knowledge Graph Tool
 ↓
관련 Event / Company / Product
 ↓
LLM
</code></pre>
<h3>1-4. 최종 의사결정</h3>
<p>Market Search, News Search, Knowledge Graph Tool에서 얻은 정보를 기반으로 하나의 LLM이 최종 판단을 수행한다.</p>
<pre><code>Market Context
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
</code></pre>
<p>모든 Tool을 항상 호출하지는 않는다.</p>
<p>본 구조는 고정적인 순차 Chain보다는 <strong>LLM이 상황에 따라 필요한 Tool을 선택하는 Agentic Multi-step Pipeline</strong>에 해당한다.</p>
<hr>
<h2>2. 파이프라인 다이어그램</h2>
<h3>2-1. LLM Harness 실행 흐름</h3>
<pre><code class="language-mermaid">flowchart TD

    A[주간 분석 Trigger / 사용자 요청] --&gt; B[LLM Harness]

    B --&gt; C{필요한 정보 판단}

    C --&gt;|시장 상태 필요| D[Market Search Tool]
    C --&gt;|최신 뉴스 필요| E[News Search Tool]
    C --&gt;|관계 정보 필요| F[Knowledge Graph Tool]

    D --&gt; D1[(Market Time-Series DB)]
    D1 --&gt; D2[Technical Indicator 계산]
    D1 --&gt; D3[Pattern / Trend 분석]
    D2 --&gt; B
    D3 --&gt; B

    E --&gt; E1[한국경제 RSS]
    E1 --&gt; E2[News 검색 / 조회]
    E2 --&gt; B

    F --&gt; F1[Clustering]
    F1 --&gt; F2[GraphRAG Retrieval]
    F2 --&gt; B

    B --&gt; G[정보 종합 및 판단]

    G --&gt; H[종목 선정]
    H --&gt; I[포트폴리오 생성 / 수정]
    I --&gt; J[Risk 분석]
    J --&gt; K[매수·매도 / 손절·익절 계획]
    K --&gt; L[투자 보고서 작성]

    L --&gt; M[Structured Result]
</code></pre>
<h3>2-2. Knowledge Graph 생성 흐름</h3>
<pre><code class="language-mermaid">flowchart LR

    A[한국경제 뉴스] --&gt; B[Embedding]
    B --&gt; C[Event Clustering]

    C --&gt; D[대표 Article 선정]

    D --&gt; E[LLM Event Extraction]

    E --&gt; F[Entity Resolution]
    E --&gt; G[Relationship Extraction]

    F --&gt; H[(PostgresSQL)]
    G --&gt; H

    H --&gt; I[GraphRAG Index / Graph Context]

    I --&gt; J[Knowledge Graph Tool]
</code></pre>
<h3>2-3. Market Search 데이터 흐름</h3>
<pre><code class="language-mermaid">flowchart LR

    A[Market API] --&gt; B[OHLCV 수집]
    B --&gt; C[(Time-Series DB)]

    C --&gt; D[Market Search Tool]

    D --&gt; E[Indicator 계산]
    D --&gt; F[Pattern 분석]
    D --&gt; G[Trend 분석]

    E --&gt; H[Market Context]
    F --&gt; H
    G --&gt; H
</code></pre>
<h3>단계별 역할</h3>

# | 단계 | 역할 | 사용 기술 / 도구 | 실패 시 |
| -- | -- | -- | -- | -- |
| 1 | market_data_ingest | OHLCV 및 시장 시계열 데이터 수집 | 증권 API, TSDB | Retry 후 이전 데이터 유지
| 2 | news_ingest | 한국경제 RSS에서 기사 수집 | RSS | Retry, 실패 기사 기록
| 3 | event_clustering | 비슷한 뉴스 기사를 동일 Event 후보로 그룹화 | Embedding, AWS 기반 Clustering 구조 | 개별 Article 상태 유지
| 4 | knowledge_graph_build | Event에서 Entity·Relationship 추출 후 Graph 저장 | LLM | 추출 실패 Event 재처리
| 5 | market_search | 기술지표·Pattern·Trend 정보 조회 | QuantHarness 기반 Tool | 오류 결과 제외
| 6 | news_search | 기업·종목·기간에 해당하는 최근 뉴스 조회 | RSS 저장소 | 결과 없음 반환
| 7 | graph_search | 기업·Event·Product 등의 관계 검색 | Neo4j GraphRAG | 검색 결과 없음 반환
| 8 | decision | Tool 결과를 종합하여 투자 판단 생성 | LLM | 재호출 / 결과 검증
| 9 | portfolio | 종목 선정 결과를 바탕으로 포트폴리오 생성·수정 | LLM | 기존 포트폴리오 유지
| 10 | risk | 종목별·포트폴리오 수준의 위험 판단 | LLM + 정량 데이터 | 제약 위반 시 재계산
| 11 | report | 분석 근거와 판단 결과를 자연어 보고서로 생성 | LLM | Structured Result로 대체