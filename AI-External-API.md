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


<p>MVP 기간 동안 실제 요청당 비용과 모델별 성능을 측정한다.</p>
<hr>
<h3>공개 가중치 모델 전환 시 비용</h3>
<p>공개 가중치 모델로 전환한 이후에는 Token 단가 대신 GPU Serving 비용이 주요 비용이 된다.</p>
<p>따라서 MVP에서 수집한 지표를 이용해 API와 자체 Serving 비용을 비교한다.</p>
<p>이후 공개 가중치 모델 Serving에서 비용을 측정한다.</p>
<!-- notionvc: 06f7b3ea-5b84-4055-9a99-ec2fcf07078f -->