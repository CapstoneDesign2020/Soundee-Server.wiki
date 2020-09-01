## 회원 탈퇴

METHOD | PATH | EXPLANATION
---- | ---- | ---- 
DELETE | /user/withdraw | 회원 탈퇴

### req Header
```
accessToken : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjgsIm5hbWUiOiLsp4DtmJwiLCJpYXQiOjE1OTcxMTEzNDMsImV4cCI6MTU5NzExNDk0MywiaXNzIjoiZHVrc3VuZyJ9.VE1M6XqCZyrXZry9GWrvmuiMHfSK6BM9iizEkJ3nzoc"
```
### req Query
* user 테이블에서 사용자 삭제

key | EXPLANATION | type | 비고
---- | ---- | ---- | ----
userIdx | user의 인덱스 | INT | NOT NULL

- - - 
### res Body
**회원 탈퇴 성공**
```
{
    "status": 200,
    "success": true,
    "message": "회원탈퇴 성공"
}
```
**회원 탈퇴 실패 - 유효하지 않은 token일 경우**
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

