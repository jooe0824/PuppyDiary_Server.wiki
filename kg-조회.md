### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /kg/show/:year | kg 조회 |

### ㅤ

| android |
| ------- |
|<img width="300" alt="android_bookstore_recommend" src="https://user-images.githubusercontent.com/45225513/93688603-f6a88600-fb01-11ea-8dad-0e327c9fbcd0.png">|
## Request Param

```json
{
    year
}
```

### ㅤ

### 



### ㅤ


## Response Body

### < Success >


```json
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