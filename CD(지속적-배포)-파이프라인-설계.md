CI와 마찬가지로 자주 반복될 재배포 과정에서 시간이 과도하게 오래 걸릴만한 요소는 최대한 배제하는 것을 기준으로 삼고 CD를 설계하였다.

# StockSpoon v1의 CD 목표는? 
1. 사용자 경험을 위한 빠른 장애 대응 -> 빠른 배포
2. 배포 후 문제 발견과 롤백까지 자동화 -> 빠른 문제 발견과, 대응까지 자동화
3. 비용 최소화 -> v1특성 상 잦은 빈도의 배포가 예상되므로 배포 횟수에 따라 비용이 크게 늘지 않는 기술을 고안하였다.

#### CI가 끝나면
CI는 추가/수정된 코드에 대한 검사를 고려하여 설계하였다. 정적 분석을 통해를 통해 코드 자체의 문제를 확인하고, 핵심 기능이 의도대로 동작하는지 확인하는 테스트 코드가 통과 되면, CI에서는 마지막으로 새로운 코드를 이미지화한다.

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
> 사용자 요청으로 동작하는 FE,BE 서버와는 다르게, 정해진 시간에 실시간 정보를 참고하여 판단 사이클이 돌아가는 AI 서버는 15:30 이후로 사이클이 돌아가지 않아 해당 EC2 서버 자체를 일시중지하기 때문에 15:30부터 다음날 9시 전까지 배포가 자유롭다.

### 3. 무중단 배포의 비용이 이득보다 크다
무중단 배포는 신·구 버전을 동시에 띄워야 하므로 애플리케이션 메모리가 약 2배 필요하다.
단일 인스턴스에 nginx·FE·BE·DB를 함께 운영하는 현재 구성에서는 그만한 여유가 없고,
트래픽 전환 로직이 추가되어 운영 복잡도와 장애 지점도 늘어난다.
**30초~1분의 다운타임을 없애기 위해 치르는 비용으로는 과하다고 판단했다.**

# 배포를 위해 만든 이미지를 어디에 저장할 것인가?
배포가 진행될 때마다 이미지가 생기므로 이를 저장할 저장소를 다음과 같은
기준으로 선정하였다.

1. 비용이 최대한 적게
   -> 우리 회사는 아직 자본이 많이 부족하고, 배포는 잦은 횟수로 진행될 예정이니
   비용을 최우선으로 고려하였다.
2. 현재 인프라 환경에서 무리없이 사용 가능

## 이미지 저장소 비교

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



# 최종 CD 전략 및 코드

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

## 이미지 태그 교체 흐름

### 전체 시퀀스

```mermaid
sequenceDiagram
    autonumber
    participant CI as Frontend CI
    participant ECR as AWS ECR
    participant CD as Frontend CD<br/>(GitHub Actions)
    participant EC2 as EC2 /opt/cloud<br/>(cloud repo)
    participant ENV as .env
    participant DC as Docker Compose

    CI->>ECR: 이미지 push<br/>spoonstock-frontend a1b2c3d
    Note over CI: CI는 여기까지

    CD->>ECR: 태그 존재 확인<br/>describe-images
    CD->>EC2: SSH 접속 후 deploy.sh 실행<br/>인자로 신규 태그 전달
    EC2->>EC2: git pull<br/>compose 정의 최신화
    EC2->>ENV: 현재 FE_TAG 읽기<br/>이전 태그 보관
    EC2->>ECR: docker pull 신규 이미지
    EC2->>ENV: FE_TAG 값 교체<br/>sed로 신규 태그 기록
    EC2->>DC: docker compose up -d --no-deps frontend
    DC->>ENV: FE_TAG 값 읽기
    DC->>DC: image 필드 치환 후<br/>컨테이너 재생성
    DC-->>EC2: Health Check 통과
    EC2-->>CD: 배포 완료
```

### 치환 구조

`docker-compose.yml`은 태그를 직접 갖지 않고 변수만 참조한다.
실제 값은 EC2의 `.env`에 있으며, `deploy.sh`가 이 파일만 고쳐 쓴다.

