# CI/CD 도입 설계 문서 (V1)
 
> StockSpoon 서비스의 CI/CD 도입 배경과 설계 근거를 정리한 문서입니다.
 
---
 
## 1. 왜 CI/CD를 도입해야 할까?
 
짧은 기간, 4명의 개발 인원, 빠른 배포를 위해 MVP 구현에 집중하여 정신없이 준비하다 보면
서비스 런칭 이후에 버그 발견과 수정이 계속될 것으로 예상된다.
 
### 1.1 현재의 재배포 과정
 
장애 발견 후 코드를 수정하고 나면, 매번 아래 12단계를 손으로 반복해야 한다.
 
```
[로컬] ① 소스 확인 → ② 빌드/테스트 → ③ 이미지 빌드 → ④ 레지스트리 push
                                                            │
[서버] ⑤ SSH 접속 → ⑥ 롤백지점 기록 → ⑦ 태그 교체 → ⑧ 이미지 pull
                                                            │
                    ⑨ 컨테이너 교체 → ⑩ 기동 대기 → ⑪ 검증 → ⑫ 정리
```
 
| 구분 | 소요 시간 | 설명 |
| :--- | :--- | :--- |
| 전체 벽시계 시간 | 약 4분 40초 | ① ~ ⑫ 전 구간 |
| 실제 서비스 다운타임 | 약 35초 | ⑨ 컨테이너 교체 + ⑩ 기동 대기 |
| **개발자가 붙잡혀 있는 시간** | **약 4분 40초** | **전 구간 — 이것이 실질적인 비용** |
 
### 1.2 문제 정의
 
이 과정은 **순서와 명령어가 정해진 반복 작업**이다.
개발 인원도 적은 우리 서비스의 개발팀원들은 장애 대응을 위해 코드 짜기도 바쁜데,
재배포도 직접 하느라 반복적인 시간이 추가로 쓰일 것이다.
 
또한 수동 작업에는 아래와 같은 실수 위험이 상존한다.
 
- 이미지 태그 오타
- 롤백 지점(이전 태그) 기록 누락 → **롤백 불가**
- 검증 단계 생략 → 장애를 사용자가 먼저 발견
### 1.3 결론
 
빠른 장애 대응은 사용자 경험과도 직결된다.
재배포에 발생하는 반복적인 작업은 자동화 기술을 도입하여 재배포 시간을 단축하고,
개발 팀원들이 코드 개발에 집중할 수 있는 환경을 만들면 StockSpoon의 성장에 큰 도움이 되지 않을까?
 
→ **그래서 배포 과정을 자동화하는 CI/CD 도입을 결정하였다.**
 
---
 
## 2. CI 기술 선정
 
### 2.1 CI란
 
개발자가 작성한 코드를 자주 중앙 저장소에 병합하고,
자동으로 빌드와 테스트를 수행하는 소프트웨어 개발 관행이다.
 
### 2.2 우리가 CI에 요구하는 것
 
- **빠른 속도** + "배포에 문제 없을 정도만" 확인
- 개발자들은 동시에 한 레포를 수정할 가능성이 없다고 가정
### 2.3 비교 기준
 
| # | 기준 | 상세 |
| :--- | :--- | :--- |
| 1 | **비용** | 초기 서비스이므로 가능한 무료 또는 저비용으로 운영 가능한가 |
| 2 | **개발 환경 적합성** | 현재 소스코드를 GitHub에서 관리 중 → 자연스럽게 연동되는가 |
| 3 | **AWS 연동성** | CSP로 AWS를 선정 → EC2 등 AWS 리소스와 쉽게 연동할 수 있는가 |
 
### 2.4 후보 비교
 
