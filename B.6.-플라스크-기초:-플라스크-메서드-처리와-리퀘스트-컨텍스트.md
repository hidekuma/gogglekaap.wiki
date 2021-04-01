## 플라스크 메서드 처리와 리퀘스트 컨텍스트

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/1.3.0...1.4.0

#### TODO
- [ ] [HTTP 리퀘스트](https://developer.mozilla.org/ko/docs/Web/HTTP/Methods)
- [ ] POST, form데이터조회
- [ ] GET, 쿼리파라미터 조회
- [ ] JSON 데이터조회
----

#### 리퀘스트 컨텍스트
```python
from flask import request, session
```
주요한 리퀘스트 컨텍스트에는 `request`, `session`이 있다.
클라이언트에 의해 인입된 HTTP 리퀘스트 컨텐츠를 상기 컨텍스트를 통해 손쉽게 접근할 수 있다.

----

#### 레퍼런스
- https://flask.palletsprojects.com/en/1.1.x/quickstart/#accessing-request-data
- https://flask.palletsprojects.com/en/1.1.x/api/#flask.Request
- https://httpie.io/docs
----