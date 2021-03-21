## Flask WTF을 이용한 CSRF 공격 조치

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/1.6.0...1.7.0

#### TODO
- [ ] flask csrf 설치
- [ ] flask config 시큐리티 설정
- [ ] flask csrf 정의
- [ ] csrf_token 노출 시켜보기
- [ ] flask form 만들기
- [ ] login.html
- [ ] register.html

----

#### CSRF란
CSRF (Cross Site Request Forgery)
사이트간 요청 위조
웹 애플리케이션 취약점 중 하나로 사용자가 자신의 의지와 무관하게 공격자가 의도한 행동을 하여 특정 웹페이지를 보안에 취약하게 한다거나, 수정, 삭제, 등록 등의 작업을 하게 만드는 공격방법을 의미합니다.

----

#### 레퍼런스
- https://flask-wtf.readthedocs.io/en/stable/csrf.html#javascript-requests
- https://wtforms.readthedocs.io/en/2.3.x/
- https://flask.palletsprojects.com/en/1.1.x/patterns/wtforms/

----