| 후보 | 비용 | GitHub 적합성 | AWS 연동성 | 판정 |
| :--- | :--- | :--- | :--- | :--- |
| **GitHub Actions** | Free 플랜 기본 사용량 제공 | 현재 흐름에 바로 연동 | **OIDC 지원** — Access Key 저장 없이 인증 | ✅ **채택** |
| Jenkins | 소프트웨어는 무료지만 **별도 서버 운영 비용·관리 부담** | 연동 가능 | 직접 구성 필요 | ❌ 탈락 |
| GitLab CI | 무료 티어 존재 | **GitHub 사용 중 → 추가 도입 이유 없음** | 별도 구성 필요 | ❌ 탈락 |
| CircleCI | 무료 티어 존재 | 연동 가능 | 연동 가능 | ❌ 탈락 — **CI만을 위해 별도 SaaS 추가** |
| AWS CodeBuild | 초기 비용 크지 않음 | 연동 가능 | 높음 | ❌ 탈락 — **관리 지점을 AWS까지 늘릴 필요 없음** |
 
> **AWS OIDC란?**
> GitHub Actions가 실행 시점에 단기 토큰을 발급받아 AWS에 인증하는 방식.
> 만료되지 않는 Access Key를 GitHub Secrets에 저장할 필요가 없어,
> **키 유출이라는 리스크 자체가 사라진다.**
 
### 2.5 결론
 
→ **GitHub Actions를 CI/CD 도구로 선정한다.**
 
---
 
## 3. CI 설계
 
### 3.1 설계 기준
 
| # | 목표 | 수단 |
| :--- | :--- | :--- |
| 1 | 개발자가 의도한 대로 기능이 제대로 동작하는가 | **테스트 코드 실행** |
| 2 | 빌드 가능한 코드인가 | **직접 빌드** |
| 3 | 빠르게 확인 | **캐시** |
 
### 3.2 서비스별 CI 요약
 
| | Frontend | Backend | AI |
| :--- | :--- | :--- | :--- |
| 기술 스택 | Next.js / TypeScript | Spring Boot / Java 21 | LangGraph / Python |
| 개발 인원 | 1명 | 1명 | **2명** |
| 트리거 | `push` (dev, main) | `push` (dev, main) | **`pull_request` + `push`** |
| 캐시 대상 | npm 의존성 + `.next/cache` | Gradle 의존성 + 빌드 결과 | pip 의존성 |
| 검사 항목 | 테스트 → 빌드 | 빌드(컴파일 + 테스트 + 패키징) | 포맷 → 린트 → 테스트 |
 
> **AI만 PR 트리거를 추가한 이유**
> AI는 유일하게 개발 인원이 2명이라 feature 브랜치를 따서 작업한다.
> `dev`에 통합되기 **전에** 검증해야 서로의 코드가 깨지는 것을 막을 수 있다.
>
> **AI만 별도 빌드 단계가 없는 이유**
> Python은 컴파일 단계가 없어 "빌드 성공"이라는 신호 자체가 없다.
> 그래서 린트(`ruff check`)가 그 역할을 대신한다.
 
---
 
## 4. Frontend CI
 
### 4.1 개요
 
- **기술 스택**: Next.js / TypeScript
- **개발 인원**: 1명
- **브랜치 전략**
  - `main`, `dev`로 나눠서 개발
  - `dev`에는 직접 commit 및 push, 배포를 위해서는 `main`에 바로 merge
  - 가끔 긴급한 수정 사항이 발생할 때는 `main`에 바로 commit할 수도 있다
### 4.2 워크플로우
 
