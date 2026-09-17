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

## 1) 프로젝트 폴더 구조 (Folder Structure)

도메인별 코드의 응집도를 높이고 공통 코드와 역할을 구분하기 위해 Feature 기반 구조로 구성한다.

```text
src/
├── app/                  # Next.js App Router (Routing, Layout, Page)
├── assets/               # 이미지, 아이콘 등 정적 에셋 (컴포넌트에서 import해서 사용)
├── features/             # 도메인별 핵심 비즈니스 로직
│   ├── stock/            # 종목 탐색·상세 도메인
│   │   ├── api/          # 해당 도메인 API 요청 함수 (순수 함수, 파일당 API 1개)
│   │   ├── components/   # 도메인 내에서 사용하는 컴포넌트
│   │   ├── hooks/        # 도메인 비즈니스 로직이 포함된 Custom Hook (TanStack Query / Mutation 포함)
│   │   ├── types/        # API Request / Response 및 도메인 타입
│   │   └── utils/        # 도메인 전용 헬퍼 함수
│   ├── account/          # 모의계좌·자산 도메인
│   ├── order/             # 주문·체결 도메인
│   ├── competition/      # AI 대결 도메인
│   ├── user/              # 사용자 도메인 (프로필, 사용자 정보)
│   └── auth/               # 인증 도메인 (로그인, 로그아웃, 인증 상태)
├── mocks/                # MSW 관련 설정 (handlers, browser, server)
├── shared/               # 여러 도메인에서 사용하는 공통 코드
│   ├── components/       # 공통 UI 컴포넌트 (Button, Input, Modal, Skeleton, Toast)
│   ├── hooks/            # 범용 Custom Hook
│   ├── lib/              # 외부 라이브러리 설정 (apiClient, queryClient)
│   ├── constants/        # 전역 상수 (API_ENDPOINT, STORAGE_KEY)
│   ├── types/            # 전역 공통 타입
│   └── utils/            # 공통 헬퍼 함수
├── store/                # 전역 클라이언트 상태 (선택 계좌, 실시간 종목 가격)
└── styles/               # 전역 스타일 (Tailwind 설정, 디자인 토큰)

types/                    # (프로젝트 루트) Ambient 타입 선언 — declare module 등 전역 적용되는 .d.ts
                          # next-env.d.ts와 같은 위치, shared/types(가져다 쓰는 타입)와는 구분
```

> 현재 전역 Provider는 TanStack Query의 `QueryClientProvider` 정도만 필요하므로 별도의 `providers` 폴더를 두지 않고 `app/providers.tsx`에서 관리한다. 추후 전역 Provider가 여러 개로 늘어날 경우 별도 폴더로 분리한다.

> api/ 폴더는 파일 하나당 API 요청 하나로 나눈다 (예: `postKakaoLogin.ts`, `getUser.ts`). 여러 API를 한 파일에 몰아넣지 않는다.

---

## 2) 컴포넌트 설계 원칙 (Component Design)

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

## 3) 상태 관리 전략 (State Management)

Server State와 Client State의 역할을 명확하게 구분하고, 동일한 데이터를 여러 상태에 중복 저장하지 않는 것을 기본 원칙으로 한다.

### 3-1. Server State 관리 (TanStack Query v5)

- **Query Key 관리**
  - 문자열 배열을 각 Hook에서 직접 작성하지 않고 도메인별 `queryKeys` 객체를 정의하여 사용
  - `selectedAccountId`, `stockCode`, `rankingType`, `period`처럼 조회 결과에 영향을 주는 값을 Query Key에 포함
  - Query Key 작성 방식의 차이나 오타를 방지하고, Mutation 이후 관련 Query를 일관된 기준으로 갱신할 수 있도록 구성

