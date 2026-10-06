V1에서는 하나의 EC2에 Frontend / Backend / Database / Nginx가 함께 실행되어
특정 기능의 부하 증가나 장애가 다른 기능에 영향을 줄 수 있었고,
각 기능을 독립적으로 확장하기 어려웠다.

V2에서는 **부하 특성, 확장 방식, 장애 영향 범위가 다른 기능을 기준으로 서버를 분리**하였다.

| 서버 | 분리 기준 |
| --- | --- |
| **Backend Server** | REST API 중심으로 요청량에 따라 일반적인 Scale-out이 가능한 영역 |
| **Socket Server** | 장시간 WebSocket Connection을 유지하며 연결 수를 기준으로 확장해야 하는 영역 |
| **Market Data Server** | 외부 시세를 지속 수신하며 동일 종목 중복 수신을 방지해야 하는 영역 |
| **Match Engine** | 주문 체결 순서와 정합성이 중요해 일반적인 Consumer Scale-out이 어려운 영역 |

각 서버는 부하 특성과 확장 정책을 독립적으로 관리하기 위해 전용 ASG + Capacity Provider를 사용한다.

| 서버 | 초기 구성 | ECS 배치 정책 | 확장 전략 |
| --- | --- | --- | --- |
| **Backend** | Task `1 vCPU / 1 GiB`| REPLICA + spread(instanceId) | Scheduled Scaling + CPU 60% Target Tracking |
| **Socket** | Task `2 vCPU / 4 GiB`=|  REPLICA + spread(instanceId) | Connection 기반 Scale-out |
| **Market Data** | Task `미정`, Active 1 + Standby 1 | REPLICA + spread(instanceId) + distinctInstance | 초기 고정 운영, 필요 시 종목 Sharding 기반 수동 확장 |
| **Match Engine** | Task `미정`, Active 1 + Standby 1 | REPLICA + spread(instanceId) + distinctInstance | 초기 고정 운영, 필요 시 종목 Sharding 기반 수동 확장 |

#### Market Data / Match Engine

Market Data와 Match Engine은 단순히 Task 수를 늘리는 것만으로 처리 Capacity가 증가하지 않고, 동일 종목의 중복 수신·중복 처리 및 순서 보장 문제가 발생할 수 있으므로 **Service Auto Scaling은 적용하지 않는다.**

* 두 서버 모두 **종목 단위 Sharding**을 기준으로 수평 확장한다.

  * Market Data: Task별로 **구독할 종목**을 분리
  * Match Engine: Task별로 **처리할 종목**을 분리

* EC2 장애 복구는 ASG만으로도 가능하지만, 애플리케이션 Task 장애 발생 시 재실행, `desiredCount` 유지, 배포 및 Task 교체까지 자동화하기 위해 **ECS Service로 운영한다.**
* 초기에는 각각 **Active 1 + Standby 1**로 운영한다.
  * Active와 Standby가 동일 EC2 장애에 함께 영향을 받지 않도록 `spread(instanceId)`와 `distinctInstance`를 적용하여 **반드시 서로 다른 EC2에 배치**한다.
  * ECS는 두 Task의 실행 상태를 유지하며, 실제 Active / Standby 역할 결정은 애플리케이션 단에서 처리한다.


### Task 사양 선정 근거

#### 1. Backend

- **현재 요구 부하**
    - 설계 Peak: 약 **80 RPS**
- **벤치마크 스펙**
    - Spring Boot 4.0.3 + Java 25
    - Application Container: **1 CPU / 512 MiB**
    - DB: 별도 AWS RDS PostgreSQL
    - Load Generator: 별도 EC2
    - 50 VU, 10분 혼합 CRUD 부하
    - 결과: **434 RPS / p99 110ms / Error 0**
    - JVM Peak RSS: 약 **390 ~ 420 MiB**
- **벤치마크 선정 이유**
    - **StockSpoon과 유사점:**
        - Spring Boot + Java 기반 애플리케이션이며, DB와 Load Generator가 애플리케이션 서버와 분리되어 있다.
        - 단순 Hello World를 날리는 부하가 아니라 실제 **CRUD 요청과 DB I/O를 포함한 부하 테스트**라는 점에서 Backend workload와 유사하다.
    - **StockSpoon과 차이점:**
        - StockSpoon은 주문·잔고·Redis·SQS 등 추가 로직이 존재
            
            → Benchmark의 최대 RPS를 StockSpoon에 직접 적용할 수는 없다.
            
