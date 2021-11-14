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

# 엑셀 파일 만들기

## 사용하는 라이브러리
- openpyxl
- pandas

## 코드 예시
```python
import pandas as pd
from typing import List, Dict, Any

def make_report(data: List[Dict[str, Any]], report_path:str) -> str:
    key_eng2kor = {
        "category": "카테고리",
        "q": "질문",
        "a": "답변",
        "level": "위험도"
    }

    df = pd.DataFrame.from_dict(data) # dict 리스트를 DataFrame으로 만들기
    df.rename(columns = key_eng2kor, inplace=True) # column 명 변경 후 기존 데이터프레임에 적용하기(inplace)

    df.to_excel(report_path, index=False) # index=False를 하지않으면 옆에 0,1,2.. 인덱스가 생김
```

# Dictionary Key 이름 바꾸기
```python
Dict[new_name] = Dict.pop(old_name)
```

# python에서 hash값 얻기
```python
from hashlib import sha512
print(sha512(str_val.encode('utf-8')).hexdigest())
```

# Timezone에 맞는 현재 시간 얻기
포맷스트링 참고

https://docs.python.org/3/library/datetime.html#strftime-strptime-behavior
```python
from datetime import datetime
import pytz

tz_KR = pytz.timezone("Asia/Seoul")
cur_kr_time = datetime.now(tz_KR).strftime("%y%m%d-%H%M%S")
```

# 엑셀 행 크기 자동 조절하기
한글의 크기가 제대로 처리되지 않는 것 같아서 2배로 하였지만

영어만 있는 데이터라면 *2를 빼는 것이 더 확실
```python
    writer = pd.ExcelWriter(report_path + cur_kr_time + EXT)

    df.to_excel(writer, sheet_name='분석 결과', index=False)
    
    for col in df:
        col_width = max(df[col].astype(str).map(len).max(), len(col))
        col_idx = df.columns.get_loc(col)
        writer.sheets['분석 결과'].set_column(col_idx, col_idx, col_width * 2)
    
    writer.save()
```