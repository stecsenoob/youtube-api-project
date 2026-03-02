# Проект: Интеграција со YouTube API (Python)

Овој проект прикажува како се прави интеграција со надворешно API (YouTube Data API v3) користејќи Python.

## Функционалности
- Испраќа HTTP барање (request) до YouTube API
- Прима JSON одговор (response)
- Ги извлекува насловите и URL линковите на видеата
- Прикажува резултати од пребарување на екран

## Технологии
- Python
- Requests (HTTP клиент библиотека)
- REST API
- JSON

## Тек на комуникација (Request/Response)
Python апликација → HTTP/HTTPS request → YouTube API → JSON response → обработка во Python → приказ на резултати

## Транспортен протокол
Комуникацијата се изведува преку HTTPS и користи TCP на транспортен слој.

## Пример излез
Апликацијата враќа листа од YouTube видеа (наслов + линк) според внесениот збор за пребарување.

---

## Како да се пушти проектот

1. Креирај API key од Google Cloud (YouTube Data API v3).
2. Во кодот замени ја вредноста:
   ```python
   API_KEY = "YOUR_API_KEY_HERE"
