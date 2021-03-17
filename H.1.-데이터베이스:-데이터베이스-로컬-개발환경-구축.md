## 데이터베이스 로컬 개발환경 구축

#### TODO
- [x] 도커설치
- [ ] 도커로 mysql 세팅
```bash
docker run --rm -d --name gk-db -p 3306:3306 -e MYSQL_DATABASE=gogglekaap -e MYSQL_ROOT_PASSWORD=password mysql:5.7 --character-set-server=utf8 --collation-server=utf8_general_ci
```