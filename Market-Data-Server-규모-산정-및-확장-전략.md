<html><head></head><body><hr><h2>1. 역할</h2><p>Market Data Server는 <strong>키움증권 WebSocket을 통해 외부 실시간 시세를 수신하고, 서비스 내부에서 사용할 형태로 가공·전달하는 역할</strong>을 담당한다.</p><ul><li><p>대상 종목: <strong>200종목</strong></p></li><li><p>수신 데이터: <strong>현재가 + 호가</strong></p></li><li><p>대상 종목은 <strong>분기별로 재선정</strong></p></li><li><p>데이터 제공: <strong>키움증권 API</strong></p></li></ul><pre><code class="language-text">키움 WebSocket
      ↓
Market Data Server
      ↓
      ├─ Redis Snapshot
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
</code></pre><blockquote><p>Redis Stream은 <strong>Match Engine에만 사용</strong>한다.</p><ul><li><p>Match Engine은 “최신 현재가 조회”보다 <strong>새 현재가 이벤트가 도착했다는 사실과 처리 순서</strong>가 중요하므로, QuestDB polling보다 Redis Stream이 적합하다.</p></li><li><p>Redis Stream은 Consumer Group, ACK, 미처리 메시지 추적을 지원해 <strong>이벤트 유실 방지와 재처리</strong>에 유리하다. (<a href="https://redis.io/docs/latest/develop/data-types/streams/?utm_source=chatgpt.com">Redis Streams</a>)</p></li><li><p>AI는 과거 현재가·호가 데이터를 분석하는 용도이므로 <strong>QuestDB에서 시계열 데이터를 조회</strong>하도록 한다. (<a href="https://questdb.com/docs/query/sql/latest-on/?utm_source=chatgpt.com">QuestDB</a>)</p></li></ul></blockquote><hr><h2>2. 실시간 시세 입력량 산정</h2><p>현재는 실제 200종목 수신량이 없으므로, <strong>코스콤의 KRX 시세데이터 전송량을 기준으로 초기 EPS를 추정</strong>한다.</p><ul><li><p>KRX 시세데이터 일평균 전송량: <strong>108,784,234건</strong></p><ul><li><p>(<a href="https://m.koscom.co.kr/mobile/main/contents.do?menuNo=400105">코스콤</a>)</p></li></ul></li><li><p>2022년 KOSPI·KOSDAQ 상장회사: <strong>2,437개</strong></p><ul><li><p>(<a href="https://www.index.go.kr/unity/potal/eNara/sub/showStblGams3.do?freq=Y&amp;idx_cd=1079&amp;period=N&amp;stts_cd=107901">e-나라지표</a>)</p></li></ul></li><li><p>정규장: <strong>09:00~15:30 = 23,400초</strong></p></li></ul><pre><code class="language-text">108,784,234 ÷ 23,400
≈ 4,649 events/s

4,649 ÷ 2,437 × 200
≈ 382 events/s
</code></pre><p>따라서 초기 설계에서는 <strong>약 380 EPS</strong>를 200종목의 평균 실시간 시세 입력량 참고값으로 사용한다.</p><blockquote><p>KRX 전체 시세데이터를 종목 수 기준으로 단순 환산한 값이므로, 실제 현재가/호가 비율과 종목별 유동성은 반영하지 않는다.</p></blockquote><hr><h2>3. Market Data Server 처리량</h2><p>Market Data Server는 약 <strong>380 EPS</strong>를 수신하여 Redis와 QuestDB로 전달한다.</p><p>현재가 EPS를 <code inline="">P</code>, 호가 EPS를 <code inline="">O</code>라고 하면:</p><pre><code class="language-text">P + O ≈ 380 EPS
</code></pre><p>Redis 작업량은:</p><pre><code class="language-text">현재가: Snapshot + Pub/Sub + Stream = 3회
호가:   Snapshot + Pub/Sub          = 2회

