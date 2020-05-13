눈송이 어플리케이션 API 문서입니다.

## 목록
- [첫 화면 API](https://github.com/prography/snowflake-backend/wiki/%EC%B2%AB-%ED%99%94%EB%A9%B4-API)
- [사용자 API](https://github.com/prography/snowflake-backend/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-API)
- 제품 API
- 리뷰 API

## Response Body
list 형태로 제공되는 response body는 항상 다음과 같은 형태로 제공 되며, results 안에 내용만 달라집니다.<br/>
| name | type   | description               |
| ---- | ------ | ------------------------- |
| count | integer | return 되는 results의 총 개수 |
| next | string | 다음 페이지 url, 없을 경우 null |
| previous | string | 다음 페이지 url, 없을 경우 null |
| results | array | 결과 값들이 담겨있는 배열 |

### 예시
```
{
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            
        }
    ]
}
```
![예시 이미지](https://user-images.githubusercontent.com/26567962/81498178-54c88f80-92fe-11ea-8a19-24b47171f938.png)