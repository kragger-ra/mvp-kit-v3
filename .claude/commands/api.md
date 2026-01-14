---
description: Add REST API endpoints
---

# REST API

**Ресурс:** $ARGUMENTS

---

## Endpoints

| Method | Endpoint | Описание |
|--------|----------|----------|
| GET | /api/$ARGUMENTS | Список (с пагинацией) |
| POST | /api/$ARGUMENTS | Создать |
| GET | /api/$ARGUMENTS/{id} | Получить по ID |
| PUT | /api/$ARGUMENTS/{id} | Обновить |
| DELETE | /api/$ARGUMENTS/{id} | Удалить |

---

## Реализация (FastAPI)

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    # поля

@app.get("/api/$ARGUMENTS")
def list_items(page: int = 1, limit: int = 20):
    # пагинация
    pass

@app.post("/api/$ARGUMENTS", status_code=201)
def create_item(item: Item):
    # создание
    pass

@app.get("/api/$ARGUMENTS/{id}")
def get_item(id: int):
    # получение или 404
    pass

@app.put("/api/$ARGUMENTS/{id}")
def update_item(id: int, item: Item):
    # обновление или 404
    pass

@app.delete("/api/$ARGUMENTS/{id}", status_code=204)
def delete_item(id: int):
    # удаление
    pass
```

---

## Запуск

```bash
pip install fastapi uvicorn
python -m uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

---

## Тестирование

```bash
# Создать
curl -X POST http://localhost:8000/api/$ARGUMENTS \
  -H "Content-Type: application/json" \
  -d '{"field": "value"}'

# Список
curl http://localhost:8000/api/$ARGUMENTS

# Получить
curl http://localhost:8000/api/$ARGUMENTS/1

# Обновить
curl -X PUT http://localhost:8000/api/$ARGUMENTS/1 \
  -H "Content-Type: application/json" \
  -d '{"field": "new_value"}'

# Удалить
curl -X DELETE http://localhost:8000/api/$ARGUMENTS/1
```

---

## Требования

- JSON request/response
- Правильные HTTP коды (201, 204, 404)
- Валидация входных данных
- Понятные сообщения об ошибках
