# 나눔 신청(/qrcode)

<img src="https://github.com/BabyClosetGroup/BabyClosetServer/blob/master/babyCloset/public/images/qrcode.png" width="40%">

# Request

## URL
[POST] ~/qrcode

## Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|
|Content-Type|application/json| |
| token    | {user token}    | 토큰값  |

## Body

| 변수 | 타입 | 설명 |
|:-------:|:-------:|:-------:|
|decode|String   |qrcode decode 값|

```
"{
            userIdx: 2,
            postIdx: 41
        }"
```

***

# Response

## Body
#### SUCCESS
```
{
    "status": 200,
    "success": true,
    "message": "인증 성공"
}
```

#### FAIL : 이미 인증이 완료된 게시물일 경우
```
{
    "status": 400,
    "success": false,
    "message": "이미 인증되었습니다."
}
```
#### FAIL : postIdx, userIdx 값이 없을 경우
```
{
    "status": 400,
    "success": false,
    "message": "decode가 잘못되었습니다."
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
    "message": "인증 실패"
}
```