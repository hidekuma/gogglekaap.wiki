## 라벨 모델생성과 API 연결, DB 마이그레이션

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/2.22.0...2.23.0

#### TODO
- [ ] 라벨 모델 생성
- [ ] 라벨 네임스페이스 생성
- [ ] 디비 마이그레이션
- [ ] content와 user_id를 이용한 유니크 생성
  - ```mysql> insert into label (content, user_id) values('test', 1);
ERROR 1062 (23000): Duplicate entry 'test-1' for key 'uk_content_user_id'
```
----

#### ERD
![labell](https://user-images.githubusercontent.com/35549955/112934173-27761180-915c-11eb-85b6-f6104c202695.png)


----