### V1 DB의 한계
| 병목 자원 | DB에서 발생하는 문제 | 사용자에게 보이는 현상 | 주요 모니터링 지표 |
|---|---|---|---|
| CPU 경쟁 | 애플리케이션 스레드와 `mysqld`가 CPU를 공유함 | SQL 실행시간 증가, API p95/p99 지연 증가 | 전체 CPU, `mysqld` CPU, load average |
| 메모리 경쟁 | JVM 힙·애플리케이션 캐시와 InnoDB Buffer Pool이 메모리 경쟁 | DB 캐시 적중률 하락, 디스크 읽기 증가 | Free Memory, Swap, Buffer Pool hit ratio |
| Swap/OOM | 메모리 부족으로 Swap 발생 또는 OOM Killer가 프로세스 종료 | DB 연결 끊김, 트랜잭션 실패, 서버 전체 장애 | Swap 사용량, OOM 로그, 프로세스 재시작 |
| 디스크 I/O 경쟁 | MySQL 데이터·Redo Log·Binlog와 애플리케이션 로그가 같은 디스크 사용 | Commit 지연, INSERT/UPDATE 지연, Replica lag 증가 | EBS latency, queue length, IOPS, throughput |
| 네트워크 경쟁 | API 트래픽, DB 접속, 복제 트래픽이 같은 네트워크 사용 | DB 응답 지연, 복제 지연, 연결 timeout | 네트워크 사용량, packet drop, Replica lag |
| 특정 앱의 트래픽 급증 | 한 앱의 배치·대량 조회가 DB 자원 독점 | 다른 앱의 API까지 함께 느려짐 | 앱별 QPS, 쿼리별 CPU·실행시간 |
| 배포·재시작 영향 | 앱 배포나 서버 재부팅이 DB에도 직접 영향 | 애플리케이션과 DB가 동시에 중단 | 재시작 이력, crash recovery 시간 |
| 장애 범위 확대 | 서버 한 대 장애 시 세 앱과 DB가 모두 중단 | 전체 서비스 장애 | Host health, system event |
| 확장 한계 | 앱만 늘리거나 DB만 키우는 독립 확장이 어려움 | 필요 이상으로 큰 서버를 사용하거나 병목 지속 | CPU·메모리·I/O별 사용률 |
| 보안 영향 | 앱 서버 침해 시 같은 호스트의 DB 접근 가능성 증가 | DB 전체 데이터 노출 위험 | 접근 로그, IAM·Security Group |

- V1에서는 MAU가 23명이었으므로 사용자 요청, DB에 저장할 유저 정보 모두 많지 않았기에 다른 애플리케이션과 함께 컴퓨팅 자원을 공유해도 문제없었지만, 서비스가 커지면서 DB 서버의 분리를 가장 먼저 고려할 수 밖에 없었다. 
  - v1 -> V2 변화 : 사용자 패턴이 단순 리포트 조회가 다였던 V1과 달리 V2는 모의투자 기능이 주요 패턴이 되면서 사용자의 수도 늘어났지만, 하루 방문 횟수, 예상 시나리오로 발생하는 요청 수도 대폭 상승하였다.
  
