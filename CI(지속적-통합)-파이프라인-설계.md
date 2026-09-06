# CI/CD를 왜 도입해야할까?

## V1

짧은 기간, 4명의 개발 인원, 빠른 배포를 위해 MVP 구현에 집중하여 정신없이 준비하다보면 서비스 런칭 이후에 버그 발견과 수정이 계속 될 것으로 예상된다.

**[재배포 과정]**

```
[로컬] ① 소스 확인 → ② 빌드/테스트 → ③ 이미지 빌드 → ④ 레지스트리 push
                                
[서버] ⑤ SSH 접속 → ⑥ 롤백지점 기록 → ⑦ 태그 교체 → ⑧ 이미지 pull → ⑨ 컨테이너 교체 → ⑩ 기동 대기 → ⑪ 검증 → ⑫ 정리
```

이 과정은 순서와 명령어가 정해진 반복작업이다. 개발 인원도 적은 우리 서비스의 개발팀원들은 장애 대응을 위해 코드 짜기도 바쁜데, 재배포도 직접하느라 반복적인 시간이 추가로 쓰일 것이다.

빠른 장애 대응은 사용자 경험과도 직결된다. 재배포에 발생하는 반복적인 작업은 자동화 기술을 도입하여 재배포 시간을 단축하고, 개발 팀원들이 코드 개발에 집중할 수 있는 환경을 만들면 StockSpoon의 성장에 큰 도움이 되지 않을까?

그래서 배포 과정을 자동화하는 CI/CD 도입을 결정하였다.

# CI 설계

## CI란

개발자가 작성한 코드를 자주 중앙 저장소에 병합하고, 자동으로 빌드와 테스트를 수행하는 소프트웨어 개발 관행이다.

## 우리가 CI에 요구하는 것

- 빠른 속도 + "배포에 문제 없을 정도만" 확인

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
3. 빠르게 확인 → 캐시, 테스트가 오래 걸리는 도구 배제, 기능 작동에 문제 없는 범위까지 과도하게 잡아내는 옵션 배제
4. 개발자의 실수를 보완해줄 수 있는 코드 품질 분석 도구 선택 → 위의 조건을 충족하는 선에서 코드(JS, Java, Python)마다 특성을 고려한 코드 품질 분석 도구를 선택

## CI Trigger 정책

| 상황 | CI 진행 여부 | 이유 |
|---|---|---|
| dev 브랜치 업데이트 | O | 개발 중 통합된 코드가 정상적으로 동작하고 빌드 가능한지 확인 |
| GitHub PR을 통해 main에 merge | X | dev에서 이미 CI를 통과한 코드이므로 동일한 검사를 반복하지 않음 |
| main 브랜치에 직접 push | O | dev CI를 거치지 않은 코드가 main에 들어올 수 있으므로 배포 전 검증 필요 |
| 문서만 변경 | X | 애플리케이션 동작 및 배포 결과에 영향을 주지 않음 |

---

## 코드 검증 도구 선택

| 레이어 | 도구 | 켠 것 |
|---|---|---|
| Frontend | Biome (린트만) | correctness · suspicious · security |
| Backend | SpotBugs | CORRECTNESS · MT_CORRECTNESS · SECURITY · STYLE |
| AI | Ruff | F · B · S · ASYNC · I |

### Biome

ESLint가 JS로 AST를 순회하고 플러그인을 개별 로딩하는 반면, Biome은 Rust로 작성돼 코어를 병렬로 쓴다. 같은 규모의 프로젝트에서 **ESLint 20~60초 → Biome 1~3초**. 검사 강도가 아니라 구현 차이다.

