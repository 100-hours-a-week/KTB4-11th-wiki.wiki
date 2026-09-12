## 추가 검토 / 미결정 사항

1. **예상 RPS 기반 ECS / EC2 Capacity 산정**

   * EC2 서버 스펙 산정
   * ECS Task CPU / Memory 산정
   * ECS Service Min / Desired / Max Task 수 결정
   * ASG Min / Desired / Max Capacity 결정

2. **추가 학습이 필요한 기술**

   * 3.8 해결 방안

     * Circuit Breaker
     * Graceful Degradation
   * 3.9 해결 방안

     * Rate Limiting
     * Load Shedding

3. **추가 작성이 필요한 부분**

   * 3.3 웹소켓 연결 분산
   * 4 비동기 작업 처리
   * 5 AI 주기 작업 Scheduler 주체 결정


## 1. 요청 증가 → 단일 EC2 자원 한계

<details>
<summary><strong>1.1 Spring 서버 분리 필요성</strong></summary>

**상황**:

- 사용자 수 확장 
  - V1: MAU 약 23명, Baseline RPS 약 0.002
  - V2 목표: MAU 100,000명, Peak REST 약 2000 RPS
- 하나의 EC2에서 `Nginx + Next.js + Spring + PostgreSQL` 실행
- Docker Compose로 컨테이너별 자원 상한 설정

**고민**:

- 요청 증가 → 백엔드 / DB의 서버 자원 사용량 증가
- 전체 EC2를 Scale-Up, Docker 자원 제한을 통해 백엔드에만 추가 자원 할당 → 이렇게 하면 백엔드만 확장 가능하지만 , 스프링 애플리케이션의 자원 추가를 위해 같은 시점에 서버가 중단되어야한다.

**해결**:

- Spring가 독립적으로 서버 자원을 사용할 수 있도록 별도의 EC2로 분리
- 단, 지금 V2 기능 배포된 상태이므로 무중단 상태로 분리되어야한다

</details>

## 2. 별도의 EC2로 분리하게 되면 무중단 상태로 분리해야 한다.

<details>
<summary><strong>2.1 Rest API 요청</strong></summary>


**문제:**

- Spring 서버를 분리하였는데, 기존의 요청을 처리하면서 새로운 서버로 분리해야한다. (무중단)

**해결:**

- 신규 EC2에 동일한 Spring 애플리케이션을 실행하고 정상 동작을 확인
- Nginx 설정을 Graceful Reload
  > **Graceful Reload**
  >
  > - 의미: Nginx를 종료하지 않고 설정만 안전하게 다시 불러오는 것
  > - 동작 방식 
  >   - 기존 Nginx worker: 이미 처리 중인 요청을 마저 처리, 처리 완료 후 종료
  >   - 새 Nginx worker: 변경된 설정 적용하여 새로운 요청 처리
- 기존 Spring으로 전달된 요청은 처리가 완료될 때까지 유지하고, 신규 요청부터 신규 Spring 서버로 전달
- 이후 기존 Spring의 진행 중인 요청이 모두 종료된 것을 확인한 후 기존 컨테이너를 종료


</details>

<details>
<summary><strong>2.2 요청을 처리하는데 오래 걸리는 AI 작업</strong></summary>


- **문제** 
  - 기존 Spring이 AI 응답을 기다리는 중에 종료되면 작업 결과가 유실
- **해결** 
  - AI 작업을 Spring 요청 스레드에서 분리
  - 작업 상태를 DB에 저장 (처리 될 작업 정보, 작업 상태, 요청 시각 등)
  - Spring과 AI 서버 사이에 Queue 사용 (Queue에 AI 서버가 처리할 작업 저장)
    ```yaml
    Spring → 작업 DB 저장 → Queue → AI 서버
                                  ↓
                             결과 DB 저장

    ```
  - 따라서 기존 Spring 서버에서는 신규 AI 작업을 그만 받고, 이미 받은 AI 요청은 Queue/DB에 저장 → 기존 Spring 서버가 DB/Queue에 작업 저장 후에는 종료
  - Spring 서버 이전 후에는 새로운 Spring 서버가 새로운 작업 접수

    (AI 서버는 Spring 서버 이전과 별개로 작업 처리)


</details>

<details>
<summary><strong>2.3 WebSocket 연결</strong></summary>


- **문제** 
  - Nginx를 Reload해도 기존 연결은 기존 Spring에 계속 유지
  - Rest Api와 달리 Websocket은 연결 시간이 길어서 기존 Spring을 바로 종료할 수 없음
- **해결** 
  - 신규 연결은 신규 Spring으로 전달
  - 기존 Spring의 연결은 유지하되, 기존 웹소켓이 끊길 때 새로 연결을 신규 서버로 재연결 하도록 한다.


</details>

<details>
<summary><strong>2.4 주문 기능 → 체결 대기 상태 이전</strong></summary>


- 상황:
  - 주문 요청은 바로 처리되지 않을 수 있다. (ex. 지정가 주문 등)
  - 인메모리 캐시를 통해 체결 대기 주문을 관리하고 있는 상황
  - 기존 Spring과 신규 Spring이 이전 과정에서 잠시 동시에 실행
