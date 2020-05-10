- [회원가입](#회원가입)
- [토큰 발급](#토큰-발급)
- [access 토큰 재발급](#access-토큰-재발급)
- [회원 정보 보기 (detail)](#회원-정보-보기-detail)
- [회원 정보 수정](#회원-정보-수정)
- [회원 탈퇴](#회원-탈퇴)

<br/>

## 회원가입
```
POST /accounts/
```

### Request Body
*은 필수 항목
| name      | type    | description        |
| --------- | ------- | ------------------ |
| email*      | string | email 값      |
| password*      | string |  비밀번호      |
| nickname*   | string  | 닉네임 |
| image     | file  | 사용자 프로필 사진          |
| social | integer  | 소셜 로그인 한 경우 표시 (1, "kakao"), (2, "naver") |
| gender*    | integer | (1, "남"), (2, "여"), (3, "선택안함")      |
| partner_gender*   | integer | (1, "남"), (2, "여"), (3, "모두"), (4, "선택안함") |

### Response Body
| name      | type    | description        |
| --------- | ------- | ------------------ |
| id      | integer | user의 pk 값. 고유한 id      |
| email      | string | email 값      |
| nickname   | string  | 닉네임 |
| image     | file  | 사용자 프로필 사진          |
| social | integer  | 소셜 로그인 한 경우 표시 (1, "kakao"), (2, "naver")|
| gender    | integer | (1, "남"), (2, "여"), (3, "선택안함")         |
| partner_gender   | integer | (1, "남"), (2, "여"), (3, "모두"), (4, "선택안함") |
| dated_join | string | 가입한 날짜 |

### Success Response
Code: 201 Created

<br/>

## 토큰 발급
```
POST /api/token/
```

### Request Body
*은 필수 항목
| name      | type    | description        |
| --------- | ------- | ------------------ |
| email*      | string | email 값      |
| password*      | string |  비밀번호      |

### Response Body
results안에 담겨 오는 것이 아닌 아래와 동일하게 return 됨
| name      | type    | description        |
| --------- | ------- | ------------------ |
| refresh   | string | refresh 토큰 값 (토큰을 새로 발급 받을 때 사용)     |
| access   | string  | access 토큰 값 (접근할 때 사용) |

### Success Response
Code: 201 Created

<br/>

## access 토큰 재발급
refresh 토큰을 이용해 access 토큰을 재발급 받을 수 있습니다.
```
POST /api/token/refresh/
```

### Request Body
*은 필수 항목
| name      | type    | description        |
| --------- | ------- | ------------------ |
| refresh*      | string | refresh 토큰 값      |


### Response Body
results안에 담겨 오는 것이 아닌 아래와 동일하게 return 됨
| name      | type    | description        |
| --------- | ------- | ------------------ |
| access   | string  | access 토큰 값 (접근할 때 사용) |

### Success Response
Code: 201 Created

<br/>

## 회원 정보 보기 (detail)
```
GET /accounts/{id}/
```

### Url Parameter
| name    | type    | description |
| ------- | ------- | ----------- |
| id | integer | user의 id값 |

### Response Body
| name      | type    | description        |
| --------- | ------- | ------------------ |
| id      | integer | user의 pk 값. 고유한 id      |
| email      | string | email 값      |
| nickname   | string  | 닉네임 |
| image     | file  | 사용자 프로필 사진          |
| social | integer  | 소셜 로그인 한 경우 표시 (1, "kakao"), (2, "naver")|
| gender    | integer | (1, "남"), (2, "여"), (3, "선택안함")         |
| partner_gender   | integer | (1, "남"), (2, "여"), (3, "모두"), (4, "선택안함") |
| dated_join | string | 가입한 날짜 |

### Success Response
Code: 200 OK

<br/>

## 회원 정보 수정
```
PUT /accounts/{id}/
```

### Url Parameter
| name    | type    | description |
| ------- | ------- | ----------- |
| id | integer | user의 id값 |

### Request Body
*은 필수 항목
| name      | type    | description        |
| --------- | ------- | ------------------ |
| email*      | string | email 값      |
| password*      | string |  비밀번호      |
| nickname*   | string  | 닉네임 |
| image     | file  | 사용자 프로필 사진          |
| social | integer  | 소셜 로그인 한 경우 표시 (1, "kakao"), (2, "naver") |
| gender*    | integer | (1, "남"), (2, "여"), (3, "선택안함")      |
| partner_gender*   | integer | (1, "남"), (2, "여"), (3, "모두"), (4, "선택안함") |

### Response Body
| name      | type    | description        |
| --------- | ------- | ------------------ |
| id      | integer | user의 pk 값. 고유한 id      |
| email      | string | email 값      |
| nickname   | string  | 닉네임 |
| image     | file  | 사용자 프로필 사진          |
| social | integer  | 소셜 로그인 한 경우 표시 (1, "kakao"), (2, "naver")|
| gender    | integer | (1, "남"), (2, "여"), (3, "선택안함")         |
| partner_gender   | integer | (1, "남"), (2, "여"), (3, "모두"), (4, "선택안함") |
| dated_join | string | 가입한 날짜 |

### Success Response
Code: 200 OK

<br/>

## 회원 탈퇴
```
DELETE /accounts/{id}/
```

### Url Parameter
| name    | type    | description |
| ------- | ------- | ----------- |
| id | integer | user의 id값 |

### Success Response
Code: 204 No Content
