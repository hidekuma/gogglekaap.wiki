## 정적파일 추가 및 디버그 환경 캐시제거

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/1.5.3...1.6.0

#### TODO
- [ ] style.css 파일생성
  - [ ] 연결
  - [ ] flask routes
- [ ] 정적파일 기본 캐시에 관해 (크롬 개발자 도구)
- [ ] flask config 수정 - 디버그 환경
  - [ ] SEND_FILE_MAX_AGE_DEFAULT - 디버깅 모드에서 캐시 제거 
  - [ ] TEMPLATES_AUTO_RELOAD - 템플릿 리로드
- [ ] url_for를 통한 정적파일 서빙

----

#### 레퍼런스
- https://flask.palletsprojects.com/en/1.1.x/config/#SEND_FILE_MAX_AGE_DEFAULT

----