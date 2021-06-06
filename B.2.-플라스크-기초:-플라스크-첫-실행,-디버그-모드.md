## 플라스크 첫 실행, 디버그 모드

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/0.0.0...1.0.0

```bash
 * Environment: production
   WARNING: This is a development server. Do not use it in a production deployment.
   Use a production WSGI server instead.
 * Debug mode: off
```

#### 플라스크 버전
Flask 1.1.2 버전으로 강의진행을 하였습니다. Flask 2.x가 릴리즈 됨에따라, 강의 진행시에 하기 커맨드로 설치해주세요.
```bash
pip install flask==1.1.2
```

#### TODO
- [ ] gitignore 세팅
  - https://www.toptal.com/developers/gitignore
  - `python`, `macos`, `window`, `flask`, `vscode`
  - etc..
    - `*.db`: sqlite 
- [ ] 가상환경설치
  - [ ] vscode 인터프리터 설정 (커맨드 쉬프트 P)
- [ ] flask 설치 (1.1.2)
- [ ] 의존성 기록 (requirements.txt 작성)
  - [ ] requirements.txt 기반 삭제, 생성 시뮬
- [ ] [app.py 작성](https://flask.palletsprojects.com/en/1.1.x/quickstart/)
- [ ] flask run
  - `FLASK_APP=gogglekaap/app.py:app flask run`
  - [ ] 앱실행 (OS 별 문서확인)
  - [ ] FLASK_APP, FLASK_ENV 이해 
  - [ ] 디버깅 모드 / 프로덕션 모드 차이 이해
    - 에러발생화면
    - 오토리로드
- [ ] `__name__`
  - [ ] port, host, debug 인자
----

#### 레퍼런스

- https://flask.palletsprojects.com/en/1.1.x/quickstart/

----