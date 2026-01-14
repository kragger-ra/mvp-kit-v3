---
description: Fix bugs from GitHub Issues
---

# 🔧 Режим исправления багов

---

## ⚠️ ПРОВЕРКА

**Это новая сессия?**

Если ты помнишь детали тестирования (какие curl-запросы делал, какие ответы получал) — это может влиять на качество фикса, но допустимо.

**Главное**: ты НЕ должен помнить детали реализации тестов тестера.

---

## Процесс

### 1. Получи список багов

```bash
gh issue list --label "bug,from-tester" --state open
```

### 2. Выбери баг (по приоритету)

Порядок: CRITICAL → HIGH → MEDIUM → LOW

```bash
gh issue view [номер]
```

### 3. Отметь что взял в работу

```bash
gh issue edit [номер] --add-label "in-progress"
```

### 4. Исправь баг

**Правила:**
- Работай в `src/`
- Минимальные изменения
- НЕ рефактори "заодно"
- НЕ добавляй фичи

### 5. Добавь/обнови тест

```bash
# В tests/ добавь тест для этого бага
# Чтобы регрессия не повторилась
```

### 6. Проверь локально

```bash
# Пересобери
cd dist && docker-compose up -d --build

# Проверь по шагам из issue
curl ...
```

### 7. Коммит

```bash
git add src/ tests/
git commit -m "fix: [краткое описание]"
```

### 8. Закрой или отправь на верификацию

**Если уверен:**
```bash
gh issue close [номер] --comment "✅ Fixed in commit $(git rev-parse --short HEAD)

Проверено локально, работает."
```

**Если не уверен:**
```bash
gh issue comment [номер] --body "🔧 Fix ready, needs verification

Изменения: [что сделал]
Как проверить: [шаги]"

gh issue edit [номер] --remove-label "in-progress" --add-label "needs-verification"
```

---

## Повтори для всех багов

```bash
# Следующий баг
gh issue list --label "bug,from-tester" --state open
```

---

## Завершение

### 1. Итог

```
## Исправление завершено

Исправлено: N
Закрыто: N
На верификации: N
Осталось: N
```

### 2. Обновить SESSION.md

```bash
sed -i 's/- \[ \] \/fixer/- [x] \/fixer/' SESSION.md
```

### 3. Обновить CHANGELOG.md

```markdown
### Fixed
- [описание бага] (#номер)
- [описание бага] (#номер)
```

### 4. Push

```bash
git push origin main
```

### 5. Сообщить оператору

```
✅ Исправления завершены

Закрыто issues: N
На верификации: N

Следующий шаг:
1. Закрыть сессию (exit)
2. Открыть новую сессию
3. Выполнить /verify (если есть needs-verification)
   или /bugs (проверить статус)
```