```mermaid
flowchart LR
    subgraph REPO["cloud repo (git 관리)"]
        C["docker-compose.yml<br/>image: ECR_REGISTRY/spoonstock-frontend:FE_TAG"]
    end

    subgraph SERVER["EC2 (git 비관리)"]
        E[".env<br/>FE_TAG=a1b2c3d"]
    end

    S["deploy.sh"] -->|sed로 값 교체| E
    E -->|변수 주입| C
    C -->|치환 완료| R["실행 이미지<br/>...:a1b2c3d"]
```

### 배포 전후

```diff
  # docker-compose.yml — 변경 없음 (git으로 관리)
  frontend:
    image: ${ECR_REGISTRY}/spoonstock-frontend:${FE_TAG}
```

```diff
  # /opt/cloud/.env — deploy.sh가 이 줄만 교체 (git 비관리)
- FE_TAG=a1b2c3d
+ FE_TAG=e4f5g6h
```

```bash
# 치환 결과 확인
$ docker compose config | grep image
    image: 123456789.dkr.ecr.ap-northeast-2.amazonaws.com/spoonstock-frontend:e4f5g6h
```

### 롤백 시 (역방향)

```mermaid
flowchart LR
    A["Health Check 실패"] --> B["rollback 함수 호출"]
    B --> C[".env FE_TAG를<br/>이전 태그로 복원"]
    C --> D["docker compose up -d --no-deps frontend"]
    D --> E["이전 이미지로 컨테이너 재생성"]
```

이전 이미지는 EC2에 이미 내려받아 있으므로 재-pull 없이 즉시 복구된다.
(`docker image prune`을 7일 보존으로 설정한 이유이기도 하다.)

### 설계 의도

**compose 파일과 배포 태그를 분리했다.**
태그를 compose에 직접 쓰면 배포할 때마다 cloud repo에 커밋이 쌓이고,
FE·BE 배포가 같은 파일을 동시에 수정해 충돌할 수 있다.
변수로 분리하면 **compose는 구조만, `.env`는 현재 운영 버전만** 담당한다.

**서비스별로 독립적으로 교체된다.**
`deploy.sh frontend <tag>`는 `FE_TAG`만 수정하고 `--no-deps` 옵션으로
frontend 컨테이너만 재생성한다. nginx · DB · backend는 영향을 받지 않는다.


## CI / CD 트리거 전략

### 흐름도

```mermaid
flowchart TB
  subgraph NORMAL["평상시 — 일반 배포"]
    direction TB
    n1["feature → dev<br/>push 또는 PR"]
    n2["CI 실행<br/>정적분석 · 테스트 · 이미지 build/push"]
    n3["dev → main<br/>Pull Request 생성"]
    n4["CD 실행<br/>ECR pull → 배포 → Health Check"]
    n5["PR Merge<br/>main push 발생"]
    n6["CI 실행"]
    n7["CD 스킵<br/>guard가 PR 경유 커밋으로 판단"]
    n1 --> n2 --> n3 --> n4 --> n5 --> n6 --> n7
  end

  subgraph URGENT["긴급 — hotfix"]
    direction TB
    e1["main 직접 push"]
    e2["CI 실행"]
    e3{"CI 성공?"}
    e4["CD 실행<br/>workflow_run으로 연결"]
    e5["배포 중단"]
    e1 --> e2 --> e3
    e3 -->|성공| e4
    e3 -->|실패| e5
  end
```

### 트리거 매트릭스

| 이벤트 | CI | CD | 비고 |
|---|:---:|:---:|---|
| feature → dev (push / PR) | ✅ | ❌ | 코드 통합 및 이미지 생성 |
| **dev → main PR 생성** | ❌ | ✅ | 개발자가 배포 시점을 직접 결정 |
| PR Merge (main push) | ✅ | ❌ | PR 시점에 배포 완료 → 중복 방지 |
| **main 직접 push** | ✅ | ✅ | CI 성공 후 순차 실행 |

### 설계 의도

**배포 시점을 개발자가 결정한다.**
dev에 코드가 쌓여도 배포되지 않고, `dev → main` PR을 여는 순간 배포된다.
"통합"과 "배포"를 분리해 의도치 않은 배포를 막는다.

**긴급 상황에서는 검증을 건너뛰지 않는다.**
main 직접 push도 CI를 먼저 통과해야 CD가 실행된다.
`workflow_run` 트리거가 CI 성공(`conclusion == success`)을 조건으로 걸어 순서를 강제한다.

