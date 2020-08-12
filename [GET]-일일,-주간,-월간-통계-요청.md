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
* 맞는지 잘 모르겠음 - 테스트 해보고 수정할거ㅓ
* 단위는 횟수가 애매하니 횟수 * 5초로 해야할듯
```
{
    "status": 200,
    "success": true,
    "message": "일일, 주간, 월간 통계 가져오기 성공",
    "data" : [
            "daily" : {
                  "water": 2,
                  "motor": 3
             },
            "weekly" : [
                      "2020-08-10" : {
                           "water": 4,
                           "motor": 5
                      },
                      "2020-08-11" : {
                           "water": 4,
                           "motor": 5
                      }
             ]
            "monthly" : [
                      "2020-07" : {
                           "water": 4,
                           "motor": 5
                      },
                      "2020-08" : {
                           "water": 4,
                           "motor": 5
                      }
             ]
    ]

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

