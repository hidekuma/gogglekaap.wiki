## 플라스크 플래싱으로 폼 유효성 검사 결과 노출
가장 빠르게 에러를 프런트에 노출시킬수있는 방법

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/1.9.1...1.10.0

#### TODO
- [ ] [플래싱이란?](https://flask.palletsprojects.com/en/1.1.x/patterns/flashing/)
- [ ] Flask wtf form 에러를 flask flash로 전환처리
  - Flask wtf 에러 외에 에러와 통합할 필요성이 있기 때문(유저검증이나 패스워드 검증과 같은)
- [ ] _errors.html 작성
- [ ] include template
- [ ] form.errors는 삭제처리
----

#### 레퍼런스
- https://flask.palletsprojects.com/en/1.1.x/patterns/flashing/

----