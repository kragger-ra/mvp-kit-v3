---
description: Security audit with real tools before deployment
---

# Security Audit

Проверка безопасности перед релизом.

---

## 1. Автоматические сканеры

### Python

```bash
# Установка
pip install bandit safety

# Сканирование кода
bandit -r src/ -ll -ii

# Проверка зависимостей
safety check -r requirements.txt 2>/dev/null || pip audit
```

### Node.js

```bash
# Проверка зависимостей
npm audit

# Линтер безопасности (если настроен)
npx eslint src/ --plugin security
```

---

## 2. Ручная проверка

### Секреты в коде

```bash
# Поиск захардкоженных секретов
grep -rn "password\|secret\|api_key\|token\|Bearer\|sk-\|pk_" src/ || echo "OK: не найдено"

# Проверка .env
if [ -f .env ]; then
    echo "⚠️ .env существует — убедись что в .gitignore"
fi

# Проверка .gitignore
grep -q ".env" .gitignore && echo "OK: .env в .gitignore" || echo "❌ Добавь .env в .gitignore"
```

### SQL Injection

```bash
# Поиск конкатенации строк в SQL
grep -rn "f\".*SELECT\|f\".*INSERT\|f\".*UPDATE\|f\".*DELETE" src/ || echo "OK: не найдено"
grep -rn '\".*%s.*\".*%' src/ || echo "OK: не найдено"
```

### Input Validation

Проверь вручную:
- [ ] Все входные данные валидируются
- [ ] Есть ограничения на длину строк
- [ ] Числа проверяются на диапазон

---

## 3. Чеклист

### Конфигурация
- [ ] Нет паролей в коде
- [ ] API ключи в переменных окружения
- [ ] .env в .gitignore
- [ ] .env.example без реальных значений

### База данных
- [ ] SQL запросы параметризованы (?, %s, не конкатенация)
- [ ] Нет сырого SQL с пользовательским вводом

### API
- [ ] Input validation на всех endpoints
- [ ] Rate limiting (если публичный API)
- [ ] Нет stack traces в ответах ошибок

### Зависимости
- [ ] Нет known vulnerabilities (npm audit / safety)
- [ ] Версии зафиксированы

---

## 4. Создание issues для проблем

Для каждой найденной проблемы:

```bash
gh issue create \
  --title "SECURITY: [описание]" \
  --label "security,priority-high" \
  --body "## Уязвимость
[что нашли]

## Риск
[что может произойти]

## Файл
[путь:строка]

## Рекомендация
[как исправить]"
```

---

## 5. Grading

| Grade | Критерий |
|-------|----------|
| **A** | 0 critical, 0 high, чеклист пройден |
| **B** | 0 critical, 1-2 high |
| **C** | 0 critical, 3+ high или medium проблемы |
| **D** | 1+ critical — деплой не рекомендуется |
| **F** | Серьёзные дыры — деплой запрещён |

---

## 6. Отчёт

```
## Security Audit Report

**Дата**: [дата]
**Grade**: [A-F]

### Автоматическое сканирование
- bandit: [N issues / OK]
- npm audit / safety: [N vulnerabilities / OK]

### Ручная проверка
- Секреты в коде: [OK / найдены]
- SQL injection: [OK / риск]
- Input validation: [OK / неполная]

### Созданные issues
- #N: [название]

### Рекомендация
[Готов к деплою / Исправить сначала / Не деплоить]
```

---

## После аудита

### Если Grade A или B

```
/release v1.0
```

### Если Grade C или ниже

```
Исправь security issues:
/fixer → /security (повторно)
```