- 문제:
  - 기존 Spring 서버에 저장된 대기 주문을 신규 Spring 서버는 알 수 없음
  - 기존 Spring 종료 시 인메모리 주문 데이터 소실
  - 두 Spring이 동시에 체결을 처리하면 동일 주문이 중복 체결될 수 있음
  - 주문의 접수 순서와 상태가 서버마다 달라질 수 있음
  - 주문은 유실되면 안되는 데이터이므로 내부 캐시만으로는 부적절하다

    (이전 V1에서는 백엔드 부하가 굉장히 적고, 어느 정도의 데이터 유실은 감수)
- 해결:
  - 기존 Spring 종료 전에 인메모리의 체결 대기 주문을 PostgreSQL에 반영
  - 신규 Spring이 PostgreSQL에서 PENDING 주문을 불러와 인메모리 캐시 재구성
  - 캐시 복원 후 신규 spring


</details>

<details>
<summary><strong>2.5 백그라운드 배치 작업 실행 주체 이전 - 장 마감 시 미체결 주문 만료·취소</strong></summary>


- **상황** 
  - 장 마감 시 PENDING 상태로 남은 당일 주문을 만료 처리
  - 무중단 이전 과정에서 기존 Spring과 신규 Spring이 잠시 동시에 실행
  - 두 Spring 모두 같은 배치 스케줄을 가지고 있음
- **문제**: 
  - 기존 Spring과 신규 Spring이 동시에 실행되면 같은 배치가 두 번 실행될 수 있음
  - 기존 서버를 배치 작업 중 종료하면 일부만 처리된다. 그리고 종료하면 캐시에 있던 데이터가 소실
  - 처리 위치를 내부 캐시로만 관리 시 어디까지 처리했는지 확인이 어렵다
  - 배치 실패 후 재실행 → 이미 처리한 주문을 다시 변경할 수도 있다.
- **고민**: 
  - 서버 이전 중에는 기존 Spring 한 대만 배치를 실행
  - 신규 Spring의 배치 스케줄러는 비활성화 한 채로 실행, 기존 spring 서버의 배치 스케줄러가 완료된 후

    → 기존 spring 서버 배치 비활성화

    → 신규 spring 서버 배치 활성화

    → 기존 spring 서버 종료


</details>

## 3. 단일 백엔드 서버의 처리·가용성 한계

<details>
<summary><strong>3.1 단일 서버의 한계와 Scale-Out 필요성</strong></summary>

- **상황**:
  - Spring을 별도 EC2로 분리, Spring 서버 한 대가 모든 API 요청을 처리 중
  - Spring 애플리케이션 단에서 가능한 튜닝 진행 완료 (가정) - JVM·스레드 풀·DB 커넥션 풀 튜닝
  - EC2 Scale-Up 이후에도 Peak 요청 증가
- **고민:**
  - 더 큰 EC2로 계속 Scale-Up할 것인가?
    - 구조, 운영이 단순하지만 단일 서버 장애 시 전체 백엔드가 중단
    - 유형 변경 시 서버 재시작 필요
    - 인스턴스 사양에 따른 수직 확장에 한계가 존재
    - 트래픽에 따라 부분적으로 증감이 어렵다
  - 작은 EC2 여러 대로 Scale-Out할 것인가?
    - 서버 한 대가 중단 되어도 다른 서버가 요청 처리 가능→ 따라서, 무중단 배포 가능
    - 서버 간 상태 공유, 요청 분산을 위한 추가 설계 필요
  - V1에서는 잠깐의 중단을 감수할 수 있었지만, V2에서는 중단 시 주문 처리 실패 등 사용자 경험에 직접적인 영향

    → V2부터는 서비스 안정성, 가용성의 중요도가 높아졌다.
- **해결**:
  - 동일한 Spring 애플리케이션을 여러 EC2에서 실행
  - ALB를 통해 요청 분산
  - 서버 증감이 가능한 구성
  - (최소 2대를 서로 다른 가용 영역에 배치 여부는 미정)

</details>

<details>
<summary><strong>3.2 여러 백엔드 서버로 요청을 어떻게 분산할 것인가?</strong></summary>


- **상황:** 
  - 기존에는 프론트가 백엔드 공인 ip를 이용해서 직접적으로 요청
- **문제:** 
  - 백엔드가 여러 대가 되면 어떤 서버로 요청해야하는지 판단 불가
- **해결:** 
  - 백엔드 서버 앞 ALB를 배치

    →  TODO: 왜 이게 해결책인가? ALB 기술에 대해 파보기 (우리가 파볼 한계점 중 하나임, 현재는 백엔드쪽만 보고 있기 때문에 일단 스킵)


</details>

<details>
<summary><strong>3.3 백엔드 서버 간 상태를 어떻게 공유할 것인가?</strong></summary>


- 상황: 
  - 사용자의 요청이 매번 다른 spring 서버로 요청될 수 있다.
  - 기존에는 서버가 1대이므로 세션, 캐시를 서버 내부에 저장 
    - 내부에 저장되는 데이터: Refresh Token, 사용자 캐시, 주문 상태, Websocket 구독 정보
- 문제: 
  - 서버 별 로컬 캐시가 다른 값을 가질 수 있다
  - 서버 종료 시 내부 캐시 데이터가 사라진다
  - 특정 서버에 상태가 종속 되면 자유롭게 서버 증설/제거가 어렵다
- 해결: 
  - spring 서버를 stateless 하게 변경
  - 서버 내부 상태 → 외부로 이전


</details>

