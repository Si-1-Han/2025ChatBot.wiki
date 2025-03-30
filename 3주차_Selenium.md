작성자 : 유재웅

---      

이전에 사용했던 BeautifulSoup 라이브러리로 다양한 정보를 크롤링 할 수 있었지만    
자바스크립트로 동적으로 생성된 정보는 가져올 수 없다는 한계가 있었다.   
이번 주는 위 한계를 해결하기 위해 동적 크롤링을 할 수 있는 셀리니움 패키지에 대해 공부해보고 실습해보려 한다    

---

## Selenium 설치 (mac os)
    
Selenium 패키지 설치는 Chromedriver를 제어하거나 정보를 얻기 위해 사용하므로 우선 Chromedriver를 설치한 후 진행한다.    

터미널 환경에서      
1.  `brew install chromedriver`  명렁어 실행  (homebrew 설치가 되있는 전제)       
2.  ` pip install selenium ` 명령어 실행


<img width="900" alt="스크린샷 2025-03-30 오후 3 29 38" src="https://github.com/user-attachments/assets/e64b7e45-7b7d-434c-8afd-12812382528b" />      
    
3. Python에서 작동확인     
```
from selenium import webdriver

driver = webdriver.Chrome()
driver.get("http://www.google.com")
print(driver.title)
driver.quit()    
```    
    
코드가 정상적으로 컴파일 된다면 구글 사이트 열렸다가 잠시 뒤에 꺼지는 걸 확인할 수 있다.   

---   




