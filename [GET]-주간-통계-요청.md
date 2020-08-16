## 일일, 주간, 월간 통계 요청
METHOD | PATH | EXPLANATION
---- | ---- | ---- 
GET | /chart/weekly | 주간 통계 요청

### req Header
```
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjgsIm5hbWUiOiLsp4DtmJwiLCJpYXQiOjE1OTcxMTEzNDMsImV4cCI6MTU5NzExNDk0MywiaXNzIjoiZHVrc3VuZyJ9.VE1M6XqCZyrXZry9GWrvmuiMHfSK6BM9iizEkJ3nzoc"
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
    "data": {
        "sun": [
            {
                "class": "motor",
                "date": "20200816",
                "value": 8
            },
            {
                "class": "water",
                "date": "20200816",
                "value": 7
            },
            {
                "class": "sum",
                "date": "20200816",
                "value": 15
            },
            {
                "class": "sum",
                "date": null,
                "value": 15
            }
        ]
    }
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

