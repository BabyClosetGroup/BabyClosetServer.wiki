BASE URL
============
https://xxx.xxx.xxx.xxx(미정)
--------------

# 업데이트 내역

>특정인과의 쪽지 -> fail(실패한 경우) 추가, 만약에 userIdx에 해당하는 user가 없을 경우 bad request 에러 처리

>전체 쪽지 조회 -> response body에서 data에서 messages -> getNotes로 바꿈

>게시물 등록 -> 성공 시 response body에 data -> postIdx 추가

>받은 나눔 게시물 조회 -> 성공 시 response body에 data -> rating 추가

>모든 나눔 완료 게시물 조회 -> 성공 시 response body에 data -> rating 추가

>특정 유저와의 쪽지 조회 -> 성공 시 response body에 data -> noteType int형으로 바꿈

>게시물 상세 조회 -> 성공 시 response body에 data -> profileImage 추가

>모든 나눔 완료 게시물 조회, 받은 나눔 완료 게시물 조회 -> 별점을 상대방에게 부여한 별점으로 바꿈(int형)

>게시물 검색 api 추가
---------------------

# 유저(User)

### [회원가입](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/회원가입)
### [로그인](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/로그인)
### [프로필 수정](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/프로필-수정)
### [프로필 조회](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/프로필-조회)

# 게시물(Post)

### [게시물 등록](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/게시물-등록)
### [홈 화면 조회](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/홈-화면-조회)
### [모든 게시물 조회](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/모든-게시물-조회)
### [마감 임박 게시물 조회](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/마감-임박-게시물-조회)
### [모든 게시물 필터 조회](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/모든-게시물-필터-조회)
### [마감 임박 게시물 필터 조회](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/마감-임박-게시물-필터-조회)
### [게시물 상세 조회](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/게시물-상세-조회)
### [게시물 수정](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/게시물-수정)
### [게시물 삭제](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/게시물-삭제)
### [QR 인증 목록 조회](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/QR-인증-목록-조회)
### [게시물 검색](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/게시물-검색)

# 쪽지(Note)

### [쪽지 보내기](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/쪽지-보내기)
### [특정 유저와의 쪽지 조회](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/특정-유저와의-쪽지-조회)
### [전체 쪽지 조회](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/전체-쪽지-조회)

# 나눔(Share)

### [나눔 신청](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/나눔-신청)
### [모든 나눔 미완료 게시물 조회](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/모든-나눔-미완료-게시물-조회)
### [모든 나눔 완료 게시물 조회](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/모든-나눔-완료-게시물-조회)
### [모든 나눔 신청자 조회](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/모든-나눔-신청자-조회)
### [받은 나눔 게시물 조회](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/받은-나눔-게시물-조회)

# QR인증(QRCode)

### [QR 인증 하기](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/QR-인증-하기)
### [QR 코드 조회](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/QR-코드-조회)

# 별점(Rating)

### [별점 주기](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/별점-주기)
### [별점 보기](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/별점-보기)

# 신고(Complain)

### [신고](https://github.com/BabyClosetGroup/BabyClosetServer/wiki/신고)
