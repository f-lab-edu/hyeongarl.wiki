## 사용자
### 회원_가입
Http Method : `POST`
URI : `/api/users/signup`
BODY :
```
{
    "userId" : "example@email.com",
    "password" : "abc@1234",
    "name" : "홍길동",
    "phoneNumber" : "01012341234"
}
```
RESPONSE :
```
{
    "userId" : "example@email.com",
    "message" : "회원 가입 성공"
}
```
----
### 회원_로그인
Http Method : `POST`
URI : `/api/users/login`
BODY :
```
{
    "userId" : "example@email.com",
    "password" : "abc@1234",
}
```
RESPONSE :
```
{
    "userId" : "example@email.com",
    "token" : "인증 토큰"
}
```
----
### 회원_정보 찾기
Http Method : `POST`
URI : `/api/users/find`
BODY :
```
{
    "userId" : "example@email.com"
}
```
RESPONSE :
```
{
    "userId" : "",
    "message" : "이메일로 인증번호 발송"
}
```
----
### 회원_비밀번호 재설정
Http Method : `POST`
URI : `/api/users/reset-password`
BODY :
```
{
    "userId" : "example@email.com",
    "newPassword" : "ace@5678"
}
```
RESPONSE :
```
{
    "message" : "비밀번호 재설정 완료"
}
```
----
### 회원_정보 조회
Http Method : `POST`
URI : `/api/users/{ userId }`
BODY :
```
{
    "userId" : "example@email.com",
    "token" : "인증 토큰"
}
```
RESPONSE :
```
{
    "userId" : "example@email.com",
    "name" : "홍길동",
    "phoneNumber" : "01012341234"
}
```
----
### 회원_탈퇴
Http Method : `DELETE`
URI : `/api/users/{ userId }`
BODY :
```
{
    "userId" : "example@email.com"
}
```
RESPONSE :
```
{
    "message" : "탈퇴 완료"
}
```
----
### URL_저장
Http Method : `POST`
URI : `/api/urls`
BODY :
```
{
    "url" : "https://www.naver.com",
    "title" : "네이버 메인페이지",
    "author" : "홍길동",
    "category" : "쇼핑",
    "content" : "네이버 기본 페이지입니다.",
    "public" : "yes"
}
```
RESPONSE :
```
{
    "urlId" : 1,
    "message" : "url 저장 성공"
}
```
----
### URL_리스트 조회
Http Method : `GET`
URI : `/api/urls/{ userId }`
BODY :
```
{
    "userId" : "example@email.com"
}
```
RESPONSE :
```
{
    data : {
        "url 리스트"
    }
}
```
----
### URL_상세 조회
Http Method : `GET`
URI : `/api/urls/{ urlId }`
BODY :
```
{
    "urlId" : "1"
}
```
RESPONSE :
```
{
    "url" : "https://www.naver.com",
    "title" : "네이버 메인페이지",
    "author" : "홍길동",
    "category" : "쇼핑",
    "content" : "네이버 기본 페이지입니다.",
    "public" : "yes"
}
```
----
### URL_수정
Http Method : `PUT`
URI : `/api/urls/{ urlId }`
BODY :
```
{
    "url" : "https://www.daum.net",
    "title" : "다음 메인페이지",
    "category" : "쇼핑",
    "content" : "다음 기본 페이지입니다.",
    "public" : "no"
}
```
RESPONSE :
```
{
    "message" : "수정 완료"
}
```
----
### URL_삭제
Http Method : `DELETE`
URI : `/api/urls/{ urlId }`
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
### 카테고리_추가
Http Method : `POST`
URI : `/api/categories`
BODY :
```
{
    "categoryName" : "쇼핑",
    "preId" : 1,
    "userId" : "example@email.com"
}
```
RESPONSE :
```
{
    "categoryId" : 2
    "message" : "카테고리 추가 완료"
}
```
----
### 카테고리_조회
Http Method : `GET`
URI : `/api/categories/{ userId }`
PATH PARAMETERS :
```
{
    "userId" : "example@email.com"
}
```
RESPONSE :
```
{
    data : { 사용자의 모든 카테고리 정보 }
}
```
----
### 카테고리_조회
Http Method : `GET`
URI : `/api/categories/{ categoryId }`
PATH PARAMETERS :
```
{
    "categoryId" : 2
}
```
RESPONSE :
```
{
    category : { 
        "categoryName" : "쇼핑",
        "preId" : 1,
        "userId" : "example@email.com"
    }
    subCategories : { }
}
```
----
### 카테고리_수정
Http Method : `PUT`
URI : `/api/categories/{ categoryId }`
BODY :
```
{
    "categoryName" : "쇼핑",
    "preId" : 1,
    "userId" : "example@email.com"
}
```
PATH PARAMETERS : 
```
{
    "categoryId" : 2
}
```
RESPONSE :
```
{
    "message" : "수정 완료"
}
```
----
### 카테고리_삭제
Http Method : `DELETE`
URI : `/api/categories/{ categoryId }`
PATH PARAMETERS : 
```
{
    "categoryId" : 2
}
```
RESPONSE :
```
{
    "message" : "삭제 완료"
}
```
----
### 문의_추가
Http Method : `POST`
URI : `/api/qna`
BODY : 
```
{
    "userId" : "example@email.com",
    "title" : "문의합니다.",
    "content" : "설정이 안되네요",
    "password" : "1234"
}
```
RESPONSE :
```
{
    "qnaId" : "123",
    "message" : "문의 등록 완료"
}
```
----
### 문의_목록 조회
Http Method : `GET`
URI : `/api/qna/{ userId }`
PATH PARAMETERS : 
```
{
    "userId" : "example@email.com"
}
```
RESPONSE :
```
{
    "qnaList" : { }
}
```
----
### 문의_상세 조회
Http Method : `GET`
URI : `/api/qna/{ qnaId }`
PATH PARAMETERS : 
```
{
    "qnaId" : "123"
}
```
RESPONSE :
```
{
    "qna" : { },
    "answerstatus" : "no",
    "answer" : null
}
```
----
### 문의_수정
Http Method : `PUT`
URI : `/api/qna/{ qnaId }`
BODY :
```
{
    "title" : "답변 바랍니다.",
    "content" : "빠른 답변 바랍니다."
}
```
PATH PARAMETERS : 
```
{
    "qnaId" : "123"
}
```
RESPONSE :
```
{
    "message" : "수정 완료"
}
```
----
### 문의_삭제
Http Method : `DELETE`
URI : `/api/qna/{ qnaId }`
PATH PARAMETERS : 
```
{
    "qnaId" : "123"
}
```
RESPONSE :
```
{
    "message" : "삭제 완료"
}
```
----
<br>

