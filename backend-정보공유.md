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

