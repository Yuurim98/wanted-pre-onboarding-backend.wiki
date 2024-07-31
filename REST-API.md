## 1. 공고 등록

`POST /job-opening/post`
#### Request Body
``` json
{
    "companyId" : 1, 
    "openingTitle" : "신입 백엔드 개발자 채용합니다",
    "openingContents" : "많은 지원바랍니다",
    "skill" : "Java",
    "position" : "자바 백엔드 신입"
}
```
#### Response Body(200)
``` json
{
    "openingId": 62,
    "companyId": 1,
    "companyName": "원티드",
    "openingTitle": "신입 백엔드 개발자 채용합니다",
    "openingContents": "많은 지원바랍니다",
    "skill": "Java",
    "position": "자바 백엔드 신입",
    "otherJobOpeningIds": [] /*다른 채용공고id*/
}
```
#### Response Body(404) - Not Found
```
유효하지 않은 companyId
```
## 2. 공고 수정
`PATCH /job-opening/update/{openingId}`
#### Request Body
``` json
{
    "openingContents" : "경력자도 채용하고 있습니다. 많은 지원바랍니다."
}
```
#### Response Body(200)
``` json
{
    "openingId": 62,
    "companyId": 1,
    "companyName": "원티드",
    "openingTitle": "신입 백엔드 개발자 채용합니다",
    "openingContents": "경력자도 채용하고 있습니다. 많은 지원바랍니다.", /*변경*/
    "skill": "Java",
    "position": "자바 백엔드 신입",
    "otherJobOpeningIds": [] /*다른 채용공고id*/
}
```
#### Response Body(404) - Not Found
```
해당하는 공고가 없습니다
```
## 3. 공고 삭제
`DELETE /job-opening/delete/{openingId}`
#### Response Body(200)
```
    채용 공고가 삭제되었습니다
```
#### Response Body(404) - Not Found
```
    공고가 존재하지 않습니다
```
## 4. 공고 목록
`GET /job-opening/list` `/job-opening/list?page=1&size=3` (default page=0, size=5)
#### Response Body(200)
``` json
{
    "totalPages": 4,
    "totalElements": 18,
    "first": true,
    "last": false,
    "size": 5,
    "content": [
        {
            "openingId": 24,
            "companyId": 8,
            "companyName": "당근마켓",
            "openingTitle": "당근마켓 개발자 경력직원과 신입직원 채용",
            "openingContents": "많은 지원바랍니다",
            "skill": "자바, 스프링부트 등",
            "position": "백엔드",
            "otherJobOpeningIds": [] /*다른 채용공고id*/
        },
        {
            "openingId": 23,
            "companyId": 7,
            "companyName": "쿠팡",
            "openingTitle": "커머스 개발자",
            "openingContents": "개발자 채용합니다",
            "skill": "리액트, 자바, 스프링부트 등",
            "position": "프론트엔드, 백엔드",
            "otherJobOpeningIds": [] /*다른 채용공고id*/
        },
        {
            "openingId": 22,
            "companyId": 6,
            "companyName": "라인",
            "openingTitle": "클라이언트 개발자",
            "openingContents": "클라이언트 담당 개발자 채용합니다",
            "skill": "리액트 필수",
            "position": "프론트엔드",
            "otherJobOpeningIds": [] /*다른 채용공고id*/
        },
     ...
    ],
}
```
#### Response Body(204) - No Content 빈문자 반환
```

```
## 5. 공고 상세페이지
`GET /job-opening/posting-detail/{openingId}`
#### Response Body(200)
``` json
{
    "openingId": 12,
    "companyId": 1,
    "companyName": "원티드",
    "openingTitle": "개발자 채용",
    "openingContents": "신입, 경력 모두 지원 가능합니다",
    "skill": "리액트, 자바",
    "position": "프론트엔드, 백엔드",
    "otherJobOpeningIds": [ /*다른 채용공고id*/
        7,
        8,
        9,
     ...
    ]
}
```
#### Response Body(404) - Not Found
```
해당하는 공고가 없습니다
```
## 6. 공고 상세페이지
`GET /job-opening/search-jobOpening?search=원티드` `/job-opening/search-jobOpening?search=자바&searchType=skill`   
(default page=0, size=5, searchType=companyName) (searchType=companyName or skill)
#### Response Body(200)
``` json
{
    "totalPages": 3,
    "totalElements": 11,
    "first": true,
    "last": false,
    "size": 5,
    "content": [
        {
            "openingId": 17,
            "companyId": 1,
            "companyName": "원티드",
            "openingTitle": "DBA 채용",
            "openingContents": "많은 지원바랍니다",
            "skill": "오라클",
            "position": "신입",
            "otherJobOpeningIds": []
        },
        {
            "openingId": 16,
            "companyId": 1,
            "companyName": "원티드",
            "openingTitle": "개발자 채용",
            "openingContents": "풀스택 개발자 신입과 경력 모두 채용합니다",
            "skill": "리액트, 노드JS, 자바, 스프링부트 등",
            "position": "풀스택",
            "otherJobOpeningIds": []
        },
        {
            "openingId": 15,
            "companyId": 1,
            "companyName": "원티드",
            "openingTitle": "개발자 채용",
            "openingContents": "풀스택 개발자 채용합니다",
            "skill": "리액트, 노드JS, 자바, 스프링부트 등",
            "position": "풀스택",
            "otherJobOpeningIds": []
        },
       ...
    ],
}
```
``` json
{
    "totalPages": 2,
    "totalElements": 7,
    "first": true,
    "last": false,
    "size": 5,
    "content": [
        {
            "openingId": 24,
            "companyId": 8,
            "companyName": "당근마켓",
            "openingTitle": "당근마켓 개발자 경력직원과 신입직원 채용",
            "openingContents": "많은 지원바랍니다",
            "skill": "자바, 스프링부트 등",
            "position": "백엔드",
            "otherJobOpeningIds": []
        },
        {
            "openingId": 23,
            "companyId": 7,
            "companyName": "쿠팡",
            "openingTitle": "커머스 개발자",
            "openingContents": "개발자 채용합니다",
            "skill": "리액트, 자바, 스프링부트 등",
            "position": "프론트엔드, 백엔드",
            "otherJobOpeningIds": []
        },
        ...
    ],
}
```
#### Response Body(400) - Bad Request
```
searchType이 올바르지 않습니다 : name
```

## 7. 공고 지원
`POST /apply/apply-job`
#### Request Body
``` json
{
    "openingId": 15,
    "memberId": 1
}
```
#### Response Body(200)
```
지원이 완료되었습니다
```
#### Response Body(404) - Not Found
```
해당 회원이 존재하지 않습니다.
```
#### Response Body(404) - Not Found
```
해당 채용 공고가 존재하지 않습니다.
```
#### Response Body(400) - Bad Request
```
이미 해당 채용 공고에 지원하였습니다.
```