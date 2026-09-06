CI와 마찬가지로 자주 반복될 재배포 과정에서 시간이 과도하게 오래 걸릴만한 요소는 최대한 배제하는 것을 기준으로 삼고 CD를 설계하였다.

# SpoonStock v1의 CD 목표는? 
1. 사용자 경험을 위한 빠른 장애 대응 -> 빠른 배포
2. 배포 후 문제 발견과 롤백까지 자동화 -> 빠른 문제 발견과, 대응까지 자동화
3. 비용 최소화 -> v1특성 상 잦은 빈도의 배포가 예상되므로 배포 횟수에 따라 비용이 크게 늘지 않는 기술을 고안하였다.

# CI가 끝나면
CI는 추가/수정된 코드에 대한 검사를 고려하여 설계하였다. 정적 테스트를 통해 코드 자체의 문제를 확인하고, 핵심 기능이 의도대로 확인하는지 테스트 코드 동작도 통과가 되면, CI에서는 마지막으로 새로운 코드를 이미지화한다.

# 선택한 배포 전략
CD를 작성하기 위해서, 우리는 어떤 배포 방식으로 운영할 것인가를 먼저 고민해야했다.
그리고 V1에서는 중단 배포를 하기로 결정하였다.

## 중단배포를 선택한 이유.
### 1. 서비스 특성상 중단에 민감한 흐름이 없다
v1에는 결제·정산처럼 중간에 끊기면 정합성이 깨지는 파이프라인이 없다.
재테크 학습 콘텐츠의 조회와 학습 기록이 주 기능이라, 배포 중 발생한 요청 실패는
사용자가 새로고침으로 복구할 수 있는 수준이다.

### 2. 이용 시간대가 특정 구간에 몰려 있다
핵심 페르소나가 직장인이므로 주 이용 시간대를 **퇴근 후 ~ 취침 전**으로 산정했다.
이 구간을 피해 배포하면 영향받는 사용자가 실질적으로 매우 적을 것으로 예상하였다.
(현재는 가설이며, 서비스 오픈 후 접속 로그로 검증해 배포 시간대를 조정한다.)
> AI 서버는 15:30 이후로 판단이 돌아가지 않아 해당 EC2 서버 자체를 일시중지하기 때문에 15:30부터 다음날 9시 전까지 배포가 자유롭다.

### 3. 무중단 배포의 비용이 이득보다 크다
무중단 배포는 신·구 버전을 동시에 띄워야 하므로 애플리케이션 메모리가 약 2배 필요하다.
단일 인스턴스에 nginx·FE·BE·DB를 함께 운영하는 현재 구성에서는 그만한 여유가 없고,
트래픽 전환 로직이 추가되어 운영 복잡도와 장애 지점도 늘어난다.
**30초~1분의 다운타임을 없애기 위해 치르는 비용으로는 과하다고 판단했다.**

## 배포를 위해 만든 이미지를 어디에 저장할 것인가?
배포가 진행될 때마다 이미지가 생기므로 이를 저장할 저장소를 다음과 같은
기준으로 선정하였다.

1. 비용이 최대한 적게
   -> 우리 회사는 아직 자본이 많이 부족하고, 배포는 잦은 횟수로 진행될 예정이니
   비용을 최우선으로 고려하였다.
2. 현재 인프라 환경에서 무리없이 사용 가능

### 이미지 저장소 비교

> 2026-09-06 공식 문서 기준.

| 항목 | Docker Hub | AWS ECR | GitHub Packages (GHCR) |
|---|---|---|---|
| 퍼블릭 이미지 | 무료 | 50GB/월 무료 저장 | **완전 무료** (저장·전송 모두) |
| 프라이빗 무료 범위 | **1개 레포만** | 500MB/월, **1년 한정** | Free 500MB / Team 2GB |
| 초과 비용 | Pro $11 · Team $16 /user/월 | **$0.10 / GB·월** | GB 단위 과금 |
| 전송 비용 | — | **같은 리전 AWS로는 무료** | 인바운드 무료, 아웃바운드는 쿼터 차감 |
| Pull 횟수 제한 | **무료 200회 / 6시간**<br>(비로그인 100회) | 없음 | 없음 (전송량으로 관리) |
| CI 인증 | 계정 토큰을 시크릿에 저장 | IAM Role | **`GITHUB_TOKEN` 자동 제공** |
| 서버 인증 | 계정 토큰 | IAM Role — **키 관리 불필요** | 읽기 전용 PAT |

