## API
Application Programming Interface의 약자로 응용 프로그램에서 사용할 수 있도록, 운영 체제나 프로그래밍 언어가 제공하는 기능을 제어할 수 있게 만든 인터페이스

## RESTful의 대표적인 특징 훑어보기
Representational State Transfer의 약자입니다. (Roy fielding)

### 먼저 아셔야할 점
- 규칙보다는 가이드입니다. 즉, 누구나 따라야 하는 법은 아닙니다.
- RESTful 하게 API를 설계할지 말지는 개발자의 선택입니다. 
- RESTful 하지 않다고 나쁜 API는 아닙니다. 다만, 웹 발전적이라고는 말할 수 없습니다.
- RESTful 의 특징은 아래 내용말고도 무수히 많습니다. 
- 따라서, RESTful 한 API를 만들기 위해선 너무나 많은 시간과 노력이 필요합니다.

### REST의 구성요소
- 자원
- 행위
- 표현

포인트는, URL을 통해 <U>자원</U>을 <U>표현</U>하고 접근 자원에 대한 <U>행위</U>를 METHOD로 구분한다는 점입니다.

---- 

### 예시로 훓어보기
#### 메서드 별 역할
메서드가 잘모르시는 분들은 HTTP 메서드에 대해 공부하시면 좋습니다.
|METHOD|Role|CRUD|
|:-:|:-:|:-:|
|POST|리소스 생성|C|
|GET|리소스 조회|R|
|PUT|리소스 교체 (없을 경우 생성)|U|
|DELETE|리소스 삭제|D|

#### 자원의 표현과 행위 예시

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

----


#### PATCH와 PUT의 차이
|METHOD|Role|CRUD|
|:-:|:-:|:-:|
|PUT|리소스 교체 (없을 경우 생성)|U|
|PATCH|리소스 부분 교체|U|

예를 들어, 아래와 같은 자원이 있고, user_id 값만 변경을 하고 싶을경우
```json
GET /api/users/1
{
    "id": 1,
    "user_id": "hidekuma",
    "user_name": "히데쿠마"
}
```
아래와 같이 데이터를 PUT 메서드 통해 호출 시
```json
PUT /api/users/1
{
    "user_id": "new_user_id"
}
```
같이 전달하지 않은 값은 제거됩니다. 해당 예시에선 user_name이 초기화 되었습니다.
```json
{
    "id": 1,
    "user_id": "hidekuma",
    "user_name": null
}
```

##### PATCH 호출 예시
PATCH 메서드를 사용하면 user_id만 변경하여, 원하는 결과를 얻을 수 있습니다.
```
PATCH /api/users/1
[
    { "op": "replace", "path": "/user_name", "value": "new_user_id" }
]
```

----
### 추가예시
#### 계층관계 표현
```
http://test.com/api/backends/languages/pythons/{version}
```

#### URI 설계 포인트
-  대문자와 밑줄(_)은 사용하지 않는다.
  - 가독성을 위해 써야한다면, 하이픈(-)을 사용한다.
-  확장자는 URI에서 제거한다. 
```
http://test.com/API/Backends/Languages (x)
http://test.com/api/backend_developers/1 (x)
http://test.com/api/backend-developers/1 (0) 
http://test.com/api/backenddevelopers/1 (0) 
```

----
#### 추가적으로 공부하면 좋은 것들
- [HTTP Status codes](https://developer.mozilla.org/ko/docs/Web/HTTP/Status)

#### 도움이 될만한 영상
- [네이버 D2: 그런 REST API로 괜찮은가](https://www.youtube.com/watch?v=RP_f5dMoHFc) _<출처: 네이버 D2 유튜브>_

----

#### 레퍼런스
- https://williamdurand.fr/2014/02/14/please-do-not-patch-like-an-idiot/
- https://restfulapi.net/http-methods/

----