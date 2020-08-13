## 일일, 주간, 월간 통계 요청
METHOD | PATH | EXPLANATION
---- | ---- | ---- 
GET | /chart | 일일, 주간, 월간 통계 요청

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
**일일, 주간, 월간 통계 가져오기 성공**
* 일단 이런식으로 가져옴
* 단위는 횟수가 애매하니 횟수 * 5초로 해야할듯
```
{
    "status": 200,
    "success": true,
    "message": "차트 데이터 가져오기 성공",
    "data": {
        "daily": [
            {
                "class": "motor",
                "date": "20200813",
                "value": 1
            },
            {
                "class": "water",
                "date": "20200813",
                "value": 1
            }
        ],
        "weekly": [
            {
                "class": "motor",
                "date": "20200809",
                "value": 1
            },
            {
                "class": "motor",
                "date": "20200810",
                "value": 1
            },
            {
                "class": "motor",
                "date": "20200811",
                "value": 3
            },
            {
                "class": "motor",
                "date": "20200812",
                "value": 1
            },
            {
                "class": "motor",
                "date": "20200813",
                "value": 1
            },
            {
                "class": "water",
                "date": "20200812",
                "value": 3
            },
            {
                "class": "water",
                "date": "20200813",
                "value": 1
            }
        ],
        "monthly": [
            {
                "class": "motor",
                "date": "202004",
                "value": 1
            },
            {
                "class": "motor",
                "date": "202005",
                "value": 1
            },
            {
                "class": "motor",
                "date": "202006",
                "value": 1
            },
            {
                "class": "motor",
                "date": "202008",
                "value": 7
            },
            {
                "class": "water",
                "date": "202004",
                "value": 1
            },
            {
                "class": "water",
                "date": "202005",
                "value": 1
            },
            {
                "class": "water",
                "date": "202006",
                "value": 1
            },
            {
                "class": "water",
                "date": "202007",
                "value": 1
            },
            {
                "class": "water",
                "date": "202008",
                "value": 4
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
**일일, 주간, 월간 통계 가져오기 실패 - 통계 값이 없는 경우**
```
{
    "status": 400,
    "success": false,
    "message": "통계값이 없습니다."
}
```
**INTERNAL SERVER ERROR**
```
{
    "status": 500,
    "message": "서버 내부 에러"
}
```

