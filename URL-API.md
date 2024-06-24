### URL_저장
Http Method : `POST`<br>
URI : `/url`<br>
BODY :<br>
```
{
    "url" : "https://www.example.com",
    "urlTitle" : "mainPage",
    "urlDescription" : "description",
    "categoryName" : "root"
}
```
HEADER : <br>
```
{
    "token" : "53f362d8-1ae8-46cc-a5be-ae6510a9e22a-1719208586152"
}
```
RESPONSE :
```
{
    "urlId" : 1,
    "url" : "https://www.example.com",
    "urlTitle" : "mainPage",
    "urlDescription" : "description",
    "categoryName" : "root",
    "urlRegDate" : "2024-06-01 00:00:00",
    "urlUpdateDate" : 
}
```
----
### URL_리스트 조회
Http Method : `GET`<br>
URI : `/url`<br>
HEADER : <br>
```
{
    "token" : "53f362d8-1ae8-46cc-a5be-ae6510a9e22a-1719208586152"
}
```
RESPONSE :<br>
```
{
    data : {
        "url 리스트"
    }
}
```
----
### URL_상세 조회
Http Method : `GET`<br>
URI : `/url/{ urlId }`<br>
PATH PARAMETERS :
```
{
    "urlId" : 1,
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
    "urlId" : 1,
    "url" : "https://www.example.com",
    "urlTitle" : "mainPage",
    "urlDescription" : "description",
    "categoryName" : "root",
    "urlRegDate" : "2024-06-01 00:00:00",
    "urlUpdateDate" : 
}
```
----
### URL_수정
Http Method : `PUT` <br>
URI : `/url/{ urlId }` <br>
PATH PARAMETERS :
```
{
    "urlId" : 1,
}
```
HEADER : <br>
```
{
    "token" : "53f362d8-1ae8-46cc-a5be-ae6510a9e22a-1719208586152"
}
```
BODY :
```
{
    "url" : "https://www.update.com",
    "urlTitle" : "update Page",
    "urlDescription" : "update Description",
    "categoryName" : "root"
}
```
RESPONSE :
```
{
    "urlId" : 1,
    "url" : "https://www.update.com",
    "urlTitle" : "update Page",
    "urlDescription" : "update Description",
    "categoryName" : "root",
    "urlRegDate" : "2024-06-01 00:00:00",
    "urlUpdateDate" : "2024-06-02 00:00:00"
}
```
----
### URL_삭제
Http Method : `DELETE`<br>
URI : `/url/{ urlId }`<br>
HEADER : <br>
```
{
    "token" : "53f362d8-1ae8-46cc-a5be-ae6510a9e22a-1719208586152"
}
```
PATH PARAMETERS :
```
{
    "urlId" : 1,
}
```
RESPONSE :
```
{
    "message" : "삭제 완료"
}
```
----
