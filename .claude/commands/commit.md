---
description: Short atomic commit
---

# Коммит

## Формат

```
type: description (max 50 chars)
```

**Без эмодзи. Без длинных описаний. Одна строка.**

## Типы

| Type | Когда |
|------|-------|
| init | Начало проекта |
| feat | Новая функция |
| fix | Исправление |
| test | Тесты |
| docs | Документация |
| refactor | Рефакторинг |

## Примеры

```bash
git commit -m "init: project structure"
git commit -m "feat: add calculation endpoint"
git commit -m "feat: implement input validation"
git commit -m "test: add unit tests"
git commit -m "fix: handle empty input"
git commit -m "docs: update README"
```

## Процесс

```bash
git add [файлы]
git commit -m "type: short description"
```

**Один коммит = одно изменение. Не больше.**

## Плохо

```bash
# Слишком длинно
git commit -m "feat: implement calculation with validation and error handling and tests"

# Эмодзи
git commit -m "✨ feat: add feature"

# Многострочно
git commit -m "feat: add feature

- did this
- did that
- also this"
```

## Хорошо

```bash
git commit -m "feat: add calculation endpoint"
git commit -m "feat: add input validation"
git commit -m "test: add calculation tests"
```
