## Stand up meeting (10:00 - 10:30) <수정중>
<details>
<summary>20.06.29</summary>

* 화면구성
* DB  
* 팀룰설정
* 스키마작성
  
</details>
<details>
<summary>20.06.30</summary>

* miro를 사용하여 전체화면정리
* 팀원의 역할정리
* 태스크카드작성

</details>

<details>
<summary>20.07.01</summary>

* sprint review 준비
* client와 server 틀잡기
* 컨셉증명(게임기본로직구현)

</details>
<details>
<summary>20.07.02</summary>

* 틀잡기 완성 후 세부구성 시작
* 게임구현
* 선택페이지
</details>

<details>
<summary>20.07.03</summary>

* 게임구현중
* 선택페이지
* 서버와 db의 세부구성 시작
* 배포완료
</details>

<details>
<summary>20.07.04 - 05(주말)</summary>

* 서버완료
* 로그인페이지, 마이페이지 작성시작
* 스테이지 선택페이지
</details>

<details>
<summary>20.07.06</summary>

### client
* 로그인 페이지 오류 수정 후 인증구현
* 마이페이지 구성
* playStage 속도조절구현
* makeStage 구현
* thema 구현
### server
* makeStage 페이지의 데이터 처리
* 소셜로그인구현
</details>

<details>
<summary>20.07.07</summary>

### client
* 컴포넌트간의 겹침현상
* link태그의 onclick
* 기본 스테이지 제작
### server
* 소셜로그인정보 테이블
* guest 권한설정
* RDS를 활용한 팀원 공유 DB
* 라우팅분할
</details>

<details>
<summary>20.07.08 - 09</summary>

## 오류핸들링 및 디테일한 기능 추가
* 마이페이지, 랭킹의 긴 이름 처리
* 반응형 footer(상황에 맞는 안내문)
* 음악재생
* 페이지 onKeydown 설정
  * ESC - mypage, ranking에서 selectStage로
  * ESC - playgame에서 팝업창(난이도 바꾸기, 게임종료)
  * M - 스테이지 만들기
  * ENTER - stage 입장
* nav - guest/google 로그아웃 버튼
* mypage - myplaylog 날짜와 놓친코드갯수 표시
* selectStage - 빈스테이지 제한
* selectStage - 삭제버튼의 확인창
* playgame - 얻게되는 점수조절
* playgame - 난이도에 따른 추가점수
* playgame - 코드길이에 따라서 색상변경,점수변경
* makeStage - 서버 전송 시, 앞뒤 공백 지우기



</details>

# 산성비
> 코딩을 시작하는 우리에게는 타이핑마저 어렵다!

**타이핑게임 + 코드**
* 타이핑 연습과 더불어 익숙해지는 코드
* 다른 사람과 함께 즐기는 나만의 스테이지
* 나의 실력이 보이는 랭킹 시스템

 

