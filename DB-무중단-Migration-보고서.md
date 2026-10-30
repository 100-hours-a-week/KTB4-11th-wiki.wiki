> 이번 보고서에는 서비스 무중단, 요청 무손실을 검증하는 결과 보고에 중점을 두었습니다.

> DB 무중단 Migration을 위해 사용한 기술(+코드 리뷰)과 전체 동작에 대한 자세한 기록 및 리허설 리뷰(롤백 Script 검증)는 이번주 내로 정리하겠습니다. 


## DB 무중단 마이그레이션 전략 개요 [전환 시 발생하는 요청]
- 읽기요청 : 전환시간이 매우 짧게 관측되었기에 재시도 처리로 전환시 읽기 요청을 처리하였습니다. 
<img width="1418" height="500" alt="mermaid-diagram-읽기요청처리" src="https://github.com/user-attachments/assets/5c90646c-14f9-4fe1-808e-3fc14fecf473" />


- 쓰기 요청 : Backend 서버에 반환되는 쓰기 요청을 SQS에 적재하도록 Backend에 fallback 로직 처리를 추가하였고, SQS에 적재된 쓰기 요청은 Lambda를 통해 소비하여 DB 쓰기요청이 정상처리되도록 파이프라인을 구성하였습니다.

<img width="2338" height="600" alt="image" src="https://github.com/user-attachments/assets/c5ec06bb-b33b-42c8-9da6-4d0f89e5f925" />

## 전체 요청 결과 

실행 시점: 2026-10-29 22:29:37~22:39:56 KST.

| 항목 | 결과 |
|---|---:|
| 목표 부하 | 20 RPS, 10분, Vuser 100명 |
| 업무 API 요청 | 11,998 |
| 최종 2xx | 11,998 |
| 4xx / 5xx / 전송 오류 | 모두 0 |
| 읽기 | 2,439, 모두 2xx |
| 쓰기 | 9,559, 모두 2xx |
| 동기 쓰기 2xx | 9,551 |
| migration 202 접수 | 8 |
| 클라이언트 쓰기 재시도 | 0 |
| 부하 생성기 dropped iterations | 0 |
| 응답 평균 / p95 / p99 | 39.969ms / 65.822ms / 99.083ms |
| 최대 HTTP 응답 시간 | 2,240.443ms |

### 전환 시간과 전환 중 쓰기 부하

K6 전체 부하 중 Switch 스크립트가 실행됐습니다. 아래 시간은 K6 호스트 시각 대신 Switch·BE·Lambda 로그의 UTC 시각을 KST로 변환해 정리했습니다.

| 시각 (KST) | 관측 결과 |
|---|---|
| 22:34:18.674931 | 기존 Primary에 `read_only=ON`을 적용해 쓰기 차단 시작 |
| 22:34:19.371~22:34:19.782 | 기존 Primary에서 MySQL `1290` 쓰기 거부 8건 발생. BE가 원 트랜잭션의 롤백을 확인한 뒤 SQS에 보관하고 HTTP 202를 응답 |
| 22:34:20.956202 | ProxySQL을 통한 새 writer 준비 완료. 쓰기 차단 구간은 **2.281초** |
| 22:34:24.398~22:34:24.730 | Lambda가 큐의 8건을 새 Primary에서 커밋했다고 기록. HTTP 202 접수부터 커밋 로그까지 **4.757~5.118초**, 평균 **4.935초** |
| 22:34:24.408~22:34:24.740 | 커밋 성공 후 SQS 메시지 삭제 완료 |
| 22:34:29.211955 | Switch 스크립트 완료 |

Switch(Primary 전환) 전 10초부터 K6 종료 후 15초까지 수집한 BE 로그에서는 **동기 쓰기 5,793건의 `commit_confirmed`와 SQS 재생 경로 8건**을 확인했습니다. 합계 5,801건에서 완료 기록과 연결되지 않은 쓰기는 없었습니다.

## 검증 방식
K6의 HTTP 성공률만으로는 DB 커밋이나 쓰기 유실 여부를 확인할 수 없었습니다. 

따라서 K6 요청 결과를 BE 트랜잭션 로그, DB 재생 큐와 Lambda 로그, Switch 스크립트의 정합성 기록, DB 복제 지표와 함께 대조했습니다.

### 수집한 자료와 검증에 사용한 결과

