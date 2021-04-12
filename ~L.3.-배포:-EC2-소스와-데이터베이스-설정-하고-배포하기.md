## EC2 소스와 데이터베이스 설정 하고 배포하기

도커컴포즈 오버라이드 분기

#### TODO
- [ ] 도커 오버라이드 작성
  - [ ] 3306 포트 제거
  - [ ] 8080 포트 제거
  - [ ] depends_on - gk-db 제거
- [ ] EC2 접속
  - [ ] git clone
  - [ ] .env 파일 작성
  - [ ] 도커 기동

```bash
git clone https://github.com/hidekuma/gogglekaap.git
cd gogglekaap
vi .env
# FLASK_ENV=production
# SQLALCHEMY_DATABASE_URI='mysql+pymysql://root:password@{endpoint}/gogglekaap?charset=utf8'
docker-compose up -d --build
```

----