> Biome 공식 테스트에서 Scanner를 사용하지 않을 때 약 2,000개 파일은 800ms, 약 5,000개 파일은 1초에 검사됐다. 일반적인 린트 규칙만 사용하는 경우 CI 부담이 작아 빠른 정적 검사 도구로 선택했다. ([Biome 공식 Linter 문서](https://next.biomejs.dev/linter/?utm_source=chatgpt.com))

린트와 포맷이 명령어부터 분리돼 있어(`biome lint` / `biome format` / `biome ci`) 필요한 쪽만 쓸 수 있다. v1에서는 포매터를 끄고 린터만 사용한다.

한계 — Next.js 전용 룰(`next/image` 사용 권고 등)과 타입 정보가 필요한 룰은 커버하지 못한다. 전자는 최적화 권고라 급하지 않고, 후자는 `tsc --noEmit`이 담당한다.

> TypeScript 공식 Performance 문서의 예시에서는 24,906라인을 대상으로 Type Check 1.07초, 전체 처리 1.75초가 측정됐다. 따라서 별도의 무거운 타입 분석 도구를 추가하지 않고 tsc로 타입 검사를 맡긴다. ([TypeScript 공식 Performance 문서](https://github.com/microsoft/TypeScript/wiki/Performance?utm_source=chatgpt.com))

### SpotBugs

소스가 아니라 **컴파일된 바이트코드**를 읽는다. 컴파일러가 타입을 확정하고 제어 흐름을 정리해둔 상태라, 분기를 따라가며 "이 경로로 오면 null" 같은 데이터 흐름 분석이 가능하다.

그래서 소스만 봐서는 못 잡는 것들이 걸린다. 예를 들어 `List<Long>`에 `contains(3)`을 호출하는 코드는 문법도 컴파일도 정상이지만, 바이트코드에서는 `Integer`가 `Long` 컬렉션에 들어가는 게 그대로 보여 "항상 false"임이 드러난다.

V1에서는 탐지 카테고리를 4개로 좁혀 노이즈를 줄였다.

> SpotBugs 공식 문서는 최근 컴퓨터와 충분한 메모리를 사용하더라도 큰 프로그램 분석에는 보통 수분이 걸릴 수 있으며, 매우 큰 프로그램은 환경에 따라 수십 분까지 걸릴 수 있다고 설명한다. [SpotBugs 공식 문서 - Running the Analysis](https://spotbugs.readthedocs.io/en/stable/gui.html?utm_source=chatgpt.com#running-the-analysis)
따라서 빠르게 배포 가능 여부를 검증한다는 V1 CI 목적에 맞춰 모든 문제를 검사 대상으로 삼지 않고, 실제 장애와 연결될 가능성이 높은 CORRECTNESS, MT_CORRECTNESS, SECURITY, STYLE과 일부 리소스 누수 패턴만 결과에 포함하였다.

### Ruff

Python은 별도의 컴파일 빌드 단계가 없기 때문에 Ruff를 이용해 실행 전에 정적으로 발견 가능한 코드 오류와 잘못된 코드 패턴을 검사한다.
Ruff는 그 자리를 메우는 도구다 — 자바로 치면 컴파일러가 하던 역할의 일부를 맡는다.

규칙이 접두어로 묶여 있어 필요한 것만 켤 수 있다(`F` 버그, `B` 버그 패턴, `S` 보안, `ASYNC` 비동기, `I` import 정렬). 특히 `ASYNC`는 async 함수 안의 동기 I/O 호출을 잡는데, 이벤트 루프를 멈추게 하는 유형이라 부하 상황에서만 드러나 테스트로는 발견되지 않는다.

포매터 옵션은 의도적으로 거의 없다(Black 철학).

> Ruff 공식 CPython 벤치마크에서 Lint는 캐시 없이 평균 293.8ms, 캐시 사용 시 평균 48.0ms였다. Ruff Formatter 공식 벤치마크에서는 CPython 138.3ms, PyTorch 274.9ms, Home Assistant 307.8ms가 측정됐다. [Ruff 공식 CPython Lint Benchmark](https://docs.astral.sh/ruff/contributing/?utm_source=chatgpt.com#cpython-benchmark)

---

### Frontend CI

- 사용 기술 스택: **Next.js / TypeScript**
- 개발 인원: 1명
- 브랜치 전략
    - main, dev로 나눠서 개발
    - dev에는 직접 commit 및 push, 배포를 위해서는 main에 바로 merge
    - 가끔 긴급한 수정 사항이 발생할 때는 main에 바로 commit할 수도 있다

#### 디렉터리 배치

`biome.json`은 **`package.json`과 같은 폴더**에 둔다.

```
레포루트/
├── package.json          # scripts 추가
├── package-lock.json
├── biome.json            # 신규
├── tsconfig.json
├── app/
└── .github/workflows/
    ├── ci-dev.yaml       # dev 브랜치 CI
    └── ci-main.yaml      # main 브랜치 직접 push CI
```

#### 설치 (레포 루트에서) - Biome

```bash
npm i -D --save-exact @biomejs/biome
npx biome init          # biome.json 생성 후 아래 내용으로 교체
```

### `biome.json` (신규)

```json
{
  "$schema": "https://biomejs.dev/schemas/2.0.0/schema.json",
  "files": {
    "includes": ["**", "!**/.next", "!**/node_modules", "!**/dist"]
  },
  "formatter": { "enabled": false },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true,
      "correctness": "error", // 실제 버그 
      "suspicious": "error", // 버그 가능성
      "security": "off", 
      "style": "off", // 컨벤션 = 협업용
      "a11y": "off", // 접근성 
      "complexity": "off",
      "performance": "off"
    }
  }
}
```

rules 안에 biome이 제공하는 검사항목 중 필요한 기능만 옵션으로 켜고 끌 수 있다.
버그 동작과 무관한 검사항목(협업용을 위한 검사항목, 과도하게 잡아내는 검사항목)은 off로 처리하였다.

### `package.json` (scripts에 2줄 추가)

```json
"scripts": {
  "lint": "biome lint .",
  "typecheck": "tsc --noEmit"
}
```

### CI 코드 Flow

앞 단계에서 실패하면 이후 단계는 진행하지 않고 CI를 실패 처리한다.

#### dev CI

```
dev 브랜치 업데이트
↓
① Repository Checkout
↓
② Node.js 환경 설정 + npm Cache 복원
↓
③ Next.js Build Cache 복원
↓
④ 의존성 설치
↓
⑤ Lint
↓
⑥ Type Check
↓
⑦ Test
↓
⑧ Next.js Build
```

#### main CI

main 브랜치에 직접 push된 경우에는 dev CI를 거치지 않았을 수 있으므로 CI를 진행한다.
GitHub PR을 통해 main에 merge된 경우에는 dev에서 이미 CI를 통과했으므로 동일한 CI를 반복하지 않는다.

```
main 브랜치 업데이트
↓
① 현재 commit이 GitHub PR Merge 결과인지 확인
↓
├── GitHub PR Merge 결과 → CI 스킵
│
└── main 직접 push
↓
② Repository Checkout
↓
③ Node.js 환경 설정 + npm Cache 복원
↓
④ Next.js Build Cache 복원
↓
⑤ 의존성 설치
↓
⑥ Lint
↓
⑦ Type Check
↓
⑧ Test
↓
⑨ Next.js Build
↓
⑩ Docker Buildx 설정
↓
⑪ AWS 인증
↓
⑫ ECR 로그인
↓
⑬ Docker Image Build + ECR Push
```

<details>
<summary>dev CI 코드 `.github/workflows/ci-dev.yaml` </summary>

```yaml
name: Frontend Dev CI

on:
  push:
    branches:
      - dev
paths-ignore: # 문서 변경 시에는 CI를 진행하지 않는다
      - "/*.md"
      - "docs/"

permissions:
  contents: read

dev에 새로운 push가 오면 이전 CI는 취소하고 최신 코드만 검사한다
concurrency:
  group: fe-dev-ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test-build:
    runs-on: ubuntu-26.04

    steps:
      # 1. CI Runner에 Repo의 코드를 가져온다
      - name: Checkout
        uses: actions/checkout@v7

      # 2. Node.js 실행 환경을 구성하고 npm 의존성 Cache를 사용한다
      - name: Setup Node.js
        uses: actions/setup-node@v7
        with:
          node-version: "22"
          cache: "npm"
          cache-dependency-path: package-lock.json

      # 3. 이전 Next.js Build Cache를 복원한다
      - name: Restore Next.js cache
        uses: actions/cache@v5
        with:
          path: ${{ github.workspace }}/.next/cache
          key: ${{ runner.os }}-next-${{ hashFiles('package-lock.json') }}-${{ hashFiles('**/*.js', '**/*.jsx', '**/*.ts', '**/*.tsx') }}
          restore-keys: |
            ${{ runner.os }}-next-${{ hashFiles('package-lock.json') }}-

      # 4. 의존성을 설치한다
      - name: Install dependencies
        run: npm ci

      # 5. Biome을 이용해 정적으로 발견 가능한 코드 문제를 검사한다
      - name: Lint
        run: npm run lint

      # 6. TypeScript 타입 오류를 검사한다
      - name: Typecheck
        run: npm run typecheck

      # 7. 테스트 코드를 실행한다
      - name: Test
        run: npm test

      # 8. 실제 Build가 가능한 코드인지 확인한다
      - name: Build
        run: npm run build
```

</details>

<details>
<summary>main CI 코드 `.github/workflows/ci-main.yaml` </summary>

```yaml
name: Frontend Main CI

on:
  push:
    branches:
      - main
paths-ignore: # 문서 변경 시에는 CI를 진행하지 않는다
      - "/*.md"
      - "docs/"

main에 새로운 push가 오면 이전 Workflow는 취소하고 최신 코드만 확인한다
concurrency:
  group: fe-main-ci-${{ github.ref }}
  cancel-in-progress: true

jobs:

현재 main commit이 GitHub PR을 통해 merge된 결과인지 확인한다
  check_trigger:
    runs-on: ubuntu-26.04

    permissions:
      contents: read
      # 현재 commit과 연결된 GitHub PR을 조회하기 위해 필요
      pull-requests: read

    outputs:
      run_ci: ${{ steps.check.outputs.run_ci }}

    steps:
      - name: Check Main Push Type
        id: check
        uses: actions/github-script@v9
        with:
          script: |
            const { data: pulls } =
              await github.rest.repos.listPullRequestsAssociatedWithCommit({
                owner: context.repo.owner,
                repo: context.repo.repo,
                commit_sha: context.sha
              });

            const mergedToMain = pulls.some(
              pr => pr.merged_at && pr.base.ref === 'main'
            );

            // GitHub PR Merge 결과 → CI Skip
            // main 직접 Push → CI 진행
            core.setOutput('run_ci', mergedToMain ? 'false' : 'true');
main에 직접 push된 경우에만 CI를 진행한다
  test-build:
    needs: check_trigger
    if: needs.check_trigger.outputs.run_ci == 'true'

    runs-on: ubuntu-26.04

    permissions:
      # Repository 코드를 가져오기 위해 필요
      contents: read

      # GitHub OIDC를 통해 AWS 임시 인증 정보를 발급받기 위해 필요
      id-token: write

    steps:
      # 1. CI Runner에 Repo의 코드를 가져온다
      - name: Checkout
        uses: actions/checkout@v7

      # 2. Node.js 실행 환경을 구성하고 npm 의존성 Cache를 사용한다
      - name: Setup Node.js
        uses: actions/setup-node@v7
        with:
          node-version: "22"
          cache: "npm"
          cache-dependency-path: package-lock.json

      # 3. 이전 Next.js Build Cache를 복원한다
      - name: Restore Next.js cache
        uses: actions/cache@v5
        with:
          path: ${{ github.workspace }}/.next/cache
          key: ${{ runner.os }}-next-${{ hashFiles('package-lock.json') }}-${{ hashFiles('**/*.js', '**/*.jsx', '**/*.ts', '**/*.tsx') }}
          restore-keys: |
            ${{ runner.os }}-next-${{ hashFiles('package-lock.json') }}-

      # 4. 의존성을 설치한다
      - name: Install dependencies
        run: npm ci

      # 5. Biome을 이용해 정적으로 발견 가능한 코드 문제를 검사한다
      - name: Lint
        run: npm run lint

      # 6. TypeScript 타입 오류를 검사한다
      - name: Typecheck
        run: npm run typecheck

      # 7. 테스트 코드를 실행한다
      - name: Test
        run: npm test

      # 8. 실제 Build가 가능한 코드인지 확인한다
      - name: Build
        run: npm run build

      # 9. Docker Image Build를 위해 Buildx 환경을 구성한다
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      # 10. GitHub OIDC를 이용해 AWS 인증을 진행한다
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ap-northeast-2

      # 11. ECR에 로그인한다
      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      # 12. 실제 배포할 Docker Image를 Build하고 ECR에 저장한다
      - name: Docker Image Build and Push to ECR
        uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: ${{ steps.login-ecr.outputs.registry }}/stocks-frontend:${{ github.sha }}

      # main의 이전 Docker Layer Cache를 GitHub Actions Cache에서 불러온다
          cache-from: type=gha,scope=stocks-frontend-main

      # 이번 Docker Build Layer를 다음 main Build에서 재사용할 수 있도록 저장한다
          cache-to: type=gha,mode=max,scope=stocks-frontend-main
```

</details>

### Backend CI

- 사용 기술 스택: **Spring Boot / Java**
- 개발 인원: 1명
- 브랜치 전략
    - main, dev로 나눠서 개발
    - dev에는 직접 commit 및 push, 배포를 위해서는 main에 바로 merge
    - 가끔 긴급한 수정 사항이 발생할 때는 main에 바로 commit할 수도 있다

#### 디렉터리 배치

```
레포루트/
├── build.gradle
├── config/
│   └── spotbugs/
│       └── include.xml   # 신규
├── src/
└── .github/workflows/
    ├── ci-dev.yaml       # dev 브랜치 CI
    └── ci-main.yaml      # main 브랜치 직접 push CI
```

#### `build.gradle` (추가) - spotbugs를 사용하기 위한 설정

```groovy
plugins {
    id 'com.github.spotbugs' version '6.0.15'   // plugins.gradle.org에서 최신 확인
}

spotbugs {
    includeFilter = file("config/spotbugs/include.xml")
    reportLevel   = com.github.spotbugs.snom.Confidence.valueOf('HIGH')
    effort        = com.github.spotbugs.snom.Effort.valueOf('DEFAULT')
}

tasks.named('spotbugsMain') {
    reports { html.required = true }   // 실패 시 아티팩트로 받아볼 리포트
}

tasks.named('spotbugsTest') { enabled = false }   // 테스트 코드는 검사 안 함
```

#### `config/spotbugs/include.xml` (신규) - Spotbugs에서 원하는 검사항목만 선택하여 추가

```xml
<FindBugsFilter>
  <Match><Bug category="CORRECTNESS"/></Match>
  <Match><Bug category="MT_CORRECTNESS"/></Match>
  <Match><Bug category="SECURITY"/></Match>
  <Match><Bug category="STYLE"/></Match>   <!-- = Dodgy code -->

  <!-- Bad practice 중 장애 직결 패턴만 -->
  <Match>
    <Bug pattern="OS_OPEN_STREAM,
                  OS_OPEN_STREAM_EXCEPTION_PATH,
                  ODR_OPEN_DATABASE_RESOURCE,
                  ODR_OPEN_DATABASE_RESOURCE_EXCEPTION_PATH,
                  DE_MIGHT_IGNORE"/>
  </Match>
</FindBugsFilter>
```

#### 카테고리 단위로 켠 것

| 필터 코드 | UI 표시명 | 잡는 것 | 예시 |
|---|---|---|---|
| `CORRECTNESS` | Correctness | 명백히 의도와 다르게 동작하는 코드 | 문자열을 `==`로 비교, 특정 분기에서만 발생하는 NPE, 타입이 달라 항상 `false`인 `contains()` |
| `MT_CORRECTNESS` | Multithreaded correctness | 멀티스레드 환경에서만 깨지는 코드 | 싱글톤 빈의 인스턴스 필드에 상태 저장, 깨진 더블체크 락킹, 동기화 누락 |
| `SECURITY` | Security | 외부 입력이 위험하게 흘러가는 지점 | SQL 인젝션, 하드코딩된 비밀번호, 검증 없는 리다이렉트 |
| `STYLE` | **Dodgy code** | 부정확하거나 오류를 유발할 수 있는 코드 | `int` 곱셈 결과를 `long`에 대입(오버플로), 죽은 지역 변수, 의심스러운 형변환 |

> **주의:** UI에는 "Dodgy code"로 보이지만 필터에 쓰는 코드는 `STYLE`이다. `DODGY`라고 쓰면 아무것도 안 걸린다.

#### CI 코드 Flow

##### dev CI

```text
dev 브랜치 업데이트
    ↓
① Repository Checkout
    ↓
② Java 환경 설정
    ↓
③ Gradle 환경 설정 + Cache 복원
    ↓
④ SpotBugs
    ↓
⑤ Compile + Test + Package
```

앞 단계에서 실패하면 이후 단계는 진행하지 않고 CI를 실패 처리한다.

##### main CI

```text
main 브랜치 업데이트
    ↓
① 현재 commit이 GitHub PR Merge 결과인지 확인
    ↓
├── GitHub PR Merge 결과 → CI 스킵
│
└── main 직접 push
        ↓
    ② Repository Checkout
        ↓
    ③ Java 환경 설정
        ↓
    ④ Gradle 환경 설정 + Cache 복원
        ↓
    ⑤ SpotBugs
        ↓
    ⑥ Compile + Test + Package
```

<details>
<summary>dev CI 코드 `.github/workflows/ci-dev.yaml`</summary>

```yaml
name: Backend Dev CI

on:
  push:
    branches:
      - dev
    paths-ignore:
      - "**/*.md"
      - "docs/**"

permissions:
  contents: read

concurrency:
  group: be-dev-ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-26.04

    steps:
      # 1. CI Runner에 Repo의 코드를 가져온다
      - name: Checkout
        uses: actions/checkout@v7

      # 2. Java 실행 환경을 구성한다
      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: "temurin"
          java-version: "21"

      # 3. Gradle 실행 환경을 구성하고 Cache를 사용한다
      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v6

      # 4. 컴파일된 Bytecode를 SpotBugs로 정적 분석한다
      - name: SpotBugs
        run: ./gradlew spotbugsMain --build-cache

      # 5. Compile, Test, Package를 수행한다
      - name: Build
        run: ./gradlew build --build-cache

      # SpotBugs 검사 실패 시 결과를 확인할 수 있도록 Report를 남긴다
      - name: Upload SpotBugs report
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: spotbugs-report
          path: build/reports/spotbugs/
```

</details>

<details>
<summary>main CI 코드 `.github/workflows/ci-main.yaml`</summary>

```yaml
name: Backend Main CI

on:
  push:
    branches:
      - main
    paths-ignore:
      - "**/*.md"
      - "docs/**"

concurrency:
  group: be-main-ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  # 현재 main commit이 GitHub PR을 통해 merge된 결과인지 확인한다
  check_trigger:
    runs-on: ubuntu-26.04

    permissions:
      contents: read
      pull-requests: read

    outputs:
      run_ci: ${{ steps.check.outputs.run_ci }}

    steps:
      - name: Check Main Push Type
        id: check
        uses: actions/github-script@v9
        with:
          script: |
            const { data: pulls } =
              await github.rest.repos.listPullRequestsAssociatedWithCommit({
                owner: context.repo.owner,
                repo: context.repo.repo,
                commit_sha: context.sha
              });

            const mergedToMain = pulls.some(
              pr => pr.merged_at && pr.base.ref === 'main'
            );

            core.setOutput('run_ci', mergedToMain ? 'false' : 'true');

  build:
    needs: check_trigger
    if: needs.check_trigger.outputs.run_ci == 'true'

    runs-on: ubuntu-26.04

    permissions:
      contents: read

    steps:
      # 1. CI Runner에 Repo의 코드를 가져온다
      - name: Checkout
        uses: actions/checkout@v7

      # 2. Java 실행 환경을 구성한다
      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: "temurin"
          java-version: "21"

      # 3. Gradle 실행 환경을 구성하고 Cache를 사용한다
      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v6

      # 4. 컴파일된 Bytecode를 SpotBugs로 정적 분석한다
      - name: SpotBugs
        run: ./gradlew spotbugsMain --build-cache

      # 5. Compile, Test, Package를 수행한다
      - name: Build
        run: ./gradlew build --build-cache

      # SpotBugs 검사 실패 시 Report를 남긴다
      - name: Upload SpotBugs report
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: spotbugs-report
          path: build/reports/spotbugs/
```

</details>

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
> **왜 Lint인가**
> Python은 문법적으로 정상이어도 실행 중에 런타임 오류가 발생 가능하다. 그래서 코드 실행하기 전에 정적으로 찾을 수 있는 문제를 빠르게 발견하기 위함이다.
- 우리 서비스는 리포트 생성이 핵심 기능 → 테스트를 통해 결과 흐름이 깨지지 않았는지 확인하는 비중을 크게 잡았다.

=> 이 두가지를 다 할 수 있는 도구가 바로 Ruff이다.

### 디렉터리 배치

```
레포루트/
├── pyproject.toml        # [tool.ruff] 섹션 추가
├── requirements.txt
├── src/
├── tests/
└── .github/workflows/
    ├── ci-dev.yaml       # dev 브랜치 CI
    └── ci-main.yaml      # main 브랜치 직접 push CI
```

### `pyproject.toml` (추가)

```toml
[tool.ruff]
line-length = 88
target-version = "py312"
exclude = [".venv", "__pycache__"]

[tool.ruff.lint]
select = ["F", "B", "S", "ASYNC", "I"]

[tool.ruff.lint.per-file-ignores]
"tests/*" = ["S101"]      # 테스트에서 assert 허용
```

`pyproject.toml`이 없으면 `ruff.toml`로 만들어도 된다. 그때는 `[tool.ruff]` 헤더 없이 키만 쓴다.

| 접두어 | 내용 |
|---|---|
| `F` | Pyflakes — 미정의 이름, 미사용 import |
| `B` | bugbear — 가변 기본인자 등 버그 패턴 |
| `S` | bandit — 보안 |
| `ASYNC` | async 안에서의 동기 호출 등 |
| `I` | import 정렬 (diff 노이즈 제거) |

#### CI 코드 Flow

##### dev CI

```text
dev 브랜치 업데이트
    ↓
① Repository Checkout
    ↓
② Python 환경 설정 + pip Cache 복원
    ↓
③ 의존성 설치
    ↓
④ Format Check
    ↓
⑤ Lint
    ↓
⑥ Test
```

앞 단계에서 실패하면 이후 단계는 진행하지 않고 CI를 실패 처리한다.

##### main CI

```text
main 브랜치 업데이트
    ↓
① 현재 commit이 GitHub PR Merge 결과인지 확인
    ↓
├── GitHub PR Merge 결과 → CI 스킵
│
└── main 직접 push
        ↓
    ② Repository Checkout
        ↓
    ③ Python 환경 설정 + pip Cache 복원
        ↓
    ④ 의존성 설치
        ↓
    ⑤ Format Check
        ↓
    ⑥ Lint
        ↓
    ⑦ Test
```

<details>
<summary>dev CI 코드 `.github/workflows/ci-dev.yaml`</summary>

```yaml
name: AI Dev CI

on:
  push:
    branches:
      - dev
    paths-ignore:
      - "**/*.md"
      - "docs/**"

permissions:
  contents: read

concurrency:
  group: ai-dev-ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    runs-on: ubuntu-26.04

    steps:
      # 1. CI Runner에 Repo의 코드를 가져온다
      - name: Checkout
        uses: actions/checkout@v7

      # 2. Python 실행 환경을 구성하고 pip 의존성 Cache를 복원한다
      - name: Setup Python
        uses: actions/setup-python@v6
        with:
          python-version: "3.12"
          cache: "pip"
          cache-dependency-path: requirements.txt

      # 3. 애플리케이션 실행 및 CI 검사에 필요한 의존성을 설치한다
      - name: Install dependencies
        run: |
          python -m pip install -r requirements.txt
          python -m pip install ruff pytest

      # 4. 코드 Format을 확인한다
      - name: Format Check
        run: ruff format --check .

      # 5. 실행 전에 정적으로 찾을 수 있는 문제를 검사한다
      - name: Lint
        run: ruff check . --output-format=github

      # 6. 테스트 코드를 실행한다
      - name: Test
        run: pytest
```

</details>

<details>
<summary>main CI 코드 `.github/workflows/ci-main.yaml`</summary>

```yaml
name: AI Main CI

on:
  push:
    branches:
      - main
    paths-ignore:
      - "**/*.md"
      - "docs/**"

concurrency:
  group: ai-main-ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  # 현재 main commit이 GitHub PR을 통해 merge된 결과인지 확인한다
  check_trigger:
    runs-on: ubuntu-26.04

    permissions:
      contents: read
      pull-requests: read

    outputs:
      run_ci: ${{ steps.check.outputs.run_ci }}

    steps:
      - name: Check Main Push Type
        id: check
        uses: actions/github-script@v9
        with:
          script: |
            const { data: pulls } =
              await github.rest.repos.listPullRequestsAssociatedWithCommit({
                owner: context.repo.owner,
                repo: context.repo.repo,
                commit_sha: context.sha
              });

            const mergedToMain = pulls.some(
              pr => pr.merged_at && pr.base.ref === 'main'
            );

            core.setOutput('run_ci', mergedToMain ? 'false' : 'true');

  test:
    needs: check_trigger
    if: needs.check_trigger.outputs.run_ci == 'true'

    runs-on: ubuntu-26.04

    permissions:
      contents: read

    steps:
      # 1. CI Runner에 Repo의 코드를 가져온다
      - name: Checkout
        uses: actions/checkout@v7

      # 2. Python 실행 환경을 구성하고 pip 의존성 Cache를 복원한다
      - name: Setup Python
        uses: actions/setup-python@v6
        with:
          python-version: "3.12"
          cache: "pip"
          cache-dependency-path: requirements.txt

      # 3. 애플리케이션 실행 및 CI 검사에 필요한 의존성을 설치한다
      - name: Install dependencies
        run: |
          python -m pip install -r requirements.txt
          python -m pip install ruff pytest

      # 4. 코드 Format을 확인한다
      - name: Format Check
        run: ruff format --check .

      # 5. 실행 전에 정적으로 찾을 수 있는 문제를 검사한다
      - name: Lint
        run: ruff check . --output-format=github

      # 6. 테스트 코드를 실행한다
      - name: Test
        run: pytest
```
</details>

  

> **ASYNC 룰** async 노드 안에서 `requests.get()`이나 `time.sleep()` 같은 동기 호출을 잡는다. 이벤트 루프를 멈추게 하는 유형이라 테스트로는 안 걸리고 부하 상황에서만 드러난다.

> **선택:** Ruff 설치를 `requirements.txt` 설치보다 앞으로 빼면, 린트 실패 시 의존성 설치(20~60초)를 건너뛴다. 지금 순서로도 동작에는 문제 없다.
