## ✍🏻 로그인/회원가입
Membership

<br>

## ✍🏻 게시글 업로드
기능 | Method | URL | Response
|:---:|:---:|:---:|:---:
게시글 저장 | POST | /registry | {"result": "success","msg": "성공적으로 업로드 되었습니다."}     
강아지 선택 | GET | /registry | { puppy : "강아지 종" }
     

<br>

## ✍🏻 메인페이지 / 사진페이지
기능 | Method | URL | Return
|:---:|:---:|:---:|:---:
게시글 가져오기 | GET | /mainpage | `mainPageDtos`
강아지 사진 가져오기 | GET | /mainpage | `mainPageDtos`
프로필 정보 가져오기 | GET | /mainpage | `mainPageDtos`
프로필 사진 가져오기 | GET | /mainpage | `mainPageDtos`

<br>

## ✍🏻 상세보기
기능 | Method | URL | Return
|:---:|:---:|:---:|:---:
피드 정보 가져오기 | GET | /feed/{idx} | `Feed`     
좋아요 저장 | PUT | /feed/{idx}/like | `Like`    

<br>

## ✍🏻 회원가입 / 로그인
기능 | Method | URL | Return
|:---:|:---:|:---:|:---:
회원 가입 | PUT | /membership | `Joined`
회원 수정 | POST | /membership/{idx} | `Updated`     
중복 아이디 확인 | GET | /membership/join/id-check | `List<Membership>`
중복 이메일 확인 | GET | /membership/join/email-check | `List<Membership>`
로그인 | GET | /login | `logged`
비밀번호 분실 | POST | /membership/lost | `email send`