## Flask 배포 스택
### flask run
```bash
$ FLASK_ENV=production flask run                                                                                                                       
 * Serving Flask app "gogglekaap"
 * Environment: production
   WARNING: This is a development server. Do not use it in a production deployment.
   Use a production WSGI server instead.
 * Debug mode: off
```
>  Do not use it in a production deployment.
   Use a production WSGI server instead.
>> 실 환경에는, WSGI 서버를 사용하라..!

즉, `flask run' 커맨드는 우리가 지금처럼 개발 및 디버깅을 용이하게 하기 위한, Framework에서 지원하는 소형 웹서버입니다.

## wsgi
Web Server Gateway Interface의 약자

 WSGI는 python application(python script)이 Web Server와 통신하기 위한 표준 Interface이며 Python Framework입니다

외부 공격등에 취약하고, https 처리가 불가능하며, 엔진엑스가 할 수 있는 일들을 할 수 있으나 성능이 부족하여 앞단에 nginx를 붙인다.
DDos 공격방지, static file전송 효율성등때문이라고 합니다. 그리고 gunicorn document에서도 말하고 있는 nginx buffering기능때문입니다
https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/

client - nginx - app servers

이 구조에서 client에 response를 전송하는데 nginx buffer가 없고 클라이언트가 response 패킷을 천천히 받으면 그 영향이 app server한테까지 끼쳐서 그 process는 블락이되어 다른 패킷을 처리 못하게 됩니다. 

하지만 nginx buffer가 있다면 nginx는 app server에게 response패킷을 모두 받을때까지 client에게 응답하지 않고 app server에게 다 받은후 client에게 응답을 보냅니다. 따라서 slow client를 만나더라도 app server는 블락이 되지않을 수 있는것이죠.

 