| 수집 자료 | 이번 관측 결과 | 검증에 사용한 내용 |
|---|---|---|
| K6 보고서·요약 | 11,998건 모두 최종 2xx, 4xx·5xx·전송 오류 0, dropped iterations 0 | 부하 중 클라이언트가 본 최종 응답과 지연을 확인. HTTP 2xx만으로 DB 커밋을 판정하지 않음 |
| Backend ECS 로그 | 수집 창에서 37,121개 이벤트와 7,602개 응답 audit. 5,793개 동기 쓰기 `commit_confirmed`, 재생 대상 8개 `rollback_confirmed`와 202를 확인 | `requestId`, `transactionId`, `writeId`를 K6·SQS·Lambda 기록과 연결. 전환 중 예외가 난 읽기/인증 요청이 최종 2xx로 회복됐는지도 확인 |
| ProxySQL 로그·지표 | 전환 구간 MySQL `1290` 거부 8회, writer hostgroup 서버 없음 1회, offline-server query 13회, broken connection 17회 | 쓰기가 기존 Primary에서 거부된 시점과 ProxySQL writer 경로 전환을 확인. 이 내부 오류 수치는 최종 HTTP 실패 건수와 구분 |
| Switch 스크립트 journal | 쓰기 차단 2.281초, 양 DB `data_verified` 19개 테이블, 완료 후 target(migration)이 Primary·source(V1)가 standby | 전환 경계·DB 역할·GTID 및 테이블 검증 결과를 확인 |
| Lambda CloudWatch 로그·지표 | invocation 1회, `processed=8`, `applied=8`, `duplicates=0`, 오류·throttle 0 | 각 SQS 메시지의 `MessageId`, 원 요청 ID, 재생 요청 ID, transaction ID, write ID, 대상 DB UUID를 맞춰 새 DB 커밋을 확인 |
| SQS 지표·속성 | sent·received·deleted 각각 8, 조회 시 대기·처리 중·지연 메시지 0 | 커밋 뒤 메시지 삭제와 큐 drain을 확인. 큐가 비었다는 사실만으로 DB 행의 업무 결과를 판정하지 않음 |
| PMM/Prometheus DB 지표 | 전환 후 복제 지연 최대 1초, 다음 표본부터 0초. IO/SQL thread 정상, 마지막 오류 0, exporter up | 새 Primary에서 V1/source로 복제가 다시 따라잡았는지와 DB 모니터링 수집 상태를 확인. 15초 표본이므로 2.281초 전환 구간 자체의 세부 변화는 분해할 수 없음 |
| 사후 read-only SQL 조회 | 10월 30일 재생 receipt 8/8과 주문·계좌·관심종목 행을 조회 | Lambda 로그에 더해 현재 행 상태를 추가 확인. 테스트 다음 날 조회라 커밋 직후 상태의 증거와 구분 |



### Switch 스크립트의 DB 정합성 검사

<details>
  <summary>Swtich 스크립트에 대한 설명을 보실 수 있습니다.</summary>
  <p>
  
  Primary DB를 전환하기 위해 필요한 명령어와 설정을 모아놓은 Script입니다.
    
**쓰기 요청 차단시간 단축 목적**

해당 스크립트를 서비스 도중에 실행함으로써, V1에서 사용한 DB에서 이관할 DB로 Primary를 옮기는 과정을 자동화하여 전환 속도를 수동으로 하는 것보다 훨씬 향상시킬 수 있었습니다.


Switch 스크립트는 전환 전에 DB UUID·역할·GTID·복제 채널, MySQL 설정, ProxySQL writer 경로를 확인합니다. 

1. 현재 Primary에 read_only=ON과 super_read_only=ON을 적용해 쓰기를 차단 
2. 승격 대상 DB가 필요한 GTID를 모두 적용했는지 대기 (적용되지 않은 relay GTID가 남아 있으면 중단합니다.)
3. 양쪽 DB가 쓰기 차단된 상태에서 
   - 스키마와 테이블별 DDL
   - 정확한 행 수 
   - CHECKSUM TABLE ... EXTENDED를 비교합니다. 
   - 구조 비교에서는 AUTO_INCREMENT 숫자만 정규화하며, 다른 차이가 있으면 승격하지 않습니다. 
4. 비교 후에는 Primary의 GTID가 검증 중 바뀌지 않았는지와 승격 대상이 필요한 GTID를 포함하는지 확인하고 data_verified를 기록합니다.
5. 새 writer를 쓰기 요청을 허용한 후(Primary 승격), ProxySQL 경로와 Primary DB UUID·쓰기 가능 상태를 확인합니다. 
6. 새 Primary에서 생긴 GTID가 이전 DB에 복제되는지 검사합니다.
  </p>
</details>