- **결정 사양**
    - **`1 vCPU / 1 GiB`**
- **결정 근거**
    - CPU는 `1 CPU` 환경에서 약 **434 RPS**를 처리한 Benchmark를 참고하여 **1 vCPU**로 선정한다.
    - 현재 일부 기능이 구현된 StockSpoon Backend의 메모리 사용량이 약 **509 MB**로 측정되어, 기능 추가에 따른 증가 여유를 고려해 **1 GiB**를 초기 Memory로 설정한다.
- **추후 검증**
    - V2에서 Backend를 독립적으로 분리한 후 실제 workload를 재현하여 CPU·Memory를 다시 측정한다.
    - Load Test에서 확인한 Peak CPU / Memory를 기준으로 Headroom을 적용하여 최종 Task 사양을 재산정한다.

---

#### 2. Socket Server

- **현재 요구 부하**
    - 동시 연결: 약 **451 Connections**
    - Outbound: 약 **1,756 frame/s**
    - Payload: **150B ~ 1KB**
    - Application Network Out: 약 **0.68 MB/s**
- **벤치마크 스펙**
    - WSO2 공식 WebSocket Performance Test
    - AWS `c5.large`: **2 vCPU / 4 GiB**
    - Payload: **500B**
    - 동시 연결: **400 Connections**
    - 연결당 **5 events/s**
    - 총 **2,000 msg/s**
    - Failed Connection **0 / Error 0%**
- **벤치마크 선정 이유**
    - **StockSpoon과 유사점:**
        - StockSpoon의 **451 Connections / 1,756 frame/s**와 Benchmark의 **400 Connections / 2,000 msg/s**가 유사하다.
        - Payload 역시 StockSpoon의 `150B ~ 1KB` 범위 안에 Benchmark의 **500B**가 포함
    - **StockSpoon과 차이점:**
        - 다만 WSO2는 API Gateway이고, StockSpoon은 Redis 데이터를 구독하여 사용자별로 Fan-out하는 전용 Socket Server이므로 실제 처리 로직은 다르다.
        - 또한 Benchmark는 단기 테스트이므로 장시간 Connection 유지에 따른 Memory·GC 특성까지 검증한 것은 아니다.
- **결정 사양**
    - **`2 vCPU / 4 GiB`**
- **결정 근거**
    - StockSpoon의 예상 WebSocket 부하와 유사한 조건을 `2 vCPU / 4 GiB` 환경에서 오류 없이 처리한 공개 Benchmark를 초기 기준으로 사용한다.
    - 해당 수치를 StockSpoon의 최대 처리량으로 직접 환산하지 않고 **초기 Task 사양 선정 근거**로만 사용한다.
- **추후 검증**
    - V2에서 Socket Server를 독립적으로 분리한 후 실제 **WebSocket Connection + Redis Pub/Sub + Fan-out + 장시간 Connection**을 포함한 Load Test를 수행한다.
    - Task당 안정적으로 처리 가능한 Connection 수와 frame/s를 측정하고, Peak CPU·Memory에 Headroom을 적용하여 최종 Task 사양을 재산정한다.

### ASG 구성


서버 | ECS 정책
-- | --
Backend | Auto Scaling O
Socket | Connection 기반 Auto Scaling O
Market Data | Active 1 + Standby 1, Auto Scaling X
Match Engine | Active 1 + Standby 1, Auto Scaling X


`[ECS Cluster 구조]`
```
[ECS Cluster 구조]

Service ASG
├─ EC2-A
│  ├─ Backend A
│  └─ Socket A
└─ EC2-B
   ├─ Backend B
   └─ Socket B

Worker ASG
├─ EC2-C
│  ├─ Market Data A
│  └─ Match Engine A
└─ EC2-D
   ├─ Market Data B
   └─ Match Engine B
```
### 구성 방식

1. **Service ASG — Backend + Socket 공유**
    - Backend와 Socket은 각각 **독립된 ECS Service**로 운영하지만 동일한 ASG의 EC2 Capacity를 공유
    - AWS ECS의 Placement Strategy `spread`로 지정 → 동일 Service의 Task가 여러 EC2에 최대한 분산
    - Backend와 Socket의 Task Scaling은 각각 독립적으로 수행하지만, EC2 내 Capacity가 부족해지면 ASG를 확장
