## 메모 추가 API 프런트 반영

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/2.8.0...2.9.0

#### TODO
- [ ] 메모 추가 API 프런트 반영

----


#### 레퍼런스
- https://masonry.desandro.com/methods.html#prepended
- https://masonry.desandro.com/methods.html#layout-masonry
- processData
  - data 파라미터로 전달된 데이터를 jQuery 내부적으로 query string화
  - 파일 전송의 경우 해당 작업은 불필요함 따라서, processData: false 처리
- contentType
  - default 값 "application/x-www-form-urlencoded; charset=UTF-8"으로, multipart/form-data (enctype) 처리 위해선 false 처리

----