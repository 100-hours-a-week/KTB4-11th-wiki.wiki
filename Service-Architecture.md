## 목적

**"3번 — 아키텍처 그리기"**에 해당하는 문서. AI 파트가 만든 에이전트 파이프라인이 실제로 어떤 서버·DB·네트워크 위에서 동작하는지를 정의한다.
Agent Planning이 "데이터가 어떻게 흐르는가"를 다뤘다면, 이 문서는 "그 흐름이 어느 컴포넌트 위에서 실행되는가"를 다룬다.

| 문서 | 관점 |
|---|---|
| Agent Planning | 데이터 · 의사결정 흐름 (시간순) |
| **Service Architecture** | **서버 · DB · 네트워크 배치 (공간적 구조)** |

## 전체 구조

```mermaid
flowchart TB
    subgraph CLIENT["Client"]
        WEB["Web / App"]
    end

    subgraph AWS["AWS · ap-northeast-2"]
        subgraph PUB["퍼블릭 서브넷 · AZ-2a"]
            BE["백엔드 서버<br/>EC2"]
            AI["AI 서버<br/>EC2 · t3.medium"]
        end

        RDS[("RDS<br/>PostgreSQL")]

    end

    subgraph EXT["외부 API"]
        SEC["증권사 API<br/>KIS / 토스"]
        DART["DART"]
        NEWSAPI["뉴스 API"]
        LLM["LLM API<br/>Terra / Luna"]
    end

    WEB -->|HTTPS · REST| BE

    BE <-->|프라이빗 IP| RDS
    AI <-->|프라이빗 IP| RDS

    AI -->|고정 IP · EIP| SEC
    AI --> DART
    AI --> NEWSAPI
    AI --> LLM

    classDef client fill:#E8EAF6,stroke:#3F51B5,stroke-width:2px,color:#1A237E
    classDef server fill:#E0F2F1,stroke:#00897B,stroke-width:2px,color:#004D40
    classDef db fill:#FCE4EC,stroke:#C2185B,stroke-width:2px,color:#880E4F
    classDef ext fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    classDef static fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px,color:#4A148C

    class WEB client
    class BE,AI server
    class RDS db
    class SEC,DART,NEWSAPI,LLM ext
    class S3,CDN static
```

**모듈화 원칙**

| 모듈 | 책임 | 독립적으로 배포·재시작 가능 |
|---|---|---|
| 백엔드 서버 | 사용자 인증 · 계좌 · 주문 API 제공 | ✅ |
| AI 서버 | 데이터 수집 · 지표 계산 · 에이전트 실행 | ✅ |
| RDS | 데이터 영속화 | 양쪽이 공유, 단일 장애점 |

AI 서버와 백엔드 서버는 **서로를 직접 호출하지 않는다.** 둘 다 RDS를 통해서만 상태를 주고받는다.
이렇게 하면 AI 서버 장애가 사용자 요청 처리(백엔드)에 영향을 주지 않고, 그 반대도 마찬가지다.

## AI 서버 내부 모듈 구조

```mermaid
flowchart TB
    subgraph AISERVER["AI 서버 · EC2"]
        direction TB

        subgraph SCHED["스케줄러"]
            CRON["15분 주기 트리거<br/>APScheduler / cron"]
        end

        subgraph COLLECT["수집 모듈"]
            C1["시세 수집기"]
            C2["수급 수집기"]
            C3["재무 수집기"]
            C4["뉴스 · 공시 수집기"]
        end

        subgraph FEATURE["피처 계산 모듈"]
            F1["TA-Lib 지표"]
            F2["일목균형표"]
            F3["패턴 감지"]
        end

        TRIGGER["변화 감지 모듈"]

        subgraph AGENTS["에이전트 실행 모듈 · LangGraph"]
            direction LR
            AG1["분석가 팀"]
            AG2["리서처 팀"]
            AG3["트레이더"]
            AG4["리스크 팀"]
            AG5["매니저"]
        end

        VALIDATE["리스크 검증 모듈<br/>코드 규칙"]
        EXECUTE["가상 주문 모듈"]

        FAST["Fast Path<br/>손절 · 익절 즉시 처리"]
    end

    RDS[("RDS")]

    CRON --> COLLECT
    COLLECT --> FEATURE
    FEATURE --> RDS
    RDS --> TRIGGER
    TRIGGER -->|변화 있음| AGENTS
    TRIGGER -->|변화 없음| RDS

    AG1 --> AG2 --> AG3 --> AG4 --> AG5
    AGENTS <-.->|as_of 필터 조회| RDS
    AG5 --> VALIDATE
    VALIDATE -->|승인| EXECUTE
    VALIDATE -->|거부| RDS
    EXECUTE --> RDS

    RDS --> FAST
    FAST --> EXECUTE

    classDef sched fill:#FFFDE7,stroke:#F9A825,stroke-width:2px,color:#F57F17
    classDef code fill:#E0F2F1,stroke:#00897B,stroke-width:2px,color:#004D40
    classDef llm fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100
    classDef db fill:#FCE4EC,stroke:#C2185B,stroke-width:3px,color:#880E4F
    classDef exec fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px,color:#4A148C

    class CRON sched
    class C1,C2,C3,C4,F1,F2,F3,VALIDATE,FAST code
    class AG1,AG2,AG3,AG4,AG5 llm
    class RDS db
    class EXECUTE exec
```