2. **Worker ASG — Market Data + Match Engine 공유**
    - Market Data와 Match Engine은 동일한 구조(**Active 1 + Standby 1**)를 가지며, 동일한 확장 방식 (종목 Sharding)을 가진다.
    - 각 Service에 placement constraint `distinctInstance`를 적용하여 **같은 Service의 Active/Standby 후보가 동일 EC2에 배치되지 않도록 강제**한다.

### 한계점 / 해결 방법

1. **Service ASG의 장애 및 Scale-in Lifecycle 공유**
    - **한계1:** 하나의 EC2가 장애 나면
        
        → 해당 EC2에서 실행 중인 Backend와 Socket Task가 동시에 영향을 받는 Correlated Failure가 발생 가능
        
    - **한계2:** Socket은 Long-lived Connection을 유지하므로 Backend보다 Drain 시간이 길다
        
        → 동일 ASG를 사용하는 경우 Socket 때문에 EC2 Scale-in이 지연
        
    - **완화하기 위한 방법:**
        - 각 Service에 `spread(instanceId)`를 적용하여서 최대한 나눠서 배치 (반드시 1개만 배치가 아니라 best effort)
        - AWS Managed Draining를 사용하여 EC2 종료 전에 ECS가 실행 중인 Task를 Graceful Drain하도록 지원
    - **추후 확장 방법:** Socket 연결 규모가 증가
        
        → 독립적인 Scale-in / Draining 정책이 필요 시 Socket 전용 ASG로 분리
        
2. **Worker ASG의 Correlated Failure**
    - **한계1:** Market Data와 Match Engine이 동일 EC2를 공유하기 때문에 EC2 한 대가 장애 나면 **두 서비스의 Task 하나씩이 동시에 종료될 수 있다**
    - **완화하기 위한 방법:**
        
        각 Service에 `distinctInstance`를 적용(서로 다른 EC2에 배치)하여 최소한 **동일 Service의 Active/Standby가 동시에 손실되는 상황은 방지**
        
    - **추후 확장 방법:**
        
        장애 격리 수준이 더 중요→ Market Data와 Match Engine을 각각 별도 ASG로 분리한다.
        

### EC2 사양 선정

EC2 사양은 **Task 스펙에 딱 맞추지 않고**, 각 ASG에서 평상시 한 EC2에 배치할 기준 Task 조합(Packing)을 먼저 정의한 뒤 선정합니다.

1. **Task 스펙 확정**
    - Backend / Socket은 벤치마크 및 실측값을 기준으로 초기 Task 스펙을 선정한다.
    - Market Data / Match Engine은 현재 임시값을 사용하고, 실제 EPS 및 Matching workload를 재현한 Load Test 후 확정한다.
2. **EC2 한 대가 평상시에 수용해야 하는 기준 Task 조합 정의**
    - Service ASG: `Backend 1 + Socket 1`
    - Worker ASG: `Market Data 1 + Match Engine 1`
3. **20% Headroom을 적용하여 최소 EC2 Capacity 계산**
    - AWS는 Auto Scaling 지연에 대비해 Spare Capacity 확보를 권장한다. 이를 참고해 **EC2 사양 산정 시 20% Headroom**을 적용한다. ([근거](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/capacity-cluster-speed-up-ec2.html?utm_source=chatgpt.com))

#### 현재 Task 스펙 기준 예시

Service ASG
```
Backend   1 vCPU / 1 GiB
Socket    2 vCPU / 4 GiB
────────────────────────
Task 합계 3 vCPU / 5 GiB

20% Headroom 적용

CPU    = 3 ÷ 0.8 = 3.75 vCPU
Memory = 5 ÷ 0.8 = 6.25 GiB

→ 최소 3.75 vCPU / 6.25 GiB 이상의 Capacity 필요
→ 이를 만족하는 실제 EC2 Instance Type 선정
```

#### Worker ASG

추후 Market Data와 Match Engine의 Load Test 결과가 확정되면 동일한 방식으로 다시 계산해야합니다.

```
Market Data   X vCPU / Y GiB
Match Engine  A vCPU / B GiB
────────────────────────────
Task 합계     X+A vCPU / Y+B GiB

필요 CPU    = (X+A) ÷ 0.8
필요 Memory = (Y+B) ÷ 0.8

→ 조건을 만족하는 EC2 Instance Type 선정
```