## 일일, 주간, 월간 통계 요청
METHOD | PATH | EXPLANATION
---- | ---- | ---- 
GET | /chart/monthly | 월간 통계 요청

### req Header
```
accessToken : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjgsIm5hbWUiOiLsp4DtmJwiLCJpYXQiOjE1OTcxMTEzNDMsImV4cCI6MTU5NzExNDk0MywiaXNzIjoiZHVrc3VuZyJ9.VE1M6XqCZyrXZry9GWrvmuiMHfSK6BM9iizEkJ3nzoc"
```
### req Body
```
NONE
```

- - - 
### res Body
**통계 가져오기 성공**
```
{
    "status": 200,
    "success": true,
    "message": "차트 데이터 가져오기 성공",
    "data": [
        {
            "month": 1,
            "soundSum": 0,
            "details": []
        },
        {
            "month": 2,
            "soundSum": 0,
            "details": []
        },
        {
            "month": 3,
            "soundSum": 0,
            "details": []
        },
        {
            "month": 4,
            "soundSum": 0,
            "details": []
        },
        {
            "month": 5,
            "soundSum": 0,
            "details": []
        },
        {
            "month": 6,
            "soundSum": 0,
            "details": []
        },
        {
            "month": 7,
            "soundSum": 0,
            "details": []
        },
        {
            "month": 8,
            "soundSum": 13,
            "details": [
                {
                    "class": "water",
                    "date": "2020-08",
                    "value": 7
                },
                {
                    "class": "motor",
                    "date": "2020-08",
                    "value": 6
                }
            ]
        }
    ]
}
```
**일일, 주간, 월간 통계 가져오기 실패 - 유효하지 않은 token일 경우**
```
{
    "status": 400,
    "success": false,
    "message": "유효하지 않은 token 입니다."
}
```
**INTERNAL SERVER ERROR**
```
{
    "status": 500,
    "message": "서버 내부 에러"
}
```