**모듈 간 결합도**

| 모듈 | 의존 대상 | 비고 |
|---|---|---|
| 수집 모듈 | 증권사 API, DART, 뉴스 API | 외부 API 장애 시 이 모듈만 실패 |
| 피처 계산 모듈 | RDS (읽기·쓰기) | 순수 계산, 외부 API 무관 |
| 에이전트 실행 모듈 | RDS, LLM API | 외부 API 장애 시 재시도 큐로 격리 |
| Fast Path | RDS만 | LLM·외부 API 장애와 무관하게 항상 동작 |

⚠️ **Fast Path를 별도 모듈로 분리한 이유**: 손절·익절은 시장 급변 시 지연 없이 실행되어야 한다. LLM API가 느려지거나 장애가 나도 Fast Path는 영향받지 않아야 한다.

## 데이터 계층

### 저장 정책

| 항목 | 정책 |
|---|---|
| 원본 데이터 (raw) | 영구 보존 — 수집 로직 버그 발견 시 재수집 없이 재계산 가능 |
| 파생 데이터 (지표·에이전트 리포트) | 영구 보존 — 판단 시점 재현 목적 |
| 트리거 비교용 스냅샷 | 최근 N개만 유지 |
| Point-in-Time | 재무제표는 공시 접수일을, 수급은 확정 시각을 함께 저장 |

### 공유 범위

| 데이터 | 범위 | 근거 |
|---|---|---|
| 종목 분석 결과 (시장·재무·뉴스·공시) | 전체 사용자 공유 | 사용자와 무관한 객관적 분석. 중복 계산·중복 LLM 호출 방지 |
| 사용자 계좌 · 보유 종목 · 주문 | 사용자별 격리 | 개인 데이터 |
| AI 에이전트 판단 (Bull/Bear · 트레이더 · 리스크 · 매니저) | 전체 사용자 공유 | 단일 에이전트가 운용, 사용자는 관찰만 |

### 캐시 키 설계

```
분석 결과: {symbol}:{timeframe}:{candle_timestamp}:{prompt_version}
재무 결과: {symbol}:fundamentals:{fiscal_period}:{price_date}:{prompt_version}
```

동일 봉 · 동일 프롬프트 버전에 대해서는 재분석하지 않는다.

## 장애 대응 및 확장

### 장애 격리

| 장애 지점 | 영향 범위 | 대응 |
|---|---|---|
| 증권사 API 중단 | 수집 모듈만 정지, 마지막 스냅샷으로 서비스 유지 | 재시도 + 알림 |
| LLM API 중단 | 에이전트 실행 모듈만 정지 | Fast Path(손절·익절)는 정상 동작 |
| AI 서버 장애 | 백엔드 · 사용자 조회 기능은 정상 | 두 서버가 직접 통신하지 않으므로 격리됨 |
| RDS 장애 | 전체 서비스 영향 | 단일 장애점 — 백업·복구 정책 필요 |

### 비용 최적화

| 방법 | 절감 효과 | 조건 |
|---|---|---|
| 장외 시간 AI 서버 중지 | 약 60% | 백엔드가 AI 서버를 직접 호출하지 않고 RDS만 참조하는 구조일 때만 적용 |
| 트리거 기반 실행 | LLM 호출 약 1/6 | 전 종목 재분석 대비 |
| 프롬프트 캐싱 | 입력 비용 절감 | 사이클 내 다단계 호출에서만 유효 (TTL 내) |

## 원 논문 대비 아키텍처 결정 사항

참고 프레임워크: TradingAgents (arXiv:2412.20138)는 배포 환경을 규정하지 않는다.
아래는 이 프로젝트가 인프라 관점에서 추가로 내린 결정이다.

| 항목 | 결정 | 근거 |
|---|---|---|
| 통신 방식 | 서버 간 직접 호출 금지, RDS 경유만 허용 | 결합도 최소화 |
| 실행 주기 | 상시 실행이 아닌 트리거 기반 | 비용·과잉 매매 방지 |
| 고정 IP | 필수 | 증권사 API 화이트리스트 요구사항 |