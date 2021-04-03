## 플라스크 메서드 처리와 리퀘스트 컨텍스트

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/1.3.0...1.4.0

#### TODO
- [ ] [HTTP](https://developer.mozilla.org/ko/docs/Web/HTTP)
  - [ ] [HTTP 메서드](https://developer.mozilla.org/ko/docs/Web/HTTP/Methods)
    - [ ] [HTTP 설명 보조](https://github.com/hidekuma/gogglekaap/wiki/G.1.-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84:-%EC%84%B8%EC%85%98%EC%9D%B4%EB%9E%80%3F)
    - [ ] [메서드 설명 보조](https://github.com/hidekuma/gogglekaap/wiki/J.1.--Restful-API:-RESTful%EC%9D%98-%EB%8C%80%ED%91%9C%EC%A0%81%EC%9D%B8-%ED%8A%B9%EC%A7%95-%ED%9B%91%EC%96%B4%EB%B3%B4%EA%B8%B0)
- [ ] POST, form데이터조회
- [ ] GET, 쿼리파라미터 조회
- [ ] JSON 데이터조회
----

#### 리퀘스트 컨텍스트

같은 엔드포인트의 HTTP 리퀘스트더라도 METHOD가 다르거나, 같이 넘어온 페이로드에 따라 서버의 응답값이 바뀌어야한다.
<br/>즉, 서버사이드에서 리퀘스트에 대한 데이터를 접근하고 구분할수 있어야한다.

```python
from flask import request, session
```
주요한 리퀘스트 컨텍스트에는 `request`, `session`이 있다.
클라이언트에 의해 인입된 HTTP 리퀘스트 컨텐츠를 상기 컨텍스트를 통해 손쉽게 접근할 수 있다.

----

#### 레퍼런스
- https://flask.palletsprojects.com/en/1.1.x/quickstart/#accessing-request-data
- https://flask.palletsprojects.com/en/1.1.x/api/#flask.Request
----