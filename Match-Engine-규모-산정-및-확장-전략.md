## 1. 역할

Match Engine은 **Market Data Server가 Redis Stream으로 전달한 현재가 이벤트를 소비하여 대기 주문의 체결 여부를 판단**한다.

* **주문 등록 흐름**: `OrderCreated → Match Engine → ZSET에 WAITING 주문 등록`
* **체결 판단 흐름**: `현재가 Stream → Match Engine → ZSET 조회 → 조건 판단 → 체결 → ZREM → OrderFilled 발행`

```text
[주문 등록 흐름]

OrderCreated Queue
        ↓
   Match Engine
        ↓
종목별 Redis ZSET에
WAITING 주문 등록

[체결 판단 흐름]

현재가 Redis Stream
        ↓
   Match Engine
        ↓
현재가 변경 종목의 ZSET 조회
        ↓
체결 조건을 만족하는
WAITING 주문 조회
        ↓
체결 처리
        ↓
ZSET에서 주문 제거(ZREM)
        ↓
OrderFilled 이벤트 발행
```

* 현재가 이벤트는 **Redis Stream Consumer Group**으로 처리한다.
* 처리 완료 후 `XACK`하여 완료 상태를 남기고, 미처리 이벤트는 재처리할 수 있도록 한다. Redis Streams는 Consumer Group과 Pending 메시지 추적을 지원한다.
* 체결이 발생하면 `OrderFilled` 이벤트를 SQS로 전달한다. SQS Standard는 최소 1회 전달 방식이므로 consumer는 **멱등 처리**를 고려해야 한다

## 2. 입력 부하 산정

Match Engine은 전체 시세 이벤트 중 **현재가(체결) 이벤트만 처리**한다.

KRX 838개 종목 주문·체결 연구에서는 종목당 분당 평균 이벤트가 다음과 같이 나타났다.

* 체결: **9.05건**
* 호가: **17.82건**

이를 기준으로 단순 비중을 계산하면 다음과 같다.

* **현재가(체결) 비중:**

  `9.05 ÷ (9.05 + 17.82) ≈ 33.7%`
* **호가 비중:**

  `17.82 ÷ (9.05 + 17.82) ≈ 66.3%`

따라서 초기 Match Engine 입력량은 **약 130 EPS**로 산정한다.

`380 EPS × 33.7% ≈ 128 EPS ≈ 130 EPS`

> **근거:** KRX 838개 종목 주문·체결 연구의 종목당 분당 평균 체결·호가 건수
>
> https://www.researchgate.net/publication/256046099_Cancellation_Latency_The_Good_the_Bad_and_the_Ugly
>
> 해당 값은 초기 추정치이며, 추후 키움 WebSocket에서 현재가·호가 이벤트를 직접 측정해 보정한다.

## 3. 대기 주문 규모 산정

국내 KOSPI200 지정가 주문 연구에서는 개인투자자의 평균 주문 지속시간이 다음과 같이 나타났다.

* 매수: **8.69분**
* 매도: **8분대**

따라서 초기 설계에서는 평균 WAITING 시간을 **약 8분(480초)**으로 적용한다.

대기 주문 수는 `대기 주문 수 ≈ 주문 생성 TPS × 평균 WAITING 시간` 와 같이 추정한다.

즉, `대기 주문 수 ≈ 주문 TPS × 480초`

예를 들어 주문 생성량이 **5 TPS**라면, `5 TPS × 480초 ≈ 2,400 WAITING Orders`

> **근거:** 국내 KOSPI200 지정가 주문의 평균 주문 지속시간
>
> https://journal.kci.go.kr/kiri/archive/articlePdf?artiId=ART001665860
>
> 해당 수치는 초기 참고값으로만 사용하며, 추후 StockSpoon의 실제 주문 유지시간을 측정해 보정한다.

## 4. 주문 생성 TPS 산정

공통 사용자 시나리오에서 구매 20% + 판매 20%로 **방문의 40%에서 주문 1건이 발생**한다고 본다.

장 시작 09~10시에는 DAU 65,000명 중 52%인 **33,800명이 1회 방문**한다고 가정한다.

```text
33,800 × 40% ÷ 3,600초
≈ 3.76 orders/s
```

20% Headroom을 적용하면:

```text
3.76 × 1.2
≈ 4.5 TPS
→ 약 5 TPS
```

따라서 초기 설계에서는 **Peak 주문 생성량을 약 5 TPS**로 사용한다.

## 5. Redis 처리량 산정

현재가 이벤트 1건마다 해당 종목의 BUY / SELL 대기 주문을 조회한다.

`현재가 130 EPS × ZSET 조회 2회 ≈ 260 ZSET 조회/s`

**평균 WAITING 주문**은 약 **2,400건**이므로, 200종목에 단순 분배하면 **종목당 평균 12건**이다.