<details>
<summary><strong>3.4 웹소켓 연결 분산</strong></summary>


- **상황:**
  - 웹소켓 연결 생성 → ALB를 통해서 해당 target과 지속 연결
    ```yaml
    User A ── ALB ── Spring 1
    User B ── ALB ── Spring 2

    ```
- **문제:**
  - 서버1에서 연결된 사용자에게 서버2에서 발생한 이벤트 전달
  - 주가 데이터가 여러 스프링에게 어떻게 전달
  - 서버가 scale-in 되면 기존 웹소켓은 어떻게 종료/재연결 → 근데 이건 이전 서버에서 무중단 이전할 때도 기존 서버에서 종료되면 재연결을 새로운 서버로 하는 방식으로 했으니 그렇게 되지 않을까?
- **해결:**
  - 알아볼 예정입니다.


</details>

<details>
<summary><strong>3.5 백그라운드 배치가 여러 번 실행되지 않게 하려면?</strong></summary>


- **상황:** 
  - 장 마감 시 미체결 주문을 만료시키는 배치
  - spring 애플리케이션은 스케줄러 코드가 존재 (@Scheduled)
  - Spring 서버가 Scale-Out되어 여러 대 존재할 수 있음
- **문제:** 
  - 모든 spring 서버가 동일한 배치 동시에 실행 시 같은 주문을 여러 번 만료할 가능성이 존재
  - 배치 실행 중 서버가 종료되면 일부 주문만 처리
  - Auto Scaling으로 서버가 증감할 때 실행 주체가 계속 변경될 수 있음
- **해결:** 
  1. 외부 스케줄러로 별도의 Worker 실행 
     - EventBridge Scheduler → Worker → DB
       > EventBridge Scheduler : AWS의 스케줄러 서비스
       >
       > - AWS가 대신 시간을 보고 있다가 정해진 시간에 특정 작업을 실행해주는 관리형 스케줄러 (serverless 서비스)
       > - at-least-once 전달을 보장하기 때문에 동일 작업이 재전달될 수 있어서 **Worker의 멱등성은 필요하다**
       > - 지원하는 방식: Lambda 직접 호출 or ECS Task 예약 실행하는 방식
     - Scheduler와 worker 사이에 Queue(SQS) 를 둬서 결합도를 낮출 수 있다

       (AWS SQS로 예시)
       - EventBridge Scheduler → SQS → Worker → DB
       - worker가 호출 시점에 죽어있어도 메세지가 sqs에 남아있음
       - worker가 처리 속도가 느려도 queue에 쌓아두고 순차적으로 처리 가능
       - worker를 여러 대로 늘려서 병렬 처리하기 쉬움
       - Scheduler와 worker가 직접 연결되지 않아서 서로 독립적으로 장애/확장 가능
  2. DB 또는 Redis 기반 분산 Lock 적용 
     - 분산 락을 이용해서 한 대만 스케줄을 실행하도록 한다.
     - 멱등성 있도록 구성해야한다 - 서버 장애, lock ttl 만료, 재시도 등 동일한 배치가 다시 실행 될 수도 있다.
     - **분산락**: 여러 서버나 프로세스가 동일한 공유 자원이나 작업에 동시에 접근하려 할 때, 공용 저장소를 통해 하나의 실행 주체만 Lock을 획득하도록 제어하는 방식
     - **Redis 분산락:** 분산락을 구현할 때 Redis를 공용 Lock 저장소로 사용하는 방식 
       - 일반적으로 `SET key value NX`와 TTL을 이용해 하나의 서버만 Lock을 획득하도록 구성한다. (NX를 통해 해당 lock key가 없을 때만 생성)
       - 배치가 정상적으로 종료 시 직접 lock 해제, 비정상 종료 시 ttl 만료로 lock이 자동 제거 되어 다른 서버가 lock 휙득 가능
       - 단, 배치 실행 시간이 ttl 보다 길어지면 첫번째 서버가 아직 작업 중인데 lock이 만료되어 다른 서버가 lock을 휙득 가능 → 충분한 ttl 설정, lock 갱신, 멱등성 보장 필요
     - **DB 분산락:** 
       - 예시: PostgreSQL의 pg\_try\_advisory\_lock(key), MySQL의 GET\_LOCK(lock\_name, timeout)
       - 둘 다 배치마다 고유한 Lock 식별자를 정하고, 여러 Spring 서버의 DB Connection이 동일한 Lock을 경쟁하도록 만드는 방식
       - Spring 서버가 PostgreSQL/MySQL에 연결하면 DB 입장에서는 하나의 Session이 생성
       - Spring 서버 종료, 네트워크 단절, Connection 종료 등으로 해당 연결이 사라지면 Session도 종료
       - (Redis는 TTL이 안전장치, DB 세션 Lock은 Connection 종료가 안전장치)


</details>

<details>
<summary><strong>3.6 트래픽에 따라 Backend EC2 수를 어떻게 자동으로 조절할 것인가?</strong></summary>


- **상황**
  - 주문 요청이 증가하는 시간: 
    - 개장 직후 09\~10시에 주문 집중
    - 뉴스·정책 발표 시 예측하기 어려운 요청 증가
  - 장 종료 후에는 요청량 감소
- **문제**
  - Peak 기준으로 항상 많은 서버를 운영하면 비용 낭비
  - 사람이 직접 서버 수를 조절하기 어려움
  - 갑작스러운 요청 증가 후 서버를 실행하면 대응이 늦을 수 있음
