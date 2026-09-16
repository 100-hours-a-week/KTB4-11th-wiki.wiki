## 목차

* [[1. 백엔드 서버 분리 및 확장 방향 결정](https://chatgpt.com/c/6aaa2d1a-5724-83ee-9373-831df8d75117#1-%EB%B0%B1%EC%97%94%EB%93%9C-%EC%84%9C%EB%B2%84-%EB%B6%84%EB%A6%AC-%EB%B0%8F-%ED%99%95%EC%9E%A5-%EB%B0%A9%ED%96%A5-%EA%B2%B0%EC%A0%95)](#1-백엔드-서버-분리-및-확장-방향-결정)
* [[2. ECS on EC2를 이용한 오케스트레이션](https://chatgpt.com/c/6aaa2d1a-5724-83ee-9373-831df8d75117#2-ecs-on-ec2%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EC%98%A4%EC%BC%80%EC%8A%A4%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%85%98)](#2-ecs-on-ec2를-이용한-오케스트레이션)
* [[3. ECS 기반 확장 운영 설계](https://chatgpt.com/c/6aaa2d1a-5724-83ee-9373-831df8d75117#3-ecs-%EA%B8%B0%EB%B0%98-%ED%99%95%EC%9E%A5-%EC%9A%B4%EC%98%81-%EC%84%A4%EA%B3%84)](#3-ecs-기반-확장-운영-설계)

  * [[3.1 Backend Service Scaling](https://chatgpt.com/c/6aaa2d1a-5724-83ee-9373-831df8d75117#31-backend-service-scaling)](#31-backend-service-scaling)
  * [[3.2 WebSocket Service Scaling](https://chatgpt.com/c/6aaa2d1a-5724-83ee-9373-831df8d75117#32-websocket-service-scaling)](#32-websocket-service-scaling)
  * [[3.3 Matching Engine Service Scaling](https://chatgpt.com/c/6aaa2d1a-5724-83ee-9373-831df8d75117#33-matching-engine-service-scaling)](#33-matching-engine-service-scaling)
* [[4. 설계 초안](https://chatgpt.com/c/6aaa2d1a-5724-83ee-9373-831df8d75117#4-%EC%84%A4%EA%B3%84-%EC%B4%88%EC%95%88)](#4-설계-초안)

  * [[4.1 각 기술 선택 근거](https://chatgpt.com/c/6aaa2d1a-5724-83ee-9373-831df8d75117#41-%EA%B0%81-%EA%B8%B0%EC%88%A0-%EC%84%A0%ED%83%9D-%EA%B7%BC%EA%B1%B0)](#41-각-기술-선택-근거)

    * [[화면용 실시간 현재가 전달 — Redis Pub/Sub](https://chatgpt.com/c/6aaa2d1a-5724-83ee-9373-831df8d75117#1-%ED%99%94%EB%A9%B4%EC%9A%A9-%EC%8B%A4%EC%8B%9C%EA%B0%84-%ED%98%84%EC%9E%AC%EA%B0%80-%EC%A0%84%EB%8B%AC--redis-pubsub)](#1-화면용-실시간-현재가-전달--redis-pubsub)
    * [[체결 판단용 현재가 전달 — Redis Streams](https://chatgpt.com/c/6aaa2d1a-5724-83ee-9373-831df8d75117#2-%EC%B2%B4%EA%B2%B0-%ED%8C%90%EB%8B%A8%EC%9A%A9-%ED%98%84%EC%9E%AC%EA%B0%80-%EC%A0%84%EB%8B%AC--redis-streams)](#2-체결-판단용-현재가-전달--redis-streams)
    * [[주문 생성 / 체결 이벤트 전달 — Amazon SQS](https://chatgpt.com/c/6aaa2d1a-5724-83ee-9373-831df8d75117#3-%EC%A3%BC%EB%AC%B8-%EC%83%9D%EC%84%B1--%EC%B2%B4%EA%B2%B0-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EC%A0%84%EB%8B%AC--amazon-sqs)](#3-주문-생성--체결-이벤트-전달--amazon-sqs)
    * [[체결 대기 주문 조회 — Redis Sorted Set](https://chatgpt.com/c/6aaa2d1a-5724-83ee-9373-831df8d75117#4-%EC%B2%B4%EA%B2%B0-%EB%8C%80%EA%B8%B0-%EC%A3%BC%EB%AC%B8-%EC%A1%B0%ED%9A%8C--redis-sorted-set)](#4-체결-대기-주문-조회--redis-sorted-set)
    * [[체결 알림 실시간 전달 — Redis Pub/Sub](https://chatgpt.com/c/6aaa2d1a-5724-83ee-9373-831df8d75117#5-%EC%B2%B4%EA%B2%B0-%EC%95%8C%EB%A6%BC-%EC%8B%A4%EC%8B%9C%EA%B0%84-%EC%A0%84%EB%8B%AC--redis-pubsub)](#5-체결-알림-실시간-전달--redis-pubsub)
  * [[4.2 주문 처리 방식](https://chatgpt.com/c/6aaa2d1a-5724-83ee-9373-831df8d75117#42-%EC%A3%BC%EB%AC%B8-%EC%B2%98%EB%A6%AC-%EB%B0%A9%EC%8B%9D)](#42-주문-처리-방식)
  * [[4.3 개인 알림 전달 방식](https://chatgpt.com/c/6aaa2d1a-5724-83ee-9373-831df8d75117#43-%EA%B0%9C%EC%9D%B8-%EC%95%8C%EB%A6%BC-%EC%A0%84%EB%8B%AC-%EB%B0%A9%EC%8B%9D)](#43-개인-알림-전달-방식)

    * [[Broadcast 비용 측정](https://chatgpt.com/c/6aaa2d1a-5724-83ee-9373-831df8d75117#broadcast-%EB%B9%84%EC%9A%A9-%EC%B8%A1%EC%A0%95)](#broadcast-비용-측정)

---


## 1. 백엔드 서버 분리 및 확장 방향 결정

### V1 구조

* 하나의 EC2에서 `Nginx + Next.js + Spring Boot + PostgreSQL`을 함께 실행

### V1 구조의 한계

* 사용자 증가에 따라 Spring과 PostgreSQL이 동일한 EC2의 CPU / Memory를 공유하므로 서로 자원 영향을 받을 수 있다.
* Backend만 별도로 자원을 확장하기 어렵다.

### V2 구조

* Spring Backend를 별도의 서버로 분리한다.
* Backend를 독립적으로 Scale-Out할 수 있는 구조로 변경한다.

### Scale-Out을 선택한 이유

* Scale-Up만 적용하면 하나의 서버가 모든 요청을 처리하는 단일 장애점(SPOF)이 유지된다.
* 서버 사양을 계속 높이는 방식에는 확장 한계가 존재한다.
* V2에서는 주문, 실시간 시세 등 서버 장애가 사용자 기능에 직접 영향을 주는 기능이 추가된다.

따라서 여러 Backend 서버가 요청을 분산 처리하도록 구성하여 **장애 영향을 분산하고 가용성을 높이는 방향**을 선택한다.

---

## 2. ECS on EC2를 이용한 오케스트레이션

### StockSpoon 트래픽 특성

* 주식 서비스 특성상 장 운영 시간, 특히 개장 직후에는 요청이 집중될 수 있다.
* 반대로 장 마감 이후에는 요청량이 크게 감소한다.
* 따라서 Peak 기준으로 항상 동일한 서버 수를 유지하기보다 **트래픽 변화에 따라 Backend 실행 자원을 자동으로 증감할 수 있는 구조**가 필요하다.

### 기술 선택: ECS on EC2

* 현재 인프라가 AWS에 구성되어 있고, 핵심 요구사항이 Container와 EC2 Capacity를 함께 자동으로 증감하는 것이므로 `ECS on EC2 + ASG Capacity Provider`를 선택한다.
* ECS는 Task 배치와 Service의 Desired Count를 관리한다.
* Capacity Provider를 통해 ASG와 연동하여 Task가 실행될 EC2 Capacity까지 확장할 수 있다.

### 검토했지만 선택하지 않은 기술

#### 1. Docker + ASG 직접 구성

기존 Docker를 그대로 사용할 수 있다는 장점이 있다.

하지만 ASG는 EC2의 생성·제거를 담당할 뿐 Container Orchestration에는 관여하지 않는다.

따라서 다음 기능을 별도로 구현·운영해야 한다.

* Container 배치
* 장애 Container 복구
* Desired Count 관리
* EC2와 Container Capacity 연계

→ Container Orchestration 기능을 별도로 구현·운영해야 하므로 제외한다.

#### 2. Docker Swarm

기본적인 Container Orchestration 기능을 제공한다.

하지만 EC2 Capacity 자동 증감을 위해서는 AWS ASG와 별도의 연동이 필요하다.

반면 ECS는 Capacity Provider를 통해 Task의 Capacity 요구와 ASG의 EC2 증감을 연계할 수 있다.

→ 현재 AWS 환경에서는 ECS가 더 적합하다고 판단한다.

#### 3. Kubernetes / EKS

현재 필요한 핵심 기능은 다음과 같다.

* Backend Task 자동 증감
* 장애 Task 복구
* EC2 Capacity 자동 증감

위 요구사항은 `ECS + ASG` 조합으로 충분히 충족 가능하다.

→ 현재 단계에서는 운영 복잡도가 큰 Kubernetes / EKS를 도입하지 않기로 판단한다.

---

## 3. ECS 기반 확장 운영 설계

Backend, WebSocket Server, Matching Engine은 **처리하는 작업과 부하가 증가하는 기준이 서로 다르다.**

따라서 각각을 별도의 ECS Service로 구성하여 **독립적으로 Scale-Out / Scale-In**할 수 있도록 한다.

* **Backend**

  * HTTP 요청량 증가에 따라 부하 증가
* **WebSocket Server**

  * 동시 연결 수와 실시간 메시지 처리량에 따라 부하 증가
* **Matching Engine**

  * 주문량과 체결 판단 이벤트 처리량에 따라 부하 증가

### Scale-Out 시 고려 사항

* Scale-Out 판단 후 새로운 Task가 실제 요청을 처리하기까지 시간이 존재한다.
* EC2 Capacity까지 부족한 경우 다음 과정이 추가된다.

```text
EC2 생성
→ ECS Cluster 등록
→ Container Image Pull
→ ECS Task 실행
→ 요청 처리 시작
```

따라서 Scale-Out 속도보다 요청 증가가 빠르면 기존 Backend Task가 먼저 과부하될 수 있다.

Spare Capacity와 `targetCapacity`를 어느 정도 확보할지는 부하 테스트를 통해 결정할 예정이다.

### EC2 Capacity Scaling

* 각 ECS Service는 독립적으로 Task 수를 증가시킨다.
* 하지만 실제 Task가 실행되기 위해서는 EC2 Capacity가 필요하다.
* 기존 EC2의 CPU / Memory가 부족하면 Capacity Provider가 ASG와 연계하여 EC2 Capacity를 증가시킨다.

---

### 3.1 Backend Service Scaling

Backend는 로그인, 종목 조회, 주문 접수 등 HTTP API 요청을 처리한다.

#### Scale-Out 전략

* 장 시작처럼 예상 가능한 트래픽 증가

  * **Scheduled Scaling**
* 뉴스 등 예상하기 어려운 트래픽 증가

  * **Target Tracking**

---

### 3.2 WebSocket Service Scaling

WebSocket Server는 HTTP Backend와 달리 **한 번 생성된 Connection을 장시간 유지**한다.

따라서 단순 요청 수보다는 다음 지표를 중심으로 Scaling 기준을 결정한다.

* 현재 Connection 수
* 메시지 처리량
* CPU / Memory 사용량
* Network 사용량

#### Scale-Out 시 Connection 불균형

새로운 WebSocket Task가 추가되더라도 기존 Connection이 신규 Task로 자동 이동하지는 않는다.

따라서 Scale-Out 직후에는 Task별 Connection 수가 불균형해질 수 있다.

부하 테스트를 통해 다음 내용을 결정한다.

* Task별 Connection 수를 Custom Metric으로 관리할지 여부
* Task 하나가 안정적으로 유지할 수 있는 최대 Connection 수
* Connection 수뿐 아니라 Message/sec 증가에 따른 처리 한계

#### Scale-In 시 기존 Connection 처리

Scale-In 대상 Task와 연결된 WebSocket Connection을 다른 Task로 직접 이전할 수는 없다.

따라서 Client의 재연결이 필요하다.

많은 Client가 동시에 재접속하는 `Reconnect Storm`이 발생할 수 있으므로 추가적인 Scale-In 정책을 고려해야 한다.

---

### 3.3 Matching Engine Service Scaling

Matching Engine은 HTTP 요청이나 WebSocket Connection 수가 아니라 **주문 및 시세 이벤트 처리량**에 따라 부하가 증가한다.

Matching Engine은 일반적인 Worker와 달리 다음 요소가 중요하다.

* 주문 처리 순서
* 중복 체결 방지
* 장애 발생 시 이벤트 재처리

#### 주문 분배

* `OrderCreated Queue`는 SQS FIFO를 사용한다.
* `MessageGroupId = symbol`로 설정한다.
* 동일 종목 주문은 순차 처리한다.
* 서로 다른 종목 주문은 병렬 처리한다.

#### 중복 체결 방지

여러 Matching Engine이 동일 주문을 동시에 처리하지 않도록 체결 대상 주문을 Redis Sorted Set에서 원자적으로 조회·제거하여 한 Task만 가져가도록 처리한다.

#### 현재가 이벤트 재처리

Redis Streams Consumer Group을 사용한다.

* 성공 시 `XACK`
* 처리 완료된 메시지는 Pending 목록에서 제거
* Task 장애 시 Pending 메시지를 다른 Consumer가 재처리

#### 반복 실패 처리

* **SQS**

  * 재시도 횟수 초과 시 DLQ(Dead Letter Queue)로 이동
* **Redis Streams**

  * 반복 실패 이벤트를 별도의 Error Stream으로 분리하여 처리

---

## 4. 설계 초안

> 아키텍처 이미지 첨부 예정

---

## 4.1 각 기술 선택 근거

### 1. 화면용 실시간 현재가 전달 — Redis Pub/Sub

* **선정 기술:** Redis Pub/Sub
* **사용 위치:** `Market Data Service → Redis Pub/Sub → WebSocket Server`

화면에 보여주는 현재가는 **"최신값인가?"**가 가장 중요하며, 이전 Tick을 반드시 재처리할 필요는 없다.

특정 Tick을 놓치더라도 다음 시세가 도착하면 화면은 최신 상태로 복구할 수 있다.

또한 화면용 시세 전달 경로와 실제 체결 판단 경로를 분리한다.

체결 판단에 필요한 현재가는 Redis Streams를 통해 별도로 전달한다.

따라서 화면용 Redis Pub/Sub 메시지 일부가 유실되더라도 주문 체결 정합성에는 직접적인 영향을 주지 않는다.

#### 선정 이유

* 화면에 표시하기 위한 현재가는 최신 시세를 빠르게 전달하는 것이 중요하다.
* Redis Pub/Sub은 별도의 메시지 저장 과정 없이 구독 중인 여러 WebSocket 서버에 즉시 Fan-Out할 수 있다.
* Pub/Sub은 `at-most-once` 방식으로 동작하므로 메시지 저장이나 재전달이 필요 없는 실시간 방송에 적합하다.

#### 고려한 대안 및 선택하지 않은 이유

* **SQS**

  * Consumer가 Polling 방식으로 메시지를 가져간다.
  * Queue의 메시지를 Consumer가 분담해서 처리하는 구조이므로 여러 WebSocket 서버에 동일 데이터를 동시에 전달하는 구조와 맞지 않는다.

* **Kafka**

  * 현재 요구사항은 실시간으로 최신 시세를 빠르게 전달하는 것이다.
  * 화면용 현재가에 장기간 저장이나 Replay 기능이 필요하지 않으므로 제외한다.

* **Redis Streams**

  * 화면용 시세에서는 메시지 저장, ACK, 재처리 기능이 필요하지 않으므로 제외한다.

---

### 2. 체결 판단용 현재가 전달 — Redis Streams

* **선정 기술:** Redis Streams
* **사용 위치:** `Market Data Service → Redis Streams → Matching Engine`

#### 선정 이유

* 체결 엔진이 사용하는 현재가는 한 이벤트를 놓치면 실제 체결 판단 누락으로 이어질 수 있다.
* 현재가는 연속적으로 발생하는 시계열 이벤트다.
* 처리 위치를 추적하고 장애 발생 시 미처리 이벤트부터 이어서 소비할 필요가 있다.
* Consumer Group과 Pending Entry를 이용하여 처리 상태를 관리할 수 있다.

#### 고려한 대안 및 선택하지 않은 이유

* **SQS**

  * FIFO Queue를 사용하면 순서 보장은 가능하다.
  * 하지만 현재 요구사항은 단순 작업 Queue보다 연속적인 시세 Stream에서 처리 위치와 Pending 메시지를 추적하는 것에 가깝다.
  * 따라서 Redis Streams가 더 적합하다고 판단한다.

* **Kafka**

  * 장기간 이벤트 보관
  * 여러 Consumer Group의 독립 소비
  * Replay

  위 기능에 강점이 있지만 현재 요구사항에는 운영 복잡도가 과하다고 판단한다.

  향후 시세 이벤트를 여러 시스템이 독립적으로 소비하거나 장기간 보관할 필요가 생기면 재검토한다.

---

### 3. 주문 생성 / 체결 이벤트 전달 — Amazon SQS

* **선정 기술:** Amazon SQS
* **사용 위치:**

  * `Backend → OrderCreated Queue → Matching Engine`
  * `Matching Engine → OrderFilled Queue → Backend`

#### 선정 이유

* 주문 생성이나 체결 이벤트는 반드시 처리되어야 하는 중요한 비즈니스 이벤트다.
* Consumer 장애 시에도 메시지를 보관하고 재전달할 수 있다.
* `at-least-once` 전달을 기반으로 안정적인 비동기 처리가 가능하다.
* AWS 관리형 서비스이므로 별도의 Broker 서버를 직접 운영할 필요가 없다.
* SQS는 메시지를 여러 Availability Zone에 중복 저장하여 내구성을 제공한다.

#### 고려한 대안 및 선택하지 않은 이유

* **RabbitMQ**

  * Exchange를 이용한 세밀한 Routing 기능을 제공한다.
  * 하지만 현재 구조에서는 복잡한 메시지 Routing보다 단순하고 안정적인 비동기 작업 전달이 핵심이다.
  * 현재 요구사항에서는 별도의 RabbitMQ Broker를 운영하는 것보다 관리형 SQS를 사용하는 것이 단순하다.

* **Kafka**

  * 하나의 이벤트를 여러 서비스가 독립적으로 소비하거나 과거 이벤트를 장기간 보관하고 Replay할 때 강점이 있다.
  * 현재 주문/체결 이벤트는 작업을 담당하는 Consumer가 안정적으로 처리하는 것이 핵심이므로 Kafka까지 도입할 필요성이 낮다.

* **Redis Streams**

  * 주문 이벤트를 안전하게 보관하려면 Redis의 Persistence, Replication, Failover 구성을 함께 고려해야 한다.
  * 반면 SQS는 이러한 내구성과 고가용성을 AWS에서 관리하므로 운영 부담이 적다.

---

### 4. 체결 대기 주문 조회 — Redis Sorted Set

* **선정 기술:** Redis Sorted Set
* **사용 위치:** Matching Engine의 `WAITING` 주문 조회

#### 선정 이유

Matching Engine은 현재가를 기준으로 체결 가능한 주문을 찾아야 한다.

따라서 현재가 이벤트가 들어올 때마다 특정 가격 범위에 해당하는 대기 주문을 빠르게 조회할 수 있어야 한다.

예를 들어 현재가가 `20,000원`이라면 해당 가격 조건에 만족하는 주문을 빠르게 탐색해야 한다.

Redis Sorted Set은 가격을 Score로 사용할 수 있어 범위 기반 조회에 적합하다.

#### 고려한 대안 및 선택하지 않은 이유

* **PostgreSQL**

  * 현재가 이벤트가 들어올 때마다 동일한 범위 조회가 반복적으로 발생한다.
  * 시세 발생 빈도와 대기 주문 수가 증가하면 DB Read 부하가 커질 수 있다.
  * 체결 판단용 고빈도 조회를 DB와 분리하기 위해 Redis를 사용한다.

* **Local Memory**

  * 조회 속도는 빠르다.
  * 하지만 ECS Task 재시작 및 Scale-Out 시 Task 간 주문 상태를 공유하기 어렵다.

---

### 5. 체결 알림 실시간 전달 — Redis Pub/Sub

* **선정 기술:** Redis Pub/Sub
* **사용 위치:** `Backend → Redis Pub/Sub → WebSocket Server → Client`

체결 자체는 SQS와 DB를 통해 안정적으로 처리한다.

DB 반영이 완료된 이후에는 접속 중인 사용자에게 체결 사실을 빠르게 전달하는 것이 중요하다.

모든 WebSocket 서버가 Redis 알림을 Subscribe하고, 각 서버는 자신에게 연결된 사용자인 경우에만 메시지를 전달한다.

향후 WebSocket 서버 수와 알림량이 증가하면 `userId → WebSocket Server` 정보를 관리하여 서버별 Routing 구조로 확장한다.

#### 고려한 대안 및 선택하지 않은 이유

* **SQS**

  * Queue 메시지를 Consumer들이 나눠 처리한다.
  * 여러 WebSocket 서버에 동일 이벤트를 Broadcast하는 구조와 맞지 않는다.
  * Polling 방식이므로 실시간 Fan-Out 용도로 사용할 이유가 크지 않다.

* **Kafka**

  * 체결 알림을 장기간 보관하거나 여러 Consumer Group이 과거 이벤트부터 반복 소비해야 할 필요가 없다.
  * 현재 요구사항에는 과도하다.

* **직접 HTTP 호출**

  * Backend가 현재 사용자가 어느 WebSocket 서버에 연결됐는지 알아야 한다.
  * WebSocket 서버가 Scale-Out / Scale-In될 때마다 연결 위치를 관리해야 한다.
  * 결과적으로 Backend가 WebSocket 서버 구조에 강하게 의존하게 된다.

Redis Pub/Sub을 중간에 두면 Backend는 WebSocket 서버의 개수나 위치를 알 필요가 없다.

---

## 4.2 주문 처리 방식

1. 사용자는 WebSocket 서버를 통해 실시간 현재가를 수신한다.

2. 주문 생성 시 Backend는 다음 작업을 수행한다.

   * PostgreSQL에 `WAITING` 주문 저장
   * SQS `OrderCreated Queue`에 주문 이벤트 발행

3. Matching Engine은 다음 작업을 수행한다.

   * SQS에서 `OrderCreated` 이벤트 소비
   * Redis Sorted Set에 대기 주문 등록
   * Redis Streams의 현재가와 대기 주문 비교

4. 주문이 체결되면 Matching Engine은 SQS에 `OrderFilled` 이벤트를 발행한다.

5. Backend는 `OrderFilled` 이벤트를 소비한 후 다음 작업을 수행한다.

   * 주문 상태 `WAITING → FILLED` 변경
   * 잔고 반영
   * 체결 내역 저장
   * 알림 데이터 DB 저장

6. DB 반영이 완료되면 다음 과정을 통해 실시간 알림을 전달한다.

   * Backend가 Redis Pub/Sub으로 `체결 알림` Publish
   * WebSocket 서버가 Subscribe
   * 해당 사용자에게 Push

```text
Client
  │
  │ 주문 생성
  ▼
Backend
  ├─ PostgreSQL : WAITING 주문 저장
  │
  └─ SQS : OrderCreated 발행
                │
                ▼
        Matching Engine
          ├─ Redis Sorted Set
          │    대기 주문 관리
          │
          ├─ Redis Streams
          │    현재가 소비
          │
          └─ 체결 판단
                │
                ▼
         SQS : OrderFilled
                │
                ▼
             Backend
          ├─ 주문 FILLED 처리
          ├─ 잔고 반영
          ├─ 체결 내역 저장
          └─ 알림 데이터 저장
                │
                ▼
         Redis Pub/Sub
                │
                ▼
       WebSocket Server
                │
                ▼
              Client
```

---

## 4.3 개인 알림 전달 방식

초기에는 구현 단순성을 위해 모든 WebSocket 서버가 동일한 Redis Pub/Sub 알림 Channel을 Subscribe한다.

```text
Backend
   │
   │ OrderFilled(userId=100)
   ▼
Redis Pub/Sub
   │
   ├─ WS-1 → user100 연결 있음 → Push
   ├─ WS-2 → user100 연결 없음 → 폐기
   └─ WS-3 → user100 연결 없음 → 폐기
```

### 장점

* 구조가 단순하다.
* Backend가 사용자가 어느 WebSocket 서버에 연결돼 있는지 알 필요가 없다.
* WebSocket 서버 Scale-Out / Scale-In 시 Backend와의 결합도가 낮다.

### 단점

개인 알림도 모든 WebSocket 서버가 수신하기 때문에 불필요한 메시지 처리가 발생한다.

WebSocket 서버가 `N`대이고 개인 알림이 `P`개라면 Redis → WebSocket 서버 간 메시지 전달량은 최대 다음과 같이 증가할 수 있다.

```text
N × P
```

---

### Broadcast 비용 측정

**목적:** Broadcast 방식의 비효율이 실제 병목으로 이어지는지 확인한다.

#### 라우팅 구조 전환 기준

다음 현상이 함께 관측되는 경우 Broadcast 방식이 실제 병목을 유발한다고 판단한다.

* Redis `EngineCPUUtilization` 증가
* Redis `NetworkBytesOut` 증가
* WebSocket Task의 CPU 사용량 증가
* WebSocket Task의 Memory 사용량 증가
* WebSocket Task의 Network 사용량 증가
* 체결 알림 전달 지연 증가

즉, Redis 또는 WebSocket 서버의 자원 사용량과 알림 지연에 실제 영향을 주기 시작하면 대상 서버 Routing 방식으로 전환한다.

#### 대상 WebSocket 서버 Routing 구조

Broadcast 비용이 실제 병목으로 확인되면 사용자 연결 위치를 Redis 등에 저장한다.

```text
userId → { serverId... }
```

1:1 구조가 아닌 이유는 하나의 사용자가 여러 기기에서 동시에 접속할 수 있기 때문이다.

이후 개인 알림은 모든 WebSocket 서버에 Broadcast하지 않고 해당 사용자가 연결된 WebSocket 서버의 Channel에만 Publish한다.

```text
Backend
   │
   │ userId=100의 연결 서버 조회
   ▼
Redis
   │
   └─ user100 → { WS-1, WS-3 }
                  │
                  ▼
             Redis Pub/Sub
              ├─ WS-1 → Push
              └─ WS-3 → Push
```
