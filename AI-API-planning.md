## BE 서버와 연계 과정

AI 서버는 BE 서버로부터 작업 큐로 데이터를 전달받고, 그 결과를 직접 BE의 API를 호출해 전달한다.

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

### 작업에 포함되는 데이터
- **작업 ID**
- **사용자 정보**: 사용자 ID, 투자 성향 등
- **계좌 정보**: 보유 종목과 수량, 주문 가능 금액 등

### 작업 결과
- 매수/매도 거래