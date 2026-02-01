# Python fast api

uvicorn main:app --reload

curl http://127.0.0.1:8000/

## Response

{"message":"Hello, FastAPI!"}


curl "http://127.0.0.1:8000/items/1?q=test"


{
  "item_id": 1,
  "query": "test"
}

