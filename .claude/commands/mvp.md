---
description: Build MVP from SPEC.md with isolated architecture
---

# Реализация MVP по спецификации

---

## ⛔ ОБЯЗАТЕЛЬНАЯ ПРОВЕРКА

```bash
# Проверка SPEC.md
if [ ! -f SPEC.md ]; then
    echo "❌ СТОП: SPEC.md не существует"
    echo "Выполни сначала: /why [идея], затем /spec"
    exit 1
fi

if ! grep -q "Scenario:" SPEC.md; then
    echo "❌ СТОП: SPEC.md пустой или не содержит сценариев"
    echo "Выполни: /spec"
    exit 1
fi

echo "✅ SPEC.md найден, сценарии есть. Продолжаем..."
```

**Если проверка не прошла — НЕ ПРОДОЛЖАЙ.**

---

## Архитектура проекта

```
project/
├── src/                    # Исходный код
│   ├── main.py            # Точка входа
│   └── ...
├── tests/                  # Unit-тесты
│   └── test_main.py
├── dist/                   # Docker (для тестера)
│   ├── Dockerfile
│   ├── docker-compose.yml
│   └── README.md          # Только инструкция запуска
└── SPEC.md                # Спецификация
```

---

## Процесс реализации

### 1. Прочитай ВСЕ сценарии

```bash
cat SPEC.md
```

Для каждого сценария определи:
- Какой endpoint/функция нужна
- Какие входные данные
- Какой ожидаемый результат
- Какие проверки

### 2. Реализуй КАЖДЫЙ сценарий

**@happy_path** — основной функционал
**@edge_case** — граничные случаи
**@error** — обработка ошибок

Не пропускай сценарии. Не додумывай. Только SPEC.md.

### 3. Создай dist/Dockerfile

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY src/ .
EXPOSE 8000
CMD ["python", "main.py"]
```

### 4. Создай dist/docker-compose.yml

```yaml
version: '3.8'
services:
  app:
    build:
      context: ..
      dockerfile: dist/Dockerfile
    ports:
      - "8000:8000"
    restart: unless-stopped
```

### 5. Создай dist/README.md

```markdown
# Запуск

\`\`\`bash
docker-compose up -d
\`\`\`

## Доступ

http://localhost:8000

## API

- POST /api/... — описание
- GET /api/... — описание
```

**НЕ включай**: структуру кода, библиотеки, логику.

---

## Технические требования

- Single file если < 300 строк
- SQLite для persistence
- FastAPI/Flask для Python API
- Tailwind CDN для UI
- Реальная обработка ошибок (не pass/TODO)

---

## После реализации

### Коммит

```bash
git add src/ dist/
git commit -m "feat: implement MVP"
```

### Обновить SESSION.md

```bash
sed -i 's/- \[ \] \/mvp выполнен/- [x] \/mvp выполнен/' SESSION.md
```

### Обновить CHANGELOG.md

Добавь в секцию [Unreleased]:
```markdown
### Added
- MVP: [список реализованного]
```

---

## Проверка

Перед завершением пройди по SPEC.md:

- [ ] Сценарий 1 — реализован
- [ ] Сценарий 2 — реализован
- [ ] ...
- [ ] Docker работает: `cd dist && docker-compose up`

---

## Следующий шаг

```
/tests
```

Создать unit-тесты для каждого сценария.