![](https://lh3.googleusercontent.com/pw/ACtC-3eER6Ft-XAlKFFkYCbUQ7UiDMzzZkJFRF2ZHwqIUTrR5HCzVwqdRzdj1yfb85DGKsz-u57RjZQggRr44LLaf7g-OlgB2XZ8i5nKRnUPd3bnpy_4zesJPOEX0V_69te_NVayzlp3ZZwLa05PzDbUQrxp=w416-h296-no?authuser=0)

---

## **서비스와 페이지 기획**

![](https://lh3.googleusercontent.com/pw/ACtC-3eCpJA6TGeaPb26CWyqaZUKhOz-uV20C9aXBrt8qSBnIpPU9YpnEnkAQHK6l9giYyFFGAPDC4IAqdk0bJ9tQadCDx0QM4q0hH4MbRhIaBW_eX5LsfjL1vi0U_KQyUKB6vriQu-cBZ39Hq33uAMgh3Gx=w896-h673-no?authuser=0)
![](https://lh3.googleusercontent.com/pw/ACtC-3cOCiFbov75qDJ9KEU2j6p5c3BqGDoedBHTVKKNbuoa5EL9jm86Zc31wZFtLcMEN114XK57maHZh3k4EwprnQxCYqEFnUkS71CL2_p9QgaZWQl4_aumBnipvGrW6WYtPGVfFBuMuSaaGTpfjLhfCn9Y=w896-h485-no?authuser=0)
![](https://lh3.googleusercontent.com/pw/ACtC-3eEINZTxSQuswxwPF7ipGHZsceefkHxywjUtTB6T5uWm6itSlM3zyCPNdi0uZfYU4Fn6OP2ozUH-hZb3oKsjT73O92FBtVOMx-j4MbMe-cpueBo33IZ0rXkpDRvJ2RJaqzAwiOn2grPyzbx35BICWWz=w896-h524-no?authuser=0)

## **기능플로우**

![](https://lh3.googleusercontent.com/pw/ACtC-3fIZx8wfjxD7mh-3bXEIG6htjd3b_XAybREBFrOm0C70pARKRX8U2Qhw8RQX1aFIzMCGTo06bKvS-w4Wx2GOdVkKgD2nNo0TlZWlt_4NYFi-QCNzWuSlL2xcY8mBb3Yh5zibsIbGJ2u0YDwKVv7hG25=w673-h535-no?authuser=0)

## **스키마**

![](https://lh3.googleusercontent.com/pw/ACtC-3dX2De_3yqTi64KWlqRd6D1VbLS9XpaxLN-F_hqqAVgw3t0xCMMBGhJwAu1gEKG8BIo6RRmPPzwrv46mPgzkl6bP1Tdfek7Zrz6-6zwnS8LJ3E6nnSga_eE267YC9cPcxGzfdcmQnNbnU1xlChd9CeT=w590-h385-no?authuser=0)

# Stand up Meeting time
10:00 - 10:30

# Team Rule
* 스페이스 / 탭 - ?
* lint - [Airbnb](https://github.com/airbnb/javascript#functions)
* `dogs`는 `dog`문자열이 들어있는 배열
* `camelCase` 함수와 변수의 선언
* `PascalCase` 생성자 함수의 이름
* commit role - [블로그](https://blog.ull.im/engineering/2019/03/10/logs-on-git.html) 참조

# Stack
|Name|Stack||
|------|---|---|
|Front End|React||
|Back End|Express, Mysql, Node.js||
|Etc|||

![](https://lh3.googleusercontent.com/pw/ACtC-3eSdEqrUiG0NUOelOnD5vPsJkr39danE_knvXPEQuwRHlheGvdwCzABzVVuzJYzMj5JzyDeQrxT8fzpicLOFybez6tFG1QUvVCoSLmleu46Y7hr68-nZaZxjBYwg-SR-RJ7e1YqpIodsc2LJgE6OVzG=w727-h423-no?authuser=0)


# Project Step
### 🐻BareMinimum

---
> server
* 서버 기본 구성 / DB 제작
* stage에 정보를 보내주기
* 유저가 선택한 스테이지의 컨텐츠 정보를 보내주기
* 현재 진행한 게임의 결과를 playLog 테이블에 저장
* 기록된 모든 게임의 결과값을 보내주기
> client
* 리액트 라우팅 구성
* 현재 저장된 스테이지 값을 보여주고 스테이지를 선택가능
* nav의 링크를 클릭시에, 게임 종료시 랭크 10위까지 보여짐
* 게임 설명, 소개 페이지 상태에서 enter를 입력하면 게임시작
* 내려오는 코드를 정확히 입력하면 점수가 증가
* ph농도 보여주는 바 생성
  * ph농도 -1: 입력값과 내려오는 코드 중에 일치하는 값이 없을때
  * ph농도 -1: 코드가 화면 최하단에 닿았을때
* 게임 결과 화면 구성
* GAME OVER


### 🐯Advanced

--- 
> server
* 회원가입 시에 DB에 저장
* 회원가입한 유저, 비회원 유저가 모두 로그인이 가능하도록
* 로그인한 유저에 session 값 부여
* 로그인한 유저의 플레이로그를 확인가능
* 마이페이지에서 유저가 닉네임을 변경한다면 변경된 닉네임 값으로 DB를 업데이트 하도록
> client
* 마이페이지 버튼, 링크 버튼, 현재 로그인한 유저의 닉네임을 보여주는 nav
* nav의 마이페이지 버튼을 게임중, 비회원 로그인 상태별로 활성화, 비활성화
* 닉네임을 변경 가능하고 유저의 플레이 로그를 보여주는 마이페이지 구성


### 🦇Nightmare

---
* 배경화면 선택가능
* 현재 스테이지의 랭크만 보여줌
* 스테이지 제작가능
* 마이페이지에서 유저의 틀린코드를 보여줄 수 있는 페이지 따로 구성