> 출처
- [Amazon ECR 요금](https://aws.amazon.com/ecr/pricing/)
- [GitHub Packages 과금 문서](https://docs.github.com/en/billing/concepts/product-billing/github-packages)
- [Docker Hub 사용량 제한](https://docs.docker.com/docker-hub/usage/)
- [Docker 요금제](https://www.docker.com/pricing/)
  
### 이미지 저장소로 AWS ECR을 선택하였다.
배포가 잦아질수록 **저장량보다 전송량이 먼저 늘어난다.** 

- **GHCR** — 컨테이너 이미지 저장은 현재 무료지만, **아웃바운드 전송은 플랜별 쿼터(Free 1GB/월)를 차감**한다. 즉 배포 횟수에 비례해 비용이 발생하는 구조다.
- **ECR** — 같은 리전의 AWS 리소스로 전송하는 트래픽은 **$0**이다. 배포 빈도와 비용이 분리된다.

**추정치 (이미지 300MB, 하루 3회 배포 = 월 90회)**

| | 전송량 | 월 비용 |
|---|---|---|
| GHCR | 약 450MB~1GB (재빌드·서버 재생성 시 급증) | 쿼터 초과 시 GB 단위 과금 |
| ECR | 동일하나 **같은 리전이므로 $0** | 월 $0.10(약 150원) → 저장 1GB 기준 월 $0.10(약 150원)|

전송은 변경된 레이어만 받으므로 평시 배포는 5MB 내외지만, 의존성 변경이나 서버 재생성 시 전체 이미지를 받는다. 이런 날이 몇 번 겹치면 GHCR의 Free 쿼터 1GB는 쉽게 초과된다.

**결론** — 1GB당, 월 $0.10(약 150원)의 저장 비용으로 전송 비용의 변동성을 제거할 수 있어 ECR을 선택했다. 추가로 Lifecycle Policy에 "최근 10개 이미지만 보존"을 설정해 저장 비용도 상한을 둘 예정이다.

## 배포 구조 및 Docker Compose 구성

FE, BE, AI는 각각 별도의 Repository에서 관리하며, 각 Repository에는 해당 애플리케이션을 Docker Image로 만들기 위한 Dockerfile을 둔다.

```
FE Repository
 └─ Dockerfile
      ↓ CI
   ECR / frontend

BE Repository
 └─ Dockerfile
      ↓ CI
   ECR / backend

AI Repository
 └─ Dockerfile
      ↓ CI
   ECR / ai
```

cloud repository 를 생성하여 App 서버에서 사용될 하나의 docker-compose.yml에 실행될 모든 컨테이너를 정의한다.

단, 배포는 서비스별로 독립적으로 진행합니다.
예를 들어 특정 서비스만 배포할 경우에는 `docker compose up -d --no-deps [배포할 서비스명]` 명령어를 사용합니다.
(--no-deps를 사용하면 해당 서비스가 의존하는 다른 서비스를 함께 재생성하지 않습니다)

```
└─ docker-compose.yml
   ├─ frontend
   ├─ backend
   ├─ nginx
   └─ postgres
```

## CD 절차

### FE CD

| 순서 | 단계 | 하는 일 | 실패 시 |
| --- | --- | --- | --- |
| 1 | 배포 전 확인 | EC2, Docker, 디스크·메모리 및 현재 FE 상태 확인 | 배포 중단 |
| 2 | 현재 Image 기록 | 현재 실행 중인 FE Image Tag / Commit SHA 저장 | 배포 중단 |
| 3 | Image Pull | ECR에서 신규 FE Image 다운로드 | 기존 서비스 유지 |
| 4 | 기존 FE 종료 | 기존 FE 컨테이너 정상 종료 | 기존 FE 재실행 |
| 5 | 신규 FE 배포 | `docker compose up -d --no-deps frontend` | 이전 Image로 Rollback |
| 6 | Health Check | FE HTTP 서버가 정상적으로 응답하는지 확인 | Rollback |
| 7 | 서버 자원 확인 | CPU, Memory, Disk 상태 확인 | Rollback |
| 8 | 배포 완료 | 신규 FE Image를 현재 운영 버전으로 확정 | - |

### BE CD

| 순서 | 단계 | 하는 일 | 실패 시 |
| --- | --- | --- | --- |
| 1 | 배포 전 확인 | EC2, Docker, DB, 현재 BE 상태 확인 | 배포 중단 |
| 2 | 현재 Image 기록 | 현재 BE Image Tag / Commit SHA 저장 | 배포 중단 |
| 3 | Image Pull | ECR에서 신규 BE Image 다운로드 | 기존 서비스 유지 |
| 4 | Graceful Shutdown | 처리 중인 요청이 끝날 시간을 준 뒤 기존 BE 종료 | 기존 BE 재실행 |
| 5 | 신규 BE 실행 | 신규 Image로 BE 컨테이너 실행 | Rollback |
| 6 | Flyway Migration | Spring Boot 기동 과정에서 DB Schema Migration | Rollback 정책 적용 |
| 7 | Health Check | Spring Boot 및 DB 연결 정상 여부 확인 | Rollback |
| 8 | 서버 자원 확인 | CPU, Memory, Disk 상태 확인 | Rollback |
| 9 | 리포트 조회 확인 | 핵심 기능인 리포트 데이터 조회 API 1회 요청 | Rollback |
| 10 | 배포 완료 | 신규 BE Image를 현재 운영 버전으로 확정 | - |

### AI CD

| 순서 | 단계 | 하는 일 | 실패 시 |
| --- | --- | --- | --- |
| 1 | 배포 전 확인 | EC2, Docker, 현재 AI 서버 상태 확인 | 배포 중단 |
| 2 | 현재 Image 기록 | 현재 AI Image Tag / Commit SHA 저장 | 배포 중단 |
| 3 | Image Pull | ECR에서 신규 AI Image 다운로드 | 기존 서비스 유지 |
| 4 | 기존 AI 종료 | 진행 중인 요청이 끝날 시간을 준 뒤 종료 | 기존 AI 재실행 |
| 5 | 신규 AI 배포 | 신규 Image로 AI 컨테이너 실행 | Rollback |
| 6 | Health Check | AI 서버 자체의 정상 기동 확인 | Rollback |
| 7 | 서버 자원 확인 | CPU, Memory 상태 확인 | Rollback |
| 8 | 리포트 조회 확인 | 핵심 결과인 리포트 데이터가 정상 조회되는지 확인 | Rollback |
| 9 | 배포 완료 | 신규 AI Image를 현재 운영 버전으로 확정 | - |