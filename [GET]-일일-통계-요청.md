## 일일, 주간, 월간 통계 요청
METHOD | PATH | EXPLANATION
---- | ---- | ---- 
GET | /chart/daily | 일일 통계 요청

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
            "class": "water",
            "date": "2020-09-01",
            "value": 1
        },
        {
            "class": "drop",
            "date": "2020-09-01",
            "value": 1
        },
        {
            "class": "baby",
            "date": null,
            "value": 0
        },
        {
            "class": "siren",
            "date": null,
            "value": 0
        },
        {
            "class": "glass",
            "date": null,
            "value": 0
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

