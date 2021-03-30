## RDBMS란?
관계형 데이터베이스(Relational Database Managaement System, RDBMS)의 약자
<br/>저번 시간에 띄운 MySQL 또한 RDBMS이다.

#### TODO
- [ ] 기본키 (=primary key)
- [ ] 외래키 (=foriegn key)

----

#### 엑셀을 상상해보자
| id | username | user_id | password |
|-|-|-|-|
|1|히데쿠마|hidekuma|123456|
|2|유저이름|helloworld|123456|

위와 같은 형태를 `table`이라고 합니다.
<br/>액셀과 마찬가지로, RDBMS에서도 `table`은 이렇게 `행:column`과 `열:row`을 가집니다.
```bash
mysql> use testdb;
Database changed

mysql> create table user(id int(11), username varchar(20));
Query OK, 0 rows affected (0.03 sec)

mysql> insert into user values(1, 'tester');
Query OK, 1 row affected (0.01 sec)

mysql> select * from user;
+------+----------+
| id   | username |
+------+----------+
|    1 | tester   |
+------+----------+
1 row in set (0.00 sec)
```

유저 테이블의 id를 이용하여 memo 테이블을 만들어보자

```bash
mysql> create table memo(id int(11), user_id int(11), content varchar(100));
Query OK, 0 rows affected (0.04 sec)

mysql> insert into memo(id, user_id, content) values(1,1,'test');
Query OK, 1 row affected (0.01 sec)

mysql> select * from memo;
+------+---------+---------+
| id   | user_id | content |
+------+---------+---------+
|    1 |       1 | test    |
+------+---------+---------+
1 row in set (0.00 sec)
```

두 개의 테이블을 만들었고, memo.user_id가 user.id 를 의미한다고 상상을 해볼게요.
<br/>하지만 두 테이블은 연관성이 실제론 없고, 각 기 다른 테이블일 뿐이죠.

그래서 우리는 두 테이블에 관계를 맺고, id 값을 고유화 해줘야합니다.
- [ ] 테이블 관계맺기
- [ ] id값을 고유화하기

테이블과 테이블을 관계를 맺을 때 사용하는 것이 외래키이고, 테이블의 id가 기본키에 적합합니다.
<br/>그리고 이렇게, 테이블과 테이블이 관계를 맺는 것이 RDBMS의 주요 특징입니다.

----

#### 관계성을 가지는 테이블 만들기
##### 유저테이블 기본키 반영
```bash
mysql> create table user(id int(11) not null auto_increment, username varchar(20) not null, primary key (id));
Query OK, 0 rows affected (0.03 sec)

mysql> show keys from user;
+-------+------------+----------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+
| Table | Non_unique | Key_name | Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment |
+-------+------------+----------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+
| user  |          0 | PRIMARY  |            1 | id          | A         |           0 |     NULL | NULL   |      | BTREE      |         |               |
+-------+------------+----------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+
1 row in set (0.00 sec)

mysql> describe user;
+----------+-------------+------+-----+---------+----------------+
| Field    | Type        | Null | Key | Default | Extra          |
+----------+-------------+------+-----+---------+----------------+
| id       | int(11)     | NO   | PRI | NULL    | auto_increment |
| username | varchar(20) | NO   |     | NULL    |                |
+----------+-------------+------+-----+---------+----------------+
2 rows in set (0.00 sec)
```
##### 메모테이블 기본키 반영 및 유저테이블 id와 외래키 관계 맺기
```bash
mysql> create table memo(id int(11) not null auto_increment, user_id int(11) not null, content varchar(20) not null, primary key(id), foreign key(user_id) references user(id));
Query OK, 0 rows affected (0.04 sec)

mysql> show keys from memo;
+-------+------------+----------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+
| Table | Non_unique | Key_name | Seq_in_index | Column_name | Collation | Cardinality | Sub_part | Packed | Null | Index_type | Comment | Index_comment |
+-------+------------+----------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+
| memo  |          0 | PRIMARY  |            1 | id          | A         |           0 |     NULL | NULL   |      | BTREE      |         |               |
| memo  |          1 | user_id  |            1 | user_id     | A         |           0 |     NULL | NULL   |      | BTREE      |         |               |
+-------+------------+----------+--------------+-------------+-----------+-------------+----------+--------+------+------------+---------+---------------+
2 rows in set (0.00 sec)

mysql> describe memo;
+---------+-------------+------+-----+---------+----------------+
| Field   | Type        | Null | Key | Default | Extra          |
+---------+-------------+------+-----+---------+----------------+
| id      | int(11)     | NO   | PRI | NULL    | auto_increment |
| user_id | int(11)     | NO   | MUL | NULL    |                |
| content | varchar(20) | NO   |     | NULL    |                |
+---------+-------------+------+-----+---------+----------------+
3 rows in set (0.00 sec)
```
- [ ] 오토인크리먼트 및 듀플리케이트 엔트리 장애 재현 (Duplicate entry '1' for key 'PRIMARY)
- [ ] 관계없는 엉뚱한 데이터 넣을 시, 제약 장애 재현(a foreign key constraint fails)

#### 도식화
![usermemo](https://user-images.githubusercontent.com/35549955/112932906-bdf50380-9159-11eb-8d3f-6ebd3b4538c7.png)

----

#### ACID
##### Atomicity(원자성)
- 트랜잭션은 실패할 거면 모두 실패하고, 성공하려면 모두 성공해야 합니다. (애매한 상태가 없어야 한다.)

##### Consistency(일관성)
- 트랜잭션 완료 이후, 데이터베이스의 데이터는 모두 일관되어야 합니다. (데이터 타입처럼)

##### Isolation(격리성)
-  각 트랜잭션은 분리되어있어야 합니다.

##### Durability(지속성)
- 트랜잭션이 성공하면, 영구적으로 보존되어야 합니다.

----

#### 레퍼런스
- https://www.w3schools.com/sql/sql_foreignkey.asp
- https://www.w3schools.com/sql/sql_autoincrement.asp

----
