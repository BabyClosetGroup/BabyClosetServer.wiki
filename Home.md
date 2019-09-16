BASE URL
============
https://xxx.xxx.xxx.xxx(미정)
--------------

# 업데이트 내역

>전체 쪽지 조회 -> Response Body -> (data의 messages에 unreadCount 추가)

>게시물 등록 -> Request Body -> (카테고리 선택 시 여러 개의 카테고리를 등록하고 싶을 때 ,를 붙여서 뒤에 데이터를 넣어주어야 함 ex) “상의, 원피스“)

>홈 화면 조회 -> Response Body -> (data에 isNewMessage 추가)

>qr인증하기-> Request Body -> (decode에 해당하는 문자열의 형식이 바뀜)

>프로필 수정-> Request Body -> (req.body.userId, req.body.username 삭제 그리고 실패 케이스 중 이미 등록된 아이디 경우 삭제)

>마감 임박 게시물 필터 조회, 모든 게시물 필터 조회 -> 실패 케이스 -> (age, cloth, area를 입력하지 않은 경우 추가)

>게시물 상세 조회 -> Response Body -> (data에 isNewMessage 추가)

>qr인증 목록 조회 -> Response Body -> (data의 allPost에서 postName -> postTitle로 key값 변경)

>전체 쪽지 조회 -> Response Body -> (data의 key들의 순서 변경 그리고 lastNote -> lastContent로 key값 변경)

>모든 나눔 미완료 게시물 조회, 모든 나눔 신청자 조회 -> Response Body -> (data에 postTitle key 추가)

>받은 나눔 게시물 조회 -> Response Body -> (data에 receiverIdx -> senderIdx, receiverNickname -> senderNickname으로 변경)

>프로필 조회 api 추가

>별점 주기 -> Request Body -> (넘겨 주어야 할 값 중 postIdx도 추가함)

>프로필 조회 -> 마이 페이지 get 요청에 해당하는 api로 만들었음

>게시물과 관련된 api 모두 areaname 바꾸었음

>나눔 관련된 api 모두 areaname 바꾸고 response data에 해당하는 순서도 바꾸고 key값도 바꾸었음(ex isRated -> senderIsRated 등으로 바꿈)

> 별점 보기, 나눔 신청자 조회에서 회원 프로필 이미지 필드 추가되었음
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
