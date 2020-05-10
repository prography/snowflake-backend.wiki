- 회원가입
- 토큰 발급
- 리프레시 토큰 발급
- 회원 정보 보기
- 정보 수정
- 탈퇴

## 회원가입

```
POST /accounts/
```

### request-body
*은 필수 항목
| name      | type    | description        |
| --------- | ------- | ------------------ |
| email*      | string | email 값      |
| nickname*   | string  | 닉네임 |
| image     | file  | 사용자 프로필 사진          |
| social | integer  | 소셜 로그인 한 경우 표시 (1, "kakao"), (2, "naver") |
| gender*    | integer | (1, "남"), (2, "여"), (3, "선택안함")      |
| partner_gender*   | integer | (1, "남"), (2, "여"), (3, "모두"), (4, "선택안함") |

### response-body
| name      | type    | description        |
| --------- | ------- | ------------------ |
| email      | string | email 값      |
| nickname   | string  | 닉네임 |
| image     | file  | 사용자 프로필 사진          |
| social | integer  | 소셜 로그인 한 경우 표시 (1, "kakao"), (2, "naver")|
| gender    | integer | (1, "남"), (2, "여"), (3, "선택안함")         |
| partner_gender   | integer | (1, "남"), (2, "여"), (3, "모두"), (4, "선택안함") |
| dated_join | string | 가입한 날짜 |