## pytest fixture를 통한 테스트 환경 구축

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/1.21.0...1.22.0

#### TODO
- [ ] pytest, pytest-watch 설치
  - [ ] requirements.txt 반영
- [ ] pytest의 항목 테스트 항목 선별기준
- [ ] 테스트 스테이지 config 작성
  - [ ] `.gitignore`에 `*.db` 추가된것 확인 (형상관리 하지 않음)
- [ ] 학습용 test_route.py 작성

---- 

#### 플라스크 테스트 예시
- https://flask.palletsprojects.com/en/1.1.x/testing

#### 테스트 항목 선별기준
- `test_*.py`
- `def test_*()`
등등 ..

#### 커맨드
```bash
pytest -sv
```
----

#### 레퍼런스
- https://docs.python.org/ko/3/library/tempfile.html
  - 이렇게 테스트 db자체를 tempfile로 만들어도 된다.
- https://docs.pytest.org/en/stable/contents.html
- https://docs.pytest.org/en/stable/reference.html#pytest-fixture

----


