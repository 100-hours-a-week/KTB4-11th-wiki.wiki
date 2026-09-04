# 1. 초기 서비스 규모 정의

## V1 기준 서비스 특성 및 사용자 니즈 분석

V1 기능 확정: AI 위임률 100% 모의주식 (사용자의 직접투자 과정X). 리포트를 통해 주식 매매 판단의 논리적 흐름을 보여주는게 서비스의 핵심 기능.

핵심 페르소나 : 실제 돈을 넣기 전에 AI가 종목을 고르고 사고파는 과정을 관찰하고 싶은 20~30대 사회초년생

### 우리 서비스를 통해 얻고자 하는 경험

자신의 돈을 잃지 않고 AI가 투자하는 과정을 구경하고 이해하고 싶음

### 구체적으로 우리 서비스에서 사용자가 원하는 경험을 제공하는 기능은?

AI 매매 리포트 생성

## 유저 수 산정

### 방문자 수 가정

Ahrefs는 **자체 크롤러를 통해 24시간 내내 전 세계 웹을 분석하고 방대한 검색 마케팅 데이터를 수집하는 빅데이터 기반 SEO 플랫폼**

2025년 기준 Ahrefs 데이터를 바탕으로 한 국내 스타트업 웹사이트 오가닉 트래픽 지표는 다음과 같습니다.(자연 검색 유입)

- **월 100명 ~ 300명대:** 클라썸(약 100회), 되는시간(약 150회), 플로우(약 150회), 콜라보(약 150회), 레몬베이스(약 200회), 해피톡(약 300회)
- **월 500명 ~ 800명대:** 모두싸인(약 500회), 잔디(약 700회), 스티비(약 700회), 센드버드(약 800회)
- **월 1,000명 ~ 3,000명대:** 세일즈맵(약 1,000회), 나인하이어(약 1,600회), 스팬딧(약 1,600회), 릴레잇(약 1,800회), 주주(약 2,300회), 인블로그(약 2,800회), **그리팅**(약 3,300회)

Unbounce가 41,000개 이상의 랜딩페이지와 약 4.64억 회의 방문을 분석한 결과, 전체 산업의 방문→전환율 중앙값은 **6.6%**, 교육 분야 랜딩페이지의 중앙값은 8.4%로 나타났다.

출처: Unbounce, 「2024 Conversion Benchmark Report」  
https://unbounce.com/conversion-benchmark-report/

→ 우리서비스랑 유사도 높은 주식분석(주주), 재무재표 분석(스팬딧) 그다음으로 높은 Esg 경영(그리팅)에 대한 플랫폼 모두 월 1000-3000명 대에 해당하므로 (나머지는 우리 서비스와 유사도 낮음) 보수적으로 잡아서 방문자수 1200-1500명 가정.


#### 따라서 <방문→가입> 전환율을 8.4%로 가정할 경우, 방문자 수 1200-1500을 대입하면 100명의 가입자 수가 나온다.

++ 별다른 마케팅 비용없이, 팀원들이 직접 잠재 사용자가 존재하는 채널에 접근하여 초기 사용자를 확보할 예정이다.

- 재테크·주식 관련 카카오톡 오픈채팅
- 투자·재테크 관련 온라인 커뮤니티
- 학교·지인 네트워크
- SNS
- 개발·창업 커뮤니티 등

> 팀의 첫 달 마케팅 목표: 월간 고유 방문자 1,200~1,500명  
> 팀의 첫 달 MAU 목표: 100명

---

## 예상 활성 MAU: 23명

TouchClass가 국내 107개 기업의 35개월 운영 데이터를 분석한 결과, 비필수 교육 서비스의 등록 학습자 대비 MAU 비율은 다음과 같다.

| 구분 | 등록 학습자 대비 MAU |
| --- | --- |
| 1분위(Q1) | 9% |
| 중앙값 | 23% |
| 3분위(Q3) | 52% |

직접 비교 가능한 국내 AI 투자 학습 서비스의 공개 활성 사용자 자료가 없으므로, 유사한 성격의 **비필수 학습 서비스 데이터**를 참고한다. -> V1 기준으로 서비스는 학습 서비스의 특성을 가장 크게 띈다고 생각했기 때문

출처: TouchClass, 「기업 이러닝 참여율 통계 — LMS MAU 실태 107개사 35개월 실측」, 2026  
https://www.touchclass.com/ko/lms-benchmark

V1의 예상값에는 일반적인 운영 수준을 나타내는 중앙값 23%를 적용한다.

