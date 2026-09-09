# API 설계

| Method | Path | Title |
| --- | --- | --- |
| GET | `/decisions/{id}` | 매매 주문 판단의 근거 가져오기 |


### GET `/decisions/{id}`

**Query Parameters**
| Name | Description |
| --- | --- |
| `id` | 매매 판단 결정의 아이디 |

**Response Body**
| Name | Type | Description |
| --- | --- | --- |
| `summary` | 문자열 | 한 줄 요약 |