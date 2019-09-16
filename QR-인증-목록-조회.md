# QR 인증 목록 조회(/post/qrcode)

<img src="https://github.com/BabyClosetGroup/BabyClosetServer/blob/master/babyCloset/public/images/qrlist.png" width="40%">

# Request

## URL
[GET] ~/post/qrcode

## Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |
| token    | {user token}    | 토큰값  |

***

# Response

## Body

#### SUCCESS
```
{
    "status": 200,
    "success": true,
    "message": "게시물 조회 성공",
    "data": {
        "allPost": [
            {
                "postIdx" : 27,
                "postTitle" : "3-6 개월 줄무늬 점프수트",
                "mainImage" : "https://sopt24server.s3.ap-northeast-2.amazonaws.com/1567341981635.jpeg",
                "areaName": [
                    "송파구"
                ]
            },
            {
                "postIdx" : 28,
                "postTitle" : "[여아] 투피스 나눔",
                "mainImage" : "https://sopt24server.s3.ap-northeast-2.amazonaws.com/1567341981636.jpeg",
                "areaName": [
                    "동대문구"
                ]
            }
        ]
    }
}
```

#### FAIL : 토큰이 존재하지 않는 경우
```
{
    "status": 400,
    "success": false,
    "message": "토큰값이 존재하지 않습니다."
}
```

#### FAIL : 토큰의 형식이 잘못된 경우
```
{
    "status": 401,
    "success": false,
    "message": "잘못된 형식의 토큰입니다."
}
```

#### FAIL : 토큰값이 만료된 경우
```
{
    "status": 401,
    "success": false,
    "message": "만료된 토큰입니다."
}
```

#### FAIL : 서버 내부 에러의 경우
```
{
    "status": 600,
    "success": false,
    "message": "게시물 조회 실패"
}
```