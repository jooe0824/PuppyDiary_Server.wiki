### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /calendar/show/:year/:month | 달력 조회 |

### ㅤ

| android |
| ------- |
|<img width="300" alt="android_bookstore_recommend" src="https://user-images.githubusercontent.com/45225513/93688577-d7a9f400-fb01-11ea-9171-4b8d1bc0d9f2.jpeg">|
## Request Param
```json
{
year
month
}
```


```json
{
    "year" : "2020",
    "month" : "8",
    "date" : "10",
    "memo" : "와 배부르다",
    "inject" : "0",
    "water" : "1"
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
    "message": "달력 조회 성공",
    "data": [
        {
            "date": 24,
            "inject": 1,
            "water": 0
        },
        {
            "date": 22,
            "inject": 1,
            "water": 1
        },
        {
            "date": 10,
            "inject": 0,
            "water": 1
        }
    ]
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