Redis OPS
= 3P + 2O
= 760 + P ops/s
</code></pre><p>따라서 현재가/호가 비율이 확정되지 않은 현재 기준으로 <strong>약 760~1,140 Redis ops/s 범위</strong>로 볼 수 있다.</p><p>QuestDB에는 현재가·호가 전체를 저장하므로 <strong>380 rows/s</strong>를 초기 적재량으로 사용한다.</p><hr><h2>4. 추후 실측 및 보정</h2><p>실제 서비스 대상 200종목이 확정되면 키움 WebSocket을 직접 연결하여 다음 값을 측정한다.</p><ul><li><p>현재가 평균 / p95 / p99 / Peak EPS</p></li><li><p>호가 평균 / p95 / p99 / Peak EPS</p></li><li><p>전체 EPS 및 Network Bytes/s</p></li></ul><p>특히 <strong>09:00~10:00</strong> 구간을 측정하여 현재 사용한 <code inline="">약 380 EPS</code>와 비교하고, 결과에 따라 <strong>Redis 처리량·QuestDB 적재량·Market Data Task 스펙을 보정</strong>한다.</p><hr><h2>5. Market Data Task 초기 스펙</h2><ul><li><p><strong>Task:</strong> <code inline="">2 vCPU / 4 GiB</code></p></li><li><p><strong>초기 예상 입력량:</strong> 약 <code inline="">380 EPS</code></p></li><li><p><strong>주요 작업:</strong> WebSocket 수신 → 파싱/정규화 → Redis / QuestDB 전달</p></li></ul><h3>선정 근거</h3><p>WSO2 공식 WebSocket 성능 테스트에서는 <strong>AWS c5.large (2 vCPU / 4 GiB)</strong> 환경에서 최대 <strong>1,000 Connections × 10 events/s = 약 10,000 events/s</strong> 수준을 테스트하였다.</p><p>StockSpoon의 초기 예상 입력량은 약 <strong>380 EPS</strong>로 훨씬 낮으므로, 동일 스펙을 초기 Baseline으로 사용한다.</p>
항목 | WSO2 Benchmark | StockSpoon
-- | -- | --
CPU / Memory | 2 vCPU / 4 GiB | 2 vCPU / 4 GiB
Event 처리 규모 | 약 10,000 events/s | 약 380 EPS
용도 | WebSocket 처리 | 시세 수신·가공

<blockquote><p>실제 200종목 수신 후 CPU·Memory·Network 사용량을 확인하여 스펙을 보정한다.</p></blockquote><hr><h2>6. 가용성 구성</h2><p>Market Data Server는 시세 중단을 줄이기 위해 <strong>2개의 Task를 유지</strong>한다.</p><pre><code class="language-text">Task A: Active  - 키움 WebSocket 수신 및 처리
Task B: Standby - 장애 시 대체
</code></pre><ul><li><p>ECS Service의 <code inline="">desiredCount=2</code>를 사용해 Task 2개를 계속 실행한다.</p></li><li><p><code inline="">distinctInstance</code>를 적용해 두 Task를 서로 다른 EC2에 배치한다.</p></li><li><p>ECS는 Task가 종료되면 새 Task를 실행해 <strong>Task 개수와 실행 상태를 유지</strong>한다.</p><ul><li><p>(<a href="https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service_definition_parameters.html">AWS ECS 문서</a>)</p></li></ul></li><li><p>2개를 동시에 Active로 두면 Redis·QuestDB에 중복 저장될 수 있으므로, 초기에는 <strong>Active-Standby 구조</strong>를 검토한다.</p></li></ul><pre><code class="language-text">Task A → Active
  └─ 키움 WebSocket 구독 + 데이터 처리

Task B → Standby
  └─ 대기

Task A 장애
      ↓
Task B가 Active 전환
      ↓
키움 WebSocket 재연결
</code></pre><p>다만 ECS는 두 Task 중 하나를 Active, 다른 하나를 Standby로 자동 지정하지 않는다.</p><p>따라서 <strong>한 Task만 키움 WebSocket에 연결하도록 Leader Election을 별도로 구현</strong>해야 한다.</p><blockquote><p>즉, ECS는 <strong>Task 이중화와 장애 시 재실행</strong>을 담당하고, 실제 <strong>Active / Standby 역할 결정과 전환은 애플리케이션에서 구현</strong>한다.</p></blockquote><hr><h2>7. 확장 전략</h2><p>초기에는 <strong>Active 1 + Standby 1</strong>의 고정 2 Task로 운영한다.</p><ul><li><p>ECS Auto Scaling은 Task 수를 늘려주지만, 현재 구조에서는 Leader Lock을 가진 <strong>Active Task 1개만 키움 WebSocket을 처리</strong>하므로 Task만 추가해도 처리량은 증가하지 않는다.</p></li><li><p>AWS ECS Service Auto Scaling은 <code inline="">desiredCount</code>를 늘려 Task 개수를 확장하는 방식이다.</p><ul><li><p>(<a href="https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html">AWS ECS Service Auto Scaling</a>)</p></li></ul></li><li><p>따라서 200종목·약 380 EPS 수준에서는 우선 단일 Active Task의 CPU·Memory·Network 사용량을 모니터링하고, 필요하면 <strong>Scale-up</strong>으로 대응한다.</p></li><li><p>이후 종목 수나 EPS가 증가해 단일 Task 처리 한계를 넘으면 <strong>종목 단위 Sharding</strong>으로 확장한다.</p></li></ul><pre><code class="language-text">초기
200종목
→ Active 1 + Standby 1