Redis `ZRANGE ... BYSCORE`의 시간복잡도는 `O(log N + M)`이며, `N`은 해당 종목의 대기 주문 수, `M`은 실제 조회되는 주문 수다. ([[Redis](https://redis.io/docs/latest/commands/zrangebyscore/?utm_source=chatgpt.com)](https://redis.io/docs/latest/commands/zrangebyscore/?utm_source=chatgpt.com))

> 실제 주문은 일부 인기 종목에 집중될 수 있으므로, 이후 Hot Symbol의 최대 WAITING 주문 수도 별도로 확인한다.

## 6. Match Engine 초기 Task 스펙

* **Task:** `2 vCPU / 4 GiB`
* **현재가 입력량:** 약 `130 EPS`
* **Redis ZSET 조회량:** 약 `260 ops/s`
* **평균 WAITING 주문:** 약 `2,400건`
* **Peak 주문 생성:** 약 `5 TPS`

### 선정 근거

Redis Sorted Set 기반 실제 Matching Engine 벤치마크에서는 **주문 검증 → 후보 조회 → 상태 변경 → 이벤트 기록**까지 포함한 처리 경로에서 약 **292~382 commands/s**가 측정되었다. ([[Oleksii Vasylenko](https://www.ovasylenko.com/blog/matching-engine-performance-benchmarking?utm_source=chatgpt.com)](https://www.ovasylenko.com/blog/matching-engine-performance-benchmarking?utm_source=chatgpt.com))

StockSpoon도 현재가 이벤트마다 BUY/SELL ZSET을 조회하므로 기본 Redis 조회량이 약 **260 ops/s**이고, 여기에 주문 등록(`ZADD`), 체결 시 `ZREM`, Stream ACK, SQS 발행 등이 추가된다.

또한 Redis 공식 벤치마크도 **key당 ZSET 10개 요소**를 가진 Sorted Set workload를 별도로 테스트하고 있으며, StockSpoon의 종목당 평균 WAITING 약 **12건**과 데이터 규모가 유사하다. ([[GitHub](https://github.com/redis/redis-benchmarks-specification/blob/main/redis_benchmarks_specification/test-suites/memtier_benchmark-1Mkeys-load-zset-with-10-elements-double-score.yml?utm_source=chatgpt.com)](https://github.com/redis/redis-benchmarks-specification/blob/main/redis_benchmarks_specification/test-suites/memtier_benchmark-1Mkeys-load-zset-with-10-elements-double-score.yml?utm_source=chatgpt.com))

> 공개 벤치마크와 실행 환경이 동일하지 않으므로 처리량을 직접 환산하지 않고, 추가 처리와 Burst 여유를 고려해 **2 vCPU / 4 GiB**를 초기 Baseline으로 사용한다. 실제 구현 후 CPU·Memory·Match Latency·Stream Lag를 측정하여 보정한다.

## 7. 가용성 및 장애 처리

Redis Stream Consumer Group은 여러 Consumer가 메시지를 나눠 처리할 수 있고, ACK되지 않은 메시지는 다른 Consumer가 `XAUTOCLAIM`으로 가져와 재처리할 수 있다.

다만 StockSpoon은 **동일 종목의 현재가 이벤트 처리 순서가 중요**하다.

```text
삼성전자 70,000 → Consumer A
삼성전자 69,900 → Consumer B

→ Consumer B가 먼저 처리되면
  실제 시세 순서와 체결 순서가 달라질 수 있음
```

* **초기 구성**

  **Active 1 + Standby 1 구성**으로 전체 종목의 현재가 이벤트를 처리한다.

  ```text
  전체 종목
     ↓
  Match Engine A (Active)

  Match Engine B (Standby)
  ```

  * 장애 발생 시 ACK되지 않은 메시지는 다른 Task가 인계하여 재처리
  * 동일 종목 이벤트가 여러 Consumer에 분산되는 상황 방지

* **향후 Scale-out**

  처리량 증가로 Scale-out이 필요하면 **종목 기준 Sharding**을 적용한다.

  ```text
  Shard A → Match Engine A
  Shard B → Match Engine B
  ```

  동일 종목은 항상 같은 Shard에 배치하여 **종목별 이벤트 처리 순서를 유지**한다.

  > Scale-out 시 symbol 기준으로 OrderCreated와 현재가 Stream도 동일 Shard에 Routing한다.
  >
  > Redis Consumer Group은 메시지 분산 처리는 지원하지만, 동일 종목의 순차 처리를 자동으로 보장하는 파티셔닝 기능은 제공하지 않는다. 따라서 Match Engine Scale-out 시에는 별도의 **종목 기준 Sharding**이 필요하다.

## 8. Auto Scaling 기준

실제 리테일 증권사의 평균 주문 체결 속도는 Fidelity 약 **30ms**, Charles Schwab 약 **50ms** 수준이다.

StockSpoon은 실제 금융거래가 아닌 모의투자 서비스이므로, 이보다 여유 있게 **현재가 이벤트 수신 → 체결 판단 완료까지 100ms 이내**를 초기 목표로 둔다.

현재 Match Engine 입력량을 약 **130 EPS**로 보면:

```text
허용 Stream Lag
≈ 130 EPS × 0.1초
≈ 13건
```

따라서 초기 확장 판단 기준은 다음과 같이 둔다.

* **Match 처리 Latency:** p95 `100ms 이하`
* **Redis Stream Lag:** 약 `13건 이하`
* 위 기준을 지속적으로 초과하면 **종목 Sharding 기반 Scale-out 검토**
* CPU / Memory는 보조 지표로 함께 확인

Redis의 `lag`는 아직 Consumer에게 전달되지 않은 메시지 수이며, Redis 공식 문서에서도 Consumer 확장 판단에 활용할 수 있는 지표로 설명한다.

> `100ms`는 Fidelity·Schwab의 실제 평균 체결 속도보다 약 **2~3배 여유 있게 잡은 초기 기준**이며, 실제 Match Engine 구현 후 처리시간을 측정해 보정한다.

## 9. 체결 정합성 및 중복 처리

Match Engine은 동일 주문이 중복 체결되지 않도록 **멱등성**을 보장해야 한다.

* SQS Standard는 동일 메시지가 중복 전달될 수 있으므로 주문 ID 기준 중복 처리를 방지한다.
* `체결 가능 여부 확인 → ZSET 제거`처럼 하나의 논리 작업은 Redis Lua/Function으로 묶어 **원자적으로 처리**하는 방식을 검토한다. Redis는 Lua Script의 원자적 실행을 보장한다.