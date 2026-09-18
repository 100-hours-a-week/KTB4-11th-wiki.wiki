<html><head></head><body><h3>1. 사용자 트래픽 산정</h3><ul><li><p>MAU: <strong>100,000</strong></p></li><li><p>DAU: <strong>65,000</strong></p></li><li><p>1인당 일 방문: <strong>6회</strong></p></li><li><p>일 방문: <code inline="">65,000 × 6 = 390,000회</code></p></li><li><p>평균 세션: <strong>100초</strong></p><ul><li><p>평균 세션 시간은 영웅문S#의 월 총 사용시간과 실행횟수를 이용해 실행 1회당 약 93.5초로 역산하였으며, 설계값은 100초로 설정하였습니다.</p></li></ul></li><li><p>Base WebSocket 동접: <code inline="">390,000 × 100 ÷ 86,400 ≈ 451명</code></p></li></ul><h3>2. 실시간 종목 범위</h3><ul><li><p>대상 종목: <strong>200개</strong></p></li><li><p>재선정 주기: <strong>분기별</strong></p></li><li><p>데이터 공급원: <strong>키움증권 REST API + WebSocket</strong></p></li><li><p>대상 데이터:</p><ul><li><p>현재가/체결: <code inline="">0B 주식체결</code></p></li><li><p>호가: <code inline="">0D 주식호가잔량</code></p></li></ul></li><li><p>200개 종목은 <strong>현재가와 호가를 모두 상시 구독</strong></p></li></ul><h3>3. 화면별 실시간 구독 수</h3><ul><li><p>홈 보유 종목: 설계값 <strong>5개</strong></p></li><li><p>관심종목: 설계값 <strong>14개</strong></p></li></ul>
화면 | 실시간 데이터 | 구독 수
-- | -- | --
홈 | 보유 종목 + KOSPI/KOSDAQ | 5 + 2 = 7개
관심종목 | 관심 종목 + KOSPI/KOSDAQ | 14 + 2 = 16개
종목 상세 | 해당 종목 현재가 | 1개
호가 | 해당 종목 호가 | 1개

