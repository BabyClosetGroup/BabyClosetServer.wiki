# QR 코드 조회(/qrcode/{postIdx})
postIdx는 각 게시물마다 부여된 인덱스 값입니다.

<img src="https://sopt24server.s3.ap-northeast-2.amazonaws.com/getqrcode.png" width="40%">

# Request

## URL
[GET] ~/qrcode/{postIdx}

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
    "message": "게시물 상세 조회 성공",
    "data": {
            "postIdx": 11,
            "postTitle": "상큼한 주황색 상의 옷입니다",
            "qrcode": "https://sopt24server.s3.ap-northeast-2.amazonaws.com/1567081401434.jpeg"
    }
}
```

#### FAIL : postIdx 값에 해당하는 게시물이 없을 때
```
{
    "status": 400,
    "success": false,
    "message": "존재하지 않는 qr코드입니다."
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
    "message": "qr코드 조회 실패"
}
```