- **해결**:
  - ECS on EC2 + ASG
    - ASG를 통한 EC2 서버 수 자동 증감
    - ECS Service auto scaling 으로 트래픽에 따라 task 수 자동 증감
    - ECS Cluster Auto Scaling을 통해 task 배치 공간이 부족하면 Desired Capacity를 증가시켜 EC2를 추가하고, 여유가 생기면 다시 감소시켜 EC2를 제거
  - 우리 서비스의 트래픽에 적절한 정책 적용
    - 09\~10시처럼 예상 가능한 증가 → Scheduled Scaling
    - 뉴스 등 예상하기 어려운 증가 → Target Tracking
    - 적용하지 않은 정책: 
      - Step Scaling: 임계치와 증감 폭을 직접 설계·튜닝해야 하므로 우선 제외, AWS도 일반적인 CPU·요청량 기반 확장에서는 Target Tracking을 권장

        (예를 들어 CPU 60%면 EC2 1대 증가, 몇 % 이하에서는 몇대 감소.. )
      - Predictive Scaling: 기존에 증권 서비스에서 몰리는 비율 관련 데이터가 존재하긴 하지만, 아직 우리 서비스의 충분한 운영 데이터가 없고, 현재는 개장 시간이라는 명확한 반복 패턴을 Scheduled Scaling으로 대응 가능하므로 초기에는 제외
  - ECS를 선택한 이유
    - 현재 AWS를 이용중으로, 기존 서비스와 연동하기 쉽다
    - 컨테이너 수 뿐만 아니라 EC2 수까지 ASG와 연계하여 자동 확장 가능하다
    - 팀이 커지기 전에 서비스 규모가 갑자기 증가한 상황, 아직 클라우드 개발자 인원이 더 추가 되지 않았으므로 기존 2명이 직접 오케스트레이터를 구축,관리하기 부담되는 상황
    - ECS가 ASG Capacity Provider를 통해 EC2 Scale-In/Out까지 관리할 수 있어 필요한 기능(리소스 증감)을 AWS 관리형 서비스 안에서 해결 가능
  - docker swarm도 고려한 이유
    - 처음에는AWS 관리형 ECS를 사용하지 않고 현재 사용 중인 Docker를 활용해 직접 컨테이너 오케스트레이션을 구성할 수 없을까?라는 관점에서 검토
    - docker swarm이 제공하는 이점:
      - Container 배치
      - Replica 수 유지
      - 장애 발생 시 재배치
    - 하지만 필요한 것은 “컨테이너 수뿐 아니라 EC2 서버 수도 트래픽에 맞춰 자동 증감하는 것”
      - swarm에서 replica만 늘려도 ec2가 고정되어 있으면 결국 기존 서버의 cpu/memory 한계에 도달
      - ec2 자동 증감까지 구현하려면 ASG 와 연동, 새로 생성된 EC2를 docker swarm에 참여까지 시켜야함
      → 따라서 AWS와 ASG가 자연스럽게 연동되는 ECS를 선택
  - k8s / eks/ HashiCorp Nomad 는 제외한 이유:
    - 현재 2명 팀이 운영 중이며, ECS + ASG만으로 필요한 자동 확장·장애 복구·컨테이너 배치를 충족 가능
    - 따라서 추가 학습·운영 복잡도가 큰 오케스트레이션 도구는 현재 단계에서 제외
- **검토 사항**

  필요한 것: 요청량에 따라 **EC2 또는 컨테이너 수를 자동 확장**
  1. EC2의 auto scaling 기능 - ASG로 서버 수 증감 
     - 정의: EC2 서버 여러 대를 하나의 그룹으로 묶고, 그 개수를 자동으로 유지/증감하는 기능
     - 설정: 
       - capacity 값 - max, desired, min
       - Launch Template 로 생성할 EC2 정의
       - Scaling Policy로 증감 타이밍 결정 
         - Target Tracking: 특정 지표의 목표값을 유지하도록 자동 증감 
           - 예: 평균 CPU 사용률 50% 유지
           - AWS에서 일반적인 경우 권장되는 방식
         - Step Scaling: 지표가 특정 임계치를 넘으면 단계별로 증감 
           - 예: CPU 70%인 경우 +1대, CPU 90%인 경우 +3대
         - Scheduled Scaling: 정해진 시간에 미리 Capacity 변경 
           - 예: 주식시장 개장 전 `08:50`에 EC2 2대 → 5대
         - Predictive Scaling: 과거 트래픽 패턴을 분석해 필요한 Capacity를 예측하고 미리 확장 
           - 머신러닝을 통해 예측
           - 과거 CPU, 네트워크 유입량 등의 기록을 이용하여 미래 시점에 적용될 ASG의 capacity를 예측
     - 제공 기능: 
       - 비정상 인스턴스 감지 시 교체
       - desired capacity 유지
       - 자동 Scale-Out / Scale-In
       - Multi-AZ 분산
          (단, ASG 생성 시 여러 AZ의 subnet이 선택 되어 있어야 가능)

1. ECS (Elastic Container Service) - 컨테이너 수 증감 및 배치 관리

- 정의:
  - AWS의 컨테이너 오케스트레이션 서비스