<blockquote><p><strong>Scale-Out:</strong> 개장 전 선확장 → Connection 증가 시 Task 증가 → 필요 시 EC2 증가</p><p><strong>Scale-In:</strong> 신규 연결 차단 → Task Drain/종료 → EC2 Drain → EC2 축소</p></blockquote><hr><h4>Scale-Out</h4><p>AWS의 Auto Scaling 기능을 사용해 <strong>WebSocket 연결 증가 시 Task와 EC2 Capacity를 단계적으로 확장</strong>한다.</p><p><strong>[AWS 기본 제공 기능]</strong></p><ul><li><p><strong>ECS Service Auto Scaling</strong></p><ul><li><p>Active Connection 증가 시 Task 수 확장</p></li><li><p>Scheduled Scaling / Target Tracking / Step Scaling 지원</p></li></ul></li><li><p><strong>ECS Capacity Provider Managed Scaling</strong></p><ul><li><p>증가한 Task를 배치할 EC2 Capacity가 부족하면 ASG를 통해 EC2 확장</p></li></ul></li></ul><p><strong>[StockSpoon에서 튜닝할 부분]</strong></p><ul><li><p><strong>Primary Metric (Auto Scaling이 가장 먼저 보는 핵심 지표): <code inline="">Active WebSocket Connections / Task (Task당 Active WebSocket Connections)</code></strong></p><ul><li><p>WebSocket은 연결을 장시간 유지하므로 Task가 담당하는 실제 연결 수를 Scaling 기준으로 사용</p></li><li><p>Target 값은 Load Test에서 확인한 Task당 안정 Connection 수로 결정</p></li></ul></li><li><p><strong><code inline="">targetCapacity = 100%</code>로 시작</strong></p><ul><li><p>개장 Peak는 Scheduled Scaling으로 미리 대응할 수 있으므로 초기에는 AWS 기본값을 사용해 EC2 Capacity를 최대한 활용</p></li><li><p>운영 후 Task가 EC2 생성 대기로 <code inline="">PENDING</code> 상태에 머무는 문제가 확인되면 <strong>90% 또는 80%로 낮춰 Spare Capacity 확보</strong></p></li></ul></li><li><p><strong>Scheduled Scaling</strong></p><ul><li><p><strong>09시 개장 전에 Task와 EC2를 선확장</strong></p></li><li><p>EC2 기동 및 ECS 등록 시간을 기다리느라 개장 직후 대응이 늦어지는 것을 방지</p></li><li><p>예상 이상의 증가분만 Dynamic Scaling으로 대응</p></li></ul></li><li><p><strong><code inline="">instanceWarmupPeriod</code></strong></p><ul><li><p>EC2 생성 직후가 아니라 <strong>ECS Cluster 등록 및 Task 배치가 가능한 시점까지를 Scaling 대기시간에 반영</strong></p></li><li><p>AWS 기본값 <strong>300초</strong>에서 시작</p></li><li><p>실제 <code inline="">EC2 시작 → ECS 등록 → Task 배치 가능</code> 시간을 측정한 후 조정</p></li></ul></li><li><p><strong>Scaling Step Size</strong></p><ul><li><p>현재 초기 클러스터가 EC2 2대 규모이므로, 한 번의 Scale-Out에서 과도하게 Capacity가 증가하지 않도록 <strong>1대 단위 Scale-Out부터 시작</strong>하고 실제 확장 속도를 확인한 후 Step Size를 조정한다.</p></li><li><p>실제 운영에서 확장 속도가 부족하면 Step Size 증가</p></li></ul></li></ul><hr><h4>Scale-In</h4><p>부하 감소 시에는 <strong>WebSocket 연결이 유지 중인 Task나 EC2가 갑자기 제거되지 않도록 Drain 후 축소</strong>한다.</p><p><strong>[AWS 기본 제공 기능]</strong></p><ul><li><p><strong>ALB Target Draining</strong></p><ul><li><p>종료 대상 Task에 신규 연결 전달을 중단하고 기존 연결 종료 대기</p></li></ul></li><li><p><strong>ECS Task 종료</strong></p><ul><li><p>정상 종료 신호인 <code inline="">SIGTERM</code>을 전달하고 정상 종료 시간을 제공</p></li></ul></li><li><p><strong>Managed Instance Draining</strong></p><ul><li><p>EC2 종료 전 신규 Task 배치를 중단하고 실행 중인 Task부터 정리</p></li></ul></li><li><p><strong>Managed Termination Protection</strong></p><ul><li><p>Task가 남아 있는 EC2가 먼저 종료되는 것을 방지</p></li></ul></li></ul><p><strong>[StockSpoon에서 튜닝할 부분]</strong></p><ul><li><p><strong>ALB <code inline="">deregistration_delay = 120초</code></strong></p><ul><li><p>AWS 기본값 300초는 평균 세션 약 100초에 비해 길어 Scale-In이 늦어질 수 있음</p></li><li><p>평균 세션 종료 시간을 확보하면서 불필요한 Capacity 유지 시간을 줄이기 위해 <strong>초기 120초</strong> 적용</p></li><li><p>운영 후 실제 Connection Duration을 기준으로 조정</p></li></ul></li><li><p><strong><code inline="">managedDraining = ENABLED</code></strong></p><ul><li><p>EC2 자체를 줄일 때 쓰는 보호 기능, EC2가 Scale-In 대상이 되면 ECS가 그 인스턴스를 <code inline="">DRAINING</code> 상태로 바꾸고 <code inline="">신규 Task 배치 중단 → 실행 중 Task 정리 → EC2 종료</code>순서로 처리</p></li><li><p>EC2 Scale-In 전에 실행 중인 Task를 먼저 정리하도록 설정</p></li></ul></li><li><p><strong><code inline="">managedTerminationProtection = ENABLED</code></strong></p><ul><li><p>WebSocket Task가 실행 중인 EC2가 ASG에 의해 먼저 종료되지 않도록 보호</p></li><li><p>사용하기 위해서는 Managed Scaling도 함께 활성화되어 있어야 하고 ASG의 Instance Scale-In Protection도 필요 (<a href="https://docs.aws.amazon.com/cli/latest/reference/ecs/create-capacity-provider.html?utm_source=chatgpt.com">AWS</a>)</p></li></ul></li></ul></body></html>### 1. 사용자 트래픽 산정

