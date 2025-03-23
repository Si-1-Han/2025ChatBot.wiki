작성자 : 한시원

---

이번 주에는 네이버 주식 페이지 데이터 수집 실습을 해 보았다.

이 프로젝트의 목적인 챗봇을 만들기 위해서는 실제 웹페이지의 정보를 크롤링하는 작업이 필요하다.

---

## 

[네이버 주식 시세](https://finance.naver.com/sise/sise_quant.naver)

개발자 도구(F12)를 눌러서 창을 연 뒤, 빨간 하이라이트 부분을 눌러 최상위 주식 종목을 선택하면 다음과 같은 화면을 볼 수 있다.

![image](https://github.com/user-attachments/assets/535a0191-cc34-4304-a996-7e6d75c5dfce)
 
`<a href="/item/main.naver?code=252670" class="tltle">KODEX 200선물인버스2X</a>`

최상위 주식 종목은 a 태그로 링크가 연결되어 있고, class명은 "title"이다.

``` Python

import requests as req
from bs4 import BeautifulSoup as bs

headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/110.0.0.0 Safari/537.36"
}

res = req.get("http://finance.naver.com/sise/sise_quant.naver", headers=headers)
soup = bs(res.text, "lxml")

# soup 데이터에서 필요한 요소 검색하기
title = soup.select("a.tltle")

```

저번 주에 실습했듯이, .get과 soup.select 를 활용하면 텍스트 값을 읽어올 수 있다.

하지만, 해당 코드를 실행했을 때 오류가 발생한다면 

파이썬이 설치되어 있는 위치로 이동한 뒤, 하위 폴더 중 Script 라는 폴더에서 cmd 창을 열어 다음과 같이 입력하면 된다.

`pip install lxml`

![image](https://github.com/user-attachments/assets/599a2e7e-44e8-4223-b0e1-edabab5ef323)

이제 해당 파서가 설치되어 정상적으로 작동할 것이다.

.get 인수로 headers를 넣는 이유는, 대형 사이트들이 무분별한 봇 크롤링을 방지하기 위해 인프라 권한 부여 헤더를 추가했기 때문이다.


