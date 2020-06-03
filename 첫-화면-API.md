- [첫 화면 카드](#첫-화면-카드)

<br/>

## 첫 화면 카드

~~~url
GET /home/welcome-cards/
~~~


### Response Body
| name | type   | description               |
| ---- | ------ | ------------------------- |
| title | string | 제목 |
| description | string | 설명 |
| tag_txt | string | tag 내용 |
| created_at | string | 생성된 날짜 |
| updated_at | string | 업데이트 된 날짜 |
| button_src | string | 버튼 누르면 이동할 페이지 |
| button_txt | string | 버튼에 들어가는 내용 |
| image | string | 포함된 이미지 url |
| design_type | string | ("NONE", "지정안됨"), ("PROD", "제품"), ("LAB", "실험실"), ("COMMU", "상담소") |
| col | integer | 좌측부터 몇번째 col 인지 의미(row 가 같은 경우, 같은 row 에 위치하며 슬라이더 형태로 카드가 나열되는 것을 의미) |
| status | string | "PUB" |


### Success Response
Code: 200 OK