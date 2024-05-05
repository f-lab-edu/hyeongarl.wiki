## 사용자 API

### URL 저장
HTTP Method : `POST` <br>
URI : `/urls` <br>
Header : `123` <br>
Query Parameters : 
```
{
    "url" : "https://example.com",
    "title" : "Example Website",
    "author" : "Hyeonga",
    "regdate" : "2024-05-02",
    "memo" : "This is a sample website",
    "image" : "image.jpg",
}
```
**Success Response**<br>
Code : `201`<br>
Contents : <br>
```
{
    "id" : 1,
    "url" : "https://example.com",
    "title" : "Example Website",
    "author" : "Hyeonga",
    "regdate" : "2024-05-02",
    "memo" : "This is a sample website",
    "image" : "image.jpg",
}
```

### URL 조회 
HTTP Method : `GET` <br>
URI : `/urls/{id}` <br>
Query Parameters : `id`
Success Response :
```
{
    "id" : 1,
    "url" : "https://example.com",
    "title" : "Example Website",
    "author" : "Hyeonga",
    "regdate" : "2024-05-02",
    "memo" : "This is a sample website",
    "image" : "image.jpg",
}
```

### URL 수정
HTTP Method : `PUT` <br>
URI : `/urls/{ id }` <br>
Query Parameters : `123` <br>
```
{
    "url" : "https://updateexample.com",
    "title" : "Update Title",
    "author" : "Hyeonga",
    "regdate" : "2024-05-02",
    "memo" : "Update memo",
    "image" : "updateimage.jpg",
}
```

**Success Response**<br>
Code : `201`<br>
Contents : <br>
```
{
    "id" : 1,
    "url" : "https://updateexample.com",
    "title" : "Update Title",
    "author" : "Hyeonga",
    "regdate" : "2024-05-02",
    "updatedate" : "2024-05-03",
    "memo" : "Update memo",
    "image" : "updateimage.jpg",
}
```

### URL 삭제
HTTP Method : `DELETE` <br>
URI : `/urls/{ id }` <br>
**Success Response**<br>
Code : `204`<br>
Contents : No Data <br>
