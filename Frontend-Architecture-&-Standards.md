# 프론트엔드 개발 표준 및 구조 설계

## 배경 (Background)

StockSpoon은 국내 주식 데이터를 기반으로 종목을 탐색하고, 모의계좌를 통해 가상 매매를 진행하며, AI Agent의 투자 과정과 대결 결과를 확인할 수 있는 모의투자 서비스이다. 또한, 현재가·등락률·호가와 같은 실시간 데이터와 선택된 모의계좌 기준의 관심 종목·보유 종목·주문 데이터를 함께 다루기 때문에, 여러 화면에서 데이터와 상태를 일관되게 관리하는 구조가 중요하다.

- **실시간 데이터 처리 (Realtime Data)**: WebSocket으로 수신하는 현재가·등락률·호가 데이터를 필요한 화면에 안정적으로 반영한다.
- **명확한 상태 분리 (State Separation)**: TanStack Query의 Server State, Zustand의 Global Client State, Local State의 역할을 구분하여 중복 상태와 데이터 불일치를 줄인다.
- **도메인 중심 구조 (Domain-Oriented Structure)**: 종목, 모의계좌·자산, 주문·체결, AI 대결 등 도메인별 책임을 분리하여 기능 간 결합도를 낮추고 유지보수하기 쉬운 구조를 지향한다.

따라서 페이지별로 상태 관리, API 호출, 컴포넌트 구성 방식이 달라지지 않도록 Frontend 전체에서 공통으로 적용할 개발 구조와 규칙을 정의한다.
본 문서는 프로젝트 내 코드의 일관성, 가독성, 유지보수성을 높이고 여러 도메인에서 동일한 기준으로 기능을 구현하는 것을 목표로 한다.

---

## 목표가 아닌 것 (Non-goals)

본 문서에서는 Frontend 개발 과정에서 공통으로 적용할 구조와 규칙을 정의하며, 다음 내용은 범위에 포함하지 않는다.

- **개별 페이지 및 컴포넌트의 상세 설계**
  - 각 컴포넌트의 Props, State, Event, Lifecycle 등 상세 내용은 도메인별 테크 스펙 문서에서 별도 정의

- **Backend 내부 Architecture 및 Database 설계**
  - Frontend에서 필요한 REST API / WebSocket 연동 방식과 데이터 처리 기준만 정의

- **디자인 시스템 전체 정의**
  - 공통 UI의 구성 및 관리 기준만 포함하고, Color, Typography, Design Token 등 세부 디자인 시스템 정의는 제외

- **모든 기능에 대한 E2E 테스트 작성**
  - 전체 화면과 기능을 E2E로 모두 검증하는 것을 목표로 하지 않으며, 종목 탐색·모의투자·AI 대결 등 핵심 사용자 흐름 중심의 테스트 우선 적용

---

## 설계 및 기술 자료 (Architecture and Technical Documentation)

| 구분 | 기술 | 주요 역할 |
| --- | --- | --- |
| Framework | Next.js 16 (App Router) | Server / Client Component 분리, Routing, Server Rendering 및 Cache 활용 |
| Language | TypeScript | Component Props, API Request / Response, State 타입 정의 |
| State / Data | TanStack Query v5, Zustand, React Hook Form + Zod | Server State, Global Client State, Form 상태 및 Validation 관리 |
| Realtime | Native WebSocket | 현재가·등락률·호가 등 실시간 데이터 처리 |
| Chart | TradingView Lightweight Charts 5.2 | 주식 Line / Candle Chart 및 가격 데이터 시각화 |
| Styling | Tailwind CSS 4 | UI Styling 및 반응형 처리 |
| Lint / Format | ESLint + Prettier | 정적 분석 및 Formatting 일관성 유지 |

---

## 1️⃣ 프로젝트 폴더 구조 (Folder Structure)

도메인별 코드의 응집도를 높이고 공통 코드와 역할을 구분하기 위해 Feature 기반 구조로 구성한다.

