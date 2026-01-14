---
description: Prepare for deployment
---

# Подготовка к деплою

**Платформа:** $ARGUMENTS

---

## Чеклист

- [ ] requirements.txt / package.json актуален
- [ ] .env.example создан
- [ ] .gitignore включает секреты
- [ ] Нет захардкоженных секретов
- [ ] README содержит инструкцию деплоя
- [ ] /security пройден

---

## requirements.txt (Python)

```bash
pip freeze > requirements.txt
```

---

## .env.example

```bash
# Скопируй в .env и заполни
DATABASE_URL=sqlite:///data.db
SECRET_KEY=your-secret-key
```

---

## По платформам

### Docker (универсально)

Уже настроено в `dist/`.

```bash
cd dist && docker-compose up -d
```

### Railway

Создай `Procfile`:
```
web: python src/main.py
```

### Vercel (для статики/Next.js)

Создай `vercel.json`:
```json
{
  "builds": [{"src": "src/main.py", "use": "@vercel/python"}],
  "routes": [{"src": "/(.*)", "dest": "src/main.py"}]
}
```

### Heroku

Создай `Procfile`:
```
web: python src/main.py
```

И `runtime.txt`:
```
python-3.11.0
```

---

## После подготовки

```bash
git add -A
git commit -m "chore: prepare for deployment"
```