**같은 코드를 두 번 배포하지 않는다.**
PR 머지는 main push를 발생시키므로 CD가 다시 호출될 수 있다.
`guard` job이 해당 커밋에 연결된 PR을 GitHub API로 조회하여,
PR을 경유한 커밋이면 배포를 건너뛴다. (직접 push한 커밋은 연결된 PR이 없다.)

#### 트리거 설정 요약

```yaml
# CI
on:
  push:
    branches: [dev, main]
  pull_request:
    branches: [dev]          # main을 제외해야 PR 시 CD만 실행됨

# CD
on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]
  workflow_run:
    workflows: ["Frontend CI"]
    types: [completed]
    branches: [main]
```

> 이 전략은 Frontend · Backend · AI 레포에 동일하게 적용한다. -> 모두 브랜치가 dev, main이 있으므로
> 레포별로 달라지는 값은 워크플로 이름, ECR 리포지토리명, concurrency group 세 가지뿐이다.

# 배포 순서 요약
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

> BE 신규 컨테이너가 시작될 때 Flyway Migration을 수행합니다.  
배포 실패 시 애플리케이션은 이전 Image로 쉽게 롤백할 수 있지만,  
DB는 데이터가 존재하기 때문에 단순한 롤백이 어렵습니다.  
따라서 V1에서는 가능하면 **이전 BE 버전과도 호환되는 방식으로 Migration을 작성**할 예정입니다.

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


## 추가 배포 정책

- 배포 실패 알림: CD Workflow 실패를 빠르게 확인할 수 있도록 **GitHub Actions의 Workflow 실패 이메일 알림을 활용**한다.
- 수동 배포 승인: 개발 인원이 적고 빠른 배포가 중요한 V1이므로, **CI/CD 검증을 통과하면 자동으로 배포**한다.

## CD 파일 구조 및 실제 Code
#### 파일구조
```
cloud repo/
├── app/                    # 메인 EC2 (nginx, FE, BE, DB)
│   ├── docker-compose.yml
│   ├── .env.example
│   └── nginx/conf.d/default.conf
├── ai/                     # AI 전용 EC2
│   ├── docker-compose.yml
│   └── .env.example
└── scripts/
    └── deploy.sh           # 세 서비스 공용

frontend repo/.github/workflows/cd.yml
backend  repo/.github/workflows/cd.yml
ai       repo/.github/workflows/cd.yml
```

#### 배포 코드 모음

<details>
<summary><b>app/docker-compose.yml</b> — 메인 EC2 (nginx · FE · BE · DB)</summary>

```yaml
services:
  nginx:
    image: nginx:1.27-alpine
    container_name: nginx
    restart: unless-stopped
    ports: ["80:80", "443:443"]
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
    depends_on:
      frontend: { condition: service_healthy }
      backend:  { condition: service_healthy }
    networks: [app-net]
    deploy:
      resources:
        limits: { memory: 128M, cpus: "0.25" }
    logging:
      driver: json-file
      options: { max-size: "10m", max-file: "3" }

  frontend:
    image: ${ECR_REGISTRY}/spoonstock-frontend:${FE_TAG}
    container_name: frontend
    restart: unless-stopped
    expose: ["3000"]
    networks: [app-net]
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:3000/"]
      interval: 5s
      timeout: 3s
      retries: 12
      start_period: 20s
    deploy:
      resources:
        limits: { memory: 512M, cpus: "0.5" }
    logging:
      driver: json-file
      options: { max-size: "10m", max-file: "3" }

  backend:
    image: ${ECR_REGISTRY}/spoonstock-backend:${BE_TAG}
    container_name: backend
    restart: unless-stopped
    expose: ["8080"]
    environment:
      SPRING_PROFILES_ACTIVE: prod
      JAVA_TOOL_OPTIONS: "-XX:MaxRAMPercentage=75"
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/${POSTGRES_DB}
      SPRING_DATASOURCE_USERNAME: ${POSTGRES_USER}
      SPRING_DATASOURCE_PASSWORD: ${POSTGRES_PASSWORD}
    depends_on:
      db: { condition: service_healthy }
    networks: [app-net]
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/actuator/health"]
      interval: 5s
      timeout: 3s
      retries: 20
      start_period: 40s
    deploy:
      resources:
        limits: { memory: 1500M, cpus: "1.0" }
    logging:
      driver: json-file
      options: { max-size: "10m", max-file: "3" }

  db:
    image: postgres:16-alpine
    container_name: db
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - db-data:/var/lib/postgresql/data
    networks: [app-net]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 5s
      timeout: 3s
      retries: 10
    deploy:
      resources:
        limits: { memory: 1024M, cpus: "0.75" }
    logging:
      driver: json-file
      options: { max-size: "10m", max-file: "3" }

volumes:
  db-data:

networks:
  app-net:
    external: true
```

