[BeautifulSoup 개발자의 설명서](https://www.crummy.com/software/BeautifulSoup/bs4/doc.ko/)

## BeautifulSoup 가져오기

해당 프로젝트를 위해서는 프로젝트 외부에서 직접 라이브러리를 설치해야 오류가 발생하지 않는다.

이를 위해서는 내 컴퓨터에 설치되어 있는 Python의 위치를 알 필요가 있다.

![image](https://github.com/user-attachments/assets/af3218c7-9f49-4726-b9ac-b57e3f61b35b)

cmd에서 py를 입력하여 파이썬 페이지로 이동한 후, 

`import sys`

`sys.executable`

를 입력하면 Python이 설치된 위치를 출력해 준다.

Python > Scripts 폴더로 이동한 후 해당 위치에서 cmd를 열어준다.

해당 cmd에서 

`pip install beautifulsoup4`

를 입력하면 라이브러리가 설치된다.

해당 라이브러리는 아래의 코드를 입력하면 프로젝트에서 사용할 수 있다.

`import requests`

`from bs4 import BeautifulSoup`

---

## BeautifulSoup를 활용한 가벼운 웹 크롤링

[웹 크롤링 관련 인프런 강의](https://www.inflearn.com/course/%ED%8C%8C%EC%9D%B4%EC%8D%AC-%ED%81%AC%EB%A1%A4%EB%A7%81-%EA%B8%B0%EC%B4%88/dashboard)

해당 실습은 위의 강의를 기반으로 진행해 보았다.

위에서 설치한 라이브러리를 활용하여 예제 사이트를 크롤링 해 보았다.

```Python

import requests
from bs4 import BeautifulSoup

response = requests.get("https://startcoding.pythonanywhere.com/basic")
html = response.text
soup = BeautifulSoup(html, 'html.parser')
items = soup.select(".product")
for item in items:
    category = item.select_one(".product-category").text
    name = item.select_one(".product-name").text
    link = item.select_one(".product-name > a").attrs['href']
    price = item.select_one(".product-price").text.split('원')[0].replace(',', '')
    print(category, name, link, price)

```