확장
Shard A: 100종목 → Active + Standby
Shard B: 100종목 → Active + Standby
</code></pre><p>즉, Market Data Server의 Scale-out은 단순 Task 증가가 아니라 <strong>구독 종목을 여러 Active Task로 분할하는 Sharding 구조</strong>가 필요하다.</p></body></html>---

## 1. 역할

Market Data Server는 **키움증권 WebSocket을 통해 외부 실시간 시세를 수신하고, 서비스 내부에서 사용할 형태로 가공·전달하는 역할**을 담당한다.

* 대상 종목: **200종목**
* 수신 데이터: **현재가 + 호가**
* 대상 종목은 **분기별로 재선정**
* 데이터 제공: **키움증권 API**

```text
키움 WebSocket
      ↓
Market Data Server
      ↓
      ├─ Redis Snapshot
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
> * Match Engine은 “최신 현재가 조회”보다 **새 현재가 이벤트가 도착했다는 사실과 처리 순서**가 중요하므로, QuestDB polling보다 Redis Stream이 적합하다.
> * Redis Stream은 Consumer Group, ACK, 미처리 메시지 추적을 지원해 **이벤트 유실 방지와 재처리**에 유리하다. ([[Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/?utm_source=chatgpt.com)](https://redis.io/docs/latest/develop/data-types/streams/?utm_source=chatgpt.com))
> * AI는 과거 현재가·호가 데이터를 분석하는 용도이므로 **[QuestDB](https://questdb.com/docs/query/sql/latest-on/?utm_source=chatgpt.com)에서 시계열 데이터를 조회**하도록 한다. ([QuestDB](https://questdb.com/docs/query/sql/latest-on/?utm_source=chatgpt.com))

---

## 2. 실시간 시세 입력량 산정

현재는 실제 200종목 수신량이 없으므로, **[코스콤](https://m.koscom.co.kr/mobile/main/contents.do?menuNo=400105)의 KRX 시세데이터 전송량을 기준으로 초기 EPS를 추정**한다.

* KRX 시세데이터 일평균 전송량: **108,784,234건**

  * ([코스콤](https://m.koscom.co.kr/mobile/main/contents.do?menuNo=400105))
* 2022년 KOSPI·KOSDAQ 상장회사: **2,437개**

  * ([[e-나라지표](https://www.index.go.kr/unity/potal/eNara/sub/showStblGams3.do?freq=Y&idx_cd=1079&period=N&stts_cd=107901)](https://www.index.go.kr/unity/potal/eNara/sub/showStblGams3.do?freq=Y&idx_cd=1079&period=N&stts_cd=107901))
* 정규장: **09:00~15:30 = 23,400초**

```text
108,784,234 ÷ 23,400
≈ 4,649 events/s

4,649 ÷ 2,437 × 200
≈ 382 events/s
```

따라서 초기 설계에서는 **약 380 EPS**를 200종목의 평균 실시간 시세 입력량 참고값으로 사용한다.

> KRX 전체 시세데이터를 종목 수 기준으로 단순 환산한 값이므로, 실제 현재가/호가 비율과 종목별 유동성은 반영하지 않는다.

---

## 3. Market Data Server 처리량

Market Data Server는 약 **380 EPS**를 수신하여 Redis와 QuestDB로 전달한다.

현재가 EPS를 `P`, 호가 EPS를 `O`라고 하면:

```text
P + O ≈ 380 EPS
```

Redis 작업량은:

```text
현재가: Snapshot + Pub/Sub + Stream = 3회
호가:   Snapshot + Pub/Sub          = 2회