$$
가입자\ 100명 \times MAU\ 비율\ 23\% = 예상\ Product\ MAU\ 23명
$$

> V1 예상 Product MAU: 23명  
> 상향 시나리오 Product MAU: 52명

# 유저 시나리오

## 활성 사용자 기준 시나리오 소개

활성 사용자 1명 당 우리 서비스를 이용하는 3가지 패턴이 있을 것이라고 예측함.

S1: 홈화면을 통해 자본의 변동 사항이 생겼는지 빠르게 확인하고 나가는 패턴  
S1-2: 홈화면을 통해 자본의 변동 사항이 생긴 것을 확인하고 새 리포트를 보고 나가는 패턴  
S3: 재테크 공부를 하기 위해 여러 리포트를 조회하고 오래 머무는 패턴

| ID | 시나리오 | 발생 조건 | 빈도 | 사용자 흐름 | 체류시간 | REST 호출 | WebSocket |
| --- | --- | --- | --- | --- | --- | --- | --- |
| S1 | 빠른 확인 | 일반 거래일 | 주 2회 | 홈→종료 | 10~30초 | 3회 | 1연결 |
| S2 | 단일 리포트 확인 | 새 판단에 관심 발생 | 주 1회 | 홈→내역→리포트 1개 | 2~5분 | 약 5회 | 1연결 |
| S3 | 일일 종합 확인 | 장 마감 후 학습 | 주 3회→ 재태크 공부 타이밍 | 홈→내역→당일 리포트 여러 개 | 30분 | 약 9회 | 1연결 |

- S1/S2/S3 → 다 합치면 주 6회의 방문 횟수가 발생한다. S1,S2는 장을 기준으로 판단루프가 돌아가 리포트가 생성되는 평일만 고려, S3도 퇴근 후 재테크 공부 시간을 가지는 직장인을 가정하며 시나리오를 작성했기에, 평일에만 트래픽이 집중된다고 가정함.→ 5일 기준 6회 발생 일 1-2회가 발생함.

## Baseline RPS 산정

1. **S1 빠른 확인**  
   : 23(활성 MAU) X 주 2회 X 3요청 = 138 요청/주

2. **S2 단일 리포트 확인**  
   : 23(활성 MAU) X 주 1회 X 5요청 = 115 요청/주

3. **S3 일일 종합 확인**  
   : 23(활성 MAU) X 주 3회 x 9요청 = 621 요청/주

4. **전체 반복 요청**  
   : 138 + 115 + 621 = 874요청/주

- 거래일 5일 기준 : 874/5 = 174.8요청/일
- 결론 -> 174.8/86.400초 => Baseline RPS≈0.00202

### Baseline RPS는 거래일 하루 동안 발생하는 전체 요청을 하루의 초로 나눈 평균값으로 정의한다. 따라서 Baseline RPS는 약 0.002RPS로 정의한다.

#### Peak RPS을 미산정한 이유는,

1. StockSpoon V1은 사용자가 지속적으로 요청을 발생시키는 실시간 거래 서비스가 아니라, 홈 화면과 AI 리포트를 필요할 때 조회하는 저빈도·읽기 중심 서비스이다.
2. V1에는 대규모 동시 유입을 발생시키는 마케팅 이벤트, 푸시 알림, 실시간 주문 경쟁 기능이 없다.

이러한 서비스 특성을 가진 StockSpoon V1은 특정 시점에 모든 사용자가 동시에 요청을 보내는 상황을 고려하여 대비할 이유가 없다고 판단하여 산정하지 않았다.

# 2. 서버 구성 요소

## CSP 선정

우리가 할거: VM 서버 2개 올리기

- 사용자 입장: 상관 없음
- 서비스 입장: 상관 없음
- 개발자 입장:
  - 난이도 - 어떤 플랫폼을 쓰던 EC2 하나 올리는건 어렵지 않음
- 팀의 입장:
  - 초기 자금이 제한적이므로 가능한 무료로 올리고 싶다
  - VM 2대 자체는 크게 비용 차이가 나지 않는다

⇒ 그러니까 그냥 오래 무료로 올릴 수 있는 걸 사용하자

⇒ 무료 크레딧을 많이 주면서 무료로 장기간 사용할 수 있는 플랫폼 선택

⇒ 스타트업 크레딧은 고려하지 않음, 인증하고 V1을 올리면 오래 걸림 / 당장 올려야하는 상황일 때 가능한 프리티어/무료 요금제를 고려

