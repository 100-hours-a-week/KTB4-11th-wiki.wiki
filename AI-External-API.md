<h2>1. 결론 요약</h2>
<p>StockSpoon 서비스에서는 <strong>MCP를 도입하지 않고</strong>, 하나의 LLM이 Tool Calling을 통해 내부 Tool을 선택적으로 호출하는 구조를 사용한다.</p>

항목 | 결정
-- | --
Tool 통합 방식 | LLM Tool Calling + 내부 Tool Interface
MCP | 미도입
Tool 수 | 3개
Market Search Tool | QuantHarness 구조 기반
News Search Tool | 한국경제 RSS 기반
Event 처리 | Embedding 기반 News Clustering
LLM | Tool Calling 및 Structured Output 지원 상용 LLM API
시장 데이터 저장 | Time-Series DB
뉴스 데이터 저장 | PostgresSQL
장애 처리 | Timeout, Retry, Rate Limit, Fallback
<hr>
<h2>2. 외부 시스템 상호작용 지점</h2>
<h3>2-1. 외부 호출 대상</h3>

대상 | 인터페이스 | 호출 목적 | 호출 주체
-- | -- | -- | --
Market Data API | WebSocket | 실시간 및 과거 OHLCV 데이터 수집 | Market Data Collector
한국경제 RSS | RSS | 최신 경제·기업 뉴스 수집 | News Collector
LLM API | API | Tool 선택, Event 추출, 투자 판단, 보고서 생성 | LLM Harness
Embedding Model | 내부 모델 | News Event Clustering | Event Pipeline
Time-Series DB | SQL | 분봉·일봉 시장 데이터 저장·조회 | Market Search Tool
PostgreSQL | SQL | 뉴스 및 서비스 데이터 저장·조회 | Backend / AI Service
Redis | Redis Protocol | 반복 조회 결과 캐싱 | AI Service


<!-- notionvc: 2656b728-2c0f-4d81-b256-75212e7239b7 -->
<h3>2-2. 파이프라인 노드별 외부 호출</h3>
<p>본 서비스는 <strong>데이터 수집·가공 파이프라인</strong>과 <strong>LLM Harness 실행 파이프라인</strong>으로 구분한다.</p>
<p>시장 데이터와 뉴스 데이터는 먼저 수집·저장하고, LLM은 분석 시점에 필요한 Tool을 선택적으로 호출한다.</p>

노드 | LLM / VLM | Embedding | 외부 호출 / 조회 | 실패 영향
-- | -- | -- | -- | --
① 시장 데이터 수집 | — | — | WebSocket / REST | 중
② 뉴스 수집 | — | — | 한국경제 RSS | 낮음
③ Event Clustering | — | 기사별 1회 | News DB 조회 | 중
④ Knowledge Graph 생성 | Cluster별 1회 | — | LLM API, Neo4j 저장 | 중
⑤ Market Search | — | — | Time-Series DB 조회 | 중
⑥ News Search | — | — | PostgreSQL 조회 | 낮음
⑦ Portfolio / Risk Decision | 1회 이상 | — | LLM API | 높음
⑧ Report 생성 | 1회 | — | LLM API | 낮음


<!-- notionvc: 135efdc4-c3b3-4213-9d4d-f183933ab5bf -->

<h2>3. AI 서비스 아키텍처</h2>
<h3>3-1. 구성</h3>
<pre><code class="language-mermaid">flowchart TD

    subgraph DATA[&quot;데이터 수집 / 가공&quot;]
        WS[Market WebSocket]
        REST[Historical Market Data]

        WS --&gt; MC[Market Data Collector]
        REST --&gt; MC
        MC --&gt; TS[(Time-Series DB)]

        RSS[한국경제 RSS] --&gt; NC[News Collector]
        NC --&gt; EMB[Embedding]
        EMB --&gt; CL[Event Clustering]
        CL --&gt; RA[Representative Article]
        RA --&gt; PG[(PostgreSQL)]

    end

    subgraph HARNESS[&quot;LLM&quot;]
        U[User / Weekly Trigger] --&gt; L[Main LLM]

        L --&gt; MS[Market Search Tool]
        L --&gt; NS[News Search Tool]
        L --&gt; KS[Knowledge Graph Tool]

        MS --&gt; TS
        NS --&gt; PG
        KS --&gt; PG

        MS --&gt; L
        NS --&gt; L
        KS --&gt; L

        L --&gt; D[Portfolio / Risk Decision]
        D --&gt; R[Report]
    end

    CACHE[(Redis)] --- MS
    CACHE --- NS
    CACHE --- KS
</code></pre>
<p>StockSpoon은 여러 Agent가 각각 판단하는 Multi-Agent 구조가 아니라, <strong>하나의 Main LLM이 세 개의 전문 Tool을 사용하는 LLM Harness 구조</strong>이다.</p>
<pre><code>Main LLM
   │
   ├── Market Search Tool
   ├── News Search Tool
   └── Knowledge Graph Tool
</code></pre>
<hr>
<h3>3-2. 파이프라인 분리 구조</h3>