</details>

<details>
<summary><b>app/.env.example</b></summary>

```bash
AWS_REGION=ap-northeast-2
ECR_REGISTRY=<account-id>.dkr.ecr.ap-northeast-2.amazonaws.com

FE_TAG=initial
BE_TAG=initial

POSTGRES_DB=spoonstock
POSTGRES_USER=spoonstock
POSTGRES_PASSWORD=<change-me>
```

</details>

<details>
<summary><b>app/nginx/conf.d/default.conf</b></summary>

```nginx
server {
    listen 80;
    server_name _;

    location /api/ {
        proxy_pass http://backend:8080/;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        proxy_pass http://frontend:3000;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

</details>

<details>
<summary><b>ai/docker-compose.yml</b> — AI 전용 EC2</summary>

```yaml
services:
  ai:
    image: ${ECR_REGISTRY}/spoonstock-ai:${AI_TAG}
    container_name: ai
    restart: unless-stopped
    ports: ["8000:8000"]
    env_file: [.env]
    networks: [ai-net]
    healthcheck:
      test: ["CMD-SHELL", "python -c \"import urllib.request; urllib.request.urlopen('http://localhost:8000/health')\""]
      interval: 5s
      timeout: 3s
      retries: 20
      start_period: 30s
    deploy:
      resources:
        limits: { memory: 2048M, cpus: "1.0" }
    logging:
      driver: json-file
      options: { max-size: "10m", max-file: "3" }

networks:
  ai-net:
    external: true
```

</details>

<details>
<summary><b>ai/.env.example</b></summary>

```bash
AWS_REGION=ap-northeast-2
ECR_REGISTRY=<account-id>.dkr.ecr.ap-northeast-2.amazonaws.com

AI_TAG=initial

OPENAI_API_KEY=<change-me>
```

</details>

<details>
<summary><b>scripts/deploy.sh</b> — 8단계 배포 스크립트 (3개 서비스 공용)</summary>

```bash
#!/usr/bin/env bash
# 사용법: ./scripts/deploy.sh <frontend|backend|ai> <image_tag>
set -Eeuo pipefail

SERVICE="${1:?service required}"
NEW_TAG="${2:?tag required}"
ROOT_DIR="/opt/cloud"
MIN_DISK_MB=3000

case "$SERVICE" in
  frontend) SUB="app"; TAG_KEY="FE_TAG"; ECR_REPO="spoonstock-frontend"; HEALTH_URL="http://localhost/" ;;
  backend)  SUB="app"; TAG_KEY="BE_TAG"; ECR_REPO="spoonstock-backend";  HEALTH_URL="http://localhost/api/actuator/health" ;;
  ai)       SUB="ai";  TAG_KEY="AI_TAG"; ECR_REPO="spoonstock-ai";       HEALTH_URL="http://localhost:8000/health" ;;
  *) echo "알 수 없는 서비스: $SERVICE"; exit 1 ;;
esac

COMPOSE_DIR="${ROOT_DIR}/${SUB}"
ENV_FILE="${COMPOSE_DIR}/.env"
LOG_FILE="${ROOT_DIR}/deploy-history.log"

cd "$COMPOSE_DIR"
set -a; source "$ENV_FILE"; set +a
log(){ echo "[$(date '+%F %T')] $*"; }

# ── 1. 배포 전 확인 ───────────────────────────────────────
log "1) 배포 전 확인 — ${SERVICE}"
docker info            >/dev/null 2>&1 || { log "  ✗ Docker 데몬 응답 없음"; exit 1; }
docker compose version >/dev/null 2>&1 || { log "  ✗ docker compose 미설치"; exit 1; }

