## Stand up meeting
<details>
<summary>Week1 Stand up Meeting 2020.06.29</summary>

* date : 2020.06.29
* participants : `김나연, 이건민, 권오연, 박찬울`
* sprint : `sprint1`
* significant
  * 화면 구성
  * 스키마 작성
  * 팀룰 설정
* etc
  * ...
  
</details>
<details>
<summary>Week1 Stand up Meeting 2020.06.30</summary>

* date : 2020.06.30
* participants : `김나연, 이건민, 권오연, 박찬울`
* sprint : `sprint1`
* significant
  * 테스크 카드 작성
  * 팀원의 역할분담
  * 서비스 기획서 작성
* etc
  * 협업툴 변경(ziteboard -> miro)

</details>

<details>
<summary>Week1 Stand up Meeting 2020.07.01</summary>

* date : 2020.07.01
* participants : `김나연, 이건민, 권오연, 박찬울`
* sprint : `sprint1`
* significant
  * sprint review 준비
  * client와 server 틀잡기
  * 컨셉증명(게임 구현)
* etc
  * ...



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
