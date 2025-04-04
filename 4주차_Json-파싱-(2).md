작성자 : 유재웅

---  

이전 네이버 뉴스 크롤링에선 api를 활용한 순수 json을 사용하지 못했다.    
이번 프로젝트 기능 중 하나인 영화 관련 데이터 크롤링을 해보면서 한번 더 시도해볼려고 한다.    

---        
## BeautifulSoup을 사용한 CGV 무비차트 크롤링     
   
☝️ 크롤링 연습 겸 BeautifulSoup으로 기본적인 크롤링 구조를 만들고 Json으로 변환시키는 단계로 작업을 해볼려함         

   
<img width="600" alt="스크린샷 2025-04-04 오후 3 23 46" src="https://github.com/user-attachments/assets/1f3148a8-b37c-4af6-8545-0c916cd3e9cf" />

    
영화 순위와 제목, 개봉일, 예매율, 에그지수 데이터를 출력

**<코드>**
```python           
import requests
from bs4 import BeautifulSoup

url = "http://www.cgv.co.kr/movies/?lt=1&ft=0"

headers = {"User-Agent":"Mozilla/5.0"}

req = requests.get(url, headers=headers)
html = req.text
soup = BeautifulSoup(html, "html.parser")

sect_movie_chart = soup.select_one(".sect-movie-chart")

movie_chart = sect_movie_chart.select("li")


for rank, movie in enumerate(movie_chart, 1):
    title = movie.select_one(".title")
    score = movie.select_one(".score")
    ticketing = movie.select_one(".percent")
    egg_gage = movie.select_one(".egg-gage.small > .percent")
    info = movie.select_one(".txt-info > strong").next_element

    print(f" <<<{rank}위>>>")
    print(f"제목 : {"title.text"}")
    print(ticketing.get_text(" : "))
    print(f"에그지수 : {"egg_gage.get_text()"}")
    print(f"개봉일 : {info.strip()} ")
    print()
```        
**<자식 요소 태그를 가져오는 메서드>**        
>  `egg_gage = movie.select_one(".egg-gage.small > .percent")`           
> 🔎 `select_one`메서드를 사용하면서 클래스 이름이 `egg-gage와 small`을 동시에 가진 태그와 그 안의 자식 요소중 클래스가 `percent`인 태그를 css 선택자로 설정     
> → 페이지 소스에 있는 `<span class="percent">97%</span>`를 가져오게됨    
             
>`info = movie.select_one(".txt-info > strong").next_element`  
> 🔎 `.txt-info` 클래스를 가진 요소의 자식 중 `strong` 태그를 하나 선택     
> `.next_element`는 선택된 `strong` 요소의 바로 다음 노드를 가져오는 역할      
         
**<결과>**     

 

<img width="600" alt="스크린샷 2025-04-04 오후 3 44 53" src="https://github.com/user-attachments/assets/2da4354f-8f07-43e8-b970-2b12ac87553d" />      

---    

     
##  Kobis(영화진흥위원회) + CGV 통합 크롤링       
☝️  CGV 사이트 element를 확인해보면서 CGV도 네이버처럼 공식 API를 제공하지 않다는 걸 확인      
🔎 Json을 최대한 활용하기 위해 해결책을 찾던 중 "Kobis"라는 영화진흥위원회에선 API를 제공하고 여러 영화 데이터를 받아올 수 있다는 정보를 알게됨        
하지만 Kobis에선 영화관 예메율은 확인할 수 없기에 Kobis에서 Json API로 크롤링 하면서 추가로 필요한 데이터는 CGV에서 받아올 수 있도록 통합 크롤링을 시도해보게 됨    

**📝 로직 구상**   
1. 영화진흥위원회(Kobis) API로 영화 차트(제목, 개봉일 , 누적 관객수) JSON 형식으로 수집

2. CGV 웹사이트에서 예매율만 추가 크롤링

3. 두 데이터를 영화 제목 기준으로 매칭해서 하나의 JSON으로 통합         
  
[Kobis API 키 발급 방법](https://bkyungkeem.tistory.com/87)
   
**<코드>**         
```python 
import requests
from bs4 import BeautifulSoup
import datetime
import json


kobis_api_key = "662d65ebb4eb2d7503390ff6d39f26fd"
target_date = (datetime.datetime.today() - datetime.timedelta(days=1)).strftime("%Y%m%d")  # 어제 날짜

kobis_url = "http://www.kobis.or.kr/kobisopenapi/webservice/rest/boxoffice/searchDailyBoxOfficeList.json"
params = {
    "key": kobis_api_key,
    "targetDt": target_date
}

res = requests.get(kobis_url, params=params)
kobis_data = res.json()

movie_list = []
for movie in kobis_data['boxOfficeResult']['dailyBoxOfficeList']:
    movie_list.append({
        "rank": movie['rank'],
        "title": movie['movieNm'],
        "open_date": movie['openDt'],
        "audience": movie['audiAcc'],
        "ticketing": "N/A"
    })


cgv_url = "http://www.cgv.co.kr/movies/?lt=1&ft=0"
headers = {
    "User-Agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/134.0.0.0 Safari/537.36"
}

req = requests.get(cgv_url, headers=headers)
soup = BeautifulSoup(req.text, "html.parser")
movies = soup.select(".sect-movie-chart ol li")

cgv_data = {}
for movie in movies:
    title_tag = movie.select_one(".title")
    ticketing_tag = movie.select_one(".percent")

    if title_tag and ticketing_tag:
        title = title_tag.text.strip()
        ticketing = ticketing_tag.get_text(strip=True)
        cgv_data[title] = ticketing


for movie in movie_list:
    for cgv_title in cgv_data:
        if cgv_title.replace(" ", "") in movie['title'].replace(" ", ""):
            movie['ticketing'] = cgv_data[cgv_title]
            break


with open("movies_with_ticketing.json", "w", encoding="utf-8") as f:
    json.dump(movie_list, f, ensure_ascii=False, indent=2)



for movie in movie_list:
    print(f"{movie['rank']}위 | {movie['title']}")
    print(f"  개봉일    : {movie['open_date']}")
    print(f"  누적관객수: {movie['audience']}")
    print(f"  CGV 예메율 :{movie['ticketing']}")
    print("-" * 40)
```
**<결과>**       
   
<img width="700" alt="스크린샷 2025-04-04 오후 4 15 53" src="https://github.com/user-attachments/assets/e1d307be-95d8-4d23-9b8a-102ecf604216" />    
    
이 이상은 못하겠다 뇌 터질듯

       




