# CI/CD를 왜 도입해야할까?
# V1
짧은 기간, 4명의 개발 인원, 빠른 배포를 위해 MVP 구현에 집중하여 정신없이 준비하다보면 서비스 런칭 이후에 버그 발견과 수정이 계속 될 것으로 예상된다.

재배포 과정은 .. (장애 발견 후 코드 수정 이후)
```
[로컬] ① 소스 확인 → ② 빌드/테스트 → ③ 이미지 빌드 → ④ 레지스트리 push
                                                            │
[서버] ⑤ SSH 접속 → ⑥ 롤백지점 기록 → ⑦ 태그 교체 → ⑧ 이미지 pull
                                                            │
                    ⑨ 컨테이너 교체 → ⑩ 기동 대기 → ⑪ 검증 → ⑫ 정리
```
이 과정은 순서와 명령어가 정해진 반복작업이다. 개발 인원도 적은 우리 서비스의 개발팀원들은 장애 대응을 위해 코드 짜기도 바쁜데, 재배포도 직접하느라 반복적인 시간이 추가로 쓰일 것이다.

빠른 장애 대응은 사용자 경험과도 직결된다. 재배포에 발생하는 반복적인 작업은 자동화 기술을 도입하여 재배포 시간을 단축하고, 개발 팀원들이 코드 개발에 집중할 수 있는 환경을 만들면 StockSpoon의 성장에 큰 도움이 되지 않을까?

그래서 배포 과정을 자동화하는 CI/CD 도입을 결정하였다.
# CI 설계
## CI란
개발자가 작성한 코드를 자주 중앙 저장소에 병합하고, 자동으로 빌드와 테스트를 수행하는 소프트웨어 개발 관행이다.
## 우리가 CI에 요구하는 것
- 빠른 속도 + "배포에 문제 없을 정도만" 확인
- 개발자들은 동시에 한 레포를 수정할 가능성이 없다고 가정
### CI(+CD) 기술 선택
#### 비교 기준
1. **비용**
    - 초기 서비스이므로 가능한 무료 또는 저비용으로 운영 여부
2. **현재 개발 환경과의 적합성**
    - 현재 소스코드를 GitHub에서 관리하고 있으므로 자연스럽게 연동 여부
3. **AWS와의 연동성**
    - CSP로 AWS를 선정했으므로 EC2 등 AWS 리소스와 쉽게 연동할 수 있는가
#### 후보
1. **GitHub Actions (모든 기준 충족)**
    - GitHub Free에서 기본 사용량 제공
    - 현재 GitHub 개발 흐름과 바로 연동 가능
    - AWS OIDC 연동 지원 (AWS Access Key를 저장하지 않고도 AWS에 로그인 가능)
2. **Jenkins (탈락)**
    - 자체는 무료지만 별도 서버 운영 비용과 관리 부담 발생
3. **GitLab CI (탈락)**
    - 현재 GitHub를 사용 중이므로 GitLab을 추가로 사용할 이유가 적음
4. **CircleCI (탈락)**
    - GitHub 연동 가능
    - 하지만 CI만을 위해 별도 SaaS를 추가해야 함
5. **AWS CodeBuild (탈락)**
    - AWS 연동성이 높고 초기 비용도 크지 않음
    - 하지만 GitHub Actions로 충분한 상황에서 CI 관리 지점을 AWS까지 늘릴 필요가 없음
#### 결론
→ **GitHub Actions를 CI 도구로 선정한다.**
# CI 설계
## 설계 기준
1. 개발자가 의도한 대로 기능이 예상대로 제대로 동작 → 테스트 코드 실행
2. 빌드 가능한 코드인지 확인 → 직접 빌드
3. 빠르게 확인 → 캐시

#### Frontend CI
- 사용 기술 스택: **Next.js / TypeScript**
- 개발 인원: 1명
- 브랜치 전략
    - main, dev로 나눠서 개발
    - dev에는 직접 commit 및 push, 배포를 위해서는 main에 바로 merge
    - 가끔 긴급한 수정 사항이 발생할 때는 main에 바로 commit할 수도 있다
```yaml
name: Frontend CI
on:
  push:
    branches: # dev, main 브랜치의 코드가 업데이트 될 때마다 진행한다
      - dev
      - main
    paths-ignore: # 문서 변경 시에는 CI를 진행하지 않는다
      - "**/*.md"
      - "docs/**"
# 같은 브랜치에 새로운 push가 오면 이전 작업은 취소한다.
concurrency:
  group: fe-ci-${{ github.ref }}
  cancel-in-progress: true
jobs:
  test-build:
    runs-on: ubuntu-26.04
    steps:
      # 1. ci runner에 repo의 코드를 가져온다
      - name: Checkout
        uses: actions/checkout@v4
      # 2. 환경 설정 및 의존성 캐시 진행
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "22"
          cache: "npm"
          cache-dependency-path: package-lock.json
      # 3. 이전 빌드 캐시를 복원한다 (다음 빌드 시간 단축을 위함)
      - name: Restore Next.js cache
        uses: actions/cache@v4
        with:
          path: ${{ github.workspace }}/.next/cache
          key: ${{ runner.os }}-next-${{ hashFiles('package-lock.json') }}-${{ hashFiles('**/*.js', '**/*.jsx', '**/*.ts', '**/*.tsx') }}
          restore-keys: |
            ${{ runner.os }}-next-${{ hashFiles('package-lock.json') }}-
      # 4. 의존성 설치 (여기서 의존성 캐시된 부분이 존재하면, 재사용하여 설치 시간 단축 가능하다)
      - name: Install dependencies
        run: npm ci
      # 5. 테스트 코드 실행을 통해 개발자가 예상한 대로 코드가 동작하는 지 확인한다. 
      - name: Test
        run: npm test
      # 6. 빌드를 하여 배포가 가능한 상태인지 확인한다
      - name: Build
        run: npm run build
```
#### Backend CI
- 사용 기술 스택: **Spring Boot / Java**
- 개발 인원: 1명
- 브랜치 전략
    - main, dev로 나눠서 개발
    - dev에는 직접 commit 및 push, 배포를 위해서는 main에 바로 merge
    - 가끔 긴급한 수정 사항이 발생할 때는 main에 바로 commit할 수도 있다
