# 시장 분석 라이브러리

[[기획|Planning]]

## 결정

시장 분석 기능의 구현·검증에는 아래 두 라이브러리를 사용한다.

| 라이브러리 | 사용 목적 |
| --- | --- |
| GS Quant (`goldmansachs/gs-quant`) | 정량 분석과 위험관리 관련 기능 참고·활용 |
| QuantLib | 금융상품 분석·가격 산정·위험 계산 관련 기능 참고·활용 |

GS Quant은 정량 트레이딩 전략과 위험관리 솔루션 개발을 위한 Python 도구 모음으로 공개되어 있다.[1] QuantLib은 공식 문서와 레퍼런스를 제공하는 오픈소스 금융 분석 라이브러리다.[2]

## 적용 원칙

- 국내주식 코스피·코스닥, 정규장, KIS API라는 현재 상품 범위를 우선한다.
- 라이브러리는 시장 데이터의 공식 소스가 아니다. 국내 시장 데이터는 계속 KIS API를 사용한다.
- 각 계산 결과에는 사용한 데이터 시점, 가정, 계산 방식, 라이브러리 버전을 남긴다.
- 시장 분석 결과와 AI의 투자 판단은 구분해 사용자에게 보여준다.

## 사전 확인 사항

GS Quant README는 Goldman Sachs API 접근에 클라이언트 ID와 secret이 필요하며, 기관 고객에게 제공된다고 안내한다.[1] 따라서 StockSpoon에서 GS API 연동이 필요한 기능은 별도의 접근 권한·비용·국내 시장 적용성을 확인한 뒤 결정한다. 라이브러리 설치만으로 해당 API 사용 권한이 생기는 것은 아니다.

QuantLib과 GS Quant의 구체적인 채택 모듈, 계산 범위, 배포 라이선스 검토는 구현 설계에서 확정한다.

## Sources

[1] https://github.com/goldmansachs/gs-quant — goldmansachs/gs-quant
[2] https://www.quantlib.org/docs.shtml — QuantLib Documentation
