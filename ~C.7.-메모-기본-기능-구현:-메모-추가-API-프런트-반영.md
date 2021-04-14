## 메모 추가 API 프런트 반영

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/2.8.0...2.9.0

#### TODO
- [ ] 메모 추가 API 프런트 반영
- [ ] ajax 옵션 (추후 이미지 업로드를 위해서 미리 추가해둠)
  - processData: false
    - data 파라미터로 전달된 데이터를 jQuery 내부적으로 query string 처리
    - 파일 전송의 경우 해당 작업은 불필요하므로 off
  - contentType: false
    - default 값 "application/x-www-form-urlencoded; charset=UTF-8" 이므로, multipart/form-data (enctype) 처리 위해선 false 처리


----


#### 레퍼런스
- https://masonry.desandro.com/methods.html#prepended
- https://masonry.desandro.com/methods.html#layout-masonry

----