* MAU: **100,000**
* DAU: **65,000**
* 1인당 일 방문: **6회**
* 일 방문: `65,000 × 6 = 390,000회`
* 평균 세션: **100초**

  * 평균 세션 시간은 영웅문S#의 월 총 사용시간과 실행횟수를 이용해 실행 1회당 약 93.5초로 역산하였으며, 설계값은 100초로 설정하였습니다.
* Base WebSocket 동접: `390,000 × 100 ÷ 86,400 ≈ 451명`

### 2. 실시간 종목 범위

* 대상 종목: **200개**
* 재선정 주기: **분기별**
* 데이터 공급원: **키움증권 REST API + WebSocket**
* 대상 데이터:

  * 현재가/체결: `0B 주식체결`
  * 호가: `0D 주식호가잔량`
* 200개 종목은 **현재가와 호가를 모두 상시 구독**

### 3. 화면별 실시간 구독 수

* 홈 보유 종목: 설계값 **5개**
* 관심종목: 설계값 **14개**

| 화면    | 실시간 데이터              | 구독 수             |
| ----- | -------------------- | ---------------- |
| 홈     | 보유 종목 + KOSPI/KOSDAQ | **5 + 2 = 7개**   |
| 관심종목  | 관심 종목 + KOSPI/KOSDAQ | **14 + 2 = 16개** |
| 종목 상세 | 해당 종목 현재가            | **1개**           |
| 호가    | 해당 종목 호가             | **1개**           |

