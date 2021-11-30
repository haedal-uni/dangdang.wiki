## ✍🏻 로그인/회원가입
Membership

<br>

## ✍🏻 게시글 업로드
기능 | Method | URL | Return
|:---:|:---:|:---:|:---:
게시글 저장 | POST | /api/upload | `Upload`     
강아지 선택 | GET | api/upload | `List<Membership>`    

<br>

## ✍🏻 메인페이지 / 사진페이지
기능 | Method | URL | Return
|:---:|:---:|:---:|:---:
게시글 가져오기 | GET | /api/upload | `Upload`
강아지 선택 값 가져오기 | GET | /api/upload | `Upload`
강아지 사진 가져오기 | GET | /api/upload | `Upload`
프로필 정보 가져오기 | GET | /api/User{userId} | `User`
프로필 사진 가져오기 | GET | /api/User{userId} | `User`