- **캐시 및 재조회 정책 (`staleTime`)**
  - 종목 기본 정보처럼 변경 빈도가 낮고 반복 조회되는 데이터는 `staleTime`을 길게 설정하여 불필요한 API 요청 감소
  - 계좌 잔액, 보유 종목, 주문 내역처럼 값이 자주 변경되는 데이터는 짧은 `staleTime`을 적용하고 Mutation 이후 관련 Query를 갱신
  - 현재가·호가처럼 실시간성이 필요한 데이터는 반복적인 REST 요청이 아닌 WebSocket을 기준으로 갱신
  - 데이터의 변경 빈도와 최신성 요구 수준에 따라 `staleTime`을 다르게 설정하여 불필요한 재조회와 오래된 데이터 노출 최소화

- **Mutation 이후 Server State 동기화**
  - 주문 성공 후 계좌 잔액, 보유 종목, 주문 내역 등 영향을 받는 Query를 `invalidateQueries`하여 서버 데이터와 다시 동기화
  - 관심 종목 등록 / 해제처럼 즉각적인 반응이 중요한 기능은 Optimistic Update를 적용하여 서버 응답 전에 UI에 먼저 반영
  - 요청 실패 시 이전 Cache 상태로 Rollback하여 실제 서버 상태와 UI가 달라지는 상황 방지

- **Server State 중복 저장 방지**
  - 관심 종목, Ranking, 검색 결과, Chart, 보유 종목처럼 Backend가 원본인 데이터는 Zustand에 다시 복사하여 저장하지 않음
  - TanStack Query Cache를 Server State의 단일 기준으로 사용하여 Query Cache와 Global Store 사이의 데이터 불일치 방지

### 3-2. Global Client State 관리 (Zustand)

- **전역 상태 범위 제한**
  - 여러 Page 또는 도메인에서 공통으로 필요한 Client State만 Zustand에서 관리
  - `selectedAccountId`와 여러 화면에서 함께 사용하는 실시간 종목 가격을 전역 상태로 관리
  - 특정 화면에서만 사용하는 UI 상태까지 Global Store에 저장하여 Store가 불필요하게 커지는 것을 방지

- **Store 역할 분리**
  - 하나의 Store에 모든 상태를 저장하지 않고 선택 계좌, 실시간 가격처럼 역할이 다른 상태는 Store를 분리하여 관리
  - 상태 간 불필요한 의존성을 줄이고 각 Store의 책임을 명확하게 유지

- **필요한 상태만 구독**
  - 컴포넌트에서 Store 전체를 구독하지 않고 Selector를 통해 실제로 필요한 상태만 구독
  - 실시간 가격은 `stockCode`를 기준으로 필요한 종목의 데이터만 구독하여 WebSocket 데이터 변경으로 인한 불필요한 리렌더링 최소화

- **Server State와의 경계**
  - API를 통해 조회한 Server State를 Zustand에 그대로 복사하지 않음
  - Zustand는 `selectedAccountId`처럼 Frontend에서 선택한 값이나 WebSocket으로 전달되는 실시간 공유 상태를 중심으로 관리하여 TanStack Query와 역할 중복 방지

### 3-3. Local / Form State 관리

- **Local State**
  - Tab, 검색어, 선택된 기간, 펼침 여부처럼 특정 Page 또는 컴포넌트 안에서만 필요한 상태는 `useState`로 관리
  - 다른 화면에서 공유하지 않는 상태를 Global Store로 올리지 않아 전역 상태의 복잡도 증가 방지
  - 기존 State나 Query 결과를 통해 계산할 수 있는 값은 별도의 State로 저장하지 않고 계산하여 상태 간 불일치 방지

- **Form State**
  - 여러 입력값과 Validation이 필요한 Form은 React Hook Form으로 관리
  - Zod Schema를 통해 입력값 검증 규칙을 한 곳에서 관리하여 Form별 Validation 방식의 차이 방지
  - 검색어처럼 단순한 단일 입력은 Local State로 관리하여 불필요한 Form 구조를 만들지 않음

---

## 4) API 연동 방식 & 실시간 데이터 처리