> 홈 화면은 사용자가 실제 보유한 종목을 표시한다. 선행 연구에서 개인 투자자의 실제 보유 종목 수는 평균 6.5개, 중앙값 4개로 보고되어, 초기 설계에서는 **5개 종목을 실시간 표시**하는 것으로 가정한다.
>
> 관심종목은 투자자 Watchlist의 평균 종목 수가 **13.5개**로 보고된 연구를 참고하여 **14개**로 설정한다. (근거자료: https://abfer.org/media/abfer-events-2023/annual-conference/papers-investment/AC23P3098-What-is-in-Investors-Information-Sets.pdf?utm_source=chatgpt.com)

### 4. 화면별 사용자 비율

V2 사용자 시나리오를 기반으로 실시간 화면 등장 횟수를 가중

* 구매 20%
* 판매 20%
* 단순 조회 60%

| 화면    | 비율        |
| ----- | --------- |
| 홈     | **33.3%** |
| 관심종목  | **9.5%**  |
| 종목 상세 | **33.3%** |
| 호가    | **23.8%** |

> 실제 화면 체류시간 데이터가 없는 상태이므로, 사용자 시나리오의 화면 등장 횟수를 이용한 초기 Proxy로 사용

### 5. Base Client 구독 부하

Base 동접 **451명**에 화면 비율을 적용하여 구한 값

따라서, Base 기준으로

* WebSocket 연결: **약 451개**
* 실시간 Client 구독 관계: **약 2,000개**
* 사용자 1명당 평균 구독: `1,995 ÷ 451 ≈ 4.42개`

| 화면     | 동시 사용자   | 1인 구독 | 동시 구독 관계    |
| ------ | -------- | ----- | ----------- |
| 홈      | 약 150명   | 7     | **1,050**   |
| 관심종목   | 약 43명    | 16    | **688**     |
| 종목 상세  | 약 150명   | 1     | **150**     |
| 호가     | 약 107명   | 1     | **107**     |
| **합계** | **451명** | -     | **약 1,995** |

### 6. Upstream / Downstream 분리

> 주의: 키움 구독과 Client 구독을 분리해서 보아야 한다.
>
> * 키움 실시간 구독량 = 200종목 기준
> * StockSpoon Fan-out 부하 = 사용자 구독 관계 기준

* Upstream: `키움 → Market Data Server`

  * 대상: **고정 200종목**
  * 현재가 + 호가 **상시 구독**
  * Client 수와 무관하게 200종목만 수신
* Downstream: `Market Data Server → Redis → WebSocket Server → Client`

  * Base 동접: **451명**
  * Client 구독 관계: **약 2,000개**
  * 동일 종목을 여러 사용자가 보는 경우 서버에서 Fan-out

### 7. **StockSpoon Client 전송 정책**

키움에서 수신한 실시간 이벤트를 Client에 그대로 전달하지 않고, **일정 시간 동안 발생한 변경사항을 Coalescing / Batching하여 전송**한다.

StockSpoon은 실제 초단타 거래 서비스가 아닌 **모의투자 서비스**이므로 모든 Tick을 그대로 전달하기보다, 사용자에게 필요한 최신 상태를 일정 주기로 묶어 전달하는 방식을 사용한다.

예를 들어 관심종목 14개가 동시에 변경되더라도 14개의 Frame을 개별 전송하지 않고, **500ms 동안 변경된 데이터를 하나의 Frame으로 묶어 전송**한다.

| 화면    | 전송 주기             | [근거](https://ibkrcampus.com/docs/web-api/v1/endpoints/market-data/market-data-update-frequency?utm_source=chatgpt.com)                         |
| ----- | ----------------- | -------------------------- |
| 홈     | **500ms / 2회/s**  | IBKR Watchlist 500ms       |
| 관심종목  | **500ms / 2회/s**  | IBKR Watchlist 500ms       |
| 종목 상세 | **500ms / 2회/s**  | 일반 시세 동일 정책                |
| 호가    | **100ms / 10회/s** | OKX·[Bybit](https://bybit-exchange.github.io/docs/v5/websocket/public/orderbook?utm_source=chatgpt.com) Order Book 100ms |

> * **일반 시세**
>
>   * 홈 / 관심종목 / 종목 상세는 **500ms 단위로 최신 데이터를 묶어 전송**
>   * 실제 대형 증권사인 IBKR의 Watchlist 시세가 **500ms 단위로 갱신되는 사례**를 참고 ([근거](https://ibkrcampus.com/docs/web-api/v1/endpoints/market-data/market-data-update-frequency?utm_source=chatgpt.com))
> * **호가**
>
>   * 호가는 일반 시세보다 변화가 빠르므로 **100ms 단위로 최신 Snapshot을 전송**
>   * 주요 거래소의 Order Book에서 **100ms 단위 Push**를 제공하는 사례를 참고 (OKX, [Bybit](https://bybit-exchange.github.io/docs/v5/websocket/public/orderbook?utm_source=chatgpt.com))

#### Payload 설계값

키움 원본 데이터를 그대로 Client에 전달하지 않고, 화면에 필요한 필드만 추출하여 JSON으로 가공한다.

| Payload       | 실제 예시 JSON 크기 | 초기 설계값   |
| ------------- | ------------- | -------- |
| 현재가 1종목       | **약 116B**    | **150B** |
| 홈 5종목 Batch   | **약 321B**    | **400B** |
| 관심 14종목 Batch | **약 816B**    | **1KB**  |
| 10단계 호가       | **약 357B**    | **400B** |

> **Payload 설계 기준**
>
> * 현재가: `type, symbol, price, change, changeRate, volume, timestamp` → 약 **116B** → 설계값 **150B**
> * 호가: `symbol + 매도 10단계(price, qty) + 매수 10단계(price, qty) + timestamp` → 약 **357B** → 설계값 **400B**
> * 실제 구현 후 직렬화 크기로 보정

#### Base Client 전송 부하

따라서 Base 동접 **451명** 기준:

* WebSocket Connections: **451개**
* Outbound: **약 1,756 frame/s**
* Application Payload Network Out: **약 0.68MB/s**

> 위 Network Out은 Payload 기준이며 WebSocket / TLS / TCP 등의 프로토콜 오버헤드는 포함하지 않는다.

| 화면     | 동시 사용자   | 전송 빈도 | Payload | Frame/s             | Network Out   |
| ------ | -------- | ----- | ------- | ------------------- | ------------- |
| 홈      | 150명     | 2회/s  | 400B    | **300**             | **120KB/s**   |
| 관심종목   | 43명      | 2회/s  | 1KB     | **86**              | **약 88KB/s**  |
| 종목 상세  | 150명     | 2회/s  | 150B    | **300**             | **45KB/s**    |
| 호가     | 107명     | 10회/s | 400B    | **1,070**           | **428KB/s**   |
| **합계** | **451명** | -     | -       | **약 1,756 frame/s** | **약 681KB/s** |

### 8. WebSocket 서버 스펙 및 확장 전략

WebSocket 서버의 초기 스펙은 **StockSpoon과 부하 형태가 유사한 공개 벤치마크를 참고해 선정**하고, 실제 예상 부하를 재현한 Load Test를 통해 최종 확정한다.

#### 초기 기준 부하

* 동시 연결: **451 Connections**
* 전송량: **약 1,756 frame/s**
* Network Out: **약 0.68 MB/s**
* Payload: **150B ~ 1KB**

#### 벤치마크 및 초기 인프라

WSO2 공식 WebSocket 성능 테스트에서는 `c5.large(2 vCPU / 4 GiB)` 환경에서 **400 Connections × 5 events/s × 500B**, 약 **2,000 msg/s**를 오류 없이 처리했다. ([[WSO2 API Manager](https://apim.docs.wso2.com/en/4.4.0/install-and-setup/setup/deployment-best-practices/performance-tests-results-async/?utm_source=chatgpt.com)](https://apim.docs.wso2.com/en/4.4.0/install-and-setup/setup/deployment-best-practices/performance-tests-results-async/?utm_source=chatgpt.com))

| 항목         | WSO2 Benchmark     | StockSpoon Base   |
| ---------- | ------------------ | ----------------- |
| Connection | **400**            | **451**           |
| 처리량        | **2,000 msg/s**    | **1,756 frame/s** |
| Payload    | **500B**           | **150B ~ 1KB**    |
| 서버 자원      | **2 vCPU / 4 GiB** | -                 |

> StockSpoon의 Base 부하와 유사하므로 초기 용량 산정의 참고 기준으로 사용하되, 구현 방식이 다르므로 최종 처리량은 Load Test로 검증한다.

#### 초기 EC2 및 Task 구성

초기 EC2는 동일한 CPU·Memory 비율의 `c7a.large(2 vCPU / 4 GiB)`를 사용한다. AWS 기준 `c7a.large`의 네트워크 대역폭은 최대 **12.5 Gbps**다.

최소 EC2 2대를 유지하고 Task를 서로 다른 인스턴스에 분산하여 **인스턴스 단위 장애가 전체 WebSocket 연결에 영향을 주는 위험을 완화**한다.

| 항목                | 초기값                |
| ----------------- | ------------------ |
| EC2               | **c7a.large**      |
| EC2 자원            | **2 vCPU / 4 GiB** |
| Task / EC2        | **1개**             |
| ECS Min / Desired | **2 / 2**          |
| ECS Max           | **Load Test 후 결정** |
| ASG Min / Desired | **2 / 2**          |
| ASG Max           | **Load Test 후 결정** |

> **Scale-Out:** 개장 전 선확장 → Connection 증가 시 Task 증가 → 필요 시 EC2 증가
>
> **Scale-In:** 신규 연결 차단 → Task Drain/종료 → EC2 Drain → EC2 축소

---

### Scale-Out

AWS의 Auto Scaling 기능을 사용해 **WebSocket 연결 증가 시 Task와 EC2 Capacity를 단계적으로 확장**한다.

**[AWS 기본 제공 기능]**

* **ECS Service Auto Scaling**

  * Active Connection 증가 시 Task 수 확장
  * Scheduled Scaling / Target Tracking / Step Scaling 지원
* **ECS Capacity Provider Managed Scaling**

  * 증가한 Task를 배치할 EC2 Capacity가 부족하면 ASG를 통해 EC2 확장

**[StockSpoon에서 튜닝할 부분]**

* **Primary Metric (Auto Scaling이 가장 먼저 보는 핵심 지표): `Active WebSocket Connections / Task (Task당 Active WebSocket Connections)`**

  * WebSocket은 연결을 장시간 유지하므로 Task가 담당하는 실제 연결 수를 Scaling 기준으로 사용
  * Target 값은 Load Test에서 확인한 Task당 안정 Connection 수로 결정
* **`targetCapacity = 100%`로 시작**

  * 개장 Peak는 Scheduled Scaling으로 미리 대응할 수 있으므로 초기에는 AWS 기본값을 사용해 EC2 Capacity를 최대한 활용
  * 운영 후 Task가 EC2 생성 대기로 `PENDING` 상태에 머무는 문제가 확인되면 **90% 또는 80%로 낮춰 Spare Capacity 확보**
* **Scheduled Scaling**

  * **09시 개장 전에 Task와 EC2를 선확장**
  * EC2 기동 및 ECS 등록 시간을 기다리느라 개장 직후 대응이 늦어지는 것을 방지
  * 예상 이상의 증가분만 Dynamic Scaling으로 대응
* **`instanceWarmupPeriod`**

  * EC2 생성 직후가 아니라 **ECS Cluster 등록 및 Task 배치가 가능한 시점까지를 Scaling 대기시간에 반영**
  * AWS 기본값 **300초**에서 시작
  * 실제 `EC2 시작 → ECS 등록 → Task 배치 가능` 시간을 측정한 후 조정
* **Scaling Step Size**

  * 현재 초기 클러스터가 EC2 2대 규모이므로, 한 번의 Scale-Out에서 과도하게 Capacity가 증가하지 않도록 **1대 단위 Scale-Out부터 시작**하고 실제 확장 속도를 확인한 후 Step Size를 조정한다.
  * 실제 운영에서 확장 속도가 부족하면 Step Size 증가

---

### Scale-In

부하 감소 시에는 **WebSocket 연결이 유지 중인 Task나 EC2가 갑자기 제거되지 않도록 Drain 후 축소**한다.

**[[AWS](https://docs.aws.amazon.com/cli/latest/reference/ecs/create-capacity-provider.html?utm_source=chatgpt.com) 기본 제공 기능]**

* **ALB Target Draining**

  * 종료 대상 Task에 신규 연결 전달을 중단하고 기존 연결 종료 대기
* **ECS Task 종료**

  * 정상 종료 신호인 `SIGTERM`을 전달하고 정상 종료 시간을 제공
* **Managed Instance Draining**

  * EC2 종료 전 신규 Task 배치를 중단하고 실행 중인 Task부터 정리
* **Managed Termination Protection**

  * Task가 남아 있는 EC2가 먼저 종료되는 것을 방지

**[StockSpoon에서 튜닝할 부분]**

* **ALB `deregistration_delay = 120초`**

  * AWS 기본값 300초는 평균 세션 약 100초에 비해 길어 Scale-In이 늦어질 수 있음
  * 평균 세션 종료 시간을 확보하면서 불필요한 Capacity 유지 시간을 줄이기 위해 **초기 120초** 적용
  * 운영 후 실제 Connection Duration을 기준으로 조정
* **`managedDraining = ENABLED`**

  * EC2 자체를 줄일 때 쓰는 보호 기능, EC2가 Scale-In 대상이 되면 ECS가 그 인스턴스를 `DRAINING` 상태로 바꾸고 `신규 Task 배치 중단 → 실행 중 Task 정리 → EC2 종료`순서로 처리
  * EC2 Scale-In 전에 실행 중인 Task를 먼저 정리하도록 설정
* **`managedTerminationProtection = ENABLED`**

  * WebSocket Task가 실행 중인 EC2가 ASG에 의해 먼저 종료되지 않도록 보호
  * 사용하기 위해서는 Managed Scaling도 함께 활성화되어 있어야 하고 ASG의 Instance Scale-In Protection도 필요 ([AWS](https://docs.aws.amazon.com/cli/latest/reference/ecs/create-capacity-provider.html?utm_source=chatgpt.com))