```yaml
name: Frontend CI
 
on:
  push:
    branches:            # dev, main 브랜치의 코드가 업데이트 될 때마다 진행한다
      - dev
      - main
    paths-ignore:        # 문서 변경 시에는 CI를 진행하지 않는다
      - "**/*.md"
      - "docs/**"
 
# 같은 브랜치에 새로운 push가 오면 이전 작업은 취소한다
concurrency:
  group: fe-ci-${{ github.ref }}
  cancel-in-progress: true
 
jobs:
  test-build:
    runs-on: ubuntu-latest
 
    steps:
      # 1. CI Runner에 Repo의 코드를 가져온다
      - name: Checkout
        uses: actions/checkout@v4
 
      # 2. Node 실행 환경을 구성하고 npm 의존성 캐시를 복원한다
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "22"
          cache: "npm"
          cache-dependency-path: package-lock.json
 
      # 3. 이전 빌드 캐시를 복원한다 (빌드 시간 단축을 위함)
      - name: Restore Next.js cache
        uses: actions/cache@v4
        with:
          path: ${{ github.workspace }}/.next/cache
          key: ${{ runner.os }}-next-${{ hashFiles('package-lock.json') }}-${{ hashFiles('**/*.js', '**/*.jsx', '**/*.ts', '**/*.tsx') }}
          # 정확히 일치하는 캐시가 없으면 접두사가 맞는 최신 캐시를 가져온다
          restore-keys: |
            ${{ runner.os }}-next-${{ hashFiles('package-lock.json') }}-
 
      # 4. 의존성 설치 (캐시된 부분이 존재하면 재사용하여 설치 시간 단축)
      - name: Install dependencies
        run: npm ci
 
      # 5. 테스트 코드 실행을 통해 개발자가 예상한 대로 코드가 동작하는지 확인한다
      - name: Test
        run: npm test
 
      # 6. 빌드를 하여 배포가 가능한 상태인지 확인한다
      - name: Build
        run: npm run build
```
 
---
 
## 5. Backend CI
 
### 5.1 개요
 
- **기술 스택**: Spring Boot / Java
- **개발 인원**: 1명
- **브랜치 전략**
  - `main`, `dev`로 나눠서 개발
  - `dev`에는 직접 commit 및 push, 배포를 위해서는 `main`에 바로 merge
  - 가끔 긴급한 수정 사항이 발생할 때는 `main`에 바로 commit할 수도 있다
### 5.2 워크플로우
 
```yaml
name: Backend CI
 
on:
  push:
    branches:            # dev, main 브랜치의 코드가 업데이트 될 때마다 진행한다
      - dev
      - main
    paths-ignore:        # 문서 변경 시에는 CI를 진행하지 않는다
      - "**/*.md"
      - "docs/**"
 
# 같은 브랜치에 새로운 push가 오면 이전 작업은 취소한다
concurrency:
  group: be-ci-${{ github.ref }}
  cancel-in-progress: true
 
jobs:
  build:
    runs-on: ubuntu-latest
 
    steps:
      # 1. CI Runner에 Repo의 코드를 가져온다
      - name: Checkout
        uses: actions/checkout@v4
 
      # 2. Java 실행 환경을 구성한다
      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: "temurin"
          java-version: "21"
 
      # 3. Gradle 실행 환경을 구성한다
      # 이 액션은 ~/.gradle의 일부를 자동 캐싱한다
      # (의존성, Gradle 프로그램 자체, 이전 compile/test 결과)
      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
 
      # 4. ./gradlew build 로 Compile → Test → Package를 수행하여 빌드 가능 여부를 확인한다
      # --build-cache 옵션으로 위 "Setup Gradle"에서 캐시한 결과를 재사용한다 (미활성화 시 미적용)
      - name: Build
        run: ./gradlew build --build-cache
```
 
---
 
## 6. AI CI
 
### 6.1 개요
 
- **기술 스택**: LangGraph / Python
- **개발 인원**: 2명
- **브랜치 전략**
  - `main`, `dev`로 나눠서 개발
  - 기능 개발 시 `feature` 브랜치를 따서 개발 → `dev`에 통합
  - `dev`에서 배포 준비가 되면 `main`에 merge
  - 가끔 긴급한 수정 사항이 발생할 때는 `main`에 바로 commit할 수도 있다
### 6.2 워크플로우
 
