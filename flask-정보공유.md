Flask Framework에 대한 정보를 공유합니다.

# 사용자가 선택한 리스트 받기
```html
<form method="post" action="{{ url_for('test') }}">
  <p>Color</p>
    <label><input type="checkbox" name="color" value="blue"> Blue</label>
    <label><input type="checkbox" name="color" value="red"> Red</label>
  <p><input type="submit" value="Submit"> <input type="reset" value="Reset"></p>
</form>
```
```python
request.form.getlist("color")
```

# render_template으로 python에서 js로 list넘겨주기
hidden tag에 value로 전달하면 된다.
```python


# flask standalone 일 때 ssl 인증서 추가 방법
https://bits.mdminhazulhaque.io/python/run-flask-app-with-let%27s-encrypt-ssl-certificate.html
```python
app.run(host=${host}, port=${port}, ssl_context=(fullchain.pem, privkey.pem))
```
check_str = "|".join(check_list)
return render_template('auto_check.html', check_list=check_list, check_str=check_str)
```
```javascript
check_str = document.getElementById("checkToken").value;
check_list = check_str.split("|");
```

# 파일 다운로드 구현하기
```python
@app.route('/download')
def downloadFile ():
    return send_file(path, as_attachment=True)
```

# URL을 동적으로 할당하기
```python
'''
@app.route('/~~/<int:param>)
def func_name(param):
    pass
'''
url_for('func_name', param=param)
```

# 에러 페이지로 보내버리기
```
from flask import abort
if cond:
    abort(404)
```