### 4-1. API Client 설계 (Axios Instance)

- **공통 Axios Instance 구성**
  - `axios.create()`를 사용하여 공통 API Client 구성
  - `baseURL`은 환경 변수로 관리하여 개발 / 배포 환경에 따라 코드 수정 없이 서버 주소 변경 가능
  - Base URL, Header 등 반복되는 요청 설정을 한 곳에서 관리하여 API 호출 방식의 일관성 유지
  - 기본 Timeout은 `10,000ms`로 설정하여 네트워크 지연으로 요청이 장시간 대기하는 상황 방지

- **Interceptor 활용**
  - Request Interceptor에서 인증 Header와 같이 모든 요청에 공통으로 필요한 값 처리
  - Response Interceptor에서 공통 Error Response를 처리하여 API별 중복 로직 최소화
  - Token 재발급과 같은 인증 관련 처리는 인증 방식 확정 후 적용

### 4-2. 에러 처리 정책

1. **치명적 오류 (Critical)**: 서버 장애, 네트워크 연결 실패, 페이지 핵심 데이터 조회 실패
   - 페이지 정상 구성이 어려운 경우 Global / Route Error Boundary를 적용
   - Error Fallback UI와 재시도 버튼을 제공하여 사용자가 직접 복구를 시도할 수 있도록 구성

2. **기능적 오류 (Functional)**: 주문 실패, 관심 종목 등록 / 해제 실패, 권한 없음, 요청 조건 미충족
   - 현재 화면은 유지하고 Toast 또는 기능 영역 내 안내 Message로 실패 원인 전달
   - 사용자의 추가 확인이나 Action이 필요한 경우 Modal을 통해 안내
   - Optimistic Update가 적용된 경우 이전 상태로 복구하여 실제 Server State와 UI의 불일치 방지

3. **입력 오류 (Form)**: 주문 수량·가격 오류, 유효하지 않은 입력값
   - 해당 Field와 가까운 위치에 Helper Text 표시
   - 사용자가 수정이 필요한 항목과 원인을 바로 확인할 수 있도록 구성

4. **데이터 없음 (Empty State)**: 검색 결과 없음, 관심 종목 없음, 보유 종목 없음, 주문 내역 없음
   - Error로 처리하지 않고 Empty UI 제공
   - 현재 상태를 설명하고 필요한 경우 다음 Action을 함께 안내

### 4-3. Loading 처리

- **초기 화면 Loading**
  - 초기 데이터가 필요한 화면은 `Suspense`, `loading.tsx` 또는 Skeleton UI를 활용하여 Loading 상태 표시
  - 실제 콘텐츠와 유사한 크기의 Skeleton을 사용하여 데이터 로딩 전후 Layout 변화 최소화

- **추가 데이터 조회**
  - 기존 데이터가 표시된 상태에서 추가 조회가 발생하는 경우 화면 전체를 Loading UI로 교체하지 않고 기존 데이터 유지
  - 추가 요청이 진행 중인 영역에만 Loading 상태를 표시하여 사용자의 탐색 흐름 유지

- **사용자 Action**
  - 주문이나 Form 제출처럼 중복 실행 시 문제가 발생할 수 있는 Action은 요청 중 버튼을 `disabled` 처리
  - 요청 진행 상태를 표시하여 동일한 요청의 중복 호출 방지

### 4-4. 실시간 데이터 처리

- **REST API와 WebSocket 역할 분리**
  - 종목 정보, Chart 등 초기 화면 구성에 필요한 데이터는 REST API를 통해 조회
  - 현재가·등락률·호가처럼 지속적으로 변경되는 데이터는 WebSocket으로 갱신하여 반복적인 Polling 방지

- **실시간 데이터 범위 분리**
  - 여러 화면에서 공통으로 사용하는 종목별 실시간 가격은 Zustand Store에서 관리
  - 종목 상세의 호가처럼 특정 Feature에서만 사용하는 실시간 데이터는 해당 Feature 내부에서 관리하여 불필요한 전역 상태 증가 방지

