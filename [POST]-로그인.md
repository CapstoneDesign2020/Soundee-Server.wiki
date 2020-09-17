## 로그인
METHOD | PATH | EXPLANATION
---- | ---- | ---- 
POST | /user/signin | 로그인

### req Header
```
NONE
```
### req Body
```
{
    "email": "wlgp2500",
    "password": "qweqweqwe"
}
```
**req 설명**
key | 설명 | type | 비고
---- | ---- | ---- | ----
email | user의 이메일 값 | String | 
password | user의 비밀번호 값 | String | 

- - - 
### res Body
* cookie에 토큰 저장 -> req.header에서 가져오기

**로그인 성공**
```
{
    "status": 200,
    "success": true,
    "message": "로그인 성공",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjUsIm5hbWUiOiJkbXNkIiwiaWF0IjoxNjAwMzUwNzM5LCJleHAiOjE2MDA5NTU1MzksImlzcyI6InNvdW5kZWUifQ.L8bWmBiJw8gaoIDlfts40qRd-JuR9J4evRKVlK7TndQ",
        "userIdx": 5,
        "email": "dmsdl@naver.com",
        "name": "dmsd"
    }
}
```
**로그인 실패**
```
{
    "status": 400,
    "success": false,
    "message": "잘못된 아이디 또는 비밀번호 입니다."
}
```
**INTERNAL SERVER ERROR**
```
{
    "status": 500,
    "message": "서버 내부 에러"
}
```

