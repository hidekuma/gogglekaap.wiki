## 메모 이미지 추가 API 작성 및 컬럼 추가, DB 마이그레이션

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/2.15.0...2.16.0

#### TODO
- [ ] .gitignore
  -  유저 이미지 파일 추가
- [ ] 플라스크 컨픽 추가
  - 유저 이미지 파일 경로 정의
- [ ] 메모 모델에 이미지 필드 추가
  - [ ] 마이그레이션
  - [ ] 파일확장자 검증
  - [ ] 랜덤 디렉토리 파일 적재 로직 개발
- [ ] 테스트케이스 해결
- [ ] API 문서에서 확인

----

#### ERD
![linkdedimgrealll](https://user-images.githubusercontent.com/35549955/112934519-ef230300-915c-11eb-8fd5-926173463077.png)



----
#### 레퍼런스
- https://flask.palletsprojects.com/en/1.1.x/patterns/fileuploads/#a-gentle-introduction

----