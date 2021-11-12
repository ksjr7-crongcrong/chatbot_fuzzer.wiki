# reduce 활용하기

https://www.daleseo.com/python-functools-reduce/

~ sum 대용으로 쓰려다가 비효율적이여서 sum으로 다시 복구했다. ~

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

# 한국어 가짜 개인정보 얻는 방법
Faker 라이브러리를 사용한다.
https://faker.readthedocs.io/en/master/locales/ko_KR.html#faker-providers-address
```python
from faker import Faker
fake = Faker('ko_KR')
fake.name()
```