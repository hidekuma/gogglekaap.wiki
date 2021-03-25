## ajax호출 시 CSRF 헤더 적용

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/2.11.0...2.12.0

#### TODO
- [ ] CSRF 헤더 적용
----

- 대외오픈용 X
- 인증은 세션기반
  - CSRF 제거

#### 레퍼런스
- https://flask-wtf.readthedocs.io/en/stable/csrf.html#javascript-requests
- csrf.exempt(api)
----