### 필요한 서버 사양(예상)

| 서버 | 구성 | 예상 메모리 | 권장 사양 |
| --- | --- | --- | --- |
| App 서버 | Nginx + FE + BE + PostgreSQL | 약 2.5~3.3GB | 2 vCPU / 4GB RAM / SSD 30~40GB |
| AI 서버 | Celery + Worker 2개 + LangGraph + LLM Client + pandas/numpy 등 | 약 1.15GB 이상 | 2 vCPU / 2GB 최소, 4GB 권장 / SSD 20GB |

### Azure

- 무료 혜택: 일부 VM을 12개월 무료 제공 (B1s는 1 vCPU / 1GB RAM)

→ “원하는 사양”을 구성 불가능

### OCI

- 비용: 영구적 무료 서비스 제공
  - 현재 A1 무료 할당량은 총 2 OCPU / 12GB RAM
  - 그러나 현재 무료 VM 추가 생성을 시도했으나 Capacity 부족으로 생성하지 못함 - 한국 리전, 주변 도쿄 리전도
    - 한 사람당 무료 사용량이 정해져있는게 아니라 한국 리전 안에 compute 물리 자원 풀이 있고 나눠 쓰는 구조
    - **선착순**, Oracle 공식 문서에서도 Capacity 부족 시 `Out of host capacity`로 인스턴스 생성이 실패할 수 있음을 명시

→ 애초에 “지금 당장” 구성 불가능

### [결론]

지금 당장 구성 가능한 CSP: **AWS, GCP**

- AWS, GCP 모두 다음 운영 패턴을 기준으로 비용을 계산한다.
  - App 서버: **24시간 상시 실행**
  - AI 서버: **09:00~16:00, 하루 7시간 실행**
- 단순히 제공 크레딧 금액이 큰 CSP를 선택하지 않고, **V1의 실제 운영 패턴을 기준으로 월 예상 비용과 무료 운영 가능 기간을 계산하여 선택한다.**

1. AWS의 $200 크레딧으로 **3개월을 초과하여 V1 운영이 가능할 경우 AWS 선택**
2. AWS 크레딧이 **3개월 이내에 소진될 것으로 예상될 경우**, 동일 기간 동안 더 큰 크레딧을 사용할 수 있는 **GCP 선택**

| CSP | App 서버 | AI 서버 | 월 예상 비용 | 무료 크레딧 | 무료 운영 가능 기간 |
| --- | --- | --- | ---: | ---: | ---: |
| **AWS** | t3a.medium<br>2 vCPU / 4GB<br>**24시간 실행** | t3a.medium<br>2 vCPU / 4GB<br>**평일 7시간 실행** | **약 $41** | 최대 **$200** | **약 4.8개월** |
| GCP | e2-medium<br>2 vCPU / 4GB<br>**24시간 실행** | e2-medium<br>2 vCPU / 4GB<br>**평일 7시간 실행** | 약 **$63** | **$300** | **최대 3개월** |

=> **결론:** GCP는 제공 크레딧 자체는 더 크지만 90일이라는 사용 기한이 있다.  
현재 V1 운영 패턴에서는 AWS의 최대 $200 크레딧으로 약 **4.8개월 운영 가능**하므로 **AWS를 선택한다.**

