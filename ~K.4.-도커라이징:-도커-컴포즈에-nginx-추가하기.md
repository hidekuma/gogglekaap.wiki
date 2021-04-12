## 도커 컴포즈에 nginx 추가하기

#### 소스버전
- https://github.com/hidekuma/gogglekaap/compare/2.34.0...2.35.0

#### TODO
- [ ] nginx 추가
  - [설정](https://docs.gunicorn.org/en/latest/deploy.html?highlight=nginx#nginx-configuration)
- [ ] 소켓 통신으로 전환
----

### copy nginx.conf
```bash
docker cp gk-nginx:/etc/nginx/conf.d/default.conf ./etc/nginx     
```

----