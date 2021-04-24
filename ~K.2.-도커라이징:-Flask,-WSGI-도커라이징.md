## Flask, WSGI 도커라이징

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/2.32.0...2.33.0

#### TODO
- [ ] .dockerignore
- [ ] Flask 도커라이징
- [ ] WSGI 도커라이징

----

### build
```bash
docker build -t gktest .
```

### gunicorn
```bash
docker run --rm -it -d --name gktest -p 8080:8080 gktest
```

### check
```bash
docker ps -a

docker logs -tf gktest
```

----

#### 레퍼런스
- https://docs.gunicorn.org/en/latest/run.html
- https://uwsgi-docs.readthedocs.io/en/latest/WSGIquickstart.html
- https://docs.docker.com/engine/reference/builder/

----