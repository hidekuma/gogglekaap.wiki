## RESTful이란?
Representational State Transfer의 약자입니다.

### REST의 구성요소
포인트는, URL을 통해 <U>자원</U>을 <U>표현</U>하고 접근 자원에 대한 <U>행위</U>를 METHOD로 구분한다는 점입니다.
- 자원
- 행위
- 표현

---- 

### 자원의 표현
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

### 메서드 별 역할
|METHOD|Role|
|-|-|
|GET|리소스 조회|
|POST|리소스 생성|
|PUT|리소스 교체|
|PATCH|리소스 부분교체|
|DELETE|리소스 삭제|

#### PATCH와 PUT의 차이
예를 들어, 아래와 같은 자원이 있고, user_id 값만 변경을 하고 싶을경우
```json
{
    "user_id": "hidekuma",
    "user_name": "히데쿠마"
}
```
아래와 같이 데이터를 PUT 메서드 통해 호출 시
```json
{
    "user_id": "new_user_id"
}
```
같이 전달하지 않은 값은 제거됩니다. 해당 예시에선 user_name이 초기화 되었습니다.
<br/>PATCH 메서드를 사용하면 user_id만 변경하여, 원하는 결과를 얻을 수 있습니다.
```json
{
    "user_id": "hidekuma",
    "user_name": null
}
```

----
### 추가예시
#### 계층관계 표현
```
http://test.com/api/backends/languages/pythons
```

#### 대문자와 밑줄(_)은 사용하지 않고, 확장자는 URI에서 제거한다. 가독성을 위한 하이픈(-)은 사용가능.
```
http://test.com/API/Backends/Languages (x)
http://test.com/api/backend_developers/1 (x)
http://test.com/api/backend-developers/1 (0) 
http://test.com/api/backenddevelopers/1 (0) 
```

이 외에도 RESTful 한 API를 만들기 위해선 너무나 많은 시간과 노력이 필요합니다.
흔히 우리가 말하고 있는 REST한 API들은 알고보면 REST하지 않기도 합니다.
어느정도 수준을 맞추면 REST하다고 우리가 말할 뿐이고, Roy fielding이 이것을 매우 싫어합니다.

----

#### 도움이 될만한 영상
- [네이버 D2: 그런 REST API로 괜찮은가](https://www.youtube.com/watch?v=RP_f5dMoHFc) _<출처: 네이버 D2 유튜브>_