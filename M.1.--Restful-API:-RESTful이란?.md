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
GET http://test.com/api/memos/view/1 (X)
```

- 메모 데이터를 생성할 경우
```
POST http://test.com/api/memos (O)
POST http://test.com/api/memos/insert (X)
```

|METHOD|Role|
|-|-|
|GET| 리소스 조회|
|GET| 리소스 조회|
|GET| 리소스 조회|

GET, POST, PUT, DELETE + PATCH


RESTful에서 강조하는 몇 가지 포인트를 활용하여, 이 후에 만들 API에 부분적으로 적용해볼예정입니다.




----

#### 도움이 될만한 영상
- [네이버 D2: 그런 REST API로 괜찮은가](https://www.youtube.com/watch?v=RP_f5dMoHFc) _<출처: 네이버 D2 유튜브>_