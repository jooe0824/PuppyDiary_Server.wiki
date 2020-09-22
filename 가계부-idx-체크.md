### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /account/check/:year/:month/:date/:item/:price | 가계부 idx 체크 |

### ㅤ

| android |
| ------- |
|<img width="300" alt="android_bookstore_recommend" src="https://user-images.githubusercontent.com/45225513/93688624-07f19280-fb02-11ea-9db3-2be5599f5beb.png">|
## Request Body

```json

```

### ㅤ

### 



### ㅤ


## Response Body

### < Success >


```json
{
    "status": 200,
    "success": true,
    "message": "가계부 조회 성공",
    "data": 4
}
```

< Fail >

```

-필요 정보 없을 시
```json
{
    "status": 200,
    "success": false,
    "message": "필요한 값이 없습니다"
}
```
#### ㅤ

### 
#### ㅤ
-DB 오류, 통신오류
{
    "status": 600,
    "success": false,
    "message": "DB 오류"
}
### 