> **[비용 산정 근거]**
> 1. [AWS Pricing Calculator](https://calculator.aws/#/createCalculator/ec2-enhancement)
> 2. [Google Cloud Pricing Calculator](https://cloud.google.com/products/calculator)
> 3. [AWS Free Tier 공식 페이지](https://aws.amazon.com/ko/free/)
> 4. [GCP 무료 체험 공식 FAQ](https://cloud.google.com/signup-faqs?hl=ko)

# AWS에서 무엇을 사용할 것인가?

우리의 목표: 빠르고 가성비있게 서비스가 배포되기를 원함.

- AWS는 기술 선택 하나, 옵션 하나당 비용이 청구되는 유료서비스
- 척척개미단은 아주 작은 자본으로 서비스를 빠르게 배포하려는 극초기 스타트업

그래서 두가지 요소만 기준으로 서비스를 선정하였다.

1. 저렴한 비용
2. 빠른 배포
# AWS에서 무엇을 사용할 것인가?

우리의 목표: 빠르고 가성비있게 서비스가 배포되기를 원함.

- AWS는 기술 선택 하나, 옵션 하나당 비용이 청구되는 유료서비스
- 척척개미단은 아주 작은 자본으로 서비스를 빠르게 배포하려는 극초기 스타트업

그래서 두가지 요소만 기준으로 서비스를 선정하였다.

1. 저렴한 비용
2. 빠른 배포

<details>
<summary>설계 과정</summary>

### 프로젝트 상황에 필요한 건 무엇일까
1. **네트워크는 어떻게 구성해야 할까?**
    - 사용자: 쉽게 접근 가능해야 한다
    - 개발 상황: BE, AI 서버에서 외부 API로 데이터를 수집한다
    - 서비스: 빠르고 비용 효율적인 배포가 필요하다.
    > → VPC + Public Subnet + Internet Gateway 만 사용
    - VPC는 기본적으로 논리적 격리 단위이므로 사용하며, 기본 VPC가 제공된다.
    - Private Subnet을 사용하면 서버가 외부로 나가 실시간 시세를 수집할 때마다 NAT Gateway를 경유해야 하므로 비용이 지속적으로 발생한다
        > → NAT Gateway는 실행 시간과 처리 데이터 양 모두에 과금되는데, 본 서비스는 실시간으로 많은 양의 외부 요청을 수행할 예정이다.
        > → 초기 단계로 인프라 예산에 제약이 있다
        > → Public Subnet에 배포해야 한다.
2. **보안은 어느 수준으로 확보해야 할까?**
    - 모든 리소스를 Public Subnet에 배치한 것은 보안과 비용·속도를 Trade-off한 결정
    - 보안 그룹을 엄격하게 설정해야 함
        - How?
        - 허용 IP, 서브넷, 보안 그룹 참조를 최대한 구체적으로 지정한다.
3. **애플리케이션은 어디에서 실행할까?**
    - 비용을 고려하여 FE/BE/AI를 단일 서버에 배포하는 방안을 먼저 검토했으나,
        - FE/BE는 사용자의 접속 시점을 예측할 수 없으므로 24시간 상시 실행되어야 한다.
        - AI 서버는 국내 주식시장 운영시간에만 필요하다. ← 사용자 요청과 무관하게 예약된 시간마다 15분씩 배치 작업이 실행된다. (9AM, 11AM, 1PM, 3PM)
> [비용 산정]
> 
>     1. 단일 EC2에 전부 배포
> 
>         4 vCPU / 8GB × 24시간
> 
>         → 약 $125.56/월
> 
>     2. EC2 분리: AI 전용 서버 / 그 외 전체
> 
>         App 2 vCPU / 4GB × 24시간
> 
>         AI 2 vCPU / 4GB × 하루 7시간
> 
>         → 약 $41.37/월
> 
>     → 월 약 $84 절감(약 67%) ⇒ AI 서버와 그 외 구성요소를 담은 서버를 분리 운영하는 편이 비용상 유리하다
    → 인스턴스를 각 1대씩만 운영하는 것은, 예상 사용자 수와 요청량(RPS)이 모두 적어 트래픽으로 인한 장애 가능성이 낮으므로 확장성을 초기 요건에서 제외했기 때문이다.
4. 사용자는 어떻게 서비스에 접근할까?
- 일반적으로 사용자는 HTTPS 도메인으로 접근한다.
    → HTTP로 접근하면 브라우저에서 '안전하지 않은 연결' 경고가 노출된다
    → 이는 서비스 신뢰도에 직접적인 영향을 준다.
- Route 53을 사용하여 도메인 기반으로 접근하도록 한다
5. **데이터베이스는 분리할까?**
- 우선, RDS는 사용하지 않는다
    - RDS가 제공하는 기능(복구, 백업, 패치 관리, 고가용성 등)은 많다.
    - 그러나 V1에서 실제로 필요한 기능은 "백업"뿐이다
        - Why?
        - Public Subnet에 배포한 DB에 침해 사고가 발생한 상황을 가정하면,
        - 자산 관리를 학습하기 위해 Stock Spoon에 접속한 사용자는
        - 리포트가 유실될 경우
            - 그동안의 투자 흐름을 다시 확인할 수 없다.
    대안: 백업 시점은 투자 리포트가 생성되는 평일 9AM, 11AM, 1PM, 3PM이며, 분석 완료 후 리포트 생성까지 약 15분이 소요된다. 해당 시각 기준 20분 후에 담당자(클라우드 팀원 2명)가 직접 접속하여 수동으로 백업을 수행한다.
→ EC2에 직접 구축한다.
- App 서버와 AI 서버가 이미 존재하는 상황에서, DB를 위해 별도의 EC2를 추가로 구성할 것인가?
    - DB는 24시간 사용될 예정이다.
    - App 서버 역시 24시간 상시 구동된다
        → App 서버는 어차피 반드시 필요한 자원이므로, 기존 인스턴스에 함께 배치하여 비용을 절감한다.
- Public Subnet 배치, 타 서버와 인스턴스 공유 → 모두 보안과의 Trade-off
    - 보완 방안
        1. 주 1회, 담당자 2인이 강력한 비밀번호 정책에 따라 직접 자격 증명을 변경한다.
        2. 접속 포트 정보는 담당자 2인만 공유한다.
6. **한 서버에 함께 배치한다면, FE / BE 요청은 어떻게 분리할 수 있을까?**
- 하나의 App 서버에서 함께 운영하는 형태로 계획
    → 요청 경로에 따라 전달 대상(FE인지 BE인지)만 분기하는 방식으로 처리한다.
- 별도의 로드밸런서는 필요하지 않다고 판단했다. 인스턴스가 다중 구성이 아니므로 분산 대상이 존재하지 않는다.
7. **장애가 발생하면 원인을 어떻게 파악할까?**
- 현재 상황:
    - V1은 배포 주기가 짧고, 배포마다 장애 발생 가능성이 높다.
- 필요한 것:
    - 개발자가 직접 서버 로그와 상태를 조회할 수 있어야 한다.
        → 장애 대응 주체가 개발자이기 때문이다.
    → 개발자가 CloudWatch로 모니터링할 수 있는 환경을 구성한다.
    별도의 도구를 도입하기보다는, "저비용·신속 배포"가 요구되는 상황에서 모니터링 시스템을 새로 구축하는 대신 AWS에서 무상으로 제공하는 CloudWatch를 활용한다. (EC2 기본 모니터링 지표 무료, 애플리케이션 로그는 월 5GB 이하 무료이므로 V1 단계에서는 무상 범위 내 사용이 가능하다)
## 결정된 내용을 바탕으로 아키텍처를 도출한다.

### [ EC2 한대에 이렇게 많은 application이 들어가도 괜찮을까? ]

하나의 EC2에 여러 애플리케이션이 존재

→ FE, BE, DB, Nginx까지 모두 같은 자원을 공유하게됨.

이때 운영을 안정적으로 하기 위해서 우선 순위를 꼽으면

BE, AI가 모두 하나의 DB를 이용하기에

#### DB에 장애가 생기면 AI는 리포트 데이터 유실 발생

### [ SOLUTION ]

EC2내에서 각 애플리케이션 당, 사용 가능한 CPU, RAM 상한선을 정해두면 DB에 장애가 될만한 요인을 예방할 수 있다.

CPU, RAM 상한선을 정해두는 방법으로는,

1. systemd, cgroup, 배포 스크립트를 통해 제어
    - 실행 방법
    - 재시작 방법
    - 자원 제한 방법
    - 배포/롤백 방법
    - 각각 따로 설정이 필요함
2. 도커 사용
    - Docker compose.yaml 파일 하나에 여러 애플리케이션의 실행 방법, 재시작 방법, 자원 제한 방법, 배포 방법, 자원 상한선 설정 모두 정의할 수 있다.
    
(예시)
```yaml
name: stockspoon

x-default-logging: &default-logging
  driver: json-file
  options:
    max-size: "10m"
    max-file: "3"

services:
  nginx:
    image: nginx:1.27-alpine

    ports:
      - "80:80"
      - "443:443"

    volumes:
      # Nginx 설정 파일
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro

      # Let's Encrypt 인증서가 EC2에 설치되어 있다는 전제
      - /etc/letsencrypt:/etc/letsencrypt:ro

    depends_on:
      frontend:
        condition: service_healthy
      backend:
        condition: service_healthy

    networks:
      - edge

    # 2 vCPU EC2 기준
    cpus: "0.10"
    cpu_shares: 128
    mem_limit: 256m
    mem_reservation: 128m
    pids_limit: 128

    init: true
    restart: unless-stopped
    logging: *default-logging


  frontend:
    # GitHub Actions에서 빌드하여 ECR에 Push한 이미지
    image: ${ECR_REGISTRY}/stockspoon-frontend:${IMAGE_TAG}

    environment:
      NODE_ENV: production
      PORT: "3000"

      # Node.js Heap이 과도하게 증가하지 않도록 제한
      NODE_OPTIONS: "--max-old-space-size=384"

    expose:
      - "3000"

    networks:
      - edge

    # 2 vCPU EC2 기준
    cpus: "0.15"
    cpu_shares: 256
    mem_limit: 512m
    mem_reservation: 256m
    pids_limit: 128

    init: true

    healthcheck:
      test:
        [
          "CMD-SHELL",
          "node -e \"fetch('http://127.0.0.1:3000/').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))\""
        ]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 20s

    restart: unless-stopped
    logging: *default-logging


  backend:
    # GitHub Actions에서 빌드하여 ECR에 Push한 이미지
    image: ${ECR_REGISTRY}/stockspoon-backend:${IMAGE_TAG}

    env_file:
      - ./env/backend.env

    environment:
      # 컨테이너 메모리 제한보다 JVM Heap을 낮게 설정
      JAVA_TOOL_OPTIONS: "-Xms256m -Xmx768m"

    expose:
      - "8080"

    depends_on:
      db:
        condition: service_healthy

    networks:
      - edge
      - data

    # 2 vCPU EC2 기준
    cpus: "0.70"
    cpu_shares: 512
    mem_limit: 1g
    mem_reservation: 768m
    pids_limit: 256

    init: true

    healthcheck:
      # Backend 이미지에 wget 또는 curl이 설치되어 있어야 함
      test:
        [
          "CMD-SHELL",
          "wget -q -O /dev/null http://127.0.0.1:8080/actuator/health || exit 1"
        ]
      interval: 30s
      timeout: 5s
      retries: 5
      start_period: 40s

    stop_grace_period: 30s
    restart: unless-stopped
    logging: *default-logging


  db:
    # 운영에서는 원하는 PostgreSQL Major 버전을 고정하고,
    # 더 엄격하게 관리하려면 이미지 Digest까지 고정
    image: postgres:16-alpine

    env_file:
      - ./env/db.env

    environment:
      TZ: Asia/Seoul

    volumes:
      # PostgreSQL 데이터 영속화
      - postgres_data:/var/lib/postgresql/data

    # DB 포트는 외부에 공개하지 않음
    # Backend만 내부 Docker 네트워크를 통해 db:5432로 접근

    networks:
      - data

    # DB 자원 우선 배정
    cpus: "0.90"
    cpu_shares: 1024
    mem_limit: 1536m
    mem_reservation: 1g
    pids_limit: 256

    # PostgreSQL의 공유 메모리 영역
    shm_size: 128m

    # 소규모 서비스 기준 PostgreSQL 설정
    command:
      - postgres
      - -c
      - max_connections=50
      - -c
      - shared_buffers=256MB
      - -c
      - work_mem=4MB
      - -c
      - maintenance_work_mem=64MB

    healthcheck:
      test:
        [
          "CMD-SHELL",
          "pg_isready -U \"$${POSTGRES_USER}\" -d \"$${POSTGRES_DB}\""
        ]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 20s

    stop_grace_period: 60s
    restart: unless-stopped
    logging: *default-logging


networks:
  # Nginx, Frontend, Backend 통신용
  edge:
    driver: bridge

  # Backend와 DB 통신용
  # Nginx와 Frontend는 DB 네트워크에 접근하지 못함
  data:
    driver: bridge


volumes:
  postgres_data:
    driver: local
```


→ 운영 안정성을 위해 자원의 상한선을 정하는 방법 두가지 중, 개발 편의를 위해 Docker를 사용하겠습니다.

</details>

### [서버 구조 산정]

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/94f9c2a3-b238-4a90-9743-cf81a3d40108"
    alt="image"
    width="900"
  />
</p>

# 현재 서버 구조의 한계점

1. App 서버 1대에 Nginx·FE·BE·PostgreSQL이 전부 올라가 있는 현재 구조는 인스턴스가 죽으면 서비스 전체가 죽는다.
2. DB가 인터넷과 연결된 public 서버 위에 있고, DB의 공격 취약 위험을 대응하는 방식이 기술이 아니라 사람의 주의력이다.
3. 확장성을 전혀 고려하지 않은 구조이다. 유저수가 많아지고, 트래픽이 상승하면 현재 구조에서는 대응할 수 없다. (어느 트래픽까지 버틸 수 있는 구조인지 예측하고, 계산하고 구체적으로 몇 이상으로 올라가면 대응할 수 없는지 추후에 작성할 예정입니다.)