```yaml
name: Backend CI
on:
  push:
    branches: # dev, main 브랜치의 코드가 업데이트 될 때마다 진행한다
      - dev
      - main
    paths-ignore: # 문서 변경 시에는 CI를 진행하지 않는다
      - "**/*.md"
      - "docs/**"
# 같은 브랜치에 새로운 push가 오면 이전 작업은 취소한다
concurrency:
  group: be-ci-${{ github.ref }}
  cancel-in-progress: true
jobs:
  build:
    runs-on: ubuntu-26.04
    steps:
      # 1. CI Runner에 Repo의 코드를 가져온다
      - name: Checkout
        uses: actions/checkout@v4
      # 2. Java 실행 환경을 구성
      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: "temurin"
          java-version: "21"
      # 3. Gradle 실행 환경을 구성
      # 여기서 사용된 액션은 ~/.gradle의 일부를 자동 캐싱 (의존성, Gradle 프로그램 자체, 이전 compile/test 결과 캐싱)
      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v6
      # 4. ./gradlew build 명령어로 Compile, Test, Package를 수행 -> 빌드 가능 여부 확인
      # --build-cache 옵션을 통해 위의 "Setup Gradle" 에서 캐시한 결과를 재사용 한다 (미활성화 시 미적용)
       - name: Build
         run: ./gradlew build --build-cache
```
#### AI CI
#### AI CI
- 사용 기술 스택: **LangGraph** **/ Python**
- 개발 인원: 2명
- 브랜치 전략
    - main, dev로 나눠서 개발
    - 기능 개발 시 feature 브랜치를 따서 개발 → dev에 통합
    - dev에서 배포 준비가 되면 main에 merge
    - 가끔 긴급한 수정 사항이 발생할 때는 main에 바로 commit할 수도 있다
#### AI CI에서 추가로 한 고민
- 개발 인원이 2명이라 코드 통합 과정에서 불필요한 diff를 줄이기 위해 포맷 검사를 추가하였다.
- 별도 빌드 단계가 없는 코드이다. 그래서 실행 전에 잡을 수 있는 문제를 Lint로 잡았다.
*** 왜 Lint인가 ***
Python은 문법적으로 정상이어도 실행 중에 런타임 오류가 발생 가능하다. 그래서 코드 실행하기 전에 정적으로 찾을 수 있는 문제를 빠르게 검색하기 위함이다.
- 우리 서비스는 리포트 생성이 핵심 기능 → 테스트를 통해 결과 흐름이 깨지지 않았는지 확인하는 비중을 크게 잡았다.
```yaml
name: AI CI
on:
  # feature 브랜치의 코드를 dev에 통합하기 전에 CI를 진행한다
  pull_request:
    branches:
      - dev
    paths-ignore: # 문서 변경 시에는 CI를 진행하지 않는다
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
    runs-on: ubuntu-26.04
    steps:
      # 1. CI Runner에 Repo의 코드를 가져온다
      - name: Checkout
        uses: actions/checkout@v7
      # 2. Python 실행 환경을 구성하고 pip 의존성 캐시를 복원한다
      - name: Setup Python
        uses: actions/setup-python@v7
        with:
          python-version: "3.12" # 실제 프로젝트 Python 버전에 맞게 변경
          cache: "pip"
          cache-dependency-path: requirements.txt
      # 3. 애플리케이션 실행 및 CI 검사에 필요한 의존성을 설치
      # (여기서 의존성 캐시가 존재 시 재사용하여 시간 단축)
      - name: Install dependencies
        run: |
          python -m pip install -r requirements.txt
          python -m pip install ruff pytest
      # 4. 코드 포멧 확인 -> 두 개발자의 코드 스타일을 일치 시키기 위함
      - name: Format Check
        run: ruff format --check .
      # 5. 코드를 실행하기 전에 정적으로 찾을 수 있는 문제를 빠르게 검사한다
      # 파이썬은 별도의 빌드 단계가 없어서, 문법적으로는 정상이라도 실행 중에 nameError, TypeError 등 런타임 오류 발생 가능 
      - name: Lint
        run: ruff check .
      # 6. 테스트 코드를 실행하여 개발자가 의도한 대로 동작하는지 체크 
      - name: Test
        run: pytest
```
 