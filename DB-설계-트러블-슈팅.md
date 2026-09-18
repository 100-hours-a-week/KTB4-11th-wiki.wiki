# DB서버 부하테스트를 결심하게 된 이유

1. 신뢰성이 높은 지표들이 조사 중에 많이 발견되어 나의 QPS 정확도를 과대평가함.

https://aerospike.com/blog/how-charles-schwab-modernized-its-database-architecture-for-real-time/?utm_source=chatgpt.com

V2의 핵심 기능은 모의 투자이다. 그러므로 V2의 사용자 패턴은 주식 매매 플랫폼과 같다. 

첨부된 Aerospike의 글에 따르면, 장중 거래 시스템에 서비스(DB)를 제공하였고 초당 110만 건의 읽기 작업과 45만 건의 쓰기 작업이 측정되었다고 한다. (유사한 사용자 패턴을 가진 서비스의 DB 부하 쓰기, 읽기 비율을 알아냄)

이 지표를 보고 토스 증권의 MAU대비 DAU 비율과, 하루 7번의 방문 패턴이 관측된 것 까지 알아내었고,

> https://platum.kr/archives/161677
> 

토스증권의 AX 리서치를 통해 사용자 시나리오까지 믿을 만한 지표들로 구성하였으므로, 이정도로 많은 지표들의 신뢰성이 있으면 정확도가 높은 RPS, QPS가 나올 것이라는 확신이 들었다.

