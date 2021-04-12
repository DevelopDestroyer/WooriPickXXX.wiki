# 멤버
## 멤버가입
### URL
[POST] /api/members
### Request
|Request|
|------|
|
{
    "name": "이재용",
    "nickname": "이재용",
    "accountNumber": "12345-12345-12345",
    "phoneNumber": "010-1111-1111",
    "password": "000000"
}
|

|제목|내용|설명|
|------|---|---|
|테스트1|테스트2|테스트3|
|테스트1|테스트2|테스트3|
|테스트1|테스트2|테스트3|

### Response
`{`
    `"statusCode": "OK",`
    `"message": "SUCCESS",`
    `"data": {`
        `"name": "이재용",`
        `"id": 5,`
        `"phoneNumber": "010-1111-1111",`
        `"accountNumber": "12345-12345-12345",`
        `"point": 0`
    `}`
`}`
### Exception
**아이디가 이미 존재할 경우**
`{`
    `"statusCode": "FAIL",`
    `"message": "동일한 닉네임의 사용자가 존재합니다.",`
    `"errorCode": "U003"`
`}`

# 친구

