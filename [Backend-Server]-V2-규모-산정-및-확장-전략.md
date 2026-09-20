## 목차
- [1. 서비스 개요 및 트래픽 산정](#1-서비스-개요-및-트래픽-산정)
- [2. 서비스 성장성을 고려한 설계 방향](#2-서비스-성장성을-고려한-설계-방향)
- [3. 예약 일정 기반 자동 확장 (Scheduled Scaling)](#3-예약-일정-기반-자동-확장-scheduled-scaling)
- [4. 대상 추적 기반 동적 확장 (Target Tracking)](#4-대상-추적-기반-동적-확장-target-tracking)
- [5. 용량 제공자 자원 최적화 (Capacity Provider)](#5-용량-제공자-자원-최적화-capacity-provider)

---

## 1. 서비스 개요 및 트래픽 산정

### 트래픽 산정

V2는 **MAU 10만**을 기준으로 트래픽을 산정하였다.

- **Base RPS:** 약 31 RPS
  - `390,000 방문 ÷ 86,400초 × 방문당 6.8 API ≈ 30.7 RPS`
- **장중 평균:** 약 52 RPS
  - 증권 앱 장중 이용량을 평상시 대비 약 **1.7배**로 적용
  - `31 × 1.7 ≈ 52.7 RPS`
- **장 시작 Peak:** 약 65 RPS
  - 09~10시 이용량을 평상시 대비 약 **2.1배**로 적용
  - `31 × 2.1 ≈ 65.1 RPS`
- **20% Headroom 포함 설계 Peak:** 약 80 RPS
  - `65 × 1.2 = 78 RPS ≈ 80 RPS`

### 스펙

- Backend Task 초기 스펙은 **1 vCPU / 2 GiB**로 선정한다.
  - `1 vCPU / 2 GiB`는 Spring Boot의 절대적인 권장 스펙이 아니라, **실측 데이터가 없는 설계 단계에서 공개 Spring Boot 벤치마크를 참고한 초기 스펙**이다.

  > Spring Boot 4.1.1 / JDK 25 공개 벤치마크에서 `0.5 vCPU`는 약 108 RPS를 처리했지만 CPU Throttling이 약 97% 발생했다. 반면 `1 vCPU`에서는 약 255 RPS 처리 시 p99 79ms, CPU Throttling 약 33%로 개선되었다. 해당 수치를 StockSpoon의 실제 처리 한계로 사용하지 않고 **Task CPU 스펙 선정 참고자료**로 활용한다. ([@ankurm](https://ankurm.com/spring-boot-4-kubernetes-probes-graceful-shutdown-cpu-limits-hpa/))
  >
  > | CPU | 처리량 | p99 | CPU Throttling |
  > | --- | --- | --- | --- |
  > | 0.5 vCPU | 약 108 RPS | 200ms | 약 97% |
  > | **1 vCPU** | **약 255 RPS** | **79ms** | **약 33%** |

- ECS on EC2의 초기 인스턴스는 **m7a.large (2 vCPU / 8 GiB)**를 사용한다.
  - AWS 공식 사양상 `m7a.large`는 **2 vCPU / 8 GiB**의 범용 인스턴스이며, Application Server 같은 일반적인 서버 워크로드에 적합하다. ([Amazon Web Services, Inc.](https://aws.amazon.com/ec2/instance-types/m7a/))
  - Task 하나가 `1 vCPU / 2 GiB`이므로 CPU 기준으로 **EC2 한 대당 최대 2개의 Backend Task**를 배치할 수 있다.

| 항목 | 초기 설정 |
| --- | --- |
| Backend Task | **1 vCPU / 2 GiB** |
| ECS Task | **Min 2 / Desired 2 / Peak 3 / Max 4** |
| Scheduling Strategy | **REPLICA** |
| Placement Strategy | **spread(instanceId)** |
| EC2 | **m7a.large (2 vCPU / 8 GiB)** |
| ASG | **Min 2 / Desired 2 / Max 3** |

> 평상시에는 `spread(instanceId)`를 사용하여 Task를 서로 다른 EC2에 최대한 분산한다.
>
> Scale-out 시 기존 EC2의 남은 CPU / Memory를 활용할 수 있도록 `distinctInstance`는 적용하지 않으며, EC2 한 대에 여러 Backend Task 배치를 허용한다.

---

## 2. 서비스 성장성을 고려한 설계 방향

StockSpoon은 현재 V2 기준 **MAU 10만**을 목표 부하로 산정하고 있다. 다만 벤치마킹한 서비스가 약 5년에 걸쳐 MAU 10만에 도달한 뒤, 약 1년 만에 **150만 MAU까지 빠르게 성장한 사례**가 있어 현재 트래픽만을 기준으로 서버 용량을 고정하지 않는다.

따라서 서비스 성장에 따라 Backend Task와 EC2 Capacity를 각각 확장할 수 있도록 **`ECS Service Auto Scaling + ASG Capacity Provider`** 구조를 사용한다.

또한 비용 절감만을 위해 Backend를 Task 1개와 EC2 1대로 운영할 경우, 해당 인스턴스 장애가 Backend 전체 장애로 이어질 수 있다. 이를 방지하기 위해 **평상시에도 최소 2개의 Backend Task와 2대의 EC2를 유지하여 인스턴스 단위의 단일 장애점을 줄인다.**

> **AWS:** Auto Scaling에는 Metric 수집, Alarm 평가, 새로운 Task Provisioning까지 시간이 필요하므로 단기적인 트래픽 증가를 처리할 수 있도록 일정한 Headroom을 유지하는 것이 필요하며, 일반적인 시작점으로 60~80% 수준의 Utilization Target을 권장한다. ([AWS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/capacity-availability-best-practice.html))

**설계 우선순위**

1. 증가하는 사용자 트래픽을 안정적으로 처리
2. 단일 인스턴스 장애 및 Peak/Burst 상황에서 서비스 중단과 서버 포화 방지
3. 필요한 시점에만 Capacity를 확장하여 비용 효율 확보

> 현재는 ALB는 AWS 요구사항에 따라 2개 AZ의 Public Subnet에 구성하고, ECS/EC2 Application Workload는 Single-AZ 중심으로 운영한다. EC2/Task 장애 대응을 우선하며, 향후 SLA 요구가 높아지면 Application Workload와 Database까지 Multi-AZ로 확장한다.

---

## 3. 예약 일정 기반 자동 확장 (Scheduled Scaling)

평상시에는 장애 대응을 위해 **Backend Task 2개를 기본으로 유지**한다.

장 시작 시간인 09시는 트래픽 증가를 미리 예상할 수 있으므로, 실제 부하가 발생한 후 Scale-out하는 것이 아니라 개장 전에 Task를 추가한다.

| 시간 | Desired Task | 목적 |
| --- | --- | --- |
| 평상시 | **2** | 기본 이중화 및 평상시 트래픽 처리 |
| 08:40 | **3** | 장 시작 Peak 사전 대응 |
| 09:00~10:00 | **3 이상** | Peak 처리 + Target Tracking 추가 확장 |
| Peak 종료 후 | **2** | 기본 Capacity로 복귀 |

예상보다 높은 트래픽이 발생하면 Scheduled Scaling에 더해 Target Tracking이 추가 Scale-out을 수행하도록 구성한다.

> **AWS:** Scheduled Scaling은 예측 가능한 Load 변화에 맞춰 특정 시간에 Task 수를 미리 증가 또는 감소시킬 수 있으며, 이를 통해 **충분한 Task를 확보하면서도 필요하지 않은 시간에는 과도한 Provisioning을 줄여 비용과 성능을 함께 최적화**할 수 있다. ([AWS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-autoscaling-schedulescaling.html))

---

## 4. 대상 추적 기반 동적 확장 (Target Tracking)

**초기 Target Tracking 기준 = `CPU 사용률 60%`**

- CPU가 거의 포화된 뒤 Scale-out을 시작하면 새로운 Task가 준비되는 동안 응답 지연이나 오류가 증가할 수 있다. StockSpoon은 사용자가 빠르게 증가할 가능성이 있는 서비스이므로 CPU를 최대한 활용하는 것보다 **일정한 여유 Capacity를 확보하여 트래픽 증가를 안정적으로 처리하는 방향**을 우선한다.
- AWS가 제시하는 60~80% 수준의 활용률 범위 중 안정성을 우선해 낮은 값을 선택했으며, 이를 통해 약 40%의 CPU Headroom을 확보해 순간적인 트래픽 증가와 Scale-out 지연에 대응한다.

> **AWS:** Auto Scaling은 즉시 이루어지지 않으므로 Short-term Burst를 처리하기 위한 Headroom이 필요하며, **60~80% 수준의 Scaling Target**을 좋은 시작점으로 제시한다. ([AWS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/capacity-availability-best-practice.html))

- Memory는 요청량과 반드시 비례한다고 보기 어렵기 때문에 초기 Auto Scaling 기준에서는 제외하고, Monitoring 지표로 활용한다.

---

## 5. 용량 제공자 자원 최적화 (Capacity Provider)

**초기 설정: `targetCapacity = 100%`**

* Backend는 장애 대응을 위해 **EC2 2대를 최소 구성으로 유지**한다.
* `spread(instanceId)`를 사용해 Backend Task를 두 EC2에 최대한 분산한다.
* `m7a.large(2 vCPU / 8 GiB)`에 `1 vCPU / 2 GiB` Task를 1개씩 배치하므로, **각 EC2 내부에도 추가 Task를 수용할 여유가 있다.**

```text
EC2-1 → Task A + 추가 Task 배치 가능
EC2-2 → Task B + 추가 Task 배치 가능
```

따라서 초기에는 **별도의 Spare EC2 Capacity를 추가 확보하지 않고 `targetCapacity=100%`로 운영**한다.

### targetCapacity=90%를 사용하지 않는 이유

* `targetCapacity=90%`는 약 **10%의 Spare Capacity**를 별도로 확보하는 설정이다.
* 하지만 현재 Backend는 **EC2 2대를 최소 구성으로 운영하는 소규모 ASG**이므로, 10%의 여유를 세밀하게 확보하기 어렵다. 실제로는 추가 EC2가 필요한 형태로 이어질 수 있다.
* 또한 AWS는 `targetCapacity < 100%`에서 `spread`를 우선 적용하면 Spare Capacity까지 Task 배치에 사용되어 불필요한 Scale-out이 발생할 수 있으므로, **`binpack`을 `spread`보다 우선 적용**하도록 안내한다.
* Backend는 비용 효율보다 **EC2 장애 분산을 위한 `spread(instanceId)`를 우선**하고, 각 EC2 내부에도 추가 Task를 배치할 여유가 있으므로 초기에는 `targetCapacity=100%`로 운영한다.

```text
Placement Strategy = spread(instanceId)
targetCapacity      = 100%
```

- 운영 후 Task `PENDING` 또는 EC2 Provisioning 지연이 실제 문제로 확인되면 `targetCapacity < 100%`를 통한 Spare Capacity 확보를 다시 검토한다.
