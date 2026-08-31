## 전체 구조

```mermaid
flowchart LR
  BE
```

**Multi Agent System**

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