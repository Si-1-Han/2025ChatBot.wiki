
작성자 : [한시원](https://github.com/Si-1-Han)

---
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

예제 사이트는 쇼핑몰 홈페이지와 유사한 디자인으로 구성되어 있다. 여기서 F12를 눌러서 개발자 도구를 열어 보면, 각각의 영역이 각자의 이름을 가지고 있는 것을 볼 수 있다.

<img src="https://github.com/user-attachments/assets/b96d7903-7d49-46d5-a5e7-4819c8b0dfe7" width="900" height="500">

따라서, 해당 페이지의 상품의 정보를 긁어 오는 코드는 해당 이름을 전수 조사해서 나열하면 되는 것이다.

예를 들어, 상품의 카테고리(노트북, 휴대폰, ...)을 크롤링 하려면 

category라는 변수에 `item.select_one(".product-category").text`

라는 코드를 사용해야 한다.

*.product-category* 라는 이름을 가진 객체들을 하나 가져와 텍스트로 변환한 뒤 category에 저장한다는 것이다.

해당 행동은 `for item in items`로 페이지 전체를 순회할 때까지 반복되므로 모든 카테고리를 가져올 수가 있다.

### 출력 결과

![image](https://github.com/user-attachments/assets/9948b3a9-fa36-48ad-a422-a5e1c332451b)

반복문으로 페이지 전체를 순회하며 원하는 객체의 목록을 출력했다.




---

작성자 : 유재웅 (작성중)

---
## 멜론사이트 요청    
웹 크롤링 실습을 시작하며 간단한 사이트를 요청하는 크롤링을 해보았다.
실습에 사용한 프로그램은 "jupyter Notebook"을 사용했다.


```Python
import requests as req
req.get("https://www.melon.com/")
head = {'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/134.0.0.0 Safari/537.36'}
req.get("https://www.melon.com/", headers=head)
res = req.get("https://www.melon.com/", headers=head)
print(res.text)

```

`req.get("https://www.melon.com/")`을 컴파일하면 `<Response [406]>` 이라는 에러가 발생하였다.   
`<Response [406]>`은 요청은 했지만 통신에는 실패했다는 의미로    
위 멜론 사이트를 브라우저 접근이 아닌 기타 코드로 접근한 것으로 인식되어 에러가 뜨는 사실을 알게 되었다.

위 에러를 해결할려면 "headers" 작업이 필요하다.      
headers 작업은 서버에게 브라우저 접근으로 요청하는 작업을 말한다.    

하는 방식은 사이트 개발자 도구-> networks -> headers 경로로 우측 하단 User-agent 데이터를 입력해줘야한다.      
  
<img width="549" alt="스크린샷 2025-03-25 오후 4 50 48" src="https://github.com/user-attachments/assets/d61586b5-2ecb-42a3-ad81-50ee7e24c79a" idth="900" height="500" />          
   
 
`head = {'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/134.0.0.0 Safari/537.36'}`     
위 코드처럼 User-agent 데이터를 입력하기 위해선 **dictionary 자료형**으로 **key값과 vlaue값을 {' ' : ' '}** 구조로 입력해야한다.        

header작업으로 컴퓨터는 header 공간에 head(user-agent 데이터)를 읽어 브라우저로서 요청을 할 수 있게 된다.     
컴파일을 하게 되면 <Response [200]> 으로 정상적으로 요청이 처리되는 것을 볼 수 있다.    




<img width="757" alt="스크린샷 2025-03-25 오후 5 07 12" src="https://github.com/user-attachments/assets/5990fb1b-9dc2-4c5d-9373-b8d946c6749c" idth="900" height="500"/>

---


 ### Dictionary 자료형 🔍 

> Dictionary는 단어 그대로 ‘사전’이라는 뜻이다. 즉 "people"이라는 단어에 "사람", "baseball"이라는 단어에 "야구"라는 뜻이 부합되듯이 딕셔너리는 Key와 Value를 한 쌍으로 가지는 자료형이다.   
> Key가 "baseball"이라면 Value는 "야구"가 될 것이다.
>Dictionary는 리스트나 튜플처럼 순차적으로(sequential) 해당 요솟값을 구하지 않고 Key를 통해 Value를 얻는다. 이것이 바로 딕셔너리의 가장 큰 특징이다. baseball이라는 단어의 뜻을 찾기 위해 사전의 내용을 순차적으로 모두 검색하는 것이 아니라 baseball이라는 단어가 있는 곳만 펼쳐 보는 것이다.   
> Dictionary 기본 구조 `{Key1: Value1, Key2: Value2, Key3: Value3, ...}`        
Key와 Value의 쌍 여러 개가 {}로 둘러싸여 있다. 각각의 요소는 Key: Value 형태로 이루어져 있고 쉼표(,)로 구분되어 있다.   
>Dictionary 기본 예시 `dic = {'name': 'pey', 'phone': '010-9999-1234', 'birth': '1118'}`
>





   
    


  
   