실행 영역 | 트리거 | 역할
-- | -- | --
Market Data Pipeline | 장중 WebSocket / 과거 데이터 REST 호출 | 시장 데이터 수집·저장
News Pipeline | 주기적 RSS 조회 | 뉴스 수집·저장
Knowledge Graph Pipeline | 신규 뉴스 수집 이후 | Event Clustering 및 Neo4j Graph 생성
LLM Harness | 사용자 요청 / 주간 분석 | Tool 호출 및 Portfolio·Risk·Report 생성


<hr>
<h3>3-3. 실행 구조</h3>
<pre><code class="language-mermaid">flowchart TD

    A[User / Weekly Trigger] --&gt; B[Main LLM]

    B --&gt; C{추가 정보가 필요한가?}

    C --&gt;|시장 정보| M[Market Search Tool]
    C --&gt;|최근 뉴스| N[News Search Tool]
    C --&gt;|관계 정보| K[Knowledge Graph Tool]

    M --&gt; B
    N --&gt; B
    K --&gt; B

    B --&gt; C

    C --&gt;|정보 충분| D[Final Decision]
    D --&gt; P[Portfolio 생성 / 수정]
    P --&gt; R[Risk Management]
    R --&gt; O[Structured Result]
    O --&gt; REP[Report]
</code></pre>
<p>고정된 순서로 세 Tool을 모두 호출하는 것이 아니라 Main LLM이 현재 판단에 필요한 Tool을 선택한다.</p>
<!-- notionvc: 8be2e711-f2f4-4349-8bc5-804cfb3e80bb -->

## 4. 상용 LLM API 사용

MVP에서는 자체 LLM을 직접 학습·서빙하지 않고 **상용 LLM API를 사용한다.**

필요 조건은 다음과 같다.

```
Tool Calling
Structured Output
긴 Context 지원
한국어 처리
낮은 응답 지연
안정적인 API
```

상용 LLM API가 담당하는 주요 역할은 다음과 같다.

```
1. Knowledge Graph 생성
   Event / Entity / Relation Extraction

2. LLM Harness
   Tool 선택
   Portfolio 생성 / 수정
   Risk 판단
   Report 작성
```

기술지표 계산과 Event Clustering은 LLM에 맡기지 않는다.

```
기술지표 계산
→ 코드 기반 계산

News Event Clustering
→ Embedding + Clustering

최종 정보 종합 및 판단
→ LLM
```

<h2>5. 상용 API와 공개 가중치(자체) 모델 활용 계획</h2>
<p>MVP 단계에서는 Tool Calling, Structured Output 등 Harness 구현에 필요한 기능을 빠르게 검증하기 위해 상용 LLM API를 사용한다.</p>
<p>이후 서비스 구조와 Prompt, Tool Interface가 안정화되면 공개 가중치 모델을 자체 Serving하여 LLM Harness를 운영한다.</p>

구분 | MVP: 상용 LLM API | 이후: 공개 가중치 모델 자체 서빙
-- | -- | --
초기 구축 | 빠름 | Serving 환경 구축 필요
GPU 필요 | 없음 | 필요
운영 부담 | 낮음 | 모델·GPU Serving
확장 | Provider가 처리 | Serving 인프라 구성
Tool Calling | API 기능 활용 | 모델별 Tool Calling 성능 검증 필요
Structured Output | API 기능 활용 | Schema 준수 성능 검증 필요
비용 구조 | Token 사용량 기반 | GPU 운영 시간 기반
데이터 처리 | 외부 API로 전달 | 내부 인프라에서 처리 가능
적용 시점 | MVP | 서비스 고도화 이후


<!-- notionvc: e7034c12-45af-406a-a299-5993f86a0d84 -->
<h2>6. 예산과 비용 설계</h2>
<h3>MVP 주요 비용 발생 지점</h3>
<p>MVP에서는 상용 LLM API를 사용하므로 Token 사용량을 중심으로 비용을 측정한다.</p>

단계 | 비용 요인
-- | --
Event / Relation Extraction | Event Cluster 대표 기사 Input Token
GraphRAG | Graph Context + LLM Token
LLM Tool Orchestration | Tool 결과 Context
Portfolio / Risk Decision | Market + News + Graph Context
Report | Portfolio 결과 + 분석 근거
Embedding | 신규 뉴스 기사
Pattern / Trend | VLM 적용 시 이미지 및 Token


<p>MVP 기간 동안 실제 요청당 비용과 모델별 성능을 측정한다.</p>
<!-- notionvc: c1abd923-0f8a-4d53-90e4-6bb15427028d -->

<p>MVP 기간 동안 실제 요청당 비용과 모델별 성능을 측정한다.</p>
<hr>
<h3>공개 가중치 모델 전환 시 비용</h3>
<p>공개 가중치 모델로 전환한 이후에는 Token 단가 대신 GPU Serving 비용이 주요 비용이 된다.</p>
<p>따라서 MVP에서 수집한 지표를 이용해 API와 자체 Serving 비용을 비교한다.</p>
<p>이후 공개 가중치 모델 Serving에서 비용을 측정한다.</p>
<!-- notionvc: eacefd29-bffb-40f4-b27e-eb3a9a0d3f82 -->