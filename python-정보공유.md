# javascript에서 list comprehension 같은거 쓰기

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map

```javascript
count = [1,2,3,4]
count.map(x=>x*2) // [2,4,6,8]
```

# 누적값 계산 할 때 reduce 활용하기

https://www.daleseo.com/python-functools-reduce/

~우리 코드에선 sum이 더 잘 맞았을 것 같은데~

# async, await 활용하기

asyncio 모듈 이용하기, 코루틴이라고 따로 부르는 말이 있는 것 같다.

https://docs.python.org/ko/3/library/asyncio-task.html

# property 활용해서 getter, setter 구현하기

https://dojang.io/mod/page/view.php?id=2476

# post request 시 json body 넘겨주기
https://stackoverflow.com/questions/9733638/how-to-post-json-data-with-python-requests
```python
import requests as req
data = {"k":v}
resp = req.post(URL, json=data)
```