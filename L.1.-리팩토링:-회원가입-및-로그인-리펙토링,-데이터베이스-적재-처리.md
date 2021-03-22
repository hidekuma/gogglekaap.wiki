## 회원가입 및 로그인 리펙토링, 데이터베이스 적재 처리

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/1.14.0...1.15.1
----
- https://github.com/hidekuma/gogglekaap/compare/1.14.0...1.15.0
  - 메모리 기반 -> 데이터베이스 기반
- https://github.com/hidekuma/gogglekaap/compare/1.15.0...1.15.1
  - g 컨텍스트 이용하기 (db, user)

#### TODO
- [ ] 모델 classmethod 생성 (유저 아이디 기반 조회쿼리)
- [ ] 메모리 기반 로그인에서 데이터베이스 기반 로그인으로 변경
- [ ] 리퀘스트 훅을 통해 유저 세션 g 컨텍스트에 담기
- [ ] 리퀘스트 훅을 통해 디비 세션 g 컨텍스트에 담기
- [ ] before_request와 before_app_request의 차이 (로그 찍어보기)
- [ ] index.html에 g.user 노출해보기

----