## 데이터베이스 로컬 개발환경 구축

#### TODO
- [x] 도커설치
  - docker
    - [docker for mac](https://docs.docker.com/docker-for-mac/install/)
    - [docker for window](https://docs.docker.com/docker-for-windows/install/)
  - [docker-compose](https://docs.docker.com/compose/install/)
- [ ] 도커로 mysql 세팅

```bash
docker run --rm -d --name gk-db -p 3306:3306 -e MYSQL_DATABASE=gogglekaap -e MYSQL_ROOT_PASSWORD=password mysql:5.7 --character-set-server=utf8 --collation-server=utf8_general_ci
```