## 아키텍처 다이어그램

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

### 예상 병목 지점 1: AI 서버의 배치 처리

매 주 한번씩 모든 사용자의 포트폴리오를 평가해야 한다. 만약 사용자가 서버의 처리량보다 많아지면 장 중 시간에 평가가 끝나지 않을 수 있고, 평가 후 처리해야 할 주문이 처리되지 않을 수 있다.

**대응 방법 1: 일찍 시작하기**

장 개시 전 모든 사용자의 포트폴리오를 평가해야 한다. 처리해야 할 연산은 사용자 수에 비례하고 예측 가능하므로, 사용자 수가 많아질 수록 일찍 연산을 시작하면 별도의 확장 없이 모든 사용자의 포트폴리오를 장 개시 전 처리할 수 있다.

하지만, 07:30부터 09:00까지 발행되는 경제 뉴스의 양이 무시할 수 없을 만큼 많고, 일찍 시작할 수록 당일의 최신 뉴스를 반영할 수 없기 때문에 평가 시간을 짧게 가져가는 것이 유리하다.

**대응 방법 2: 수직적 확장**

AI 서버의 사양을 높혀 처리량을 키우는 방법을 생각해볼 수 있다. 하지만, AI 서버 연산의 대부분은 데이터베이스를 조회하고, 외부 LLM API 를 호출하는 I/O 작업이므로 처리량 증가에 한계가 있다.

**대응 방법 3: 수평적 확장**

```mermaid
architecture-beta
	group worker
	junction worker_junction in worker
	
	service be(server)[BE Server]
	service queue(database)[Work Queue]
	service ai-1(server)[AI Server 1] in worker
	service ai-2(server)[AI Server 2] in worker
	service ai-3(server)[AI Server 3] in worker
	
  be:R -- L:queue
  queue:R -- L:worker_junction
  worker_junction:T -- L:ai-1
  worker_junction:R -- L:ai-2
  worker_junction:B -- L:ai-3
```

AI 서버와 BE 서버 사이에 작업 큐를 두고, 정해진 시간마다 서비스 데이터인 유저의 정보와 포트폴리오 정보를 BE의 데이터베이스에서 읽어와 작업 큐에 넣어두면, AI 서버가 작업 큐에서 정보를 읽어 평가한다.

여러 AI 서버가 작업 큐에서 독립적으로 작업을 가져가 병렬로 평가하도록 구성하면, 사용자 수에 대한 처리량을 유연하게 조절할 수 있다.

### 예상 병목 지점 2: GPU 서버

초기 GPU 서버로 교육장에 상시 가동 중인 맥북을 사용한다. 교육장 인근 공사 일정이 있으므로 안정적인 네트워크를 기대하기 어렵다. GPU 서버의 네트워크 연결이 유실되거나 서버에 장애가 발생하면 뉴스 임베딩과 클러스터 요약 처리가 지연될 수 있다.

**대응 방법 1: 작업 큐를 이용한 지연 처리**

뉴스 전처리 서버와 GPU 서버 사이에 작업 큐를 두어 GPU 서버가 일시적으로 사용할 수 없더라도 처리해야 할 작업을 보존한다.

GPU 서버가 복구되면 큐에 쌓인 작업을 순차적으로 처리할 수 있으므로, 일시적인 장애가 뉴스 데이터의 유실로 이어지는 것을 방지할 수 있다.

```mermaid
architecture-beta
	service preprocesser(server)[News Pre Processer]
	service queue(database)[Work Queue]
	service gpu(internet)[GPU Server]

	preprocesser:R -- L:queue
	queue:R -- L:gpu
```

하지만 GPU 서버 장애가 장시간 지속되면 작업이 계속 쌓이면서 최신 뉴스의 처리가 늦어질 수 있다.

**대응 방법 2: 외부 서비스로 전환**

GPU 서버에 일정 시간 이상 연결할 수 없거나 작업 큐의 적체량이 일정 수준을 넘으면 외부 임베딩 API 또는 LLM API를 사용하도록 구성할 수 있다.

```mermaid
architecture-beta
	junction provider

	service preprocesser(server)[News Pre Processer]
	service queue(database)[Work Queue]
	service gpu(internet)[GPU Server]
	service cloud(internet)[External AI API]

	preprocesser:R -- L:queue
	queue:R -- L:provider
	provider:T -- L:gpu
	provider:B -- L:cloud
```

평상시에는 추가 비용이 발생하지 않는 자체 GPU 서버를 사용하고, 장애가 발생했을 때만 외부 서비스를 사용함으로써 비용을 최소화하면서 서비스의 가용성을 확보할 수 있다.

**대응 방법 3: GPU 서버 이중화**

GPU 서버를 추가로 구성하여 하나의 GPU 서버에 장애가 발생해도 다른 서버에서 작업을 처리하도록 할 수 있다.

다만 초기 서비스에서는 GPU 서버의 사용량이 크지 않고 별도의 GPU 서버를 상시 운영하는 비용이 발생하므로, 초기에는 작업 큐와 외부 API Fallback을 사용하고 처리량이 증가한 이후 GPU 서버를 추가하는 방식이 적합하다.

### 예상 병목 지점 3: 뉴스 전처리

뉴스 발행량이 급증하거나 임베딩 서버의 장애로 전처리 속도가 감소하면, 입력되는 뉴스의 양이 처리 가능한 양을 초과해 병목이 발생할 수 있다. 이 경우 최신 뉴스의 처리가 지연되거나 일부 뉴스가 누락될 수 있다.

**대응 방법 1: 원문 저장 후 전처리**

수집한 뉴스를 전처리하기 전, 데이터베이스에 저장한다. 전처리 서버나 임베딩 서버에 장애가 발생하더라도 원문이 저장되어 있으므로 복구 이후 다시 처리할 수 있다. 이를 통해 뉴스가 누락되는 문제를 해결할 수 있다.

```mermaid
architecture-beta
	service collector(server)[News Collector]
	service db(database)[DB]
	service preprocesser(server)[News Pre Processer]

	collector:B -- T:db
	collector:R -- L:preprocesser
	preprocesser:B -- R:db
```

**대응 방법 2: 작업 큐를 이용한 버퍼링**

뉴스 수집 서버와 전처리 서버 사이에 작업 큐를 두어 GPU 서버가 요청을 받지 못하더라도 처리해야 할 작업을 보존할 수 있다.

```mermaid
architecture-beta
	service collector(server)[News Collector]
	service db(database)[DB]
	service queue(database)[Work Queue]
	service preprocesser(server)[News Pre Processer]

	collector:B -- T:db
	collector:R -- L:queue
	queue:R -- L:preprocesser
	preprocesser:B -- R:db
```

**대응 방법 3: 전처리 서버 수평적 확장**

작업 큐에서 여러 전처리 서버가 독립적으로 작업을 가져가 처리하도록 구성할 수 있다. 뉴스 발행량이 증가하거나 작업 큐의 적체량이 커지면 전처리 서버를 추가하여 전체 처리량을 높일 수 있다.

```mermaid
architecture-beta
	group worker
	junction worker_junction in worker

	service queue(database)[Work Queue]
	service pre-1(server)[Pre Processor 1] in worker
	service pre-2(server)[Pre Processor 2] in worker
	service pre-3(server)[Pre Processor 3] in worker

	queue:R -- L:worker_junction
	worker_junction:T -- L:pre-1
	worker_junction:R -- L:pre-2
	worker_junction:B -- L:pre-3
```