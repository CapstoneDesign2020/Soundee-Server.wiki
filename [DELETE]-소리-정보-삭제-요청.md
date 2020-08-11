## 소리 정보 삭제 요청
* 예측한 현재 들리는 소리가 맞지 않을 때 ("아니오" 버튼 눌렀을 때)

METHOD | PATH | EXPLANATION
---- | ---- | ---- 
DELETE | /home/current-sound-false/:current_sound_idx | 예측한 현재 들리는 소리가 맞지 않을 때 소리 정보 삭제 요청

### req Header
```
token : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjgsIm5hbWUiOiLsp4DtmJwiLCJpYXQiOjE1OTcxMTEzNDMsImV4cCI6MTU5NzExNDk0MywiaXNzIjoiZHVrc3VuZyJ9.VE1M6XqCZyrXZry9GWrvmuiMHfSK6BM9iizEkJ3nzoc"
```
### req Query
* current_sound 테이블에서 삭제

key | EXPLANATION | type | 비고
---- | ---- | ---- | ----
current_sound_idx | current_sound의 인덱스 | INT | NOT NULL

- - - 
### res Body
**소리 정보 삭제 성공**
```
{
    "status": 200,
    "success": true,
    "message": "소리 정보 삭제 성공"
}
```
**소리 정보 삭제 실패 - 유효하지 않은 token일 경우**
```
{
    "status": 400,
    "success": false,
    "message": "유효하지 않은 token 입니다."
}
```
**소리 정보 삭제 실패 - 잘못된 current_sound_idx일 경우**
```
{
    "status": 400,
    "success": false,
    "message": "잘못된 current_sound_idx 입니다."
}
```
**INTERNAL SERVER ERROR**
```
{
    "status": 500,
    "message": "서버 내부 에러"
}
```

