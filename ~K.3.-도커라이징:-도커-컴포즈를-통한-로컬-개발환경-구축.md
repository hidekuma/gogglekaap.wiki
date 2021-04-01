## 도커 컴포즈를 통한 로컬 개발환경 구축

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/2.33.0...2.34.0

#### TODO
- [ ] docker-compose.yml
- [ ] .env 파일 작성
----


### build and run
```bash
docker-compose up --build -d
```

### down
```bash
docker-compose down
```

### check
```bash
docker ps -a

docker logs -tf gk-web
```
----

dkrp -f uwsgi.docker-compose.yml up --build -d      
dkrp -f uwsgi.docker-compose.yml down 