```yaml
name: AI CI
 
on:
  # feature 브랜치의 코드를 dev에 통합하기 전에 CI를 진행한다
  pull_request:
    branches:
      - dev
    paths-ignore:        # 문서 변경 시에는 CI를 진행하지 않는다
      - "**/*.md"
      - "docs/**"
 
  # dev, main 브랜치의 코드가 업데이트 될 때마다 진행한다
  push:
    branches:
      - dev
      - main
    paths-ignore:
      - "**/*.md"
      - "docs/**"
 
# 같은 PR 또는 브랜치에 새로운 push가 오면 이전 작업은 취소한다
concurrency:
  group: ai-ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
 
jobs:
  test:
    runs-on: ubuntu-latest
 
    steps:
      # 1. CI Runner에 Repo의 코드를 가져온다
      - name: Checkout
        uses: actions/checkout@v4
 
      # 2. Python 실행 환경을 구성하고 pip 의존성 캐시를 복원한다
      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"
          cache-dependency-path: requirements.txt
 
      # 3. 애플리케이션 실행 및 CI 검사에 필요한 의존성을 설치한다
      # (의존성 캐시가 존재하면 재사용하여 시간 단축)
      - name: Install dependencies
        run: |
          python -m pip install -r requirements.txt
          python -m pip install ruff pytest
 
      # 4. 코드 포맷 확인 → 두 개발자의 코드 스타일을 일치시키기 위함
      - name: Format Check
        run: ruff format --check .
 
      # 5. 코드를 실행하기 전에 정적으로 찾을 수 있는 문제를 빠르게 검사한다
      # Python은 별도의 빌드 단계가 없어서, 문법적으로 정상이라도
      # 실행 중에 NameError, TypeError 등 런타임 오류가 발생할 수 있다
      - name: Lint
        run: ruff check .
 
      # 6. 테스트 코드를 실행하여 개발자가 의도한 대로 동작하는지 체크한다
      - name: Test
        run: pytest
```
 
---
 
## 부록 A. 공통 설정의 의미
 
세 워크플로우에 공통으로 들어간 설정의 근거를 정리한다.
 
| 설정 | 목적 | 효과 |
| :--- | :--- | :--- |
| `paths-ignore` | 문서만 바뀐 커밋은 CI 제외 | 불필요한 실행 제거 |
| `concurrency` + `cancel-in-progress` | 연속 push 시 이전 실행 취소 | **Actions 무료 분(minutes) 절약** + 동시 실행 슬롯 확보 |
| `cache` | 의존성·빌드 결과 재사용 | CI 시간 대폭 단축 |
| `restore-keys` | 캐시 부분 적중 허용 | 의존성 1개 추가돼도 나머지는 재사용 |
 
> **`concurrency`가 왜 비용과 연결되는가**
> 프라이빗 레포는 Actions 무료 분에 한도가 있고(Free 플랜 기준 월 2,000분 수준),
> 초과분은 과금된다. 또한 플랜별로 **동시 실행 잡 개수**에도 제한이 있어,
> 결과를 보지도 않을 이전 실행이 슬롯을 점유하면
> 정작 급한 배포 잡이 큐에서 대기하게 된다.
 
---
 
## 부록 B. 캐시가 잘 먹지 않을 때
 
GitHub Actions 캐시는 **브랜치 스코프**가 있다.
 
- 기본 브랜치(`main`)에서 만든 캐시 → **모든 브랜치**에서 복원 가능
- `feature/*` 브랜치에서 만든 캐시 → **그 브랜치와 해당 PR**에서만 복원 가능
따라서 `push` 트리거를 `dev`·`main` 양쪽에 걸어두는 것은
**캐시 워밍(cache warming)** 효과도 함께 노린 것이다.
 
---
 
## 부록 C. 다음 단계 (V2 후보)
 
현재 V1은 "빌드/테스트 통과 확인"까지만 다룬다. 이후 검토할 항목:
 
| 항목 | 목적 | 배치 |
| :--- | :--- | :--- |
| 시크릿 스캔 (gitleaks) | API 키가 커밋에 섞이는 사고 방지 | PR — 차단 |
| CD 워크플로우 | `main` push → EC2 자동 재배포 | main push |
| 배포 후 헬스체크 + 자동 롤백 | 장애 감지 시간을 30분 → 35초로 단축 | 배포 직후 |
| AI 데이터 소스 계약 테스트 | 외부 API 스키마 변경을 조기 감지 | Nightly |