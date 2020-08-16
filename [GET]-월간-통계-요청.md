## 일일, 주간, 월간 통계 요청
METHOD | PATH | EXPLANATION
---- | ---- | ---- 
GET | /chart/monthly | 월간 통계 요청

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
        "1": [],
        "2": [],
        "3": [],
        "4": [
            {
                "class": "motor",
                "date": "202004",
                "value": 1
            },
            {
                "class": "water",
                "date": "202004",
                "value": 1
            },
            {
                "class": "sum",
                "date": "202004",
                "value": 2
            },
            {
                "class": "sum",
                "date": null,
                "value": 2
            }
        ],
        "5": [
            {
                "class": "motor",
                "date": "202005",
                "value": 1
            },
            {
                "class": "water",
                "date": "202005",
                "value": 1
            },
            {
                "class": "sum",
                "date": "202005",
                "value": 2
            },
            {
                "class": "sum",
                "date": null,
                "value": 2
            }
        ],
        "6": [
            {
                "class": "motor",
                "date": "202006",
                "value": 1
            },
            {
                "class": "water",
                "date": "202006",
                "value": 1
            },
            {
                "class": "sum",
                "date": "202006",
                "value": 2
            },
            {
                "class": "sum",
                "date": null,
                "value": 2
            }
        ],
        "7": [
            {
                "class": "water",
                "date": "202007",
                "value": 1
            },
            {
                "class": "sum",
                "date": "202007",
                "value": 1
            },
            {
                "class": "sum",
                "date": null,
                "value": 1
            }
        ],
        "8": [
            {
                "class": "motor",
                "date": "202008",
                "value": 21
            },
            {
                "class": "water",
                "date": "202008",
                "value": 11
            },
            {
                "class": "sum",
                "date": "202008",
                "value": 32
            },
            {
                "class": "sum",
                "date": null,
                "value": 32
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

