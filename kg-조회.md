### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /kg/show/:year/:month | 달별 kg 조회 |

### ㅤ

| android |
| ------- |
|<img width="300" alt="android_bookstore_recommend" src="https://user-images.githubusercontent.com/45225513/93688603-f6a88600-fb01-11ea-8dad-0e327c9fbcd0.png">|
## Request Header
```json
{
    json, token
}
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
    "message": "kg 조회 성공",
    "data": 3.5
}
```

< Fail >

```
-토큰 값 만료
{
    "status": 401,
    "success": false,
    "message": "토큰 값이 만료되었습니다."
}

-kg 정보 없을 시 
```json
{
    "status": 200,
    "success": false,
    "message": "kg 조회 실패"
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