| 검사 항목 | 검증 방법 | 이번 실행 기록 | 판정 |
|---|---|---|---|
| DB 식별·역할 | 설정된 UUID·server ID, Primary/Standby 역할 확인 | 사전 점검 통과 | 통과 |
| 전환 설정 | GTID·binlog·복제 설정, MySQL 버전, ProxySQL writer/reader 경로 확인 | 사전 점검 통과 | 통과 |
| 양쪽 쓰기 차단 | 비교 중 `read_only=ON`, `super_read_only=ON` 적용 확인 | 두 DB를 쓰기 차단한 상태에서 비교 | 통과 |
| 복제 따라잡기 | 필수 GTID 적용 대기 및 미적용 relay GTID 확인 | GTID 대기·복제 경계 검사 통과 | 통과 |
| 스키마·테이블 | 스키마 설정과 19개 테이블 정의 비교 | 불일치 기록 없음 | 통과 |
| 행 수·체크섬 | 테이블별 `COUNT(*)` 및 `CHECKSUM TABLE ... EXTENDED` 비교 | 19개 테이블 모두 `data_verified` 기록 | 통과 |
| AUTO_INCREMENT | 12개 테이블의 다음 번호 비교 | 12개 모두 같음, 조정 0건 | 통과 |
| GTID 경계 | 비교 중 기존 Primary GTID 불변 및 승격 후보의 필수 GTID 포함 확인 | 검증 통과. 전환 전부터 대상 DB에만 있던 GTID `68916670-…:1-8`은 별도 기록 | 통과 |
| 새 writer 확인 | ProxySQL 경로와 새 앱 연결의 DB UUID·쓰기 가능 여부 확인 | target이 Primary, source가 Standby로 완료 | 통과 |
 

### 전환 이후에 사후 검사

- 양 DB를 읽기 전용으로 조회 (2026-10-30 08:22 KST)
  
| 검사 항목 | V1/source | Migration/target | 비교 결과 |
|---|---:|---:|---|
| 테이블 수 | 19 | 19 | 일치 |
| 전체 행 수 | 28,843 | 28,843 | 일치 |
| 행 수가 같은 테이블 | — | — | 19/19 |
| 체크섬이 같은 테이블 | — | — | 18/19 |
| **체크섬 차이가 난 테이블** | `monitoring_heartbeat` 2행 | `monitoring_heartbeat` 2행 | 계속 갱신되는 heartbeat 값 차이 |
| 업무 테이블 체크섬 | — | — | heartbeat를 제외한 18개 모두 일치 | 
<details>
  <summary>복제 지연 관측을 위한 [monitoring_heartbeat]</summary>
  <p>stockspoon.monitoring_heartbeat는 주문·계좌 같은 애플리케이션 업무 데이터를 저장하는 테이블이 아니라, DB 복제가 얼마나 최신 상태인지 관측하기 위한 InnoDB 테이블입니다.

pr-heartbeat는 Percona Toolkit에 들어있는 별도 프로그램으로, DB에 1초마다 시각과 binlog 위치 표식을 기록하는 역할을 수행합니다.

    [heartbeat가 수집되는 과정]
    pr-heartbeat가 약 1초마다 기록시간(ts), server_id, binlog위치(file·position)을 기록합니다. (Primary 쓰기 한정)
    -> 기록이 추가되면 복제본에도 해당 기록이 전달됩니다. 
    **Primary가 바뀌면 이전 primary의 기록기는 멈추고, 새 Primary의 기록기가 기록을 이어갑니다.**
    -> mysqld-exporter가 두 DB의 stockspoon.monitoring_heartbeat을 읽어 최신 heartbeat 시각과 해당 DB의 현재 시각을 지표로 내보냅니다.
    -> Promethus가 초 단위 차이를 계산합니다. 
    시간 계산: DB의 현재 UTC 시각 − 가장 최근 heartbeat의 UTC 시각
    -> Grafana에 해당 값이 전달되어 확인할 수 있습니다. 


- monitoring_heartbeat 체크섬 차이 해석
   
    pt-heartbeat가 약 1초 간격으로 현재 시각과 binlog 위치를 기록하고, 이 기록을 복제본이 전달받습니다. 값이 계속 갱신되므로 두 DB를 순차 조회하면 조회 시점 차이와 복제 지연에 따라 체크섬이 달라질 수 있습니다.  

    이번 검사에서는 양쪽에 행이 각각 2개 있었고, monitoring_heartbeat를 제외한 18개 업무 테이블의 체크섬은 모두 일치했습니다. 따라서 heartbeat 체크섬 차이는 업무 데이터 불일치로 판정하지 않았습니다. 대신 heartbeat와 PMM 복제 지연 지표를 별도로 확인했으며, 관측된 복제 지연은 최대 1초였습니다.

  
  </p>
