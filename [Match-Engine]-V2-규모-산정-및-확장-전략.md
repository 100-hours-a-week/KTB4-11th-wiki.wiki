## 목차
- [1. 역할](#1-역할)
- [2. 입력 부하 산정](#2-입력-부하-산정)
- [3. 주문 생성 TPS 산정](#3-주문-생성-tps-산정)
- [4. 대기 주문 규모 산정](#4-대기-주문-규모-산정)
- [5. Redis 처리량 산정](#5-redis-처리량-산정)
- [6. Match Engine 초기 Task 스펙](#6-match-engine-초기-task-스펙)
- [7. 가용성 및 장애 처리](#7-가용성-및-장애-처리)
- [8. 모니터링 및 확장 판단 기준](#8-모니터링-및-확장-판단-기준)
- [9. 체결 정합성 및 장애 대응](#9-체결-정합성-및-장애-대응)

---

## 1. 역할

Match Engine은 **Market Data Server가 Redis Stream으로 전달한 현재가 이벤트를 소비하여 대기 주문의 체결 여부를 판단**한다.

* **주문 등록 흐름:** `OrderCreated → Match Engine → ZSET에 WAITING 주문 등록`
```text
OrderCreated Queue
        ↓
   Match Engine
        ↓
종목별 Redis ZSET
WAITING 주문 등록
```

* **체결 판단 흐름:** `현재가 Stream → Match Engine → ZSET 조회 → 체결 판단 → ZREM → OrderFilled 발행`
```text
현재가 Redis Stream
        ↓
   Match Engine
        ↓
현재가 변경 종목
BUY / SELL ZSET 조회
        ↓
체결 조건 확인
        ↓
Redis Atomic 처리
ZREM + Filled Outbox 기록
        ↓
OrderFilled 발행
```

현재가 이벤트는 **Redis Stream Consumer Group**으로 처리한다.

- `XREADGROUP`으로 전달된 메시지는 처리 완료 전까지 Pending Entries List(PEL)에 기록되고, 정상 처리 후 `XACK`하면 PEL에서 제거된다. 
- Consumer 장애로 ACK되지 않은 메시지는 다른 Consumer가 다시 가져와 처리할 수 있다.

체결 이벤트는 최종적으로 **SQS Standard Queue**를 통해 Backend에 전달한다.

- SQS Standard는 **at-least-once delivery** 방식이므로 동일 메시지가 두 번 이상 전달될 수 있다. 따라서 Backend Consumer는 반드시 멱등성을 보장한다.

---

## 2. 입력 부하 산정

Match Engine은 Market Data Server가 수신하는 전체 시세 이벤트 중 **현재가 이벤트만 처리**한다.

KOSPI200 200종목을 키움 WebSocket으로 직접 측정한 결과 현재가 이벤트량은 다음과 같다.

| 기준      |       현재가 EPS |
| ------- | ------------: |
| 평균      | **약 127 EPS** |
| p99     | **약 257 EPS** |
| 관측 Peak | **1,062 EPS** |

> 측정 구간, 측정 방법 및 상세 결과 근거: **[Market Data EPS 실측 문서](링크)**

따라서 Match Engine 처리량은 다음 세 가지 수준으로 검증한다.

- 일반 부하 ≈ 127 events/s
- 높은 부하 ≈ 257 events/s
- 관측 Burst Peak = 1,062 events/s

---

## 3. 주문 생성 TPS 산정

현재 StockSpoon은 실제 주문 데이터를 확보할 수 없으므로, **예상 DAU와 사용자 행동 시나리오를 기반으로 주문 TPS를 추정**한다.

### 3.1 장중 평균 주문 TPS

설계 기준 DAU는 약 **65,000명**이며, 구매 20% + 판매 20%를 **사용자 1명의 하루 대표 행동 비율**로 가정한다.

따라서 DAU의 40%가 하루에 주문 1건을 생성한다고 보고:
`65,000 × 40% = 26,000 Orders/day`

정규장 `09:00~15:30(23,400초)` 동안 발생한다고 보면:

`26,000 ÷ 23,400 ≈ 1.11 TPS`

따라서 **장중 평균 주문 생성량은 약 1.1 TPS**로 추정한다.

### 3.2 개장 직후 Peak 보정

2026년 6월 키움증권 주문 현황 분석에서 개인투자자 주문 참여율은 **09:00~10:00에 52%로 가장 높았으며**, 이후 31%, 25%, 23%, 24%, 24% 수준으로 나타났다. ([v.daum.net](https://v.daum.net/v/20260713112221166))

> `52%`는 하루 전체 주문의 52%가 해당 시간에 발생한다는 의미가 아니므로 주문 건수에 직접 곱하지 않고, **시간대별 활동 집중도를 나타내는 보정 지표**로 사용한다.

09:00~15:00 평균 참여율은 약 `29.8%`이므로 개장 직후 활동 배율은: `52 ÷ 29.8 ≈ 1.74배`

이를 장중 평균 TPS에 적용하면: `1.11 TPS × 1.74 ≈ 1.93 TPS`

여기에 순간적인 집중과 추정 오차를 고려해 **20% Headroom**을 적용한다.
`1.93 × 1.2 ≈ 2.32 TPS → 설계값 3 TPS`

| 구분              |        주문 생성량 |
| --------------- | ------------: |
| 장중 평균           | **약 1.1 TPS** |
| 개장 직후 예상        | **약 1.9 TPS** |
| 20% Headroom 적용 |     약 2.3 TPS |
| **초기 Peak 설계값** |     **3 TPS** |

> `3 TPS`는 실측값이 아니라 **DAU·사용자 시나리오·시간대별 시장 활동을 기반으로 산정한 초기 Capacity Planning 값**이다. 서비스 운영 이후 실제 주문 TPS를 측정하여 보정한다.

---

## 4. 대기 주문 규모 산정

대기 주문 규모는 **주문 생성 TPS × 평균 주문 유지시간**으로 추정한다.

국내 KOSPI200 지정가 주문 연구에서는 개인투자자의 평균 주문 지속시간이 매수 **8.69분**, 매도 역시 **8분대**로 나타났다.

따라서 초기 설계에서는 평균 WAITING 시간을 **약 8분(480초)**으로 사용한다.

`대기 주문 수 ≈ 주문 생성 TPS × 평균 WAITING 시간`

3절에서 산정한 초기 Peak 주문 생성량 `3 TPS`를 적용하면: `3 TPS × 480초 ≈ 1,440 WAITING Orders`

따라서 초기 설계에서는 **약 1,440건의 WAITING 주문**을 기준값으로 사용한다.

200종목에 단순 분배하면: `1,440 ÷ 200 ≈ 종목당 평균 7.2건`

즉 평균적으로 종목당 약 **7건의 대기 주문**이 존재하는 규모다.

> 실제 주문은 일부 종목에 집중될 수 있으므로 **Hot Symbol의 WAITING 주문 수**도 별도 확인한다.
>
> `3 TPS`와 평균 WAITING 시간은 초기 추정값이며, 운영 이후 실측값으로 보정한다.
>
> **근거:** [국내 KOSPI200 지정가 주문 연구](https://journal.kci.go.kr/kiri/archive/articlePdf?artiId=ART001665860)

---

## 5. Redis 처리량 산정

현재가 이벤트 1건마다 해당 종목의 **BUY / SELL ZSET을 각각 조회**한다.

### ZSET 조회량

- 평균: 127 EPS × 2 ≈ 254 조회/s
- p99: 257 EPS × 2 ≈ 514 조회/s
- Peak: 1,062 EPS × 2 ≈ 2,124 조회/s

| 기준      |          ZSET 조회량 |
| ------- | ----------------: |
| 평균      |   **약 254 ops/s** |
| p99     |   **약 514 ops/s** |
| 관측 Peak | **약 2,124 ops/s** |

현재가 이벤트 처리에는 추가로 Stream ACK가 발생한다.

논리적인 Redis 연산을 단순 계산하면, 현재가 1건에 약 기본 3 operations이다.  
`BUY ZSET 조회(1) + SELL ZSET 조회(1) + XACK(1)`  

| 기준   |      기본 Redis 연산량 |
| ---- | ----------------: |
| 평균   |   약 **381 ops/s** |
| p99  |   약 **771 ops/s** |
| Peak | 약 **3,186 ops/s** |

다만 실제 Redis Network Command 수는 `XREADGROUP`, `XACK`, 후보 조회 등을 **Batch 또는 Pipeline 처리하는 방식에 따라 감소할 수 있다.**

- 체결 발생 시에는 추가로 `ZREM` + `Filled Outbox XADD` 작업이 발생한다.
- 주문 생성 시에는 `ZADD`가 추가된다.

Redis Sorted Set 조회의 시간복잡도는 반환되는 데이터 수를 포함해 `O(log N + M)` 형태이므로, 종목당 전체 WAITING 주문 수뿐 아니라 **한 번에 조건을 만족하는 주문 수 M**도 중요하다.

---

## 6. Match Engine 초기 Task 스펙

초기 Task는 다음과 같이 구성한다.

* **Task:** `2 vCPU / 4 GiB`
* **현재가 입력량**

  * 평균: 약 `127 EPS`
  * p99: 약 `257 EPS`
  * 관측 Peak: `1,062 EPS`
* **ZSET 조회량**

  * 평균: 약 `254 ops/s`
  * p99: 약 `514 ops/s`
  * Peak: 약 `2,124 ops/s`
* **평균 WAITING:** 약 `1,440건`
* **종목당 평균 WAITING:** 약 `7.2건`
* **Peak 주문 생성 시나리오:** 약 `3 TPS`

### 주요 처리 경로

```text
Redis Stream
      ↓
XREADGROUP
      ↓
현재가 Event 파싱
      ↓
BUY / SELL 후보 조회
      ↓
체결 조건 판단
      ↓
Redis Atomic 처리
ZREM + Filled Outbox XADD
      ↓
Current Price Event XACK
```

### 유사 Matching Engine 벤치마크

공개된 **Bitsten Matching Engine Benchmark**는 StockSpoon과 상당히 유사한 처리 구조를 가진다.

처리 경로는 다음과 같다.

```text
Broker Command
      ↓
중복 여부 확인
      ↓
Redis ZSET Candidate 조회
      ↓
Matching 계산
      ↓
HSET / ZREM
      ↓
Redis Stream XADD
      ↓
Redis Transaction Commit
      ↓
Outbox
      ↓
RabbitMQ
```

실제로 후보 주문을 Redis Sorted Set에서 `ZRANGEBYSCORE / ZREVRANGEBYSCORE`로 조회하고, 체결된 주문을 `ZREM`한 뒤 체결 이벤트를 Redis Stream에 `XADD`한다.

벤치마크 결과는 다음과 같다.

| Boundary           | 포함 작업                                             |                    처리량 |
| ------------------ | ------------------------------------------------- | ---------------------: |
| Pure Domain        | Matching 계산만                                      |        **107K~135K/s** |
| Datastore          | `HSET + ZADD + XADD` + durability                 |         **3,254 tx/s** |
| Conductor          | 검증 + 중복 확인 + ZSET 조회 + Matching + 상태/Event Commit | **292~382 commands/s** |
| Confirmed Pipeline | Conductor + Outbox + Broker Confirm               |     **106 commands/s** |

특히 이 벤치마크에서도 순수 Matching 계산은 매우 빨랐지만, Redis durability와 Broker Confirm까지 포함하면 전체 처리량이 크게 감소했다.

즉 Matching Engine에서는 단순 CPU 연산보다:

```text
Redis Round Trip
+
State Commit
+
Event 기록
+
Broker 전달
```

같은 **I/O 경로가 실제 병목이 될 가능성**이 높다.

### StockSpoon과의 차이

Bitsten 벤치마크는 가장 높은 경합을 만들기 위해 다음과 같은 작업을 수행했다.

* 하나의 Trading Pair에 모든 주문 집중
* Buy / Sell 주문 교차 입력
* 매 두 번째 주문마다 실제 Match 발생
* Redis AOF + Replica durability
* RabbitMQ Confirm

StockSpoon은 대부분의 현재가 Event에서 다음과 같은 작업이 진행될 가능성이 높아 Bitsten보다 처리 경로가 가볍다.

```text
현재가 Event
     ↓
후보 ZSET 조회
     ↓
조건 만족 주문 없음
     ↓
종료
```

반대로 StockSpoon Peak 입력은 **1,062 EPS**까지 관측되므로 Burst 대응은 별도 검증이 필요하다.

또한 해당 벤치마크 환경은:

```text
Apple M3 Max
14 Logical CPUs
36 GiB RAM
Docker Desktop
Redis 7
RabbitMQ
```

이며 CPU·Memory Resource Limit이 적용되지 않았다. 따라서 해당 결과를 **2 vCPU / 4 GiB의 처리량으로 직접 환산할 수는 없다.** 저자 역시 이를 Production Capacity 수치가 아닌 로컬 Benchmark라고 명시한다.

따라서 `2 vCPU / 4 GiB`는 **초기 Baseline**으로 설정하고 다음 입력 부하를 실제 구현체에 재현하여 확정한다.

```text
127 EPS      평균
257 EPS      p99
1,062 EPS    Peak Burst
```

---

## 7. 가용성 및 장애 처리

StockSpoon에서는 **동일 종목의 현재가 이벤트 처리 순서가 중요**하다.

예:

```text
삼성전자 70,000
        ↓
삼성전자 69,900
```

두 이벤트가 서로 다른 Consumer에서 병렬 실행되면:

```text
69,900 처리 완료
        ↓
70,000 처리 완료
```

처럼 실제 시세 이벤트의 순서와 체결 판단 순서가 달라질 수 있다.

Redis Stream은 Stream 내부 Entry를 추가된 순서대로 제공하지만, Consumer Group에서 여러 Consumer에게 작업을 분배한 뒤 **애플리케이션의 처리 완료 순서까지 보장하는 것은 아니다.**

### 초기 구성

초기에는 **Active 1 + Standby 1** 구조로 운영한다.

```text
ECS Service
REPLICA
desiredCount = 2

EC2 A
└─ Match Engine A (Active)

EC2 B
└─ Match Engine B (Standby)
```

두 Task가 동일 EC2 장애에 함께 영향을 받지 않도록 다음 배치 정책을 적용한다.

- `spread(instanceId)`: Task를 서로 다른 EC2에 최대한 분산
- `distinctInstance`: 두 Task를 반드시 서로 다른 EC2에 배치

Active Match Engine만 Redis Stream의 현재가 이벤트를 처리하고, Standby는 장애 전환을 대기한다.

Active 장애 발생 시:

```text
Active A 장애
      ↓
Leader Lock 해제 / 만료
      ↓
Standby B가 Active 획득
      ↓
Pending Event 회수
      ↓
신규 Event 처리
```

ASG만으로도 EC2 장애 복구는 가능하지만, **Task 장애 시 재실행, `desiredCount` 유지, 배포 및 Task 교체까지 자동화하기 위해 ECS Service로 운영한다.**

> ASG는 **EC2 단위 장애 복구**, ECS는 **Task 단위 장애 복구와 실행 상태 관리**를 담당한다.
>
> ECS는 Active / Standby 역할을 결정하지 않으며, 해당 역할은 애플리케이션의 Leader Election 또는 Lock 로직에서 결정한다.

### 향후 Scale-out

단일 Engine의 처리량을 초과하면 단순 Task 증가가 아니라 **종목 기준 Sharding**을 적용한다.

```text
Shard A
종목 1~100
    ↓
Match Engine A
```

```text
Shard B
종목 101~200
    ↓
Match Engine B
```

- 동일 종목은 항상 동일 Shard로 전달하므로 `symbol → shardId` 매핑을 고정하여 **종목별 Single Writer 구조**를 유지한다.

- 즉 Match Engine의 Scale-out 단위는 단순 Task가 아니라 `Symbol Shard + Shard별 Single Active Consumer`가 된다.

---

## 8. 모니터링 및 확장 판단 기준

Match Engine은 단순 CPU 사용률보다 **현재가 이벤트를 정상적으로 따라잡고 있는지**를 중심으로 판단한다.

주요 지표:

- Match Processing Latency
- Redis Stream Lag
- Pending Age
- CPU / Memory

### 8.1 Match Processing Latency

**측정 구간**: `Current Price Event → ZSET 조회 → 체결 판단 → Redis Atomic Commit`

**초기 목표**:
- p95: **100ms 이하**
- p99: **250ms 이하**

> Google SRE에서는 Latency를 주요 SLI로 사용하고, `99%의 요청이 100ms 이내`와 같은 형태의 SLO 정의 예시를 제시한다.  
StockSpoon은 이를 참고해 초기 내부 SLO를 설정하고, 실제 Load Test 결과로 보정한다. ([Google SRE - Service Level Objectives](https://sre.google/sre-book/service-level-objectives/))

---

### 8.2 Redis Stream Lag

`XINFO GROUPS`의 `lag`를 확인한다.

> Redis `lag`는 **아직 Consumer Group에 전달되지 않은 Stream Entry 수**를 의미하며, Redis 공식 문서에서도 값과 추세를 Consumer 확장 판단에 활용할 수 있다고 설명한다.  
([Redis XINFO GROUPS](https://redis.io/docs/latest/commands/xinfo-groups/))

**정상적인 Burst**: `EPS 급증 → Lag 증가 → Match Engine 처리 → Lag 감소`

반대로 `Input Rate > Processing Rate` 상태로 **Lag가 지속적으로 증가**하면 Match Engine이 입력 속도를 따라가지 못하는 것으로 판단한다.

Metric은 **10초 간격으로 수집**하고, **3회 연속인 30초 동안 Lag가 계속 증가**하면 일시적인 Burst가 아닌 지속적인 처리 지연 가능성이 있다고 본다.

---

### 8.3 Pending Age

Consumer에게 전달됐지만 아직 `XACK`되지 않은 메시지는 PEL(Pending Entries List)에 남는다.

`XPENDING`으로 다음 정보를 확인할 수 있다. ([Redis XPENDING](https://redis.io/docs/latest/commands/xpending/)). 
- Pending 메시지 수
- Consumer
- Idle Time
- Delivery Count

Pending Count 자체보다 **가장 오래 ACK되지 않은 메시지의 시간**을 중요하게 본다.

**초기 기준**: `Oldest Pending Age < 10초`

10초 이상 ACK되지 않은 메시지는 Consumer 장애 또는 처리 실패 후보로 본다.

> Redis는 Pending Age의 고정 권장값을 제공하지 않는다. 다만 Google Pub/Sub의 Acknowledgment Deadline 기본값과 최소값이 **10초**이므로, 정상 처리 중인 메시지를 너무 빨리 재처리하지 않도록 초기 기준을 10초로 설정한다. ([Google Cloud Pub/Sub - Subscription properties](https://docs.cloud.google.com/pubsub/docs/subscription-properties))

---

### 8.4 장애 메시지 회수

Active Consumer 장애 시 Standby Consumer가 `XAUTOCLAIM`으로 Pending 메시지를 회수한다.

**초기 설정**: `min-idle-time = 10000ms`

> `XAUTOCLAIM`은 지정한 `min-idle-time` 이상 Pending 상태인 메시지만 다른 Consumer가 가져올 수 있도록 한다. ([Redis XAUTOCLAIM](https://redis.io/docs/latest/commands/xautoclaim/))

`Match Engine A 장애 → 10초 이상 Pending → Match Engine B XAUTOCLAIM → 재처리`

- `min-idle-time`은 Pending Age 기준과 동일하게 10초로 맞춰, 정상 처리 중인 메시지를 조기에 Claim하는 것을 방지한다.
- Delivery Count가 반복적으로 증가하는 메시지는 별도 실패 처리 및 Alert 대상으로 분류한다.

---

### 8.5 확장 판단

다음 상태가 지속되면 단일 Match Engine의 처리 한계에 접근했다고 판단한다.

- **p95 Match Latency > 100ms**
- **Stream Lag가 30초 이상 지속 증가**
- **Oldest Pending Age ≥ 10초**

추가로 다음 지표를 함께 확인한다.
- CPU
- Memory
- Redis Latency
- SQS Publish Latency

- `CPU ↑ + Match Latency ↑ + Lag ↑` → Application 처리 병목 가능성
- `CPU 정상 + Lag ↑ + Redis Latency ↑` → Redis / Network I/O 병목 가능성

따라서 **CPU 하나만으로 확장 여부를 결정하지 않는다.**

단일 Match Engine의 처리 한계가 확인되면 **Service Auto Scaling으로 Task 수를 단순 증가시키지 않고, 종목 기준 Sharding으로 수평 확장**한다.

```text
Shard A → Match Engine A
Shard B → Match Engine B
```

---

## 9. 체결 정합성 및 장애 대응

Match Engine은 Redis Stream과 SQS Standard의 **at-least-once 전달 특성**을 고려하여, 메시지가 중복 전달되더라도 동일 주문이 중복 체결되지 않도록 설계한다.

전체적인 정합성 구조는 다음과 같다.

```text
Market Data Server
        ↓
Redis Stream
        ↓
Match Engine
        ↓
Redis WAITING Order
        ↓
OrderFilled Event
        ↓
SQS Standard
        ↓
Backend
        ↓
MySQL
```

### 9.1 메시지 재처리

Redis Stream은 Consumer가 처리 완료한 이벤트를 ACK하는 구조를 사용한다.

Consumer 장애 등으로 ACK되지 않은 이벤트는 다시 처리될 수 있으므로, Match Engine은 **현재가 이벤트의 재전달을 허용하는 구조**로 설계한다.

Redis Streams는 Consumer Group과 Pending Entries List를 통해 미처리 메시지를 추적하고 다른 Consumer가 회수할 수 있다.
([근거](https://redis.io/docs/latest/develop/data-types/streams/))

---

### 9.2 체결 이벤트 유실 방지

주문 체결 상태 변경과 `OrderFilled` 이벤트 생성 사이에 장애가 발생하면 다음과 같은 문제가 발생할 수 있다.

```text
주문 체결 완료
      ↓
프로세스 장애
      ↓
OrderFilled Event 유실
```

따라서 **체결 상태 변경과 체결 이벤트 생성 사이의 정합성을 보장하는 구조**를 사용한다.

구체적인 Atomic 처리 및 Outbox 구현 방식은 애플리케이션 상세 설계 단계에서 결정한다.

AWS에서도 데이터 상태 변경과 메시지 발행 사이의 Dual Write 문제를 해결하기 위한 방법으로 Transactional Outbox Pattern을 제시한다.
([근거](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html))

---

### 9.3 SQS 중복 전달 대응

체결 이벤트는 SQS Standard Queue를 통해 Backend로 전달한다.

SQS Standard는 **at-least-once delivery** 방식이므로 동일 메시지가 두 번 이상 전달될 가능성이 있다.

따라서 Backend는 동일 체결 이벤트가 재전달되더라도 결과가 중복 적용되지 않는 **멱등성 처리 구조**를 사용한다.

([근거](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues-at-least-once-delivery.html))

---

### 9.4 MySQL 트랜잭션 보장

Redis는 대기 주문 Matching을 빠르게 처리하기 위한 용도로 사용하고, **최종 주문 상태와 잔고의 Source of Truth는 MySQL**로 유지한다.

```text
Redis
→ Matching을 위한 임시 상태 / Index

MySQL
→ 주문 상태 / 체결 내역 / 보유 자산 / 잔고
```

Backend에서는 주문 상태, 체결 내역, 보유 자산, 잔고 변경을 하나의 Transaction 범위에서 처리하여 일부 데이터만 반영되는 상태를 방지한다.

MySQL의 InnoDB Storage Engine은 Transaction을 지원하며, COMMIT과 ROLLBACK을 통해 여러 데이터 변경을 하나의 작업 단위로 처리할 수 있다.
([근거](https://dev.mysql.com/doc/refman/8.4/en/innodb-autocommit-commit-rollback.html))

---

### 9.5 장애 대응 원칙

| 장애 상황                  | 대응 방향                      |
| ---------------------- | -------------------------- |
| Redis Stream Event 재전달 | Match Engine 중복 체결 방지      |
| Match Engine 장애        | Pending Event 재처리          |
| 체결 후 메시지 발행 실패         | Outbox 기반 재전송              |
| SQS 중복 전달              | Backend 멱등 처리              |
| Backend 처리 중 장애        | MySQL Transaction Rollback |
| Redis 장애               | Redis 복구 후 미처리 Event 재처리   |

즉 StockSpoon은 **Exactly-once 메시지 전달 자체에 의존하지 않고**, 다음 조합으로 최종 정합성을 보장한다.

```text
At-least-once Delivery
        +
Idempotent Processing
        +
Outbox Pattern
        +
Database Transaction
```

Redis Function, Lua Script, Event ID 형식, SQL 조건부 Update와 같은 구체적인 구현 방법은 **애플리케이션 상세 설계 단계에서 결정한다.**