```text
src/
├── app/                  # Next.js App Router (Routing, Layout, Page)
├── features/             # 도메인별 핵심 비즈니스 로직
│   ├── stock/            # 종목 탐색·상세 도메인
│   │   ├── api/          # 해당 도메인 API 요청 및 TanStack Query / Mutation
│   │   ├── components/   # 도메인 내에서 사용하는 컴포넌트
│   │   ├── hooks/        # 도메인 비즈니스 로직이 포함된 Custom Hook
│   │   ├── types/        # API Request / Response 및 도메인 타입
│   │   └── utils/        # 도메인 전용 헬퍼 함수
│   ├── account/          # 모의계좌·자산 도메인
│   ├── order/            # 주문·체결 도메인
│   ├── competition/      # AI 대결 도메인
│   ├── user/             # 사용자 도메인 (프로필, 사용자 정보)
│   └── auth/             # 인증 도메인 (로그인, 로그아웃, 인증 상태)
├── shared/               # 여러 도메인에서 사용하는 공통 코드
│   ├── components/       # 공통 UI 컴포넌트 (Button, Input, Modal, Skeleton, Toast)
│   ├── hooks/            # 범용 Custom Hook
│   ├── lib/              # 외부 라이브러리 설정 (apiClient, queryClient)
│   ├── constants/        # 전역 상수 (API_ENDPOINT, STORAGE_KEY)
│   ├── types/            # 전역 공통 타입
│   └── utils/            # 공통 헬퍼 함수
├── store/                # 전역 클라이언트 상태 (선택 계좌, 실시간 종목 가격)
└── styles/               # 전역 스타일 (Tailwind 설정, 디자인 토큰)
```

> 현재 전역 Provider는 TanStack Query의 `QueryClientProvider` 정도만 필요하므로 별도의 `providers` 폴더를 두지 않고 `app/providers.tsx`에서 관리한다. 추후 전역 Provider가 여러 개로 늘어날 경우 별도 폴더로 분리한다.

---

## 2️⃣ 컴포넌트 설계 원칙 (Component Design)

### 2-1. 역할 및 책임 분리

- 컴포넌트는 코드 길이보다 어떤 역할을 담당하는지를 기준으로 분리
- API 요청, WebSocket 연결, 상태 처리, UI 렌더링처럼 서로 다른 책임이 하나의 컴포넌트에 과도하게 모이지 않도록 구성
- 특정 UI와 함께 사용되는 상태와 로직은 해당 컴포넌트와 가까운 위치에서 관리
- 여러 컴포넌트에서 함께 사용하거나 UI와 분리해서 관리할 필요가 있는 로직은 Custom Hook으로 분리
- Page는 Route Parameter와 화면 단위의 데이터 흐름을 연결하고, 세부 UI는 하위 컴포넌트에서 담당
- 단순히 파일을 작게 만들기 위한 과도한 컴포넌트 분리는 지양

### 2-2. 재사용 기준

- **Shared 영역 (`shared/components`)**
  - 특정 도메인에 의존하지 않고 여러 영역에서 사용할 수 있는 공통 UI 컴포넌트 관리
  - 특정 도메인의 API나 `features` 내부 로직에 직접 의존하지 않도록 구성

- **Feature 영역 (`features/<domain>/components`)**
  - 특정 도메인의 데이터와 기능에 의존하는 컴포넌트 관리
  - 해당 도메인의 데이터와 로직은 사용할 수 있지만 다른 도메인의 내부 로직을 직접 포함하지 않도록 구성

- 단순히 여러 화면에서 사용된다는 이유만으로 `shared`로 이동하지 않고 도메인 의존 여부를 기준으로 판단


### 2-3. Props 규칙

- 하위 컴포넌트에 실제로 필요한 값만 전달
- 불필요한 API Response 전체 Object 전달 지양
- Boolean Props는 `is`, `has`, `can`, `should` Prefix 사용
- Event Handler Props는 `on` Prefix 사용
- 컴포넌트 내부 Handler는 `handle` Prefix 사용
- Props는 `interface` 또는 `type`으로 타입 명시

```tsx
interface RankingTypeTabsProps {
  value: RankingType;
  onChange: (type: RankingType) => void;
}

const handleChange = (type: RankingType) => {
  onChange(type);
};
```
---