## 부하테스트 보고서
- 시나리오 작성 및 QPS 산정 근거
>   - [DB 설계 및 트러블슈팅](https://github.com/100-hours-a-week/KTB4-11th-wiki/wiki/DB-%EC%84%A4%EA%B3%84-%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85)
- 실제 서비스의 Backend 코드가 아니고, 단지 API를 통해 유추함 예상 SQL문 발생으로 작성한 부하 시나리오기에 매우 높은 예측은 힘들 지라도, t3.medium/t3.small로 peak 트래픽을 감당할 수 있을지 테스트를 통해 확인하고 싶었다. 
> t3.small은 진행하지 못하였습니다.

### 테스트 조건
- Peak 방문 QPS으로 Stress test 
  | 모드 | 방문 이벤트/s | 추가 체결 이벤트/s | Read SQL QPS | Write SQL QPS | R+W SQL QPS | Read : Write |
  |---|---:|---:|---:|---:|---:|---:|
  | stress | 10 | 19 | 152.5 | 102.5 | 255 | 59.80 : 40.20 | 
  
- 인스턴스 유형 : t3.medium
- EBS : gp3 100GiB/3,000 IOPS/125MiB/s (gp3 기본구성)

#### 테스트 관측값
| 항목 | 관측값 | 판단 |
|---|---:|---|
| DB CPU active | 부하구간 평균 17.3%, 최대 18.4% | 포화 징후 없음. 다만 t2.medium baseline 20%에 근접 |
| CPU iowait | 평균 11.5%, 최대 12.3% | I/O 대기 존재. 하지만 EBS 포화로 보이진 않음 |
| EBS Write IOPS | 최대 444/s | 3,000 IOPS의 약 15% |
| EBS Write throughput | 최대 6.9MiB/s | 125MiB/s의 약 5.5% |
| EBS queue | 최대 0.42 | 낮음. AWS의 3,000 IOPS 예시 queue depth 3보다 낮음 |
| EBS latency | 대략 1ms 전후, 사진상 최대 약 1.65ms | 양호 |
| MySQL | pending read/write 0, log wait 0, row lock/deadlock 0 | 내부 경합 없음 |
| 디스크 사용량 | 약 9.8% | 용량 여유 큼 |

-> t3.medium로 예상한 시나리오의 부하는 안정적으로 받을 수 있다.

## V2 DB 설계 시 적용하였던 우선순위

우선순위 | 항목 | StockSpoon 기준
-- | -- | --
P0 | **정합성** | 중복 주문, 잔액 오류, 보유 수량 불일치 방지
P1 | 장애대응 | 실제 금융자산보다 낮은 RTO·RPO 허용
P2 | 비용 | 위 조건을 만족하는 범위에서 최소화


- 위 우선순위를 기준으로 DB 서버를 위한 모든 기술을 선택하였다. 
  
## DB 서버 V2 배포 계획
- EC2 -> 2대
  - Instance type : t3.medium
  - EBS : gp3 100GiB/3,000 IOPS/125MiB/s
- ReplicaSet
  - Primary-Standby 두 대로 운영할 예정

## 근거
- V1의 한계로 DB 서버의 분리를 결정하였다.
- DB 서버의 Scale-up은 부하테스트로 결정되었지만, 단일 인스턴스로 DB서버를 운영할 경우 가장 큰 문제점은 **단일 장애 지점**
  - 단일 장애 지점을 보완할 수 있는 방법은 크게 두 가지가 있는데,
    - RDS
    - ReplicaSet
  
  - RDS
    - Multi AZ
      - 고가용성 
      - 동기 복제 지원 : Primary, Standby 데이터 동시 기록, 항상 100% 일치된 상태를 유지하는 데이터 복제 방식
      - 가장 비싼 금액 : 산정한 DB 스팩 기준 약 24만원
  
    - Single AZ
      - 자동 백업과 트랜잭션 로그를 이용해 보존 기간 내 특정 시점으로 복원 
      > https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html
        - 최신 복구 가능 시점이 5분 이내
        - 비동기 복제만 지원
      - 1대만 운영 시 가격 : 약 12만원
  - ReplicaSet (Primary-Standby)
    - 반동기 복제 지원 -> Commit된 데이터는 보장 가능
    - 자동 장애 대응 어려움 : 별도의 Failover Controller 필요
    - 사용시 수동 승격이 안정적이고 단순하게 운영 가능
    - 별도의 모니터링 툴을 달아야 함. 
    - 가격 : 약 12만원

=> 결론 : 가용성과 가격을 고려했을 때 Multi AZ로 운영해야하는 서비스는 아니라고 판단하여 포기. Single AZ RDS, ReplicaSet은 가격이 같으므로, 장애 대응 관점에서 Peak Time에 주로 DB 부하로 장애가 발생하기 쉬우므로, RDS 사용으로 손실하는 5분의 데이터와 비동기 복제 방식은 데이터 정합성에 큰 영향을 끼칠 것으로 생각하여 ReplicaSet으로 운영하는 것을 결정하였다. 
