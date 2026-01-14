---
description: Generate/update project documentation
---

# Документация

Обновить README.md для передачи проекта.

---

## Структура README

```markdown
# Project Name

Краткое описание — какую проблему решает.

## Quick Start

\`\`\`bash
# Установка
git clone [repo]
cd project

# Запуск
cd dist && docker-compose up
# или
pip install -r requirements.txt && python src/main.py
\`\`\`

## Возможности

- Фича 1: что делает
- Фича 2: что делает
- Фича 3: что делает

## API (если есть)

| Endpoint | Method | Описание |
|----------|--------|----------|
| /api/... | GET | ... |
| /api/... | POST | ... |

## Конфигурация

Переменные окружения (если есть):
- `VAR_NAME` — описание

## Технологии

- Python 3.11 / Node.js 18
- FastAPI / Express
- SQLite
- Docker

## Для проверяющих

Ключевые файлы AI-методологии:
- `WORKFLOW.md` — процесс разработки
- `AGENTS.md` — роли и изоляция
- `SPEC.md` — спецификация
- `tests/` — unit-тесты

## Лицензия

MIT
```

---

## После обновления

```bash
git add README.md
git commit -m "docs: update README"
```
