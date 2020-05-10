- 첫 화면 카드

## 첫 화면 카드

~~~url
GET /home/welcome-cards/
~~~

### response-body

| name | type   | description               |
| ---- | ------ | ------------------------- |
| count | integer | 총 card의 개수 |
| next | string | 다음 페이지 url |
| previous | string | 다음 페이지 url |
| results | array | 결과 값들 담겨있는 배열 |

#### results 안의 내용
| name | type   | description               |
| ---- | ------ | ------------------------- |
| title | string | 제목 |
| description | string | 설명 |
| created_at | string | 생성된 날짜 |
| updated_at | string | 업데이트 된 날짜 |
| button_src | string | 버튼 누르면 이동할 페이지 |
| image | string | 포함된 이미지 url |
| row | integer | 최상단부터 몇번째 row 인지 의미 |
| col | integer | 좌측부터 몇번째 col 인지 의미(row 가 같은 경우, 같은 row 에 위치하며 슬라이더 형태로 카드가 나열되는 것을 의미) |
| status | string | 'PUB'- published, 'DEL' - Deleted, 'DRAFT' - Draft |

status는 항상 'PUB'이 들어가지만 혹시 몰라서 적어둠

### 예시 이미지
![return 예시](https://user-images.githubusercontent.com/26567962/81496367-3bb9e180-92f2-11ea-8a6c-6c1745e5a02a.png)