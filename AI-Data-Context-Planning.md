## 뉴스 지식 베이스 구축과 검색

뉴스를 읽고 필요한 데이터를 추출해내는 것이 투자의 기본이다. 하지만 현실에는 수많은 신문사가 있고, 같은 이벤트에서 수많은 뉴스가 발행된다. 그렇기 때문에 중복된 뉴스를 하나로 묶고 핵심을 뽑아내는 기능은 필수적이다.

### 뉴스 클러스터링과 요약 흐름도

```mermaid
flowchart LR
		news(인터넷 신문사) -- RSS --> A
    A(새 뉴스 수집) -- 제목 + 본문 + 메타데이터] --> C(임베딩 생성)
    C --> D{거리가 가까운 클러스터가 있나?}

    D -- 있음 --> E(클러스터에 추가)
    D -- 없음 --> F(싱글턴 생성)

    E --> G(클러스터 중심점 업데이트)
    F --> H{비슷한 싱글턴이 쌓였나?}
    
    H -- 쌓였음 --> I(새 클러스터 생성)
    H -- 안쌓였음 --> J(그대로 두기)
```

- RSS를 통해 신문사를 주기적으로 스캔하며 새로운 뉴스에 대해 임베딩을 주기적으로 생성
- 매 주 한번 임베딩된 뉴스를 대상으로 클러스터링을 진행하고 요약 생성
- 생성된 주제와 요약을 데이터베이스에 저장

### 이벤트 검색 흐름도

**매주 한번 포트폴리오를 평가하는 흐름**
```mermaid
flowchart LR
	user_portfolio(유저 포트폴리오)
	llm(LLM)
	db(데이터베이스)
	
	user_portfolio -- 매 주 한번 --> llm
	llm -- 종목 이벤트 검색 도구 --> db
	llm -- 테마 이벤트 검색 도구 --> db
	
```

**매주 한번 새로운 종목을 선정하는 흐름**
```mermaid
flowchart LR
	theme(테마 리스트)
	llm(LLM)
	db(데이터베이스)
	
	theme -- 매 주 한번 --> llm
	llm -- 테마 이벤트 검색 도구 --> db
	llm -- 종목 이벤트 검색 도구 --> db
	
```

**데이터베이스 구조 예시**
```mermaid
erDiagram
    STOCK ||--o{ STOCK_THEME : belongs_to
    THEME ||--o{ STOCK_THEME : contains

    STOCK {
        int id
        string name
        string ticker
    }

    THEME {
        int id
        string name
    }

    STOCK_THEME {
        int stock_id
        int theme_id
    }

    EVENT ||--o{ EVENT_STOCK : affects
    STOCK ||--o{ EVENT_STOCK : affected_by

    EVENT ||--o{ EVENT_THEME : affects
    THEME ||--o{ EVENT_THEME : affected_by

    EVENT {
        int id
        string title
        string summary
        datetime occurred_at
    }

    EVENT_STOCK {
        int event_id
        int stock_id
        string impact
    }

    EVENT_THEME {
        int event_id
        int theme_id
        string impact
    }
```