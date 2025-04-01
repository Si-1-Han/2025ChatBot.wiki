작성자 : 유재웅

---      

이전에 사용했던 BeautifulSoup 라이브러리로 다양한 정보를 크롤링 할 수 있었지만    
자바스크립트로 동적으로 생성된 정보는 가져올 수 없다는 한계가 있었다.   
이번 주는 위 한계를 해결하기 위해 동적 크롤링을 할 수 있는 셀리니움에 대해 공부해보고 실습해보려 한다.        

---

## Selenium 설치 (mac os)      

    
Selenium 패키지 설치는 Chromedriver를 제어하거나 정보를 얻기 위해 사용하므로 우선 Chromedriver를 설치한 후 진행한다.    

터미널 환경에서      
1.  `brew install chromedriver`  **명렁어 실행  (homebrew 설치가 되있는 전제)**       
2.  ` pip install selenium ` **명령어 실행**


<img width="900" alt="스크린샷 2025-03-30 오후 3 29 38" src="https://github.com/user-attachments/assets/e64b7e45-7b7d-434c-8afd-12812382528b" />      
    
**3. Python에서 작동확인**     
```python
from selenium import webdriver

driver = webdriver.Chrome()
driver.get("http://www.google.com")
print(driver.title)
driver.quit()    
```    
    
코드가 정상적으로 컴파일 된다면 구글 사이트 열렸다가 잠시 뒤에 꺼지는 걸 확인할 수 있다.    
  
윈도우나 기타 OS 설치는 아래 링크를 참고    
[Selenium 설치가이드](https://pointer81.tistory.com/entry/Selenium-%EC%8B%A4%ED%96%89%EC%9D%84-%EC%9C%84%ED%95%9C-ChromeDriver-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C)   

---      
## Selennium과 BeautifulSoup 차이    
  
네이버 카페의 페이지 크롤링으로 두 방식의 차이점을 확인해보려고 한다.        

**1. 페이지 소스 확인**
```     
<!DOCTYPE html><html lang="ko"><head><meta charset="utf-8"><meta http-equiv="Content-Type" content="text/html; charset=utf-8"><meta http-equiv="X-UA-Compatible" content="IE=edge"><meta name="robots" content="noindex, nofollow"><meta name="viewport" content="width=device-width,initial-scale=1"><link rel="icon" href="https://ca-fe.pstatic.net/web-section/favicon.ico"><title>네이버 카페</title><link href="https://ca-fe.pstatic.net/web-section/css/app.a16bf16e.css" rel="stylesheet"></head><body><noscript><strong>We're sorry but web-pc doesn't work properly without JavaScript enabled. Please enable it to continue.</strong></noscript><div id="app"></div><script src="https://ca-fe.pstatic.net/web-section/js/chunk-vendors.27a7235e.js"></script><script src="https://ca-fe.pstatic.net/web-section/js/app.8f889c44.js"></script></body></html>         
```     
[네이버 카페 ](https://section.cafe.naver.com/ca-fe/home)에서 페이지 소스를 확인하자 전부 자바스크립트 형식인 것을 확인할 수 있다.     
    
**2. BeautifulSoup(+request)**.    

코드
```python  
import requests
from bs4 import BeautifulSoup

url = "https://section.cafe.naver.com/ca-fe/"

req = requests.get(url)

html = req.text
print(html)     
```          
결과       

<img width="1590" alt="스크린샷 2025-03-30 오후 4 02 16" src="https://github.com/user-attachments/assets/4c74752c-696a-40a1-bd59-46bc333428a0" />

   
페이지 소스에 있던 소스 텍스트만 그대로 크롤링됨    
   
**3. Selenium**
```python     
from selenium import webdriver
import time
url = "https://section.cafe.naver.com/ca-fe/"

driver = webdriver.Chrome()
driver.get(url)
html = driver.page_source
time.sleep(3)

print(html)  
```        
 * JavaScript로 동적 로드는 페이지를 로드한 후 데이터를 출력하므로 `time.sleep()` 으로 대기를 설정해주는 것이 좋음
     
<img width="1590" alt="스크린샷 2025-03-31 오전 9 22 15" src="https://github.com/user-attachments/assets/2a6d0a83-0a27-4573-b7aa-e227c2f1afb2" />    
페이지 소스에서 보이지 않았던 여러 데이터들이 출력되는 것을 확인
       
    
---     
   
## Selenium을 활용한 네이버 뉴스탭 크롤링 실습     
Selenium과 BeautifulSoup을 활용하여 원하는 주제의 키워드를 검색하여 관련 최신 뉴스들을 크롤링하는 실습을 해보려 한다        

**<코드>**          

```python
    
from bs4 import BeautifulSoup
from selenium import webdriver
import time

base_url = "https://search.naver.com/search.naver?ssc=tab.news.all&where=news&sm=tab_jum&query="
keyword = input("검색어를 입력하세요 : ")
url = base_url + keyword
print("검색 URL:", url)


driver = webdriver.Chrome()
driver.get(url)
time.sleep(3)


for i in range(3):  
    driver.execute_script("window.scrollTo(0, document.body.scrollHeight)")
    time.sleep(2)

html = driver.page_source
soup = BeautifulSoup(html, "html.parser")
items = soup.select(".api_ani_send")

rank_num = 1
for area in items:
    ad = area.select_one(".link_ad")  
    if ad:
        continue

    title_tag = area.select_one(".news_tit")
    press_tag = area.select_one(".info_group a")

    if title_tag and press_tag:
        print(f"\n<<< {rank_num}위 >>>")
        print("언론사:", press_tag.text)
        print("제목:", title_tag.text)
        print("링크:", title_tag['href'])
        rank_num += 1

driver.quit()
    
```          
**<코드 작동 구조>**    
1. `from bs4 ~ ~ .soupselect()` : 기본적인 페이지 소스 불러오기 작업 및 뉴스 블럭처리 .    
2. `rank_num = 1 for area in items:`. : 뉴스 기사 반복 처리    
3. `ad = area.select_one(".link_ad") if ad:  continue` : 광고 필터링    
4. `title_tag = area.select_one(".news_tit") press_tag = area.select_one(".info_group a") `: <a>태그에 있는 데이터(뉴스) 추출       
5. `if title_tag and press_tag: ~ rankn_num+=1` : 위 두 정보가 모두 존재할 때 데이터(뉴스) 출력  

**<결과>**

          
<img width="1500" alt="스크린샷 2025-03-31 오전 10 58 56" src="https://github.com/user-attachments/assets/a4c44c8c-f578-433d-b63b-ca4e00099dd3" />

코스피 관련 뉴스기사를 확인하고 싶어 인풋에 키워드를 입력했더니 관련 최신 뉴스가 크롤링되는 것을 확인할 수 있었다.      
    

 ---  
    
          
**새로 알게된 메서드🔍**          
* `execute_script`는 자바스크립트를 실행시킬 수 있도록 해주는 메서드            
* `window.scrollTo(x,y)`브라우저 창을 (x, y) 위치로 스크롤,      
  `document.body.scrollHeight`는 현재 문서의 전체 높이를 의미(위 코드에선 x좌표가 0이므로 화면 맨 아래로 스크롤을 의미)    

## 다음주까지 할 일
* 피그마를 활용해서 웹 디자인 및 기능 기획
* 쿠팡 웹 사이트 제품 크롤링





     
     
   






