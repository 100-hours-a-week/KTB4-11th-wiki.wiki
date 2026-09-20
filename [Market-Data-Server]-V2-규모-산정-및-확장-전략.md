## 목차
- [1. 역할](#1-역할)
- [2. 실시간 시세 입력량](#2-실시간-시세-입력량)
- [3. Market Data Server 처리량](#3-market-data-server-처리량)
- [4. 추가 검증 계획](#4-추가-검증-계획)
- [5. Market Data Task 초기 스펙](#5-market-data-task-초기-스펙)
- [6. 가용성 구성](#6-가용성-구성)
- [7. 확장 전략](#7-확장-전략)

---

## 1. 역할

Market Data Server는 **키움증권 WebSocket을 통해 외부 실시간 시세를 수신하고, 서비스 내부에서 사용할 형태로 가공·전달하는 역할**을 담당한다.

* 대상 종목: **200종목 (KOSPI200)**
* 수신 데이터: **현재가 + 호가**
* 대상 종목은 **분기별로 재선정**
* 데이터 제공: **키움증권 API**

```text
키움 WebSocket
      ↓
Market Data Server
      ↓
      ├─ Redis Snapshot (Hash)
      │    └─ 최신 현재가/호가 조회
      │
      ├─ Redis Pub/Sub
      │    └─ 사용자 WebSocket Push
      │
      ├─ Redis Stream       ← 현재가만
      │    └─ Match Engine
      │
      └─ QuestDB
           └─ 현재가 + 호가 History
                └─ AI 분석
```

> Redis Stream은 **Match Engine에만 사용**한다.
>
> * Match Engine은 최신 값 조회보다 **새로운 현재가 이벤트가 도착했다는 사실과 처리 상태**가 중요하므로 Redis Stream을 사용한다.
> * Redis Streams의 Consumer Group은 처리되지 않은 메시지를 Pending 상태로 추적하고, 처리 완료 후 `XACK`할 수 있어 장애 발생 시 재처리 구조를 구성할 수 있다.
> * AI는 과거 현재가·호가 데이터를 분석하는 용도이므로 **시계열 데이터를 저장하는 QuestDB를 조회**하도록 한다. QuestDB는 designated timestamp를 기반으로 시간 범위 조회와 `LATEST ON`, `SAMPLE BY` 등의 시계열 연산을 지원한다.

---

## 2. 실시간 시세 입력량

KOSPI200 200종목의 현재가·호가 데이터를 **키움 WebSocket으로 직접 수신하여 EPS를 측정**하였다.

설계에 사용하는 주요 실측값은 다음과 같다.

| 기준      |        전체 EPS |
| ------- | ------------: |
| 평균      | **약 353 EPS** |
| p99     | **약 634 EPS** |
| 관측 Peak | **1,492 EPS** |

* 평균·p99: 대표 실측 구간 기준
* Peak: 전체 유효 측정 구간에서 확인된 최대값

> 측정 환경, 측정 구간, 현재가·호가별 EPS 및 시간대별 분석은 **[Market Data EPS 실측 문서](https://github.com/100-hours-a-week/KTB4-11th-wiki/wiki/%5BMarket-Data%5D-EPS-%EC%8B%A4%EC%B8%A1-%EB%B0%8F-%EC%8B%9C%EA%B0%84%EB%8C%80%EB%B3%84-%EB%B6%80%ED%95%98-%EC%82%B0%EC%A0%95)** 참고

따라서 이후 처리량 및 서버 스펙 산정에서는 기존 추정치가 아닌 **실제 200종목 수신 결과를 기준값으로 사용**한다.

---

## 3. Market Data Server 처리량

Market Data Server는 수신한 현재가·호가 이벤트를 Redis와 QuestDB로 전달한다.

### 평균 처리량

실측 평균은 다음과 같다.

```text
현재가 P ≈ 127 EPS
호가   O ≈ 226 EPS

P + O
≈ 353 EPS
```

Redis에는 이벤트 종류에 따라 다음 작업이 발생한다.

```text
현재가
→ Snapshot
→ Pub/Sub
→ Stream
= 이벤트당 3회

호가
→ Snapshot
→ Pub/Sub
= 이벤트당 2회
```

따라서 평균 Redis 작업량은:

```text
Redis OPS
= 3P + 2O

= (127 × 3) + (226 × 2)

≈ 833 ops/s
```

### Peak 처리량

전체 측정에서 가장 높은 EPS가 발생한 시점은 다음과 같다.

```text
현재가 = 1,062 EPS
호가   =   430 EPS
전체   = 1,492 EPS
```

해당 시점의 Redis 작업량은:

```text
Redis OPS
= (1,062 × 3) + (430 × 2)

= 4,046 ops/s
```

따라서 현재 실측 기준 Redis 처리량은 다음 범위로 본다.

```text
평균          ≈   833 ops/s
p99           ≈ 1,511 ops/s
관측 Peak     = 4,046 ops/s
```

### QuestDB 적재량

QuestDB에는 현재가와 호가 이벤트 전체를 저장한다.

따라서 적재량은 전체 EPS와 동일하게 본다.

```text
평균      ≈   353 rows/s
p99       ≈   634 rows/s
관측 Peak = 1,492 rows/s
```

실측된 JSON 직렬화 데이터량의 최대값은 약 **1.85 MB/s**였다.

> `event_bytes`는 애플리케이션에서 JSON으로 직렬화한 데이터 크기이므로 TCP/IP 및 WebSocket 헤더까지 포함한 실제 Network Wire Size와는 다르다.

---

## 4. 추가 검증 계획

현재 200종목에 대한 실제 EPS를 확보했으므로, 이후에는 **EPS 자체를 다시 추정하는 것이 아니라 서버가 해당 부하를 안정적으로 처리할 수 있는지 검증**한다.

추가 확인 항목:

* **09:00~10:00 개장 직후 EPS 추가 측정**
* Market Data Task CPU 사용률
* Memory 사용률
* Network In/Out
* Redis 처리 지연
* QuestDB 적재 지연
* 이벤트 수신 → Redis/QuestDB 전달까지의 처리 지연

특히 현재 측정에서는 **1,492 EPS의 순간 Peak**가 확인되었으므로, Load Test에서는 최소 해당 수준의 이벤트를 재현하여 처리 지연과 자원 사용량을 확인한다.

09:00~10:00 추가 실측에서 더 높은 Peak가 확인될 경우 해당 값을 기준으로 다시 보정한다.

---

## 5. Market Data Task 초기 스펙

* **Task:** `2 vCPU / 4 GiB`
* **평균 입력량:** 약 `353 EPS`
* **p99:** 약 `634 EPS`
* **관측 Peak:** `1,492 EPS`
* **Peak Redis 작업량:** 약 `4,046 ops/s`
* **관측 최대 JSON 데이터량:** 약 `1.85 MB/s`

주요 처리 흐름:

```text
WebSocket 수신
      ↓
파싱 / 정규화
      ↓
├─ Redis Snapshot
├─ Redis Pub/Sub
├─ Redis Stream
└─ QuestDB
```

### 선정 근거

초기 Task 크기는 **2 vCPU / 4 GiB**로 설정한다.

WSO2의 공식 WebSocket 성능 테스트에서는 **AWS c5.large(2 vCPU / 4 GiB)** 환경의 WSO2 API Manager를 사용하여 WebSocket 부하 테스트를 수행하였다.

테스트에서는 `500 bytes` 메시지를 사용하고, 최대 `1,000`개의 동시 WebSocket 연결과 연결당 최대 `10 events/s` 조건을 시험하였다.

| 항목           | WSO2 Benchmark           | StockSpoon                 |
| ------------ | ------------------------ | -------------------------- |
| CPU / Memory | 2 vCPU / 4 GiB           | **2 vCPU / 4 GiB**         |
| Protocol     | WebSocket                | WebSocket                  |
| 주요 처리        | WebSocket Gateway + Echo | 시세 수신·가공 + Redis + QuestDB |
| 입력 기준        | 동시 연결 및 event rate 기반    | **실측 Peak 1,492 EPS**      |

다만 WSO2 테스트와 StockSpoon의 처리 구조는 동일하지 않다.

WSO2 테스트는 WebSocket 메시지를 Backend로 전달하고 응답하는 Gateway 시나리오인 반면, StockSpoon은 이벤트 수신 후 **파싱·정규화와 Redis/QuestDB 쓰기 작업까지 수행**한다.

따라서 해당 벤치마크는 **2 vCPU / 4 GiB라는 초기 리소스 크기를 선정하기 위한 참고자료**로 사용하고, 실제 처리 가능 EPS를 직접적으로 증명하는 자료로 사용하지 않는다.

최종 Task 스펙은 **실측 Peak 1,492 EPS 이상의 부하를 재현한 Load Test**에서 CPU·Memory·처리 지연을 확인한 뒤 확정한다.

---

## 6. 가용성 구성

Market Data Server는 서버 장애로 인한 시세 수신 중단을 줄이기 위해 **2개의 Task를 유지**한다.

```text
Task A: Active
Task B: Standby
```

초기 구성:

```text
ECS Service
desiredCount = 2

EC2 A
└─ Market Data Task A (Active)

EC2 B
└─ Market Data Task B (Standby)
```

ECS Service의 `desiredCount=2`는 지정한 수의 Task가 계속 실행되도록 유지한다.

또한 EC2 기반 ECS에서는 `distinctInstance` Placement Constraint를 적용하여 동일 Task Group의 Task를 **서로 다른 EC2 Container Instance에 배치**할 수 있다.

이를 통해 하나의 EC2에 장애가 발생하더라도 두 Market Data Task가 동시에 종료되는 것을 방지한다.

```text
Task A
  ↓
Active
  ↓
키움 WebSocket 구독
  ↓
시세 처리


Task B
  ↓
Standby
```

Active Task 장애 발생 시:

```text
Task A 장애
      ↓
Leader Lock 해제 / 만료
      ↓
Task B가 Active 획득
      ↓
키움 WebSocket 연결
      ↓
시세 수신 재개
```

두 Task를 동시에 Active로 운영하면 동일 시세가 Redis와 QuestDB에 **중복 처리될 수 있으므로 초기에는 Active-Standby 구조**를 사용한다.

다만 ECS 자체에는 특정 Task를 Active 또는 Standby로 지정하는 기능이 없다.

따라서 애플리케이션에서 **Leader Election을 구현하여 한 Task만 키움 WebSocket을 구독**하도록 한다.

> ECS는 **Task 개수 유지 및 장애 Task 재실행**을 담당하고, Active / Standby 결정과 장애 전환은 애플리케이션의 Leader Election이 담당한다.

---

## 7. 확장 전략

초기에는 KOSPI200 **200종목을 하나의 Active Task가 모두 처리**하고, 장애 대응을 위한 Standby Task를 하나 둔다.

```text
200종목

Active Task 1
+
Standby Task 1
```

즉 초기 Market Data Service는:

```text
desiredCount = 2

Active  = 1
Standby = 1
```

로 고정한다.

### ECS Service Auto Scaling을 바로 적용하지 않는 이유

ECS Service Auto Scaling은 CloudWatch Metric 등을 기준으로 Service의 **desired Task Count를 증가 또는 감소**시키는 방식이다.

하지만 현재 구조에서는 Leader Lock을 획득한 **Active Task 하나만 실제 키움 WebSocket을 수신**한다.

따라서:

```text
Task 2개
→ Active 1 + Standby 1

Task 3개
→ Active 1 + Standby 2

Task 4개
→ Active 1 + Standby 3
```

처럼 Task 수만 증가시키더라도 **실제 시세 처리량은 증가하지 않는다.**

따라서 초기에는 ECS Service Auto Scaling을 적용하기보다 `desiredCount=2`를 유지하고, Active Task의 다음 지표를 모니터링한다.

* CPU
* Memory
* Network
* Event 처리 지연
* Redis 처리 지연
* QuestDB 적재 지연

단일 Active Task의 처리 한계에 가까워질 경우 우선 **Task Scale-up**을 검토한다.

### Sharding을 통한 Scale-out

향후 종목 수 또는 EPS가 증가하여 단일 Task의 처리 한계를 넘을 경우에는 단순 Task 증가가 아니라 **구독 종목을 여러 Active Task에 분배하는 Sharding 구조**로 확장한다.

```text
초기

KOSPI200 200종목
        ↓
Active A
+
Standby A
```

확장 후:

```text
Shard A
1~100 종목
→ Active A + Standby A

Shard B
101~200 종목
→ Active B + Standby B
```

각 Shard는 자신에게 할당된 종목만 키움 WebSocket에서 구독한다.

따라서 Market Data Server의 Scale-out은:

```text
Task 수 증가
```

가 아니라

```text
구독 종목 Sharding
+
Shard별 Active / Standby 구성
```

방식으로 수행한다.

즉, **초기에는 Active 1 + Standby 1로 단순하게 운영하고, 단일 Active Task의 실제 처리 한계가 확인된 이후 Sharding 구조로 확장**한다.