Redis OPS
= 3P + 2O
= 760 + P ops/s
```

따라서 현재가/호가 비율이 확정되지 않은 현재 기준으로 **약 760~1,140 Redis ops/s 범위**로 볼 수 있다.

QuestDB에는 현재가·호가 전체를 저장하므로 **380 rows/s**를 초기 적재량으로 사용한다.

---

## 4. 추후 실측 및 보정

실제 서비스 대상 200종목이 확정되면 키움 WebSocket을 직접 연결하여 다음 값을 측정한다.

* 현재가 평균 / p95 / p99 / Peak EPS
* 호가 평균 / p95 / p99 / Peak EPS
* 전체 EPS 및 Network Bytes/s

특히 **09:00~10:00** 구간을 측정하여 현재 사용한 `약 380 EPS`와 비교하고, 결과에 따라 **Redis 처리량·QuestDB 적재량·Market Data Task 스펙을 보정**한다.

---

## 5. Market Data Task 초기 스펙

* **Task:** `2 vCPU / 4 GiB`
* **초기 예상 입력량:** 약 `380 EPS`
* **주요 작업:** WebSocket 수신 → 파싱/정규화 → Redis / QuestDB 전달

### 선정 근거

WSO2 공식 WebSocket 성능 테스트에서는 **AWS c5.large (2 vCPU / 4 GiB)** 환경에서 최대 **1,000 Connections × 10 events/s = 약 10,000 events/s** 수준을 테스트하였다.

StockSpoon의 초기 예상 입력량은 약 **380 EPS**로 훨씬 낮으므로, 동일 스펙을 초기 Baseline으로 사용한다.

| 항목           | WSO2 Benchmark    | StockSpoon         |
| ------------ | ----------------- | ------------------ |
| CPU / Memory | 2 vCPU / 4 GiB    | **2 vCPU / 4 GiB** |
| Event 처리 규모  | 약 10,000 events/s | 약 380 EPS          |
| 용도           | WebSocket 처리      | 시세 수신·가공           |

> 실제 200종목 수신 후 CPU·Memory·Network 사용량을 확인하여 스펙을 보정한다.

---

## 6. 가용성 구성

Market Data Server는 시세 중단을 줄이기 위해 **2개의 Task를 유지**한다.

```text
Task A: Active  - 키움 WebSocket 수신 및 처리
Task B: Standby - 장애 시 대체
```

* ECS Service의 `desiredCount=2`를 사용해 Task 2개를 계속 실행한다.
* `distinctInstance`를 적용해 두 Task를 서로 다른 EC2에 배치한다.
* ECS는 Task가 종료되면 새 Task를 실행해 **Task 개수와 실행 상태를 유지**한다.

  * ([[AWS ECS 문서](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service_definition_parameters.html)](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service_definition_parameters.html))
* 2개를 동시에 Active로 두면 Redis·QuestDB에 중복 저장될 수 있으므로, 초기에는 **Active-Standby 구조**를 검토한다.

```text
Task A → Active
  └─ 키움 WebSocket 구독 + 데이터 처리

Task B → Standby
  └─ 대기

Task A 장애
      ↓
Task B가 Active 전환
      ↓
키움 WebSocket 재연결
```

다만 ECS는 두 Task 중 하나를 Active, 다른 하나를 Standby로 자동 지정하지 않는다.

따라서 **한 Task만 키움 WebSocket에 연결하도록 Leader Election을 별도로 구현**해야 한다.

> 즉, ECS는 **Task 이중화와 장애 시 재실행**을 담당하고, 실제 **Active / Standby 역할 결정과 전환은 애플리케이션에서 구현**한다.

---

## 7. 확장 전략

초기에는 **Active 1 + Standby 1**의 고정 2 Task로 운영한다.

* ECS Auto Scaling은 Task 수를 늘려주지만, 현재 구조에서는 Leader Lock을 가진 **Active Task 1개만 키움 WebSocket을 처리**하므로 Task만 추가해도 처리량은 증가하지 않는다.
* [AWS ECS Service Auto Scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html)은 `desiredCount`를 늘려 Task 개수를 확장하는 방식이다.

  * ([AWS ECS Service Auto Scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html))
* 따라서 200종목·약 380 EPS 수준에서는 우선 단일 Active Task의 CPU·Memory·Network 사용량을 모니터링하고, 필요하면 **Scale-up**으로 대응한다.
* 이후 종목 수나 EPS가 증가해 단일 Task 처리 한계를 넘으면 **종목 단위 Sharding**으로 확장한다.

```text
초기
200종목
→ Active 1 + Standby 1

확장
Shard A: 100종목 → Active + Standby
Shard B: 100종목 → Active + Standby
```

즉, Market Data Server의 Scale-out은 단순 Task 증가가 아니라 **구독 종목을 여러 Active Task로 분할하는 Sharding 구조**가 필요하다.