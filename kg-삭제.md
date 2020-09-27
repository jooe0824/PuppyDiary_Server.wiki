### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| DELETE    | /kg/delete/:year/:month | ㅏㅎ 삭제 |

### ㅤ

| android |
| ------- |
|<img width="300" alt="android_bookstore_recommend" src="">|
## Request Body

```json

```

### ㅤ

### 



### ㅤ

## Request param
{
     year
     month
}
###
## Response Body

### < Success >


```json
{
    "status": 200,
    "success": true,
    "message": "kg 삭제 성공"
}
```

< Fail >

```

-값이 없었던 곳일때
```json
{
    "status": 200,
    "success": false,
    "message": "kg 삭제 실패"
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