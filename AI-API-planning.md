## BE 서버와 연계 과정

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