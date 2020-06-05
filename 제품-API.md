- [제품 첫 화면](#제품-첫-화면)
- [Condom Trio Top1 리스트](#Condom-Trio-Top1-리스트)
- [Condom Top5 제품 리스트](#Condom-Top5-제품-리스트)
- [Condom 리스트 조회](#Condom-리스트-조회)
- [Condom 디테일 보기](#Condom-디테일-보기)

## 제품 첫 화면

~~~url
GET /products/welcome-cards/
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

<br/>

## Condom Trio Top1 리스트

~~~url
GET /products/condom/trio/
~~~

### Response Body
| name | type   | description               |
| ---- | ------ | ------------------------- |
| thickness | list | 두께 - 아래 내용이 포함 됨 |
| durabiltiy | list | 내구성 - 아래 내용이 포함 됨 |
| oily | list | 윤활제 - 아래 내용이 포함 됨 |

<br/>

| name | type   | description               |
| ---- | ------ | ------------------------- |
| id | integer | 제품의 id |
| name_kor | string | 제품 명 한글 |
| name_eng | string | 제품 명 영어 |
| thumbnail | string | 제품 썸네일 이미지 |
| manufacturer_kor | string | 제조사 한글 |
| manufacturer_eng | string | 제조사 영어 |
| score | float | 제품의 총 별점 |

### Success Response
Code: 200 OK

<br/>

## Condom Top5 제품 리스트

~~~url
GET /products/condom/top-n/
~~~

### Response Body
| name | type   | description               |
| ---- | ------ | ------------------------- |
| id | integer | 제품의 id |
| name_kor | string | 제품 명 한글 |
| name_eng | string | 제품 명 영어 |
| thumbnail | string | 제품 썸네일 이미지 |
| manufacturer_kor | string | 제조사 한글 |
| manufacturer_eng | string | 제조사 영어 |
| score | float | 제품의 총 별점 |

### Success Response
Code: 200 OK

<br/>


## Condom 리스트 조회

~~~url
GET /products/condom/
~~~
### URL Parameter
| name    | type    | description |
| ------- | ------- | ----------- |
| order | string | review, oily, thickness, durability 안쓰면 별점 높은 순 |
| category | string | NORMAL, SLIM, CHOBAK, DOLCHUL, GGOKJI, DELAY 안쓰면 전체 리스트  |

### Response Body
| name | type   | description               |
| ---- | ------ | ------------------------- |
| id | integer | 제품의 id |
| name_kor | string | 제품 명 한글 |
| name_eng | string | 제품 명 영어 |
| thumbnail | string | 제품 썸네일 이미지 |
| manufacturer_kor | string | 제조사 한글 |
| manufacturer_eng | string | 제조사 영어 |
| num_of_reviews | integer | 제품의 리뷰 개수 |
| category | string | "NORMAL", "SLIM", "CHOBAK", "DOLCHUL", "GGOKJI", "DELAY" |
| score | float | 제품의 총 별점 |
| avg_oily | float | 윤활제 별점 평균 |
| avg_thickness | float | 두께 별점 평균 |
| avg_durabiliy | float | 내구성 별점 평균 |

### Success Response
Code: 200 OK

<br/>

## Condom 디테일 보기
~~~url
GET /products/condom/{id}
~~~
### URL Parameter
| name    | type    | description |
| ------- | ------- | ----------- |
| id* | integer | 제품의 pk 값 |


### Response Body
| name | type   | description               |
| ---- | ------ | ------------------------- |
| id | integer | 제품의 id |
| name_kor | string | 제품 명 한글 |
| name_eng | string | 제품 명 영어 |
| thumbnail | string | 제품 썸네일 이미지 |
| image | string | 제품 썸네일 이미지 |
| description | string | 제품 설명 |
| manufacturer_kor | string | 제조사 한글 |
| manufacturer_eng | string | 제조사 영어 |
| ingredients | string | 제품 성분 |
| num_of_reviews | integer | 제품의 리뷰 개수 |
| category | string | "NORMAL", "SLIM", "CHOBAK", "DOLCHUL", "GGOKJI", "DELAY" |
| thickness | float | 제품의 두께 |
| thickness | float | 제품의 두께 |
| length | float | 제품의 길이 |
| width | float | 제품의 넓이 |
| avg_oily | float | 윤활제 별점 평균 |
| avg_thickness | float | 두께 별점 평균 |
| avg_durabiliy | float | 내구성 별점 평균 |

### Success Response
Code: 200 OK