- 실행 환경 (Compute Capacity):

  ECS Task를 실행할 Compute Capacity를 어떤 방식으로 제공할지 결정
  - EC2 / ASG Capacity Provider 
    - EC2를 ECS Cluster에 등록해서 사용
    - ECS가 EC2들의 cpu/memory 등을 확인하고 task 배치
    - ASG와 조합하여 EC2 대수를 자동으로 관리 가능
  - Fargate 
    - AWS가 컨테이너 실행 서버를 대신 관리해주는 환경
    - EC2 서버를 직접 관리하지 않고 Task에 필요한 CPU/Memory만 지정하면, AWS가 실행 환경 제공
  - Fargate Spot 
    - AWS의 남는 Fargate 용량를 저렴하게 사용
    - AWS가 Capacity를 회수하면 Task가 중단될 수 있음 (단, 2분 전 경고)
  - ECS Managed Instances 
    - EC2 기반 Compute 환경
    - EC2 기반 인프라 관리를 ECS에 더 많이 위임하는 방식 - Task의 요구사항을 보고 적절한 인스턴스 타입 선정부터 생성, 증감까지 진행하는 방식
- 구성:
  - Task Definition: 컨테이너 실행 설계도, 하나 이상의 컨테이너를 정의한다. 
    - 구성: 
      - 사용할 Docker Image
      - CPU / Memory: tas
      - Port Mapping
      - 환경 변수
      - Logging
      - Volume
      - entryPoint
      - command
    - entryPoint / command는 Docker Image에 이미 정의되어 있을 수 있으며, Task Definition에서 지정하면 해당 값을 override하게 된다.
  - Task: 
    - Task Definition을 실제로 실행한 단위
  - Service: 원하는 task 개수를 지속적으로 유지 (task 장애 시 새로운 task 를 실행하여 개수를 복구)
- Service Auto Scaling:
  - 증감 대상: ECS Service의 Task 수 
    - ASG Capacity Provider를 통해 ECS와 ASG 연결
    - Task 배치 공간 부족 → ECS가 ASG의 EC2 수 증감
    - Fargate는 대상 아님 - Task 실행 시 필요한 Compute Capacity를 AWS가 자동 제공하므로 별도도 Cluster Auto Scaling이 필요하지 않음
  - 지원 방식 (AUG와 동일, 조절 대상이 EC2인지 task인지에 대한 차이만 존재) 
    - Target Tracking
    - Step Scaling
    - Scheduled Scaling
    - Predictive Scaling
  - 동작 방식: service의 desired count 변경 (task 2개 → 5개)
  - 한계: EC2의 cpu/memory 한계 → 새로운 task 배치 불가능
- ECS Cluster Auto Scaling
  - 증감 대상: ASG의 EC2 인스턴스 수
  - 동작 방식: 
    - Task 배치 공간 부족
    - → ECS가 필요한 EC2 Capacity 계산
    - → ASG의 Desired Capacity 증가
    - → EC2 추가
    - → 새로운 Task 배치

1. ~~EKS~~

AWS 서비스를 사용하지 않는다면?

1. ~~Kubernetes 직접 구축~~
2. ~~HashiCorp Nomad~~
3. Docker Swarm 
   - 의미: 
     - 기존에 사용하고 있던 docker engine 를 통한 비교적 단순한 컨테이너 오케스트레이션 기능
     - 여러 Docker 서버를 하나의 Cluster처럼 묶어 관리
   - 관리 방식: 
     - desired state 선언 (TODO: 오케스트레이션 서비스 ASG이나 k8s도 다 이렇게 원하는 상태 선언해서 관리하던데, 이유가 뭘까? 다른 방식은 왜 안하는지?) → swarm이 이 상태에 맞게 유지하려고 함
   - 구성 요소: 
     - Manager Node 
       - Cluster 상태 관리
       - Service 관리
       - Container 배치 결정
     - Worker Node 
       - 실제 Container 실행
     - Service 
       - 어떤 Container를 몇 개 실행할지 정의
     - Task 
       - Service에 의해 실제 실행되는 Container 단위
   - 동작 방식: 
     - Docker 서버들을 Swarm Cluster로 구성
     - manager node가 service의 원하는 replica 수 확인
     - worker node의 cpu/memory를 고려하여 task 배치
     - container 장애 → 새로운 task 생성
     - replicas 값 수정에 따라 container 자동 증감
     - 내부 Service Discovery(컨테이너 IP를 직접 외우지 않아도 replica들을 하나의 서비스 이름으로 서로 찾게 해주는 기능) / Load Balancing 지원


</details>

<details>
<summary><strong>3.7 Scale-in 시에 서버를 어떻게 안전하게 줄일까?</strong></summary>


- **상황**:
  - 트래픽이 줄면 서버도 줄어들어야한다
- **문제:**
  - EC2나 task를 갑자기 종료하면 처리 중이던 작업이 끊길 수 있음 
    - REST 처리 중
    - WebSocket 연결 중
    - AI 작업 등록 중
    - DB Transaction 수행 중
