## 데이터베이스 로컬 개발환경 구축

#### TODO
- [x] 도커설치
  - docker
    - [docker for mac](https://docs.docker.com/docker-for-mac/install/)
    - [docker for window](https://docs.docker.com/docker-for-windows/install/)
  - [docker-compose](https://docs.docker.com/compose/install/)
- [ ] 도커로 mysql 세팅
- [ ] sqlite 세팅

#### MySQL with Docker
```bash
docker run --rm -d --name gk-db \ # 도커를 실행(run)할건데 컨테이너 정지 시, 컨테이너를 삭제(--rm)하고 백그라운드(-d)로 띄우고 컨테이너명(--name)은 gk-db이다.
-p 3306:3306 \ # 포트는 3306을 사용할 것이고, 외부에 3306 포트로 오픈할것이다.
-e MYSQL_DATABASE=gogglekaap \ # 기본적으로 googlekaap이라는 MySQL 데이터베이스를 생성할 것이고,
-e MYSQL_ROOT_PASSWORD=password \ # root 유저의 패스워드는 password로 설정하고,
mysql:5.7 \ # MySQL 5.7버전을 이용할 것이다.
--character-set-server=utf8 \ # 한국어 지원을 위해 utf-8설정을 진행한다.
--collation-server=utf8_general_ci
```

#### Sqlite
```bash
# sqlite cli
.header on # 헤더추가
.mode column # 컬럼형식으로 보기
pragma table_info('user') #테이블 정보보기
```

----