AVAIL_MB=$(df -Pm /var/lib/docker | awk 'NR==2{print $4}')
[ "$AVAIL_MB" -ge "$MIN_DISK_MB" ] || { log "  ✗ 디스크 부족 (${AVAIL_MB}MB < ${MIN_DISK_MB}MB)"; exit 1; }
FREE_MB=$(free -m | awk '/^Mem:/{print $7}')
log "  디스크 ${AVAIL_MB}MB · 가용 메모리 ${FREE_MB}MB"

if docker compose ps --status running --services | grep -qx "$SERVICE"; then
  log "  현재 ${SERVICE} 실행 중"
else
  log "  ⚠ ${SERVICE} 미실행 — 신규 기동으로 진행"
fi

# ── 2. 현재 Image 기록 ────────────────────────────────────
PREV_TAG=$(grep -E "^${TAG_KEY}=" "$ENV_FILE" | cut -d= -f2)
[ -n "$PREV_TAG" ] || { log "✗ ${TAG_KEY} 값을 찾을 수 없음"; exit 1; }
log "2) 현재 태그 ${PREV_TAG} → 신규 태그 ${NEW_TAG}"

# ── 3. Image Pull (실패 시 기존 서비스 유지) ──────────────
IMAGE="${ECR_REGISTRY}/${ECR_REPO}:${NEW_TAG}"
log "3) Image Pull — ${IMAGE}"
aws ecr get-login-password --region "$AWS_REGION" \
  | docker login --username AWS --password-stdin "$ECR_REGISTRY" >/dev/null
docker pull "$IMAGE" || { log "  ✗ Pull 실패 — 기존 서비스 유지"; exit 1; }

rollback() {
  log "!! 롤백 → ${PREV_TAG}"
  sed -i "s|^${TAG_KEY}=.*|${TAG_KEY}=${PREV_TAG}|" "$ENV_FILE"
  docker compose up -d --no-deps "$SERVICE"
  exit 1
}

# ── 4. 기존 컨테이너 정상 종료 ────────────────────────────
log "4) 기존 ${SERVICE} 정상 종료 (SIGTERM, 최대 30초)"
if ! docker compose stop -t 30 "$SERVICE"; then
  log "  ✗ 종료 실패 — 기존 컨테이너 재기동"
  docker compose start "$SERVICE" || true
  exit 1
fi

# ── 5. 신규 배포 ──────────────────────────────────────────
log "5) 신규 Image로 교체"
sed -i "s|^${TAG_KEY}=.*|${TAG_KEY}=${NEW_TAG}|" "$ENV_FILE"
docker compose up -d --no-deps "$SERVICE" || rollback

# ── 6. Health Check ───────────────────────────────────────
log "6) Health Check"
CID=$(docker compose ps -q "$SERVICE")
for i in $(seq 1 40); do
  STATUS=$(docker inspect -f '{{.State.Health.Status}}' "$CID" 2>/dev/null || echo starting)
  [ "$STATUS" = "healthy" ] && break
  [ "$i" -eq 40 ] && { log "  ✗ 컨테이너 healthy 실패 (${STATUS})"; rollback; }
  sleep 2
done
curl -fsS --retry 3 --retry-delay 2 "$HEALTH_URL" >/dev/null \
  || { log "  ✗ HTTP 응답 실패"; rollback; }
log "  ✓ 정상 응답"

# ── 7. 서버 자원 확인 ─────────────────────────────────────
log "7) 서버 자원 확인"
STATS=$(docker stats --no-stream --format '{{.Name}}|{{.CPUPerc}}|{{.MemPerc}}' | grep "^${SERVICE}|")
CPU=$(echo "$STATS" | cut -d'|' -f2 | tr -d '%')
MEM=$(echo "$STATS" | cut -d'|' -f3 | tr -d '%')
DISK=$(df -Pm /var/lib/docker | awk 'NR==2{print $4}')
log "  CPU ${CPU}% · MEM ${MEM}% · 디스크 여유 ${DISK}MB"
awk -v m="$MEM" 'BEGIN{exit (m+0 < 90) ? 0 : 1}' \
  || { log "  ✗ 메모리 사용률 임계 초과 (${MEM}%)"; rollback; }

