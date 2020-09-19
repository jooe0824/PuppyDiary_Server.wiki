### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| POST    | /kg/update | 몸무게 업데이트 |

### ㅤ

| android |
| ------- |
|<img width="300" alt="android_bookstore_recommend" src="https://user-images.githubusercontent.com/45225513/93688603-f6a88600-fb01-11ea-8dad-0e327c9fbcd0.png">|
## Request Body

```json
{
    "year" : "2020",
    "month" : "9",
    "kg" : "3.5"
}
```

### ㅤ

### 



### ㅤ


## Response Body

### < Success >

- 기존에 가입된 사용자
```json
{
    "status": 200,
    "success": true,
    "message": "kg 업데이트 성공",
    "data": [
        {
            "kgIdx": 8,
            "userIdx": 31,
            "year": 2018,
            "jan": 0,
            "feb": 0,
            "mar": 0,
            "apr": 0,
            "may": 0,
            "jun": 0,
            "jul": 0,
            "aug": 0,
            "sep": 0,
            "oct": 0,
            "nov": 0,
            "dec": 0,
            "month": 5,
            "kg": 3.5
        },
        {
            "kgIdx": 9,
            "userIdx": 31,
            "year": 2020,
            "jan": 0,
            "feb": 0,
            "mar": 0,
            "apr": 0,
            "may": 0,
            "jun": 0,
            "jul": 0,
            "aug": 0,
            "sep": 0,
            "oct": 0,
            "nov": 0,
            "dec": 0,
            "month": 3,
            "kg": 3.5
        },
        {
            "kgIdx": 10,
            "userIdx": 31,
            "year": 2019,
            "jan": 0,
            "feb": 0,
            "mar": 0,
            "apr": 0,
            "may": 0,
            "jun": 0,
            "jul": 0,
            "aug": 0,
            "sep": 0,
            "oct": 0,
            "nov": 0,
            "dec": 0,
            "month": 4,
            "kg": 3.5
        },
        {
            "kgIdx": 11,
            "userIdx": 31,
            "year": 2019,
            "jan": 0,
            "feb": 0,
            "mar": 0,
            "apr": 0,
            "may": 0,
            "jun": 0,
            "jul": 0,
            "aug": 0,
            "sep": 0,
            "oct": 0,
            "nov": 0,
            "dec": 0,
            "month": 12,
            "kg": 3.5
        }
    ]
}```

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