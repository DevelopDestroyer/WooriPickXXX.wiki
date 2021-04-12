# 1. 멤버 API
## 1.1. 멤버가입
### URL
[POST] /api/members
### Request
``` 
{
    "name": "이재용",
    "nickname": "이재용",
    "accountNumber": "12345-12345-12345",
    "phoneNumber": "010-1111-1111",
    "password": "000000"
}
```

### Response
```
{
    "statusCode": "OK",
    "message": "SUCCESS",
    "data": {
        "name": "이재용",
        "id": 5,
        "phoneNumber": "010-1111-1111",
        "accountNumber": "12345-12345-12345",
        "point": 0
    }
}
```

### Exception
**아이디가 이미 존재할 경우**
```
{
    "statusCode": "FAIL",
    "message": "동일한 닉네임의 사용자가 존재합니다.",
    "errorCode": "U003"
}
```

# 2. 친구 API
## 2.1. 전화번호 리스트로 친구신청 가능한 리스트 받아오기
### URL
[GET] /api/friends
### Request
``` 
    {
        "nickname" : "태호",
        "list": [
             {"phoneNumber" : "010-1111-1234"},
             {"phoneNumber" : "010-2222-1234"},
             {"phoneNumber" : "010-3333-1234"}
         ]
    }
```
> nickname에는 사용자의 닉네임, list.phoneNumber는 사용자의 주소록에 있는 전화번호를 의미합니다. 전화번호 리스트는 갯수 제약 없이 전송 가능합니다.


### Response
```
{
    "statusCode": "OK",
    "message": "SUCCESS",
    "data": {
        "name": "이재용",
        "id": 5,
        "phoneNumber": "010-1111-1111",
        "accountNumber": "12345-12345-12345",
        "point": 0
    }
}
```

```

```

### Exception
**아이디가 이미 존재할 경우**
```
{
    "statusCode": "FAIL",
    "message": "동일한 닉네임의 사용자가 존재합니다.",
    "errorCode": "U003"
}
```
