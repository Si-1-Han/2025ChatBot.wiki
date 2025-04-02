작성자 : 유재웅

---      
이전까지 BeautifuSoup 라이브러리와 Selenium 패키지로 정적크롤링 부터 동적크롤링까지 해봤다면    
앞서 두 방식 보다 많은 최적화를 이룰 수 있는 JSON 파싱을 활용하여 크롤링 해보려고 한다.

---     
   
## 크롤링을 할 때 JSON을 사용하면 좋은 점       
⁉️   웹 서버가 JSON이 아닌 html,xml등 다른 형태로 응답할 수 있기 때문에 우린 직접적으로는 JSON 형태가 아닌 데이터를 받아올 수 는없지만 JSON으로 파싱해서 변환시켜 받을 수 있다.
 
***

1.  JSON은 **딕셔너리 구조**라서 원하는 값을 키(key) 이름으로 바로 접근 가능 ➡️   `data["title"]`
2.  HTML 변경에 민감하지 않다 ➡️ JSON은 **API값을 기반으로 크롤링** 하기 떄문에 HTML 구조가 바뀌어도 API값이 변하지 않는 이상 크롤러가 오래 살아있다.      
3.  속도가 매우 빠름 ➡️ JSON은 **태그와 클래스 데이터를 포함하지 않기 때문에** 소비하는 메모리가 적고 랜더링을 할 필요가 없다.        
---   


## JSON 파싱으로 네이바 뉴스탭 크롤링 
:one: **사이트 API 구조 분석**          
크롬 개발자도구 (F12) > Network > XHR 탭에서 확인 가능    

 <img width="693" alt="스크린샷 2025-04-02 오후 2 23 00" src="https://github.com/user-attachments/assets/a5d60eae-0ccd-491a-a823-01a7cb2e314b" />



      
:two:  **코드 작성**      
```python
import requests
from bs4 import BeautifulSoup
import json
from urllib.parse import quote

keyword = input("검색어를 입력하세요: ")
encoded_keyword = quote(keyword)

url = f"https://s.search.naver.com/p/newssearch/2/search.naver?where=news_tab_api&query={encoded_keyword}&start=1&sort=0"
headers = {"User-Agent": "Mozilla/5.0"}

res = requests.get(url, headers=headers)

if res.status_code == 200:
    data = res.json()
    html_content = data["collection"][0]["html"]

    
    soup = BeautifulSoup(html_content, "html.parser")
    news_items = soup.select(".news_wrap.api_ani_send")

    for idx, item in enumerate(news_items, 1):
        title_tag = item.select_one(".news_tit")
        press_tag = item.select_one(".info_group a")

        if title_tag and press_tag:
            print(f"\n<<< {idx}위 >>>")
            print("제목:", title_tag.text)
            print("언론사:", press_tag.text)
            print("링크:", title_tag["href"])

else:
    print(" 요청 실패:", res.status_code)

``` 
 3️⃣ 결과     

<img width="900" alt="스크린샷 2025-04-02 오후 2 42 46" src="https://github.com/user-attachments/assets/fd133e4e-c95d-4dd3-b4ab-d9b16b27b44f" />    
   
---   

## 오류해결     
 :no_entry_sign: **크롤링 실패**     
JSON 요청은 보냈지만 출력 결과가 하나도 없는 것을 확인  

<img width="1369" alt="스크린샷 2025-04-02 오후 2 51 02" src="https://github.com/user-attachments/assets/97e7d9f9-d3ef-46d7-9481-3044528583a9" />    
    
      

💡 이런 경우 **응답 JSON 구조**를 확인해봐야 된다는 것을 구글링을 통해 알게 되었다
   
 **응답 JSON 구조 확인 코드**  
```python
if res.status_code == 200:
    try:
        data = res.json()

        print("응답 구조:")
        print(json.dumps(data, indent=2, ensure_ascii=False))

```           
> `if res.status_code == 200:` : `request,get()` 요청이 성공했을 때 조건문 실행 (응답 코드: 200)   
> `data = res.json()` : 응답 내용을 JSON(딕셔너리) 형태로 파싱    
    
<img width="663" alt="스크린샷 2025-04-02 오후 3 20 44" src="https://github.com/user-attachments/assets/d46bf641-d9a3-425e-baec-4a3b107b2f30" />
    
사용했던 API는 JSON 구조 안에 "html" 문자열이 들어 있는 구조라는 것을 확인         
    
 💡 JSON 응답에서 `["html"]`을 추출 후 BeautifulSoup으로 다시 파싱해야된다는 것을 알게 되었다       

**html 파싱 코드**
```python
if res.status_code == 200:
    data = res.json()
    html_content = data["collection"][0]["html"]

   
    soup = BeautifulSoup(html_content, "html.parser")
    news_items = soup.select(".news_wrap.api_ani_send")    
```     
  
이후 위와 같은 코드와 정상적인 출력 결과를 확인할 수 있음
 
---  

## 한계점     
지난주에 Selenium으로 뉴스 탭을 크롤링 했던 것을 Json 파싱을 활용하여 해봤다
하지만 사이트 API 구조가 html 문자열 구조를 포함하고 있으면 결국 다시 JSON 내부의 html 데이터를 BeautifulSoup으로 다시 파싱해야 된다는 점을 알게 되었다.      
네이버의 경우 보안과 여러 이유 등으로 순수 JSON API를 제공하지 않고 있기 때문에 이번 실습에선 유지보수가 조금 간편해졌을 뿐 다른 순수 JSON의 장점을 확실하게 살리지 못했다.

