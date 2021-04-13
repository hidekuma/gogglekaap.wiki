## 환경별 Flask config 설정 분리 및 정리

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/1.20.0...1.21.0

#### TODO
- [ ] 관리되지않는 config 파일 스테이지 별로 관리하기

----

#### Flask 앱에 컨픽정의 예시
```python
app.config.from_object(config)
```

----

#### 레퍼런스
- https://flask.palletsprojects.com/en/1.1.x/config/

----