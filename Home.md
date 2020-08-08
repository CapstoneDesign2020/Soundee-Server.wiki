Welcome to the Soundee-Server wiki!

# 📃API 명세서📃

📎 BASE URL : AWS 땜에... 일단 localhost...^^

## 프로그램 요청

**회원 관리**
* [[POST] 로그인](https://github.com/CapstoneDesign2020/Soundee-Server/wiki/%5BPOST%5D-%EB%A1%9C%EA%B7%B8%EC%9D%B8)

**소리결과**
* [POST] 프로그램에서 예측한 현재 들리는 소리 정보 전달


## 안드로이드 요청

**회원 관리**
* [POST] 회원가입 
* [POST] 로그인 

**HOME**
* [GET] 현재 들리는 소리 정보 요청
* [DELETE] 예측한 현재 들리는 소리가 맞지 않을 때 소리 정보 삭제 요청

**CHART**
* [GET] 일일, 주간, 월간 통계 요청

**SETTING**
* [DELETE] 회원 탈퇴
* [GET] 로그아웃
***

node 서버 5초 안에 일어나는 일 (걍 지혜 생각🙄)

* 프로그램에서 요청(5초 마다) 오면 임시 변수에 데이터 저장하고 sound 테이블에 저장
(프로그램에서 클래스 줄 때 우리에게 없는 클래스면 other로 받을 수 있나?)

* 안드로이드에서 요청(5초 마다) 오면 임시 변수에 저장된 데이터 값 전달
(5초마다 소리 정보 표시는 db에서 소리 정보 가져오는게 아니라 서버 변수에 저장된 값 줄거임 괜찮나..?
DB에서 가져오면 그 DATE를 조건으로 가져와야하는데 아 좀 애매함)