- **해결:**

  ALB Draining→ Graceful Shutdown→ Task 종료→ Capacity Provider가 EC2 Draining→ Task가 없는 EC2를 ASG가 종료
  1. Task 안전하게 종료 
     - ALB Connection Draining - ALB Target Group 설정
       - 종료 대상 Task로 신규 요청을 보내지 않고 기존 요청이 끝나기를 기다림
       - 상태: healthy → draining → unused
       - deregistration\_delay.timeout\_seconds 
         - ALB Target Group에서 설정하는 기존 요청을 기다리는 최대 시간
         - 추후 실제 요청의 처리 시간을 측정하여 조정 (AWS에서 기본값은 300초, 응답이 1초 미만인 서비스면 5초까지 줄일 수 있다고 안내)
     - Graceful Shutdown (ECS + Spring/Nginx)
       - ECS는 Task를 바로 강제 종료하지 않고 종료 신호를 전달하고 일정 시간 대기한다.
       - 종료 신호를 받은 spring, nginx는 graceful shutdown 수행

         → ECS는 종료 신호만 전달, 실제 요청 정리는 애플리케이션 단에서 수행
     - 오래 걸리는 작업 (ex, AI 작업)
       - ECS에서 “Task Scale-in Protection” 설정을 해서 작업 시작 시 Protection을 직접 ON, 완료 시 OFF

         (작업 시작 → Protection ON → 완료 → OFF)
       - 단, Queue 에 작업 등록만 하는 구조라면 시간이 오래 걸리지 않을 것이므로 별도로 보호가 필요하지 않다
       - 4장에서 AI 작업 처리 고민 예정
  2. Task 종료 후 EC2를 안전하게 종료 
     - 주체: Capacity Provider 
       - ECS의 **Task와 ASG의 EC2 사이를 연결하는 ECS 리소스**
       - ASG는 EC2 대수를 관리하지만, 어떤 EC2에서 ECS Task가 실행 중인지까지 고려하여 Scale-in을 제어하지는 않음
       - 따라서 Capacity Provider가 Task 상태와 ASG를 연결하여 **ECS에 맞게 EC2 Scale-out / Scale-in을 관리**
     - 흐름: ECS Service → Capacity Provider → ASG → EC2
     - 관련 옵션: 
       - Managed Termination Protection를 통해서 task가 있는 EC2를 바로 종료하지 않도록 보호, task가 이미 처리 중인 작업이 있을 수 있기 때문이다
       - Managed Draining: 종료 대상 EC2에는 새로운 task가 배치 되지 않도록 한다. 
         - EC2를 Draining 상태로 변경해서 새로운 task 배치를 막고 기존 task를 먼저 종료 시킨 후 EC2 종료


</details>

<details>
<summary><strong>3.8. Scale-out 속도보다 트래픽이 늘어나는 속도가 빠르면?</strong></summary>


- **상황**: 
  - 예상된 트래픽은 발생 전에 sheduled scaling 으로 미리 서버를 늘려놓을 수 있다.
  - 우려되는 지점은, 트래픽이 늘면 task 가 늘어나고, Capacity Provider의 Cluster Auto Scaling이 필요한 EC2 용량을 계산하고 ASG를 확장하게 되는데…
- **문제:** 
  1. EC2가 추가되는 데 시간이 오래 걸리면? 기존 Task들이 요청을 받아서 과부하가 될 수 있다. 
     - task가 실행되기 위해서는 “EC2 생성 → 부팅 → ECS Cluster 등록 → 이미지 Pull → Task 실행” 의 과정이 필요하다.
     - EC2는 등록되는데 부팅되는 시간이 필요하다 (AWS가 보장하는 고정된 부팅 시간은 존재하지 않음)
  2. AUG max보다 더 서버가 배치될 필요가 있다면? 그보다 많은 트래픽을 처리해야한다면? 
     - Capacity Provider가 더 많은 EC2가 필요하다고 판단해도 ASG MaxSize를 초과해서 생성할 수 없다
     - EC2가 부족하면 추가 Task는 실행되지 못하고 PROVISIONING/PENDING 상태에서 Capacity 확보를 대기
       > task 상태 종류
       >
       > - `PROVISIONING`: Task 실행에 필요한 리소스를 준비하는 단계
       > - `PENDING`: Task가 실행될 Capacity를 기다리는 단계
       > - `RUNNING`: 정상 실행 중
       > - `STOPPED`: 실행 종료
- **해결:** 
  1. 추가될 때 시간이 오래 걸린다 → 빠르게 띄우거나 띄워질 공간을 미리 마련해두어야한다 
     - 미리 task를 띄울 여유 공간 혹보 - ECS Capacity Provider의 targetCapacity 설정
       - EC 자원을 항상 100%를 채우지 않고 일정 공간을 남겨둔다
       - 각 EC2에 여유 공간 설정을 해두면 갑작스러운 Task 증가 시 새 EC2를 기다리지 않고 기존 EC2의 여유 공간에 먼저 배치 가능
       - AWS에서 권장하는 값은 따로 없으며, 다만 공식문서에서 예시로 80%가 사용됨

         → 따라서 부하테스트를 통해 직접 조정 필요
     - ECS Capacity Provider의 instanceWarmupPeriod
       - 새 EC2가 추가된 직후 또 Scale-out하지 않고, 해당 EC2의 Capacity가 반영될 때까지 기다리는 시간
       - 너무 짧으면 과도한 Scale-out이 발생할 수 있지만, 너무 길면 급격한 트래픽 증가 시 다음 확장이 늦어질 수 있음
       - 기본값 300초, AWS는 과도한 프로비저닝 방지를 위해 60초 이상을 권장
     - ECS Capacity Provider의 minimumScalingStepSize / maximumScalingStepSize
       - 한 번의 Scale-out에서 추가할 EC2 수의 최소/최대 범위를 설정
       - 급격한 트래픽 증가에 대비하려면 한 번의 Scale-out할 때 1대씩이 아니라 여러 EC2를 추가할 수 있도록 Step Size를 조정 가능
     - EC2 Auto Scaling Warm Pool
       - ASG에서 제공하는 기능으로, 미리 초기화된 EC2를 준비해두는 것.
       - 처음부터 EC2를 생성하는 것보다 확장 시간을 줄일 수 있지만, warm pool 유지 비용이 발생할 수도 있다. 
         - Stopped 상태로 보관 시 EBS 컴퓨팅 저장 비용 정도만 발생
         - Running 상태로 유지해놓으면 EC2와 동일 비용 발생
  2. ASG Max capacity보다 더 많은 EC2가 필요하면? 
     - 평상시 필요한 EC2 수보다 ASG MaxSize를 충분히 크게 설정 + ECS Service의 Maximum Task 수도 예상 최대치보다 여유 있게 설정 필요
     - max를 넘어서 무한정으로 생성 하게 되면, 예상된 비용을 초과 + 백엔드만 늘리는거니까 오히려 백엔드에서 호출하는 AI, DB 쪽에서 병목이 발생할 것


