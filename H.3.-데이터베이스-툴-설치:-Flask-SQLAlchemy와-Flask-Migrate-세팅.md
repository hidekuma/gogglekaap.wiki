## Flask SQLAlchemy와 Flask Migrate 세팅

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/1.12.0...1.13.0

#### TODO
- [ ] flask config 설정
- [ ] pip install flask-migrate (flask-sqlalchemy는 내포되어있음)
- [ ] SQlAlchemy 설정
- [ ] Migrate 설정
- [ ] requirements.txt 반영
- [ ] flask db init, alembic_version 테이블 확인 (FLASK_APP설정 되어있어야합니다)
- [ ] migrations 폴더 확인
- [ ] flask db current, ModuleNotFoundError: No module named 'MySQLdb'
- [ ] pymysql 설치, 컨픽 설정
- [ ] requirements.txt 재반영

----

#### ORM이란?
ORM은 Object Relational Mapping 즉, 객체-관계 매핑의 줄임말이며,
<br/>객체 관계 매핑은 데이터베이스와 객체 지향 프로그래밍 언어 간의 호환되지 않는 데이터를 변환하는 프로그래밍 기법입니다.

![AqWiAibCpYn8p2jH2AWioSZFuof04l8FybLGpibCpoXnBqfDHPKB3lJX0idRwEhQWJXMRrjxtipTydh758MtKxUyQPdB1J4GeW2eqahXrOQvRpPjWKe30000](https://user-images.githubusercontent.com/35549955/111947741-63d4bc80-8b21-11eb-88b7-de49443bab7b.png)


----

#### 레퍼런스
- https://flask-sqlalchemy.palletsprojects.com/en/2.x/
- https://flask-migrate.readthedocs.io/en/latest/

----