##  테스트 케이스 세션적용과 스콥정의 및  ini 설정

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/2.1.0...2.2.0

#### TODO
- [ ] ptw
- [ ] pytest.ini
```
# 2.2.0 버전파일에 오타존재
[pytest]
addopts = -sv
```
- [ ] 테스트 클라이언트에 세션입히기
  - [ ] fixture - session scope
- [ ] 테스트 완료 후, 불필요 sqlite 디비파일 삭제

----

#### 레퍼런스
- https://flask.palletsprojects.com/en/1.1.x/testing/#accessing-and-modifying-sessions

----