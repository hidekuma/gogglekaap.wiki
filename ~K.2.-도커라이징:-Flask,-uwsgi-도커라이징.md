## Flask, uwsgi 도커라이징

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/2.32.0...2.33.0

#### TODO
- [ ] Flask 도커라이징
- [ ] uwsgi 도커라이징

----

### build
```bash
docker build -t gktest .
```

### gunicorn
```bash
docker run --rm -it -d --name gktest -p 8080:8080 gktest
```


----

#### 레퍼런스
- https://docs.gunicorn.org/en/latest/run.html
- https://uwsgi-docs.readthedocs.io/en/latest/WSGIquickstart.html

----