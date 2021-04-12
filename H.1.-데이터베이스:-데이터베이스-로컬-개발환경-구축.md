## 데이터베이스 로컬 개발환경 구축
컴퓨터가 재기동 되거나 할 경우, 도커를 다시 run해줘야 할수도있습니다.

#### TODO
- [x] 도커설치
  - docker
    - [docker for mac](https://docs.docker.com/docker-for-mac/install/)
    - [docker for window](https://docs.docker.com/docker-for-windows/install/)
  - [docker-compose](https://docs.docker.com/compose/install/)
- [ ] 도커로 mysql 세팅

----

#### MySQL with Docker
[도커란?](https://github.com/hidekuma/gogglekaap/wiki/~K.1.-%EB%8F%84%EC%BB%A4%EB%9D%BC%EC%9D%B4%EC%A7%95:-%EB%8F%84%EC%BB%A4%EC%97%90-%EB%8C%80%ED%95%B4%EC%84%9C)
##### 1) 그냥 mysql 5.7로 런해보기
```bash
docker run --rm --name testdb mysql:5.7
...
[ERROR] [Entrypoint]: Database is uninitialized and password option is not specified
You need to specify one of MYSQL_ROOT_PASSWORD, MYSQL_ALLOW_EMPTY_PASSWORD and MYSQL_RANDOM_ROOT_PASSWORD
```
`MYSQL_ROOT_PASSWORD` 등을 설정하라고 나옵니다.

##### 2) 패스워드 설정과 함께 mysql 5.7로 런해보기
```bash
docker run --rm -d --name testdb -e MYSQL_ROOT_PASSWORD=password mysql:5.7
docker exec -it testdb bash
...
root@xxxx: mysql -u root -p 
Enter password: [패스워드입력]

Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 2
Server version: 5.7.33 MySQL Community Server (GPL)

Copyright (c) 2000, 2021, Oracle and/or its affiliates.

...

mysql>
```
##### 3) 러닝된 MySQL 컨테이너 포트 확인해보기
```bash
docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                    NAMES
2a283ba1c349        mysql:5.7           "docker-entrypoint.s…"   5 minutes ago       Up 5 minutes        3306/tcp, 33060/tcp      testdb
```
`3306`포트가 외부에 오픈되어있지 않습니다.

##### 4) 3306포트 열어주기
```bash
docker stop testdb # 만약에 --rm 옵션을 빠트리셨다면, docker rm -f testdb
docker run --rm -d --name testdb -p 3306:3306 -e MYSQL_ROOT_PASSWORD=password mysql:5.7
docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                  PORTS                               NAMES
c2346a7e9cc6        mysql:5.7           "docker-entrypoint.s…"   1 second ago        Up Less than a second   0.0.0.0:3306->3306/tcp, 33060/tcp   testdb
```

##### 5) 접속하여 데이터베이스 확인 및 생성
```bash
docker exec -it testdb mysql -u root -p
Enter password: [패스워드입력]
...

mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
4 rows in set (0.00 sec)
mysql> create database gogglekaap;
```

##### 6) 혹은, 컨테이너 생성 시 부터 데이터베이스 생성하기
```bash
docker stop testdb
docker run --rm -d --name testdb -p 3306:3306 -e MYSQL_ROOT_PASSWORD=password -e MYSQL_DATABASE=gogglekaap mysql:5.7
docker exec -it testdb mysql -u root -p
Enter password: [패스워드입력]
...

mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| gogglekaap         |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
5 rows in set (0.00 sec)

mysql> select * from information_schema.SCHEMATA;
+--------------+--------------------+----------------------------+------------------------+----------+
| CATALOG_NAME | SCHEMA_NAME        | DEFAULT_CHARACTER_SET_NAME | DEFAULT_COLLATION_NAME | SQL_PATH |
+--------------+--------------------+----------------------------+------------------------+----------+
| def          | information_schema | utf8                       | utf8_general_ci        | NULL     |
| def          | gogglekaap         | latin1                     | latin1_swedish_ci      | NULL     |
| def          | mysql              | latin1                     | latin1_swedish_ci      | NULL     |
| def          | performance_schema | utf8                       | utf8_general_ci        | NULL     |
| def          | sys                | utf8                       | utf8_general_ci        | NULL     |
+--------------+--------------------+----------------------------+------------------------+----------+
```

----
#### MySQL에서 한국어 입력 가능하게 하기
```bash
mysql> select * from information_schema.SCHEMATA;
mysql> show full columns from '테이블명';
mysql> alter table '테이블명' convert to character set utf8;
```

----

#### 최종 커맨드
```bash
docker run --rm -d --name testdb \
-p 3306:3306 \
-e MYSQL_DATABASE=gogglekaap \
-e MYSQL_ROOT_PASSWORD=password \
mysql:5.7 \
--character-set-server=utf8 \
--collation-server=utf8_general_ci
```

##### 해석
```bash
docker run --rm -d --name testdb \ # 도커를 실행(run)할건데 컨테이너 정지 시, 컨테이너를 삭제(--rm)하고 백그라운드(-d)로 띄우고 컨테이너명(--name)은 testdb이다.
-p 3306:3306 \ # 포트는 3306을 사용할 것이고, 외부에 3306 포트로 오픈할것이다.
-e MYSQL_DATABASE=gogglekaap \ # 기본적으로 googlekaap이라는 MySQL 데이터베이스를 생성할 것이고,
-e MYSQL_ROOT_PASSWORD=password \ # root 유저의 패스워드는 password로 설정하고,
mysql:5.7 \ # MySQL 5.7버전을 이용할 것이다.
--character-set-server=utf8 \ # 한국어 지원을 위해 utf-8설정을 진행한다.
--collation-server=utf8_general_ci
```

----