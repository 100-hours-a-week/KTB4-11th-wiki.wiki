## 전체 구조

```mermaid
flowchart LR
  gpu(GPU 16GB\nLangGraph + vLLM) --> database(DB PostgreSQL)
```

**LangGraph Multi Agent System**

```mermaid
flowchart LR
  subgraph analyst_team
  market_analyst(Market Analyst Agent)
  news_analyst(News Analyst Agent)
  fundamentals_analyst(Fundamentals Analyst Agent)

  analyst@{ shape: f-circ, label: "Junction" }
  market_analyst --- analyst
  news_analyst --- analyst
  fundamentals_analyst --- analyst
  end

  subgraph researcher_team
  bullish_researcher(Bullish Researcher Agent)
  bearish_researcher(Bearish Researcher Agent)

  bullish_researcher <-- discussion (max 3 turns) --> bearish_researcher
  end

  trader(Trader Agent)

  subgraph risk_management_team
  aggresive_agent(Aggresive Agent)
  neutral_agent(Neutral Agent)
  conservative_agent(Conservative Agent)

  aggresive_agent --> neutral_agent
  conservative_agent --> neutral_agent
  end

  manager(Manager Agent)

  analyst --> researcher_team --> trader
  trader --> aggresive_agent
  trader --> conservative_agent
  neutral_agent --> manager
```

**News Analyst Agent**

```mermaid
flowchart LR
  news(News + Market)
  llm(kanana 1.5 8B)
  positive(Positive\n+1)
  neutral(Neutral\n0)
  negative(Negative\n-1)
  
  news --> llm
```

<details>
<summary>
<strong>왜 멀티 에이전트 시스템이 필요할까?</strong>
</summary>

- 컨텍스트를 에이전트들에게 분산시키면 더 큰 문제를 해결할 수 있다
  - Capable language models can outgrow the benefits of collaboration
- 자동 생성된 MAS 보다 사람이 잘 설계한 MAS는 하나의 에이전트보다 성능이 좋다
  - The Illusion of Multi-Agent Advantage


</details>