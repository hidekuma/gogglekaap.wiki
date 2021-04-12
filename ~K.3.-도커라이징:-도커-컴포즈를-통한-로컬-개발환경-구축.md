## 도커 컴포즈를 통한 로컬 개발환경 구축

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/2.33.0...2.34.0

#### TODO
- [ ] docker-compose.yml
- [ ] mysql 도커컴포즈에 적용 - [참고](https://github.com/hidekuma/gogglekaap/wiki/H.1.-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4:-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EB%A1%9C%EC%BB%AC-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95)
- [ ] .env 파일 작성
- [ ] etc/uwsgi.docker-entrypoint.sh
- [ ] 도커 컴포즈 
----

## gunicorn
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

## 참고
### gogglekaap/configs.py
이렇게도 적용할수 있음
```python
    @property
    def SQLALCHEMY_DATABASE_URI(self):
        db_env = os.environ.get('SQLALCHEMY_DATABASE_URI')
        if db_env:
            return db_env
        return self.SQLALCHEMY_DATABASE_URI

```

### 도커 컴포즈 파일명이 다를경우
```bash
docker-compose -f uwsgi.docker-compose.yml up --build -d      
docker-compose -f uwsgi.docker-compose.yml down 
```

----