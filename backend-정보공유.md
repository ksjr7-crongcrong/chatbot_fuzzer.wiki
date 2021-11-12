# gunicorn
## 기본 실행 옵션
```bash
gunicorn file_name:flask_app_name
```
## async worker 옵션 선택 방법
https://stackoverflow.com/questions/35837786/how-to-run-flask-with-gunicorn-in-multithreaded-mode
```bash
gunicorn -k gevent
```
## port bind 방법
https://stackoverflow.com/questions/16225872/getting-gunicorn-to-run-on-port-80
```bash
gunicorn -b 0.0.0.0:80
```
## HTTPS 인증서 추가 방법
https://stackoverflow.com/questions/7406805/running-gunicorn-on-https
```bash
gunicorn --certfile=fullchain.pem --keyfile=privkey.pem
```

# Let's Encrypt DNS 인증 방식을 사용할 때 주의 사항
subdomain에 대해 받을 때는 `_acme-challenge.subdomain` 이렇게 TXT Record 이름을 설정해주어야 한다!!!!!!!!!!!!!
ttl 1분 설정하면 곧 온다
RECORD 설정이 잘 되어있는지 아래 링크로 들어가 확인 가능하다.
https://toolbox.googleapps.com/apps/dig/

# flask standalone 일 때 ssl 인증서 추가 방법
https://bits.mdminhazulhaque.io/python/run-flask-app-with-let%27s-encrypt-ssl-certificate.html
```python
app.run(host=${host}, port=${port}, ssl_context=(fullchain.pem, privkey.pem))
```

