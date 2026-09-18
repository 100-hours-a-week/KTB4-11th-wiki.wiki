## 서비스 아키텍처

```mermaid
architecture-beta
  group vpc(cloud)[VPC]

  service browser(internet)[Browser]
  service news(internet)[News]
  service gpu-server(internet)[GPU Server]

  service fe(server)[FE Server] in vpc	
  service bedb(database)[BE Database] in vpc
  service be(server)[BE Server] in vpc
  service ai(server)[AI Server] in vpc
  service ai-rdb(database)[AI RDB] in vpc
  service ai-tsdb(database)[AI TimeSerial DB] in vpc
  service ai-news-preprocesser(server)[News Pre Processer] in vpc
  service ai-news-summarizer(server)[News Summarizer] in vpc

  browser:T -- L:fe
  browser:B -- L:be
  be:T -- B:bedb
  be:R -- L:ai
  ai:T -- B:ai-rdb
  ai:B -- B:gpu-server
  ai:B -- T:ai-tsdb
  ai-news-summarizer:L -- R:ai-rdb
  ai-news-preprocesser:B -- T:ai-news-summarizer
  news:B -- T:ai-news-preprocesser
  gpu-server:B -- R:ai-news-preprocesser
  gpu-server:L -- R:ai-news-summarizer
```

모듈명 | 책임 | 기능 | 분리한 이유
-- | -- | -- | --
Browser | 브라우저 | FE 서버로부터 문서를 받아 보여주는 기능 |  
FE Server | 웹페이지 서빙 | 유저의 요청에 맞게 문서를 만들어 보내주는 기능 |  
BE Server | 서비스 데이터 서빙 | 유저의 요청에 맞게 데이터베이스의 자료를 보내주는 기능 |  
BE Database | 서비스 데이터 저장 | 유저, 계좌, 주식 등 서비스에 필요한 자료를 저장하는 기능 |  
AI Server | 뉴스/시장 데이터로 행동 | 유저처럼 시장 데이터를 보고 뉴스를 읽는 에이전트 | 메인
AI TimeSerial Database | 시장 데이터 저장 | 시장 데이터를 저장해두고 요청에 맞게 반환해주는 기능 | 효율적으로 시계열 형식의 데이터를 저장하고 불러올 수 있도록
AI Relational Database | 뉴스 데이터 저장 | 뉴스 데이터를 저장하고 요청에 맞게 반환해주는 기능 | 효율적으로 데이터를 저장하고 불러올 수 있도록
News | 뉴스 발행 | 인터넷 신문사 홈페이지 RSS | 외부 인터넷 뉴스 발행 기관
News Pre-Processer | 외부에 뉴스 임베딩 요청 | (AWS Lambda) 인터넷 신문 이벤트 감지 시 임베딩 후 큐에 저장 | 별도의 상시 서버 없이 인터넷 뉴스 기관에서 발행한 뉴스를 읽고 처리하기 위해
News Queue | 뉴스 임베딩 큐 | 전처리된 뉴스 데이터를 저장하는 기능 | 전처리된 뉴스 기사를 보관하기 위해
News Summarizer | 뉴스 요약 | 뉴스를 가져와 요약해 저장하는 기능 | 한 주에 한 번씩 실행시키고, 전처리된 뉴스 기사를 불러와 클러스터링한 후 데이터를 RDB와 S3에 저장하기 위해
MacBook Pro | AI 모델 추론 | 임베딩과 10B 이상 모델을 추론하는 기능 | 외부 GPU


<!-- notionvc: 4d6a7a7d-3ef9-4f57-a646-3c28cca39ae7 -->