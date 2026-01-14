---
description: Quick Docker setup for project
---

# Docker Setup

Быстрая настройка Docker для изоляции.

---

## Создать конфигурацию

### dist/Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Зависимости
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Код
COPY src/ .

EXPOSE 8000

CMD ["python", "main.py"]
```

### dist/docker-compose.yml

```yaml
version: '3.8'

services:
  app:
    build:
      context: ..
      dockerfile: dist/Dockerfile
    ports:
      - "8000:8000"
    environment:
      - ENV=production
    volumes:
      - app_data:/app/data
    restart: unless-stopped

volumes:
  app_data:
```

### dist/README.md

```markdown
# Запуск

\`\`\`bash
docker-compose up -d
\`\`\`

## Команды

\`\`\`bash
# Запуск
docker-compose up -d

# Логи
docker-compose logs -f

# Стоп
docker-compose down

# Пересборка
docker-compose up -d --build
\`\`\`

## Доступ

http://localhost:8000
```

---

## Команды

```bash
# Создать файлы
mkdir -p dist

# Запуск
cd dist && docker-compose up -d

# Проверка
docker-compose ps
curl http://localhost:8000/health

# Пересборка после изменений
docker-compose up -d --build
```

---

## Для тестера

Тестер работает ТОЛЬКО через Docker:

```bash
cd dist
docker-compose up -d
# Тестировать через curl/браузер
# Исходный код НЕ доступен внутри контейнера
```
