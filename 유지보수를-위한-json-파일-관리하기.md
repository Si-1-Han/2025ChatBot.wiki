작성자 : 한시원

이번 주에는 효과적인 유지 보수를 위해서 각종 변수들을 json 파일로 묶어서 관리하는 작업을 했다.

```json

{
  "exit_keywords": ["exit", "quit", "esc", "종료"],
  "model_path": "../../model/kobert_intent_model",
  "label_path": "../../model/label_encoder.pkl",
  "save_path": "../../data/intent_data.json",
  "tokenizer_name": "monologg/kobert",


   "kobis": {
    "api_key": "662d65ebb4eb2d7503390ff6d39f26fd",
    "url": "http://www.kobis.or.kr/kobisopenapi/webservice/rest/boxoffice/searchDailyBoxOfficeList.json"
  },
  "cgv": {
    "url": "http://www.cgv.co.kr/movies/?lt=1&ft=0"
  },
  "headers": {
    "User-Agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/134.0.0.0 Safari/537.36"
  },
  "selectors": {
    "CGV": {
      "movie_list": "div.sect-movie-chart ol li",
      "title": "strong.title",
      "ticketing": "strong.percent span"
    }
  }



  }

```

위와 같이 시간이 지나면 변경될 가능성이 있는 변수나 업데이트시 수정해야 할 값들을 config.json으로 묶어서 관리했다.

```python

import os
import json
import torch
import joblib
from transformers import AutoTokenizer, AutoModelForSequenceClassification

# 기준 디렉토리 = 현재 파일의 경로
BASE_DIR = os.path.abspath(os.path.join(os.path.dirname(__file__), "..", ".."))

config_path = os.path.join(BASE_DIR, "data", "config.json")

# json 파일로 묶인 키워드 파일 로드
with open(config_path, "r", encoding="utf-8") as f:
    config = json.load(f)

# 경로 설정
exit_keywords = config["exit_keywords"]
model_path = os.path.abspath(os.path.join(BASE_DIR, config["model_path"]))
label_path = os.path.abspath(os.path.join(BASE_DIR, config["label_path"]))
save_path = os.path.abspath(os.path.join(BASE_DIR, config["save_path"]))

tokenizer_name = config["tokenizer_name"]

# 모델 및 토크나이저 로드
model = AutoModelForSequenceClassification.from_pretrained(model_path, trust_remote_code=True)
tokenizer = AutoTokenizer.from_pretrained(tokenizer_name, trust_remote_code=True)

# 라벨 인코더 로드
label_encoder = joblib.load(label_path)
labels = list(label_encoder.classes_)

# 예측 함수
def predict_intent(text):
    inputs = tokenizer(text, return_tensors="pt", truncation=True, padding=True, max_length=64)
    outputs = model(**inputs)
    logits = outputs.logits
    predicted = torch.argmax(logits, dim=1).item()
    return labels[predicted]

# 예제 실행 (터미널에서 테스트할 때만 실행)
if __name__ == "__main__":
    intent_data = []

    while True:
        userText = input("무엇이 궁금하신가요? : ")
        if userText.lower() in exit_keywords:
            break
        userIntent = predict_intent(userText)
        print(f"예측된 의도: {userIntent}")
        intent_data.append({"text": userText, "intent": userIntent})

    with open(save_path, "w", encoding="utf-8") as f:
        json.dump(intent_data, f, ensure_ascii=False, indent=2)

```

위의 코드에서 볼 수 있듯이 config_path 등의 경로들이 변수로 치환되어 보안성이 증가하고 유지 보수가 편해졌다.