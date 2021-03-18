## RESTful이란?
Representational State Transfer의 약자입니다.

### REST의 구성요소
포인트는, URL을 통해 <U>자원</U>을 <U>표현</U>하고 접근 자원에 대한 <U>행위</U>를 METHOD로 구분한다는 점입니다.
- 자원
- 행위
- 표현

#### 자원의 표현
- 메모 데이터 조회할 경우
```
GET http://test.com/api/memos/1 (O)
GET http://test.com/api/memos/read/1 (X)
```

- 메모 데이터를 생성할 경우
```
POST http://test.com/api/memos (O)
POST http://test.com/api/memos/create (X)
```

- 메모 데이터를 삭제할 경우
```
DELETE http://test.com/api/memos/1 (O)
DELETE http://test.com/api/memos/delete/1(X)
```

- 메모 데이터를 수정할 경우
```
PUT http://test.com/api/memos/1 (O)
PUT http://test.com/api/memos/update/1(X)
```

#### 메서드 별 역할
|METHOD|Role|
|-|-|
|GET|리소스 조회|
|POST|리소스 생성|
|PUT|리소스 수정|
|DELETE|리소스 삭제|

> PATCH와 PUT의 차이
>> PUT은 자원의 교체, PATCH는 자원의 특정 부분만 교체


----

#### 도움이 될만한 영상
- [네이버 D2: 그런 REST API로 괜찮은가](https://www.youtube.com/watch?v=RP_f5dMoHFc) _<출처: 네이버 D2 유튜브>_