- **연결 복구**
  - WebSocket 연결이 끊어진 경우 재연결 후 필요한 종목을 다시 구독할 수 있도록 구성
  - 재연결 이후 필요한 데이터는 REST API를 기준으로 다시 동기화하여 연결이 끊긴 동안 발생한 데이터 누락 방지

---

## 5) 반응형 디자인 지원 전략 (Responsive Design Strategy)

StockSpoon은 Mobile Web App 형태의 Layout을 기준으로 구성하며, 화면 크기에 따라 Content 영역의 너비를 조정한다.

- Mobile에서는 Viewport 너비를 기준으로 Content 영역을 유동적으로 표시
- Desktop에서는 Content의 최대 너비를 제한하고 중앙에 배치하여 Mobile Web App 형태의 Layout 유지
- 고정 Width 사용을 최소화하고 `%`, `max-width`, `flex` 등을 활용하여 다양한 화면 너비에 대응
- Chart와 같이 너비에 영향을 받는 UI는 Container 크기에 맞춰 함께 조정

---

## 6) 코드 컨벤션 (Code Convention)

### 6-1. Naming Convention

| 대상 | 규칙 |
| --- | --- |
| 컴포넌트 / 타입 | `PascalCase` |
| 함수 / 변수 | `camelCase` |
| Custom Hook | `use` Prefix 사용 |
| Boolean 값 | `is`, `has`, `can`, `should` Prefix 사용 |
| Event Handler Props | `on` Prefix 사용 |
| 컴포넌트 내부 Event Handler | `handle` Prefix 사용 |
| 상수 | `UPPER_SNAKE_CASE` |

### 6-2. File / Folder Naming

- **React Component 파일**: `PascalCase`를 사용하고, 파일명은 대표 컴포넌트명과 동일하게 작성
- **Hook / 일반 TypeScript 파일**: `camelCase`
- **Folder**: 소문자 사용

### 6-3. Import 규칙

1. **React / Next.js**: `react`, `next/*`
2. **외부 Library**: `zustand`, `axios`
3. **내부 절대 경로 (Alias)**: `@/shared`, `@/features`, `@/store`
4. **상대 경로**: `./components`, `../hooks`

### 6-4. TypeScript 타입 규칙

- **타입 정의**: Props, API Request / Response, Store State 등 주요 데이터 구조의 타입 명시
- **타입 Naming**: Type과 Interface는 `PascalCase`를 사용하며, 컴포넌트 Props는 `Props`, API 타입은 `Request` / `Response` 접미사 사용
- **`any` 사용**: 사용을 지양하고 필요한 경우 `unknown`과 Type Narrowing 활용
- **타입 관리**: 공통으로 사용하는 타입은 중복 정의하지 않고 `types`에서 관리

---

## 7) Lint / Formatting (정적 분석 & 포맷)

### 7-1. ESLint 설정 (Static Analysis)

- **`@typescript-eslint/no-unused-vars`**: 사용하지 않는 변수와 Import가 코드에 남지 않도록 검사
- **`react-hooks/rules-of-hooks`**: Hook이 React의 호출 규칙을 따르도록 검사
- **`react-hooks/exhaustive-deps`**: `useEffect`, `useMemo`, `useCallback` 에서 사용하는 값의 의존성 누락 방지
- **`no-console`**: Production 환경에서는 불필요한 `console.log` 사용 제한
- **`jsx-a11y`**: 이미지 `alt` 속성 누락, 버튼·링크 사용 등 기본적인 웹 접근성 오류 검사

### 7-2. Prettier 설정 (Formatting)

- **`semi: true`**: 세미콜론 사용
- **`singleQuote: true`**: 작은따옴표 사용
- **`tabWidth: 2`**: 들여쓰기 2칸
- **`printWidth: 100`**: 한 줄 최대 길이 100자
- **`trailingComma: 'all'`**: 여러 줄로 작성된 항목의 마지막에도 쉼표 사용