# ── 8. 배포 완료 ──────────────────────────────────────────
log "8) 배포 완료 — ${SERVICE} ${PREV_TAG} → ${NEW_TAG}"
echo "$(date '+%F %T') ${SERVICE} ${PREV_TAG} -> ${NEW_TAG}" >> "$LOG_FILE"
docker image prune -af --filter "until=168h" >/dev/null
```

</details>

<details>
<summary><b>CI 트리거 수정</b> — 세 레포 공통</summary>

```yaml
on:
  push:
    branches: [dev, main]     # main 추가 (긴급 push 시 CI → CD 순차 실행)
    paths-ignore: ["**/*.md", "docs/**"]
  pull_request:
    branches: [dev]           # main 제거 (main 대상 PR에는 CD만 실행)
    paths-ignore: ["**/*.md", "docs/**"]
```

</details>

<details>
<summary><b>frontend/.github/workflows/cd.yml</b></summary>

```yaml
name: Frontend CD

on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]
    paths-ignore: ["**/*.md", "docs/**"]
  workflow_run:
    workflows: ["Frontend CI"]
    types: [completed]
    branches: [main]
  workflow_dispatch:
    inputs:
      tag:
        description: "배포할 이미지 태그 (커밋 SHA)"
        required: true

concurrency:
  group: fe-cd
  cancel-in-progress: false

env:
  AWS_REGION: ap-northeast-2
  ECR_REPOSITORY: spoonstock-frontend
  SERVICE: frontend

jobs:
  guard:
    runs-on: ubuntu-latest
    permissions: { contents: read, pull-requests: read }
    outputs:
      deploy: ${{ steps.check.outputs.deploy }}
      tag:    ${{ steps.check.outputs.tag }}
    steps:
      - name: 배포 조건 판단
        id: check
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          EVENT="${{ github.event_name }}"

          if [ "$EVENT" = "pull_request" ]; then
            echo "PR 이벤트 → 배포 진행"
            echo "tag=${{ github.event.pull_request.head.sha }}" >> $GITHUB_OUTPUT
            echo "deploy=true" >> $GITHUB_OUTPUT; exit 0
          fi

          if [ "$EVENT" = "workflow_dispatch" ]; then
            echo "수동 실행 → 배포 진행"
            echo "tag=${{ inputs.tag }}" >> $GITHUB_OUTPUT
            echo "deploy=true" >> $GITHUB_OUTPUT; exit 0
          fi

          if [ "${{ github.event.workflow_run.conclusion }}" != "success" ]; then
            echo "CI 실패 → 배포 중단"
            echo "deploy=false" >> $GITHUB_OUTPUT; exit 0
          fi

          SHA="${{ github.event.workflow_run.head_sha }}"
          PR_COUNT=$(gh api "repos/${{ github.repository }}/commits/${SHA}/pulls" --jq 'length')
          if [ "$PR_COUNT" -gt 0 ]; then
            echo "PR 경유 커밋 → PR 시점에 배포 완료, 스킵"
            echo "deploy=false" >> $GITHUB_OUTPUT
          else
            echo "main 직접 push → 배포 진행"
            echo "tag=${SHA}" >> $GITHUB_OUTPUT
            echo "deploy=true" >> $GITHUB_OUTPUT
          fi

  deploy:
    needs: guard
    if: needs.guard.outputs.deploy == 'true'
    runs-on: ubuntu-latest
    environment: production
    permissions: { id-token: write, contents: read }
    steps:
      - name: AWS 인증 (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: ECR 이미지 존재 확인
        run: |
          aws ecr describe-images \
            --repository-name ${{ env.ECR_REPOSITORY }} \
            --image-ids imageTag=${{ needs.guard.outputs.tag }} > /dev/null
          echo "배포 대상 이미지 확인: ${{ needs.guard.outputs.tag }}"

      - name: EC2 배포 실행
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          command_timeout: 10m
          script: |
            cd /opt/cloud
            git pull --ff-only
            ./scripts/deploy.sh ${{ env.SERVICE }} ${{ needs.guard.outputs.tag }}

      - name: 배포 결과 요약
        if: always()
        run: |
          {
            echo "### 배포 결과"
            echo "- 서비스: ${{ env.SERVICE }}"
            echo "- 태그: \`${{ needs.guard.outputs.tag }}\`"
            echo "- 결과: ${{ job.status }}"
          } >> $GITHUB_STEP_SUMMARY
```

</details>

<details>
<summary><b>backend/.github/workflows/cd.yml</b></summary>

```yaml
name: Backend CD

on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]
    paths-ignore: ["**/*.md", "docs/**"]
  workflow_run:
    workflows: ["Backend CI"]
    types: [completed]
    branches: [main]
  workflow_dispatch:
    inputs:
      tag:
        description: "배포할 이미지 태그 (커밋 SHA)"
        required: true

