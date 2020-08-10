## 회원가입
METHOD | PATH | EXPLANATION
---- | ---- | ---- 
POST | /user/signup | 회원가입

### req Header
```
NONE
```
### req Body
```
{
    "email": "wlgp2500",
    "password": "qweqweqwe",
    "name": "신지혜"
}
```
**req 설명**
key | 설명 | type | 비고
---- | ---- | ---- | ----
email | user의 이메일 값 | String | 
password | user의 비밀번호 값 | String | 
name | user의 이름 | String | 

- - - 
### res Body
**회원 가입 성공**
```
{
    "status": 200,
    "success": true,
    "message": "회원 가입 성공",
    "data": {}
}
```
**회원가입 실패**
```
{
    "status": 400,
    "success": false,
    "message": "이미 사용중인 아이디입니다."
}
```
**INTERNAL SERVER ERROR**
```
{
    "status": 500,
    "message": "서버 내부 에러"
}
```