## 관리자
### 관리자_로그인
Http Method : `POST`
URI : `/api/admin/login`
BODY :
```
{
    "email" : "admin@email.com",
    "password" : "abc@1234"
}
```
RESPONSE :
```
{
    "email" : "admin@email.com",
    "token" : "인증 토큰"
}
```
----
### 관리자_계정 생성
Http Method : `POST`
URI : `/api/admin`
BODY :
```
{
    "email" : "admin@email.com",
    "password" : "abc@1234",
    "name" : "이몽룡",
    "phoneNumber" : "01012341234",
    "grade" : "Manager"
}
```
RESPONSE :
```
{
    "email" : "admin@email.com",
    "meassage" : "계정이 등록되었습니다."
}
```
----
### 관리자_계정 수정
Http Method : `PUT`
URI : `/api/admin/{ email }`
BODY :
```
{
    "email" : "admin@email.com",
    "password" : "efg@5678",
    "name" : "이몽룡",
    "phoneNumber" : "01045674567",
    "grade" : "Admin"
}
```
RESPONSE :
```
{
    "meassage" : "계정이 수정되었습니다."
}
```
----
### 관리자_계정 삭제
Http Method : `DELETE`
URI : `/api/admin/{ email }`
PATH PARAMETERS :
```
{
    "email" : "admin@email.com"
}
```
RESPONSE :
```
{
    "meassage" : "계정이 삭제되었습니다."
}
```