concurrency:
  group: be-cd
  cancel-in-progress: false

env:
  AWS_REGION: ap-northeast-2
  ECR_REPOSITORY: spoonstock-backend
  SERVICE: backend

jobs:
  guard:
    runs-on: ubuntu-latest
    permissions: { contents: read, pull-requests: read }
    outputs:
      deploy: ${{ steps.check.outputs.deploy }}
      tag:    ${{ steps.check.outputs.tag }}
    steps:
      - name: 배포 조건 판단
        id: check
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          EVENT="${{ github.event_name }}"

          if [ "$EVENT" = "pull_request" ]; then
            echo "PR 이벤트 → 배포 진행"
            echo "tag=${{ github.event.pull_request.head.sha }}" >> $GITHUB_OUTPUT
            echo "deploy=true" >> $GITHUB_OUTPUT; exit 0
          fi

          if [ "$EVENT" = "workflow_dispatch" ]; then
            echo "수동 실행 → 배포 진행"
            echo "tag=${{ inputs.tag }}" >> $GITHUB_OUTPUT
            echo "deploy=true" >> $GITHUB_OUTPUT; exit 0
          fi

          if [ "${{ github.event.workflow_run.conclusion }}" != "success" ]; then
            echo "CI 실패 → 배포 중단"
            echo "deploy=false" >> $GITHUB_OUTPUT; exit 0
          fi

          SHA="${{ github.event.workflow_run.head_sha }}"
          PR_COUNT=$(gh api "repos/${{ github.repository }}/commits/${SHA}/pulls" --jq 'length')
          if [ "$PR_COUNT" -gt 0 ]; then
            echo "PR 경유 커밋 → PR 시점에 배포 완료, 스킵"
            echo "deploy=false" >> $GITHUB_OUTPUT
          else
            echo "main 직접 push → 배포 진행"
            echo "tag=${SHA}" >> $GITHUB_OUTPUT
            echo "deploy=true" >> $GITHUB_OUTPUT
          fi

  deploy:
    needs: guard
    if: needs.guard.outputs.deploy == 'true'
    runs-on: ubuntu-latest
    environment: production
    permissions: { id-token: write, contents: read }
    steps:
      - name: AWS 인증 (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: ECR 이미지 존재 확인
        run: |
          aws ecr describe-images \
            --repository-name ${{ env.ECR_REPOSITORY }} \
            --image-ids imageTag=${{ needs.guard.outputs.tag }} > /dev/null
          echo "배포 대상 이미지 확인: ${{ needs.guard.outputs.tag }}"

      - name: EC2 배포 실행
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          command_timeout: 10m
          script: |
            cd /opt/cloud
            git pull --ff-only
            ./scripts/deploy.sh ${{ env.SERVICE }} ${{ needs.guard.outputs.tag }}

      - name: 배포 결과 요약
        if: always()
        run: |
          {
            echo "### 배포 결과"
            echo "- 서비스: ${{ env.SERVICE }}"
            echo "- 태그: \`${{ needs.guard.outputs.tag }}\`"
            echo "- 결과: ${{ job.status }}"
          } >> $GITHUB_STEP_SUMMARY
```

</details>

<details>
<summary><b>ai/.github/workflows/cd.yml</b> — 별도 EC2</summary>

```yaml
name: AI CD

on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]
    paths-ignore: ["**/*.md", "docs/**"]
  workflow_run:
    workflows: ["AI CI"]
    types: [completed]
    branches: [main]
  workflow_dispatch:
    inputs:
      tag:
        description: "배포할 이미지 태그 (커밋 SHA)"
        required: true

concurrency:
  group: ai-cd
  cancel-in-progress: false

env:
  AWS_REGION: ap-northeast-2
  ECR_REPOSITORY: spoonstock-ai
  SERVICE: ai