</details>

<details>
<summary><strong>3.9 백엔드만 Scale-out되고 DB·AI가 처리량을 따라오지 못하면?</strong></summary>


- **상황**
  - Spring Task는 Auto Scaling을 통해 계속 증가 가능한 상황이지만,

    Spring이 사용하는 DB, AI 서버, 외부 API 등의 처리량은 같이 증가하지 않을 수 있음

    → 결국 백엔드는 정상이어도 하위 시스템이 병목이 되어 전체 응답이 느려지는 상황이 발생 가능
- **문제**
  - 요청 증가 → Spring Task 증가 → DB Connection / Query 증가 → AI 서버 호출 증가 → 하위 시스템 과부하
  - 하위 시스템이 과부하인데, 백엔드를 계속 Scale-out하면 병목만 계속 발생, 장애 악화됨 → 백엔드 task 증설이 해결책이 아니라 또 다른 장애의 원인으로 됨
- **해결**
  1. Backpressure

     하위 시스템(downstream)이 처리할 수 있는 양보다 요청이 많이 들어오면 상위 시스템(upstream)의 요청 전달 속도를 제한
     - 예시: AI 서버가 동시에 20개만 안정적으로 처리 가능한 경우 → Spring은 아무리 scale-out되어도 ai 서버에 동시에 20개 이상 전달하지 않도록 제한
     - 장점: 요청을 무한하게 밀어넣어서 하위 시스템이 같이 죽는 것을 방지한다.
     - 구현 원리: 하위 시스템 과부하 전, 요청 전달량을 제한
     - 구현 방법(애플리케이션 단): 
       - Spring: Resilience4j Bulkhead 의존성 이용 
         - 특정 외부 시스템으로 보내는 동시 호출 수 제한 → 정확히는 목적이 동시성 제한, 격리 수단이지만 하위 시스템 보호 목적으로 사용 가능
       - DB: HikariCP Connection Pool 제한 
         - Spring 인스턴스가 DB에 만들 수 있는 최대 Connection 수 제한
         - Pool이 가득 차면 Connection 획득 요청은 대기 후 timeout
     - 구현 방법(클라우드 단): 
       - SQS를 Buffer로 사용 (AWS에서 Queue로 SQS를 쓴다면) 
         - 요청을 바로 AI/Worker에 전달하지 않고 SQS에 적재 
           - 요청 발생 속도 & 실제 처리 속도 분리
         - AWS에서 트래픽 피크를 완충하는 대표적인 Backpressure수단
       - API Gateway Throttling 
         - API Gateway를 사용할 경우 API가 backend로 전달하는 요청량 자체를 제한
         - `다음 두 값을` 설정해서 downstream으로 전달되는 요청량 제한 
           - `Rate:`지속적으로 허용할 초당 요청 수(RPS)
           - `Burst:`순간적으로 추가 허용할 요청량
         - 초과 요청은 `429 (Too Many Requests)` 반환
       - CloudWatch + ECS Auto Scaling 
         - SQS에 쌓인 메시지 수를 CloudWatch로 관찰
         - Queue가 많이 쌓이면 ECS Worker Task (Consumer) 증가, 줄어들면 감소
  2. Circuit Breaker

     AI/외부 API가 계속 timeout/실패하면 일정 시간 호출 자체를 중단
     - 목적: 실패하는 시스템에 계속 요청을 보내며 자원을 낭비하는 것을 방지
     - 기본 흐름: 호출 실패가 증가 → Circuit Breaker로 호출 차단 → 일정 시간 후에 일부 호출로 복구 확인 → 정상화되면 Circuit Breaker 중단
     - 구현 방법: 
       - Spring:  Spring Cloud Circuit Breaker
  3. Graceful Degradation

     하위 시스템이 느리거나 장애가 발생해도 서비스 전체를 실패 시키지 않고 중요도 낮은 기능만 축소
     - 목적: 핵심 기능 유지
     - 예시 
       - AI 서버 과부하 → AI 추천/분석 기능 일시 중단
       - 실시간 조회 실패 → 최근 캐시 데이터 반환
       - 부가 정보 조회 실패 → 해당 정보만 제외하고 응답
     - 구현 방법: 
       - Circuit Breaker + Fallback: 외부 호출 실패/차단 시에 대체 응답 실행
       - Cache Fallback: 실시간 조회 실패 시 이전 캐시 데이터 사용
       - Feature Flag/설정값: 과부하 시 중요도가 떨어지는 부가 기능을 일시적으로 비활성화