---

## 8) 지원 브라우저 범위 (Browser Compatibility)

### 8-1. 공식 지원 대상

| 환경 | 브라우저 | 지원 범위 | 비고 |
| --- | --- | --- | --- |
| Desktop | Chrome | 최신 2개 메이저 버전 | 주요 개발 및 테스트 기준 브라우저 |
|  | Edge | 최신 2개 메이저 버전 | Chromium 기반 환경 대응 |
|  | Safari | 최신 2개 메이저 버전 | macOS WebKit 환경 대응 |
|  | Firefox | 최신 2개 메이저 버전 | 주요 Desktop 브라우저 호환성 대응 |
| Mobile | iOS Safari | 최신 2개 메이저 버전 | iOS WebKit 환경 대응 |
|  | Android Chrome | 최신 2개 메이저 버전 | Android 기본 사용 환경 대응 |
|  | Samsung Internet | 최신 2개 메이저 버전 | Android 모바일 브라우저 환경 대응 |

### 8-2. 지원 제외 및 대응 정책

- Internet Explorer 전 버전과 최신 Web API 및 WebSocket을 정상적으로 지원하지 않는 구형 브라우저는 공식 지원 대상에서 제외
- 지원 범위 외 브라우저로 접속한 경우 별도의 안내 페이지를 노출하여 서비스 이용이 불가능함을 안내
- 안내 페이지에는 다음 문구를 제공

  > 원활한 서비스 이용을 위해 지원 브라우저의 최신 버전을 이용해 주세요.  
  > 지원 브라우저는 **Chrome, Edge, Safari, Firefox**입니다.

---

## 9) Polyfill 전략 (Polyfill Strategy)

### 9-1. Next.js 기본 지원 활용

- Next.js에서 제공하는 Browser Compatibility 및 기본 Polyfill 처리를 우선 활용
- `fetch`, `URL`, `Object.assign` 등 Next.js에서 기본 지원하는 Polyfill은 별도로 중복 추가하지 않음
- 공식 지원 브라우저의 최신 2개 메이저 버전을 기준으로 불필요한 Polyfill 사용을 최소화하여 Client Bundle 증가 방지

### 9-2. 프로젝트 적용 기준

- 현재 StockSpoon에서 사용하는 WebSocket과 주요 CSS 기능은 공식 지원 브라우저에서 기본 지원되므로 별도의 Polyfill을 적용하지 않음
- 추후 새로운 Web API를 도입할 경우 공식 지원 브라우저의 지원 여부를 확인하고, 지원이 부족한 기능에 한해 Polyfill 적용 여부 결정
- Polyfill로 안정적인 지원이 어렵거나 서비스 핵심 기능을 사용할 수 없는 구형 브라우저는 공식 지원 대상에서 제외하고 안내 페이지 제공

---

## 10) Metadata 관리 (Metadata Management)

StockSpoon은 로그인 이후 사용하는 기능이 중심이므로 검색 엔진 노출보다 Browser Tab 표시와 페이지 식별을 목적으로 Next.js Metadata API를 사용한다.

- 페이지별 `title`, `description` 등 기본 Metadata 설정
- 로그인 이후 사용하는 페이지는 검색 노출보다 사용자가 현재 페이지를 명확하게 인지할 수 있도록 구성
- Dynamic Route인 `/stocks/[stockCode]`는 조회한 종목 정보를 기준으로 동적 Metadata 구성

#### 페이지 Title 예시

```text
StockSpoon
StockSpoon | 발견
StockSpoon | 관심
StockSpoon | 삼성전자   // 종목 상세 페이지는 종목명 기준으로 동적 생성
```
---

## 11) 테스트 전략 (Testing Strategy)

### 11-1. 크로스 브라우징 테스트

