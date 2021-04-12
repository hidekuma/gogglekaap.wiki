## EC2 소스와 데이터베이스 설정 하고 배포하기

도커컴포즈 오버라이드 분기

#### TODO
- [ ] `git clone https://github.com/hidekuma/gogglekaap.git`
- [ ] `.env` 파일 작성
- [ ] `docker-compose up -d`

```bash
git clone https://github.com/hidekuma/gogglekaap.git
cd gogglekaap
vi .env # 
# FLASK_ENV=production
# SQLALCHEMY_DATABASE_URI='mysql+pymysql://root:password@{endpoint}/gogglekaap?charset=utf8'
docker-compose up -d --build
```

----