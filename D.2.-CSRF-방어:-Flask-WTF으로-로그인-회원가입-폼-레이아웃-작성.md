## Flask WTF으로 로그인 회원가입 폼 레이아웃 작성

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/1.7.0...1.8.0

#### TODO
- [ ] 로그인, 회원가입 auth_form 상세 작성
  - [ ] 패스워드 확인 비교
- [ ] 폼 전송 후 데이터 노출
  - form.validate_on_submit()을 통한 메서드별 화면분기
  - [ ] 로그인 인입 데이터 노출해보기
  - [ ] 회원가입 인입 데이터 노출해보기
- [ ] 각 함수의 내부 TODO 작성하기
- [ ] login.html, register.html 폼 필드 뷰로 재현하기
- [ ] form.errors 확인해보기

----

#### 레퍼런스
- https://wtforms.readthedocs.io/en/2.3.x/
- https://wtforms.readthedocs.io/en/2.3.x/fields/#field-definitions
- https://flask.palletsprojects.com/en/1.1.x/patterns/wtforms/

----