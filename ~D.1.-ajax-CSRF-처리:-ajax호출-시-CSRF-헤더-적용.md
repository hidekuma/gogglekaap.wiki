## ajax호출 시 CSRF 헤더 적용

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/2.11.0...2.12.0

#### TODO
- [ ] CSRF 헤더 적용
----

#### 참고) CSRF 특정 블루프린트에서 제거처리
```bash
csrf.exempt(api)
```
- 프로덕션 환경에서도, API 문서를 정상 테스트 처리해주기 위해선 IP ACL등을 정하는 듯 조치필요.
- 우리의 목적은 CSRF방지이므로, 제거안함

----

#### 레퍼런스
- https://flask-wtf.readthedocs.io/en/stable/csrf.html#javascript-requests
----