</details>

<details>
<summary><strong>3.10 서버 과부하 상황에 제일 중요한 주문 기능를 보호하는 방법 같은건 없을까?..</strong></summary>


- **상황**: 
  - 일반 조회 API와 주문 API 요청이 동시에 몰릴 수 있다
  - 이때 일반 조회 요청을 일부 실패시키더라도 서비스의 신뢰도와 직결되는 주문 API는 보호할 필요가 있다
- **문제:** 
  - 조회 API와 주문 API가 같은 서버 자원(ECS Task의 CPU/Memory)을 사용하면 조회 요청 폭증으로 주문 API까지 느려지거나 실패할 수 있다
- **해결:** 
  1. **Rate Limiting** 
     - 일정 시간 동안 받을 조회 요청량에 상한 설정
     - **AWS WAF라는 별도 서비스**의 Rate-based Rule을 사용하고, WAF Web ACL을 ALB에 연결
     - Scope-down Statement로 /api/stocks/\* 같은 조회 경로만 제한 가능
  2. Load Shedding 
     - 과부하 상태라면 중요도가 낮은 조회 요청을 빠르게 실패시켜 주문 처리 Capacity 보호
  3. 주문 API의 ECS Service 분리 
     - 조회와 주문을 서로 다른 ECS Service → 서로 다른 Task/컨테이너 풀로 실행
     - 그냥 아예 실행 컨테이너를 나눠서
     - 두 Service가 독립적으로 Auto Scaling 가능
     - 단, 같은 ASG의 EC2를 사용하면 물리적인 CPU/Memory Capacity는 여전히 공유
  4. 아예 ASG를 분리하여서 EC2 capacity 분리 
     - 주문 전용 / 조회 전용 각각의 Service에 별도의 Capacity Provider + ASG를 할당 
       - 주문 전용 Capacity Provider + ASG
       - 조회 전용 Capacity Provider + ASG
     - 조회 서버가 모두 과부하되더라도 주문 서버가 사용할 EC2 Capacity를 별도로 확보


</details>

## 4. 비동기 작업 처리

<details>
<summary><strong>4.1 AI 작업은 어떻게 비동기로 처리할 것인가?</strong></summary>


- **상황** 
  - AI는 주기적으로 개장 하루 전 마다 AI 리포트 생성이라는 처리 시간이 긴 작업이 존재
  - AI 처리에는 사용자·계좌·투자 정보 등 백엔드 데이터베이스가 보유한 데이터가 필요
- **문제** 
  - Spring이 AI 작업 완료까지 기다리면 요청 처리 시간이 길어지고 자원을 오래 점유
- **해결** 
  - (작성 예정입니다.)


</details>

<details>
<summary><strong>4.2 알림은 어떻게 비동기로 처리할 것인가?</strong></summary>


- **상황** 
  - 주문 체결, AI 리포트 완료 등 이벤트 발생 시 사용자에게 알림을 전달해야 한다
  - 이벤트가 몰리는 경우 짧은 시간에 다수의 알림이 발생할 수 있다.
- **문제** 
  - 주문·AI 처리 과정에서 알림 전송 과정을 동기적으로 수행하면 핵심 로직의 응답 시간이 길어질 수 있다
  - 알림 서버 장애가 주문이나 AI 처리 실패로 전파되어서는 안된다.
- **해결** 
  - (작성 예정입니다.)


</details>

<details>
<summary><strong>4.3 주문 접수 이후 체결은 어떻게 비동기로 처리할 것인가?</strong></summary>


- **상황** 
  - 사용자의 주문 요청은 먼저 접수할 수 있지만 실제 체결은 즉시 발생하지 않을 수 있다.
  - 지정가 주문의 경우 체결까지 시간이 오래 걸릴 수도 있다.
  - 동일 계좌에서 여러 주문이 연속해서 발생할 수 있다
- **문제** 
  - HTTP 요청을 실제 체결 완료까지 유지할 수 없다. (언제 체결될지 모른다)
  - 주문 접수와 체결 처리를 분리하면서도 주문 상태와 정합성을 유지
  - 동일 계좌의 주문의 경우는 처리 순서가 중요할 수 있다
- **해결** 
  - (작성 예정입니다.)


</details>

<details>
<summary><strong>4.4 기능별 Queue는 어떻게 선택하고 구성할 것인가?</strong></summary>


- **상황** 
  - AI, 알림, 주문 모두 비동기 처리가 필요하지만 작업 특성이 서로 다르다
  - AI 리포트 생성이나 알림은 처리 순서의 중요도가 낮지만, 주문은 순서와 중복 처리 문제가 중요하다.
- **문제** 
  - 모든 작업에 동일한 Queue 구조를 사용하는 것이 적절한지 검토 필요
  - 순서 보장, 중복 전달, 재시도, 실패 메시지 처리 방식이 기능별로 다름
  - 작업 Queue와 결과 Queue를 분리할 필요가 있는지도 결정 필요
- **해결** 
  - (작성 예정입니다.)
</details>