</details>

- 복제 방향 및 GTID 확인

| 항목 | 사후 관측 결과 | 의미 |
|---|---|---|
| 쓰기 역할 | Migration/target `read_only=0`, V1/source `read_only=1` | 전환 방향과 일치 |
| 복제 방향 | V1/source가 Migration/target을 복제 | 새 Primary에서 V1로 역복제 중 |
| 복제 스레드 | IO `Yes`, SQL `Yes` | 연결·적용 스레드 정상 |
| 복제 지연 | PMM 15초 표본에서 최대 1초, 다음 표본부터 0초 | 짧은 지연 관측 후 따라잡음 |
| 마지막 복제 오류 | IO/SQL 오류 번호 모두 0 | 기록된 복제 오류 없음 |
| GTID 차이 | target에만 있는 `68916670-…:1-8`은 전환 전부터 존재. 이후 생성된 이력은 source에서 확인 | 전환 후 GTID 누락 증거 없음 |

### SQS/Lambda -> DB Commit 검증 
  
- BE가 원 요청 ID와 트랜잭션 ID, writeId, 재생 requestId를 SQS로 보내는 메시지에 담습니다.
- Lambda가 SQS MessageId와 대상 DB UUID, 처리 결과를 로그로 남깁니다.
    
    이를 이용해 **HTTP 요청 → SQS 재생 메시지 → Lambda 처리·커밋 → SQS 메시지 삭제를 대조했습니다.**

| 단계 | 대조한 기록·식별자 | 이번 실행 결과 | 이 기록이 보여주는 것 |
|---|---|---:|---|
| 원 요청의 처리 | BE `requestId`, `transactionId`, `writeId` 및 트랜잭션 결과 | 8건 모두 `rollback_confirmed` | 큐에 넣기 전에 원 DB 트랜잭션이 롤백됐음을 확인 |
| 큐 접수 | BE 재생 접수 로그, HTTP 202, `replayRequestId` | 8건 접수 | 요청이 큐에 수락됐음. **이 단계만으로 DB 커밋을 의미하지 않음** |
| 메시지 전달 | SQS `MessageId`와 Lambda 로그 | 8건 연결 | BE가 SQS 전송 결과로 받은 `MessageId`를 Lambda가 받은 메시지와 대조 |
| 새 DB 커밋 | Lambda의 커밋 이벤트: 원 요청 ID, 재생 요청 ID, `transactionId`, `writeId`, DB UUID, 결과 | 8건 모두 `applied`, 대상 DB UUID 일치 | Lambda가 새 Primary에서 트랜잭션 커밋에 성공했음을 기록 |
| 큐 완료 | Lambda 처리 완료 로그와 SQS 지표 | sent 8, received 8, deleted 8 | 커밋 뒤 메시지 삭제까지 완료 |
| 최종 큐 상태 | SQS 속성 | 대기·처리 중·지연 메시지 0 | 확인 시점에 미처리 메시지가 남아 있지 않음 |


### DB커밋 결과
전환 중 SQS로 접수된 8건은 모두 새 Primary의 DB UUID에서 applied 커밋 기록이 확인됐고, 이후 SQS 메시지 삭제도 완료되었습니다.


# 한계점

| 영역 | 현재 구성에서 하는 일 | 남는 한계 |
|---|---|---|
| Primary 전환 | 양쪽 쓰기를 막고 복제와 테이블 정합성을 확인한 뒤 새 Primary를 엽니다. | 이번 실행의 쓰기 차단 구간은 **2.281초**였습니다. 요청 오류 없이 넘겼지만, 쓰기가 한순간도 멈추지 않은 것은 아닙니다. |
| FIFO 큐와 DLQ | 메시지 순서를 지키고, 반복 실패한 메시지는 설정된 수신 한도에 도달하면 DLQ로 보냅니다. | 앞 메시지가 막히면 뒤 메시지도 기다립니다. |
| 데이터 비교 | 전환 중 19개 테이블의 구조·행 수·체크섬과 GTID를 검사합니다. | 전체 테이블 스캔은 데이터가 커질수록 전환 시간을 늘립니다. 체크섬은 강한 비교 증거지만 암호학적인 완전 동일성 증명은 아닙니다. |
| 복제 heartbeat | 1초 간격 표식을 통해 복제 데이터의 최신성을 관측합니다. | heartbeat는 복제 지연 지표입니다. 개별 업무 요청의 커밋 여부를 증명하지 않습니다. |