jobs:
  guard:
    runs-on: ubuntu-latest
    permissions: { contents: read, pull-requests: read }
    outputs:
      deploy: ${{ steps.check.outputs.deploy }}
      tag:    ${{ steps.check.outputs.tag }}
    steps:
      - name: 배포 조건 판단
        id: check
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          EVENT="${{ github.event_name }}"

          if [ "$EVENT" = "pull_request" ]; then
            echo "PR 이벤트 → 배포 진행"
            echo "tag=${{ github.event.pull_request.head.sha }}" >> $GITHUB_OUTPUT
            echo "deploy=true" >> $GITHUB_OUTPUT; exit 0
          fi

          if [ "$EVENT" = "workflow_dispatch" ]; then
            echo "수동 실행 → 배포 진행"
            echo "tag=${{ inputs.tag }}" >> $GITHUB_OUTPUT
            echo "deploy=true" >> $GITHUB_OUTPUT; exit 0
          fi

          if [ "${{ github.event.workflow_run.conclusion }}" != "success" ]; then
            echo "CI 실패 → 배포 중단"
            echo "deploy=false" >> $GITHUB_OUTPUT; exit 0
          fi

          SHA="${{ github.event.workflow_run.head_sha }}"
          PR_COUNT=$(gh api "repos/${{ github.repository }}/commits/${SHA}/pulls" --jq 'length')
          if [ "$PR_COUNT" -gt 0 ]; then
            echo "PR 경유 커밋 → PR 시점에 배포 완료, 스킵"
            echo "deploy=false" >> $GITHUB_OUTPUT
          else
            echo "main 직접 push → 배포 진행"
            echo "tag=${SHA}" >> $GITHUB_OUTPUT
            echo "deploy=true" >> $GITHUB_OUTPUT
          fi

  deploy:
    needs: guard
    if: needs.guard.outputs.deploy == 'true'
    runs-on: ubuntu-latest
    environment: production
    permissions: { id-token: write, contents: read }
    steps:
      - name: AWS 인증 (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: ECR 이미지 존재 확인
        run: |
          aws ecr describe-images \
            --repository-name ${{ env.ECR_REPOSITORY }} \
            --image-ids imageTag=${{ needs.guard.outputs.tag }} > /dev/null
          echo "배포 대상 이미지 확인: ${{ needs.guard.outputs.tag }}"

      - name: AI 서버 상태 확인
        run: |
          nc -z -w5 ${{ secrets.AI_EC2_HOST }} 22 \
            || { echo "AI 서버에 접속할 수 없습니다. 인스턴스 중지 여부를 확인하세요."; exit 1; }

      - name: EC2 배포 실행
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.AI_EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.AI_EC2_SSH_KEY }}
          command_timeout: 10m
          script: |
            cd /opt/cloud
            git pull --ff-only
            ./scripts/deploy.sh ${{ env.SERVICE }} ${{ needs.guard.outputs.tag }}

      - name: 배포 결과 요약
        if: always()
        run: |
          {
            echo "### 배포 결과"
            echo "- 서비스: ${{ env.SERVICE }}"
            echo "- 태그: \`${{ needs.guard.outputs.tag }}\`"
            echo "- 결과: ${{ job.status }}"
          } >> $GITHUB_STEP_SUMMARY
```

</details>

<details>
<summary><b>서버 초기 설정</b></summary>

```bash
# ── 메인 EC2 ──────────────────────────────────────────────
sudo git clone <cloud-repo> /opt/cloud
cd /opt/cloud && chmod +x scripts/deploy.sh
cp app/.env.example app/.env && vi app/.env
docker network create app-net

# ── AI EC2 ───────────────────────────────────────────────
sudo git clone <cloud-repo> /opt/cloud
cd /opt/cloud && chmod +x scripts/deploy.sh
cp ai/.env.example ai/.env && vi ai/.env
docker network create ai-net
```

두 서버 모두 IAM Role에 `AmazonEC2ContainerRegistryReadOnly` 부착 필요.

**GitHub Secrets**

| 이름 | 사용처 |
|---|---|
| `AWS_ROLE_ARN` | 전체 (OIDC) |
| `EC2_HOST` / `EC2_USER` / `EC2_SSH_KEY` | FE · BE |
| `AI_EC2_HOST` / `AI_EC2_SSH_KEY` | AI |

**Backend Dockerfile에 curl 추가 필요** (healthcheck용)

```dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
```

</details>
