# Overview
Flask Framework에 대한 정보를 공유합니다.

## 사용자가 선택한 리스트 받기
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