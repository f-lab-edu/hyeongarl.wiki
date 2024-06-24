## 회원
### 회원_가입
Http Method : `POST`<br>
URI : `/user`<br>
BODY :<br>
```
{
    "userEmail" : "example@email.com",
    "password" : "abc@1234"
}
```
RESPONSE :<br>
```
{
    "userEmail" : "example@email.com",
    "message" : "회원 가입 성공"
}
```
----
### 회원_로그인
Http Method : `POST`<br>
URI : `/login`<br>
BODY :
```
{
    "userEmail" : "example@email.com",
    "password" : "abc@1234",
}
```
HEADER : <br>
```
{
    "token" : "53f362d8-1ae8-46cc-a5be-ae6510a9e22a-1719208586152"
}
```
RESPONSE :<br>
```
{
    "로그인 성공"
}
```
----
### 회원_정보 찾기
Http Method : `POST`<br>
URI : `/user/find-user`<br>
BODY :<br>
```
{
    "userEmail" : "example@email.com"
}
```
RESPONSE :<br>
```
{
    "userEmail" : "example@email.com",
    "message" : "이메일로 인증번호 발송"
}
```
----
### 회원_비밀번호 재설정
Http Method : `POST`<br>
URI : `/user/reset-password`<br>
BODY :<br>
```
{
    "userEmail" : "example@email.com",
    "newPassword" : "ace@5678"
}
```
RESPONSE :<br>
```
{
    "message" : "비밀번호 재설정 완료"
}
```
----
### 회원_정보 조회
Http Method : `POST`<br>
URI : `/getUser`<br>
HEADER : <br>
```
{
    "token" : "53f362d8-1ae8-46cc-a5be-ae6510a9e22a-1719208586152"
}
```
BODY :<br>
```
{
    "password" : "ace@5678"
}
```
RESPONSE :<br>
```
{
    "userEmail" : "example@email.com",
    "password" : "",
    "userRegdate" : "2024-06-01 00:00:00"
}
```
----
### 회원_탈퇴
Http Method : `DELETE`<br>
URI : `/user/{ userId }`<br>
PATH PARAMETERS :
```
{
    "userId " : 1,
}
```
HEADER : <br>
```
{
    "token" : "53f362d8-1ae8-46cc-a5be-ae6510a9e22a-1719208586152"
}
```
BODY :<br>
```
{
    "password" : "ace@5678"
}
```
RESPONSE :<br>
```
{
    "message" : "탈퇴 완료"
}
```
----