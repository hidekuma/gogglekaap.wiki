
## 기초 마무리 : 정리
### 추가 설명
- [ ] 로그인 페이지에서 일부로 비밀번호 틀리고, 에러 리스트 봐보기
- [ ] restx 네임스페이스에 프리픽스가 `/api` 붙는 부분 추가 설명
- [ ] 하기 버그수정

----

### 버그수정
강의 진행 후에 발견된 버그내용입니다.

#### 1) [리팩토링: 플라스크 매크로와 폼에 MDL 디자인 적용 - /static/_mdlforms.html](https://github.com/hidekuma/gogglekaap/wiki/I.2.-%EB%A6%AC%ED%8C%A9%ED%86%A0%EB%A7%81:-%ED%94%8C%EB%9D%BC%EC%8A%A4%ED%81%AC-%EB%A7%A4%ED%81%AC%EB%A1%9C%EC%99%80-%ED%8F%BC%EC%97%90-MDL-%EB%94%94%EC%9E%90%EC%9D%B8-%EC%A0%81%EC%9A%A9)
- style 적용을 실수한 부분을 수정진행

##### AS-IS
```html
<div width="100%" ...
```
![스크린샷 2021-04-11 오후 7 47 43](https://user-images.githubusercontent.com/35549955/114301227-e805d880-9afe-11eb-8c3f-94e83e4d0562.png)
##### TO-BE
```html
<div style="width: 100%;" ...
```
![스크린샷 2021-04-11 오후 7 47 50](https://user-images.githubusercontent.com/35549955/114301228-e9370580-9afe-11eb-820a-5b6cde09c811.png)

----

### Flask 기초
 - Flask 템플릿 엔진을 통한 로그인, 로그아웃, 회원가입 정적페이지 작성완료

### 학습한 Flask 기술 스택
    - Flask
        - Application factories
        - Application context
        - Authentication
        - Blueprint
        - Configs
        - Debugging
        - Router
        - Request Hooking
        - Request context
        - Staging
        - Session
        - Serving static files
        - Template engine & rendering
        - Test Client
    - Flask-WTF
        - CSRF
    - Flask-restx
        - RESTful API
    - Flask-SQLAlchemy
        - ORM
    - Flask-Migrate
        - Database Migration
    - Flask unittest & TDD
        - pytest

### Flask 프로젝트: 기초에서 이어지는 Goggle Kaap 프로젝트 (구글 킵 클론코딩)
    - 기초에서 만든 기능을 토대로 Google Keep 클론코딩을 진행합니다.
        - 메모 추가, 수정, 삭제, 편집, 복구
        - 메모 이미지 삽입 기능
        - 메모 라벨링 기능
        - 메모 페이지네이션
        - 메모 검색
        - 각 기능 API 작성
        - API 문서 자동화
        - 데이터베이스 마이그레이션
    - 기초와는 다르게 동적인 페이지를 작성합니다.

----