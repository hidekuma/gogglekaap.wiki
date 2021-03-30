## 메모 라벨 모델 관계맺기, DB 마이그레이션

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/2.28.0...2.29.0

#### TODO
- [ ] 다대다 테이블 이해하기
- [ ] 메모, 라벨 테이블 관계맺기
- [ ] 더미데이터 생성 및 테이블 상태보기
  - ```bash
show create table memos_labels;
```
- [ ] flask shell

----

#### ERD
##### AS-IS
![labell](https://user-images.githubusercontent.com/35549955/112934173-27761180-915c-11eb-85b6-f6104c202695.png)

##### TO-BE
![labelmemo](https://user-images.githubusercontent.com/35549955/112934816-88eab000-915d-11eb-8e9c-d6d47a3a4502.png)

- [ ] 기본키를 구성하는 컬럼이 복수일 수는 있어도 기본키가 복수일 수는 없다

#### 설명
```python
    labels = db.relationship(
        'Label', # 라벨과의 연관성을 가져라
        secondary=memos_labels, # 다대다 관계 테이블을 참조하라
        backref=db.backref('memos') # Label객체에서도 memos객체 접근하도록 처리하라
    )

```
----