- **Desktop**: Chrome, Edge, Safari, Firefox의 공식 지원 범위를 기준으로 주요 화면과 기능 검증
- **Mobile**: iOS Safari, Android Chrome 환경에서 Layout, Touch Interaction, Scroll 동작 확인
- WebSocket, Chart 등 브라우저 환경에 영향을 받을 수 있는 기능을 우선적으로 확인

### 11-2. 핵심 사용자 흐름 테스트

- 전체 기능을 동일한 수준으로 테스트하기보다 서비스의 핵심 사용자 흐름을 우선 검증
- 종목 탐색 → 종목 상세 → 모의계좌 주문 흐름 확인
- 관심 종목 등록 / 해제에 따른 상태 변경 확인
- AI 대결 생성 → 진행 상태 → 결과 확인 흐름 검증
- API 실패, Empty State, Loading 등 주요 예외 상황 함께 확인

### 11-3. 배포 전 자동 검사

- **CI Pipeline (GitHub Actions)**
  - Pull Request 또는 배포 전 `lint`, `type-check`, `build`를 자동 실행
  - 검사 실패 시 다음 단계가 진행되지 않도록 하여 코드 품질과 Build 안정성 확보

- **ESLint**: 코드 품질 및 Convention 위반 여부 확인
- **Type Check**: TypeScript 타입 오류 확인
- **Build**: Production Build 성공 여부 확인

---

## 용어 정의 (Glossary)

- **Query Key**: TanStack Query에서 Query Cache를 구분하고 관리하기 위해 사용하는 Key
- **`staleTime`**: 조회한 데이터를 얼마 동안 최신 상태로 판단할지 설정하는 TanStack Query 옵션
- **Mutation**: 생성·수정·삭제처럼 Server State를 변경하는 비동기 요청
- **Invalidation**: 특정 Query를 오래된 상태로 표시하고 최신 데이터를 다시 조회하도록 하는 처리
- **Optimistic Update**: 서버 응답 전에 UI를 먼저 변경하고, 요청 실패 시 이전 상태로 복구하는 방식
- **Selector**: Zustand Store에서 필요한 상태만 선택하여 구독하기 위해 사용하는 함수
- **Axios Instance**: Base URL, Header, Timeout 등 공통 설정을 적용하여 생성한 Axios Client
- **Interceptor**: HTTP 요청 전 또는 응답 후 공통 로직을 처리할 수 있도록 Axios에서 제공하는 기능
- **Timeout**: API 요청이 일정 시간 이상 완료되지 않을 경우 요청을 종료하기 위한 제한 시간
- **Error Boundary**: 화면 렌더링 중 발생한 오류를 처리하고 대신 Fallback UI를 표시하는 방식
- **Skeleton UI**: 데이터 Loading 중 실제 콘텐츠와 비슷한 형태를 미리 보여주는 UI
- **WebSocket**: Client와 Server의 연결을 유지하며 실시간 데이터를 주고받는 통신 방식
- **의존성 배열 (Dependency Array)**: `useEffect`, `useMemo`, `useCallback` 등이 어떤 값의 변경에 따라 다시 실행될지 지정하는 배열
- **`react-hooks/exhaustive-deps`**: Hook에서 사용하는 값의 의존성 배열 누락을 검사하는 ESLint 규칙
- **`jsx-a11y`**: JSX에서 이미지 대체 텍스트 등 기본적인 웹 접근성 오류를 검사하는 ESLint 규칙
- **Polyfill**: 브라우저에서 기본 지원하지 않는 기능을 사용할 수 있도록 보완하는 코드
- **Fallback**: 특정 기능이나 화면을 정상적으로 사용할 수 없을 때 대신 제공하는 대체 동작 또는 UI
- **Metadata**: Browser Tab의 Title, Description 등 페이지에 대한 정보를 정의하는 데이터
- **CI (Continuous Integration)**: 코드 변경 시 Lint, Type Check, Test, Build 등의 검사를 자동으로 수행하는 과정