- 예상 QPS 계산
    
    ## 1. 사용자 시나리오 V2 기준으로 새로 작성
    
    ```
    V2의 페르소나는 주식을 경험한 적이 있고, 투자 실력을 기르고 싶은 주식 경험자이다.
     V1은 주식을 경험한 적이 없는 사회초년생이었고, 이번 페르소나는 더욱 적극적인 사용자 행동(AI 100%위임투자 -> 모의 투자)으로 주식 실력을 키우고 싶어하므로 주요 행동 패턴을 실제 투자 행동 패턴을 기준으로 작성하였다.
    ```
    
    > [참고] 토스증권의 UX Reaserch 블로그 - 사용자 행동 패턴에 대해 다룬 게시물이다. [https://toss.tech/article/uxresearcher-meets-investor](https://toss.tech/article/uxresearcher-meets-investor)
    > 
    
    #### V2 사용자 시나리오
    
    ```
    1. 구매 흐름 : 홈 → 관심 → 종목 상세 → 호가 → 구매하기 → 종목상세[차트] → 홈 → 마이페이지→ 주문내역
    2. 판매 흐름 : 홈 → 관심 → 종목 상세 → 호가 → 내 구매내역→ 판매하기 → 종목상세 → 홈 → 마이페이지 → 주문내역
    3. 단순 조회 흐름: 홈 → 검색 → 종목 상세 → 호가
    ```
    
    ## 2. API 수 계산
    
    ```
    1. 홈(홈 요약조회 1, 보유종목 목록 조회1 )  → 관심(관심 종목 목록조회1) → 종목 상세 → 호가 → 구매하기(주문 생성 1) → 종목상세[차트] → 홈(홈 요약조회1, 보유종목 목록 조회1)→ 마이페이지(내 정보 조회1, 계좌 요약 조회 1→ 주문내역(보유 종목 목록 조회 1)
    2. 홈 → 관심 → 종목 상세 → “ 호가 → 내 구매내역(내 주식 조회1 ) → 판매하기(주문생성 1) → 종목상세 → 홈 → 마이페이지 → 주문내역
    3. 홈 → 검색(키워드 기록 조회1, 종목검색 조회 1, 키워드기록 저장 1) → 종목 상세 → 호가
    ```
    
    와이어프레임과 API 문서를 확인하며 해당 화면에서 호출되는 API 수를 계산하였다. 그리고 Websocket API는 DB 부하에 아무 영향을 미치지 않으므로 제외하였다.
    
    ## 3. 가중치
    
    시나리오 3번은 단순 조회로 1,2번인 매매보다 훨씬 많은 비중을 차지할 것으로 예상하였다. 토스 증권 AX Research의 단순조회가 많이 나타난다는 보고와 매매가 가능한 시간이 한정적인 주식 시장의 특성을 반영하여, 3번 행동은 가중치를 3을 주어 1:1:3으로 시나리오 비율을 설정하였다.
    
    MAU는 일전에 10만으로 잡았고, DAU는 65,000으로 잡았다.
    
    > 토스증권 MAU 대비 DAU 비율 65%로 보고
    > 
    
    하루 3번 사용자가 조회한다고 가정하였다. (이 부분에 대한 근거는 준비하지 못하였습니다.)
    
    > 재태크 앱 방문 시간대 : [https://www.openads.co.kr/content/contentDetail?contsId=17874&utm_source=chatgpt.com](https://www.openads.co.kr/content/contentDetail?contsId=17874&utm_source=chatgpt.com)
    > 
    
    65,000명 × 6회 = 390,000 방문/일
    
    일 방문 수, 화면 당 API 수, API당 쿼리 수를 뽑아내었고,
    
    390,000 ÷ 86,400초 ≈ 4.514 방문/s
    
    ### 2. 시나리오 가중치
    
    | 시나리오 | 비중 | 읽기 | 쓰기 |
    | --- | --- | --- | --- |
    | 구매 흐름 | 20% | 13 | 1 |
    | 판매 흐름 | 20% | 14 | 1 |
    | 검색 흐름 3회 | 60% | 12 | 3 |
    
    가중 평균:
    
    ```
    읽기 = 13×0.2 + 14×0.2 + 12×0.6 = 12.6회/방문
    쓰기 = 1×0.2 + 1×0.2 + 3×0.6 = 2.2회/방문
    ```
    
    ## 3. Baseline
    
    ### 하루 전체 평균
    
    ```
    읽기 = 390,000 × 12.6 ÷ 86,400 ≈ 56.9 QPS
    쓰기 = 390,000 × 2.2 ÷ 86,400 ≈ 9.9 QPS
    전체 = 약 66.8 QPS
    ```
    
    | 구분 | 읽기 | 쓰기 | 전체 |
    | --- | --- | --- | --- |
    | Baseline | 약 57 QPS | 약 10 QPS | 약 67 QPS |
    
    하루 예상 SQL 요청량은:
    
    ```
    읽기: 4,914,000회
    쓰기: 858,000회
    전체: 5,772,000회
    ```
    
    ## 52%를 적용한 Peak 계산
    
    가정:
    
    ```
    DAU = 65,000명
    하루 방문 = 6회
    9~10시 방문 사용자 비율 = 52%
    ```
    
    ### 1. 피크 시간대 방문 사용자 수
    
    ```
    65,000 × 52% = 33,800명
    ```
    
    여기서는 **9~10시에 각 사용자가 한 번 방문한다**고 가정한다.
    
    하루 6회 방문은 일평균 트래픽 계산에 반영하고, 52% 피크 사용자 계산에 다시 곱하면 안 된다.
    
    ### 2. 방문 1회당 가중 SQL 수
    
    기존 시나리오 가중치:
    
    ```
    읽기 = 13×0.2 + 14×0.2 + 12×0.6 = 12.6회
    쓰기 = 1×0.2 + 1×0.2 + 3×0.6 = 2.2회
    전체 = 14.8회
    ```
    
    ### 3. 9~10시 Peak QPS
    
    읽기:
    
    ```
    33,800 × 12.6 ÷ 3,600
    ≈ 118 QPS
    ```
    
    쓰기:
    
    ```
    33,800 × 2.2 ÷ 3,600
    ≈ 21 QPS
    ```
    
    전체:
    
    ```
    118 + 21 ≈ 491 QPS
    ```
    
    | 구분 | 읽기 | 쓰기 | 전체 |
    | --- | --- | --- | --- |
    | Baseline: 6회 방문/일 | 약 57 | 약 10 | 약 67 |
    | Peak: 9~10시 사용자 52% | 약 118 | 약 21 | 약 491 |
    
    ## 읽기·쓰기 6:4 스트레스 모델을 적용하면
    
    기존처럼 DB 부하테스트에서 읽기·쓰기를 강제로 6:4로 맞추면(모의투자 서비스니 사용자의 니즈를 고려하여 실제 투자인 7:3보다 매매비율이 높아 쓰기 부하가 더 많아질 것으로 예상하여 6:4로 예상 쓰기 읽기 비율을 산정, 예상된 지표에서 읽기QPS를 6에 해당하게 두고, 쓰기비율이 4가되게끔 역산)
    
    ```
    읽기 = 491 × 0.6 ≈ 295 QPS
    쓰기 = 491 × 0.4 ≈ 196 QPS
    ```
    
    | 구분 | 읽기 | 쓰기 | 전체 |
    | --- | --- | --- | --- |
    | Peak 사용자 행동 기반 | 약 118 | 약 21 | 약 491 |
    | Peak DB 스트레스 6:4 | 약 295 | 약 196 | 약 491 |
    

1. 어떠한 확장 전략을 선택하든 (Scale-up, Scale-out) 예상 부하로 인한 병목 지점이 나와야 이에 맞는 전략을 선택하는데 논리적인 근거가 나온다고 생각함.

DB 성능을 높이기 위한 여러 기술을 조사하고 문서를 읽어보아도 실제 서비스를 통해 관측된 장애가 해당 기술을 선택하는 근거가 되어야한다 말한다. 

나 또한 아무리 설계 단계라도, 실제 관측된 결과가 아무것도 없이 상상만으로 우리 서비스 DB 부하를 예측하고, 전략을 선택하는 것은 논리적이지 않다고 판단. 

 실제 사용자 시나리오에 맞게 QPS도 산정했으니, 이를 토대로 DB서버에 부하테스트를 진행하여 모니터링을 통한 장애지점을 관측하는 것이 예측의 정확도를 높이는 지금 할 수 있는 유일한 방법이라는 확신이 들었다. 

부하테스트를 통해 내가 관측하고자 하는 지표는 컴퓨팅 자원(CPU, RAM, Disk)의 사용량과 처리속도였다.

- 컴퓨팅 자원 사용량으로 DB 병목을 예측하는 법

Brendan Gregg의 [USE Method](https://www.brendangregg.com/usemethod.html?utm_source=chatgpt.com)에 의하면 모든 자원을 세 가지로 확인하는 방법이 있다고 한다.

- Utilization: 얼마나 사용 중인가
- Saturation: 처리하지 못하고 얼마나 대기하는가
- Errors: 오류가 발생하는가

CPU, RAM, DISK 각각의 단순 사용률만 보는 것이 아니라, 대기열과 지연까지 같이 봐야한다는 관점에서 나온 DB 병목을 예측하는 방법론이다.

| 자원 | 주요 관측 지표 | 병목으로 의심하는 상황 |
| --- | --- | --- |
| CPU | user, system, iowait, steal, run queue, scheduler latency | CPU 사용률이 높고 run queue·쿼리 CPU 시간이 함께 증가 |
| RAM | available memory, swap in/out, major page fault, memory PSI, OOM, dirty/writeback | 가용 메모리 부족, swap 증가, 메모리 PSI 상승, OOM 발생 |
| Disk | IOPS, throughput, await, queue length, util, disk full, fsync/redo log wait | I/O 대기시간·대기열 증가, 디스크 util 포화, 쓰기 트랜잭션 지연 |
- 이렇게 여러 관측 지표를 통해 예상 병목을 정확하게 예측하려고 부하테스트를 결정하게 되었다.

- 테스트 사용 도구 - sysbench
    
    `sysbench`는 Spring을 거치지 않고 MySQL에 직접 부하를 넣는 DB 전용 테스트이다. 대부분 우리가 알고있는 부하테스트기는 API를 통해 테스트를 진행하므로, 백엔드서버가 준비되어 있지 않은 설계 단계에서 API 없이 SQL문으로만 실험을 진행할 수 있는 방법을 찾아보았고, sysbench를 알게 되었다.
    
    sysbench는 luajit 기반의 스크립트 형태의 멀티스레드 기반의 benchmark 프로그램이며 다음과 같은 특징이 있다.
    
    - open source
    - database benchmark
        - mysql
        - mariadb
        - postgresql
    - os benchmark
        - cpu
        - memory
        - disk i/o

# 부하테스트 진행

- 백엔드가 설계단계에서 작성한 ERD와, 투자 패턴을 참고하여 SQL문을 작성하였고, 이를 시나리오로 sysbench에 넣었다.
- 예상 부하(peak QPS)까지 sysbench에 반영하여
- CloudWatch Agent까지 설치하여 기본 CloudWatch보다 더 많은 지표를 관측할 예정이었다
    - CloudWatch Agent
    - 수집하려던 지표 목록
    
    ```
    CPU
    - cpu_usage_user
    - cpu_usage_system
    - cpu_usage_iowait
    - cpu_usage_steal
    
    Memory
    - mem_used_percent
    - swap_used_percent
    
    Disk
    - disk_used_percent
    - diskio_io_time
    - diskio_reads
    - diskio_writes
    - diskio_read_bytes
    - diskio_write_bytes
    ```
    
- CloudWatch 지표로는 EBS 볼륨 성능을 1분 단위로 기본 제공되므로
    - 참고하려던 지표
    
    | 지표 | 의미 |
    | --- | --- |
    | `VolumeQueueLength` | 처리 대기 중인 I/O 요청 수 |
    | `VolumeAvgReadLatency` | 평균 읽기 지연시간 |
    | `VolumeAvgWriteLatency` | 평균 쓰기 지연시간 |
    | `VolumeReadOps` | 읽기 작업 수 |
    | `VolumeWriteOps` | 쓰기 작업 수 |
    | `VolumeReadBytes` | 읽은 데이터량 |
    | `VolumeWriteBytes` | 쓴 데이터량 |
    | `VolumeIOPSExceededCheck` | 설정된 IOPS 초과 여부 |
    | `VolumeThroughputExceededCheck` | 설정된 처리량 초과 여부 |
- `sysbench`는 TPS, 처리량, 평균 latency, p95 latency, 오류율을 제공하고, CloudWatch Agent는 그 결과가 발생한 순간에 CPU·RAM·Disk 중 무엇이 포화됐는지를 보여준다.

### 실험 구성

- Mysql EC2, 부하테스트용 EC2 생성
    - MySQL EC2에는 Docker 설치후 그 위에 MySQL을 설치하였고, Docker-compose파일로 Buffer Pool 사용량 제한 및 CPU, Mem 제한을 직접 정하여 넣었다.
        - Docker-compose.yaml
            
            ```
            name: stockspoon-db-loadtest
            
            services:
              mysql:
                image: mysql:8.4.11
                container_name: stockspoon-mysql
                restart: unless-stopped
            
                env_file:
                  - .env
            
                ports:
                  - "3306:3306"
            
                volumes:
                  - /data/mysql:/var/lib/mysql
            
                command:
                  - --character-set-server=utf8mb4
                  - --collation-server=utf8mb4_0900_ai_ci
                  - --innodb-buffer-pool-size=4G
                  - --innodb-redo-log-capacity=2G
                  - --innodb-flush-log-at-trx-commit=1
                  - --log-bin=mysql-bin
                  - --binlog-format=ROW
                  - --sync-binlog=1
                  - --binlog-expire-logs-seconds=604800
                  - --server-id=1
                  - --max-connections=200
                  - --performance-schema=ON
                  - --skip-name-resolve
            
                cpus: "2.0"
                mem_limit: 6g
            
                healthcheck:
                  test:
                    [
                      "CMD-SHELL",
                      "mysqladmin ping -h localhost -uroot -p$$MYSQL_ROOT_PASSWORD"
                    ]
                  interval: 10s
                  timeout: 5s
                  retries: 20
            
                logging:
                  driver: json-file
                  options:
                    max-size: "10m"
                    max-file: "3"
            ```
            

```
MacBook
  └─ sysbench로 EC2의 MySQL에 직접 부하 전송

EC2
  ├─ MySQL
  ├─ EBS
  └─ CloudWatch Agent
       ├─ CPU
       ├─ RAM
       ├─ Swap
       └─ Disk I/O

CloudWatch
  └─ sysbench 실행 시간대의 자원 그래프 확인
```

### 이를 통해 얻으려던 것

```
CPU iowait 증가
+ VolumeQueueLength 증가
+ Read/Write Latency 증가
= EBS 또는 디스크 I/O 병목 가능성
```

이런 구체적인 지표를 토대로 병목을 예측하고, 정확도 높은 근거로 우리 서비스에 맞는 DB 확장 전략을 선정하고자 하였다. 

# 그러나, 결국 부하테스트를 하지 않기로 결심하였다.

1. 변경되는 기능, AI 서버의 DB 접근 패턴

설계 기간이라 그 어떤 기능도 확정된 것이 없고, 하루가 다르게 바뀐다. 이에따라 사용자 패턴도 영향을 미치고, 패턴이 바뀌면, 시나리오도 바뀌고, 시나리오가 바뀌면 예상 화면 순서도 바뀌므로 발생 API도 바뀌고, API가 바뀌면 SQL도 바뀌고…..

AI는 아예 DB에 접근하지 않는다고 가정하여 계산을 세웠지만

실제 장이 열리는 시간에 맞게 Agent들도 BE 서버를 통해 투자에 참여하고, 내가 설계를 하고 있는 DB에 쓰기작업이 추가로 발생할 것이라고 부하테스트 직전에 이야기를 들었다. 

이러면 실제로 AI 기능을 사용할 활성 사용자 비율도 정하고, 사용자 시나리오와 다른 패턴이 나올 것으로, QPS 계산도 다시 계산해서 Sysbench에 이를 반영한 시나리오로 변경해야 한다.

그동안은 실제 서빙된 서비스에서 제시한 신뢰성이 높은 근거로 비율을 정하고, 계산을 할 수 있었지만

AI 서비스는 참고할만한 지표가 없으므로 

이전까진 나름 정확도가 높은 QPS를 산정했다고 자부하여 부하테스트를 강행하게 되었는데, 

스텔라의 뇌피셜에 근거한 AI의 패턴이 시나리오에 섞이면 실제 서비스를 바탕으로 계산한 QPS, 시나리오와 섞이며 테스트의 정확도를 보장할 수 없게 된다. 

2. AI의 개입이 없다 하더라도 애초에 내가 짠 시나리오는 엉터리였다.

**sysbench로 진행하는 테스트는 이벤트 하나가 SQL 하나에 가까운 압력 모델이다. 그러나 실제 서비스는 API 발생을 기준으로 SQL 부하가 발생한다.**

- sysbench도 API에 따라 발생하는 SQL문을 그대로 반영할 수 있으나 애초에 내가 시나리오를 잘못 짰다.
- 그러나 이미 너무 많은 시간을 할애하였고, 시나리오를 짜기 위해 시나리오를 점검해서 API, SQL, 사용자 시나리오, 내가 선정한 비율이 제대로 잘 반영되었는지 확인하기에는 실제 코드와 유사도도 보장되지 않았고, 내가 예측해서 작성하기에는 개발적 지식이 필요하다.
- 제대로된 시나리오를 짜기엔 나의 지식도, 정확도 높은 DB 접근 패턴도 없으므로 나중에 실제 BE 코드가 작성되고 나서 k6같은 API로 발생하는 부하를 통해 모니터링하는 것이 낫겠다는 결론에 이르렀다.
    - 그러나 이 또한 실제 서비스를 서빙하고 모니터링된 지표만큼 정확하지 않을 것이므로 계획이 있는 것은 아니다.

<h1>방향성 최종</h1>
<ol>
<li><strong>데이터, 서비스 특성에 맞게 고려해야할 가치의 우선순위를 정하고 그에 맞게 기술을 추려본다</strong></li>
<li><strong>백엔드, 인프라 엔지니어의 책임을 나눈 다음에 인프라 엔지니어의 책임이 확실한 부분을 골라냄.</strong></li>
<li><strong>당장 설계에서 내가 고려해야할 기술만 추리고 나머지는  이후 모니터링을 통해 개선할 예정인 부분 정리</strong></li>
</ol>

우선순위 | 항목 | StockSpoon 기준
-- | -- | --
P0 | 정합성·정확성 | 중복 주문, 잔액 오류, 보유 수량 불일치 방지
P1 | 피크 성능·최신성 | 주문·AI 매매 결과가 빠르게 반영되고 바로 조회됨
P2 | 장애 시 기능 축소 | 리포트·검색·통계는 제한하더라도 거래 상태 보호
P3 | 가용성 | 짧은 중단이나 재배포 허용
P4 | 재해복구 | 실제 금융자산보다 낮은 RTO·RPO 허용
P5 | 비용 | 위 조건을 만족하는 범위에서 최소화


<ul>
<li>P0 - 정합성/정확성을 위한 기술
<ul>
<li>정합성을 위한 기술로는
<ul>
<li>ACID 트랜잭션 → 원자성, 일관성, 독립성, 영속성을 보장</li>
<li>동시성 제어 → 락이나 MVCC를 사용해 동시 요청 시 데이터 충돌 막기</li>
<li>데이터 정규화</li>
</ul>
</li>
<li>단일 DB 기준이라면 할 수 있는 방법이
<ul>
<li>InnoDB</li>
<li>DB 제약조건</li>
<li>트랜잭션</li>
<li>행 잠금</li>
<li>조건부 UPDATE</li>
<li>멱등성 키
<ul>
<li>이정도 있는데 다 백엔드가 고민할 부분이거나 나중에 확장 전략 고르고 나서 돌아와서 고민할 부분</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>P1 - 성능
<ul>
<li>SQL·인덱스 최적화</li>
<li>짧은 트랜잭션</li>
<li>커넥션 풀 제한</li>
<li>CPU·RAM·EBS Scale-up</li>
<li>부가 기능 축소
<ul>
<li>이정도 고민들이 있는데 이 중에서 인프라 엔지니어가 고려할 고민은 CPU-RAM-EBS Scale-up</li>
</ul>
</li>
</ul>
</li>
<li>P2 - 장애 시 기능 축소
<ul>
<li>Graceful Degradation</li>
</ul>
</li>
</ul>
<!-- notionvc: f7c80a19-5ed1-489f-8b82-32ad98537d16 -->