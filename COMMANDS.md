# Справочник команд MVP Kit v3

Полное описание всех 17+ команд для Claude Code.

---

## Содержание

- [Проектирование](#проектирование)
  - [/init](#init)
  - [/why](#why)
  - [/spec](#spec)
- [Реализация](#реализация)
  - [/mvp](#mvp)
  - [/tests](#tests)
  - [/feature](#feature)
  - [/api](#api)
  - [/db](#db)
  - [/ui](#ui)
  - [/docker](#docker)
- [Стабилизация](#стабилизация)
  - [/tester](#tester)
  - [/fixer](#fixer)
  - [/verify](#verify)
  - [/bugs](#bugs)
- [Релиз](#релиз)
  - [/security](#security)
  - [/release](#release)
- [Утилиты](#утилиты)
  - [/commit](#commit)
  - [/fix](#fix)
  - [/refactor](#refactor)
  - [/readme](#readme)
  - [/deploy](#deploy)

---

## Проектирование

### /init

**Назначение:** Создание структуры проекта с полной документацией

**Синтаксис:**
```
/init [название-проекта]
```

**Что делает:**
1. Создает директорию проекта
2. Инициализирует Git репозиторий
3. Создает структуру:
   - `src/` - исходный код
   - `tests/` - тесты
   - `dist/` - Docker конфигурация
4. Создает все файлы документации:
   - README.md
   - CLAUDE.md
   - AGENTS.md
   - WORKFLOW.md
   - SPEC.md
   - SESSION.md
   - CONTRIBUTING.md
   - VERSIONING.md
   - CHANGELOG.md
   - .gitignore
5. Создает GitHub репозиторий (private)
6. Настраивает post-commit hook для автопуша
7. Включает GitHub Issues
8. Делает первый коммит: `init: project structure`

**Пример:**
```
/init compound-calculator
```

**Результат:**
```
✅ Проект compound-calculator создан

📁 Структура: src/, tests/, dist/, 9 .md файлов
🔗 GitHub: https://github.com/username/compound-calculator
🪝 Auto-push hook установлен

📋 Следующий шаг: /why [описание идеи]
```

**Когда использовать:**
- Начало нового проекта
- Первая команда в любом workflow

**Требует:**
- `gh` CLI установлен и авторизован
- Git настроен

---

### /why

**Назначение:** Уточнение концепции через 3 итерации вопросов

**Синтаксис:**
```
/why [краткое описание идеи]
```

**Что делает:**

**Итерация 1 - Проблема:**
- Какую боль решаем?
- Для кого?
- Как справляются сейчас?

**Итерация 2 - Решение:**
- Что делает MVP?
- Что НЕ делает?
- Как выглядит успех?

**Итерация 3 - Финализация:**
- Правильно понял?
- Главный риск?
- Готов?

**Результат:** MVP Summary в начале SPEC.md

**Пример:**
```
/why Калькулятор сложных процентов для студентов
```

**Диалог:**
```
Claude: Какую боль решаем?
User: Студенты долго считают проценты вручную

Claude: Что делает MVP?
User: Вводишь сумму, ставку, срок → видишь результат и график

Claude: Правильно понял: веб-калькулятор с визуализацией?
User: Да, готов!
```

**MVP Summary:**
```markdown
**Проблема**: Студенты тратят много времени на ручные расчеты
**Пользователь**: Студенты финансовых специальностей
**Решение**: Веб-калькулятор с графиком роста
**Не делает**: Сравнение банков, экспорт, история
**Готов когда**: Расчет за 30 секунд
**Риск**: Формула может быть неверной
```

**Когда использовать:**
- После `/init`
- Перед `/spec`
- Когда scope неясен

**Обновляет:**
- `SESSION.md` - отмечает `/why` как выполненный

---

### /spec

**Назначение:** Создание BDD-спецификации в Gherkin формате

**Синтаксис:**
```
/spec
```

**Что делает:**
1. Проверяет наличие MVP Summary (из `/why`)
2. Создает 6-8 сценариев:
   - 2-3 `@happy_path` - успешные кейсы
   - 2-3 `@edge_case` - граничные случаи
   - 1-2 `@error` - обработка ошибок
3. Сохраняет в SPEC.md
4. Делает коммит: `docs: add BDD specification`

**Структура сценария:**
```gherkin
@happy_path
Scenario: [Название]
  Given [начальное состояние]
  When [действие]
  Then [ожидаемый результат]
  And [дополнительная проверка]
```

**Пример SPEC.md:**
```gherkin
Feature: Расчёт сложных процентов

  @happy_path
  Scenario: Базовый расчёт
    Given пользователь на главной странице
    When вводит сумму 10000, ставку 5%, срок 12 месяцев
    And нажимает "Рассчитать"
    Then видит результат 10511.62
    And видит график роста по месяцам

  @edge_case
  Scenario: Нулевая сумма
    Given пользователь на главной странице
    When вводит сумму 0
    Then видит сообщение "Сумма должна быть больше нуля"

  @error
  Scenario: Пустые поля
    Given пользователь на главной странице
    When нажимает "Рассчитать" без ввода
    Then видит "Заполните все поля"
```

**Когда использовать:**
- После `/why`
- Перед `/mvp`
- ОБЯЗАТЕЛЬНО перед любой реализацией

**Правило:**
> SPEC.md — закон. Код реализует SPEC.md, не наоборот.

---

## Реализация

### /mvp

**Назначение:** Реализация всех сценариев из SPEC.md

**Синтаксис:**
```
/mvp
```

**Что делает:**
1. ⛔ Проверяет наличие SPEC.md с сценариями (иначе СТОП)
2. Читает ВСЕ сценарии
3. Реализует каждый сценарий:
   - @happy_path → основной функционал
   - @edge_case → граничные случаи
   - @error → обработка ошибок
4. Создает:
   - `src/main.py` (или `src/app.js`)
   - `requirements.txt` (или `package.json`)
   - `dist/Dockerfile`
   - `dist/docker-compose.yml`
   - `dist/README.md` (только инструкция запуска)
5. Делает коммит: `feat: implement MVP`

**Архитектура:**
- Single file если < 300 строк
- SQLite для persistence
- FastAPI/Flask для Python
- Express для Node.js
- Tailwind CDN для UI
- Реальная обработка ошибок (не pass/TODO)

**Пример создаваемого кода:**
```python
# src/main.py
from fastapi import FastAPI, HTTPException
from fastapi.responses import HTMLResponse

app = FastAPI()

def calculate_compound_interest(principal, rate, months):
    if principal <= 0:
        raise ValueError("Сумма должна быть больше нуля")
    # ... реализация по SPEC.md

@app.get("/", response_class=HTMLResponse)
async def home():
    # HTML с Tailwind CSS
    return """..."""
```

**Docker:**
```dockerfile
# dist/Dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY src/ .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0"]
```

**Проверка:**
```bash
cd project-name/dist
docker-compose up -d
# Откройте http://localhost:8000
```

**Когда использовать:**
- После `/spec`
- ТОЛЬКО когда SPEC.md готов

**Обновляет:**
- `SESSION.md`
- `CHANGELOG.md`

---

### /tests

**Назначение:** Создание unit-тестов с assertions для каждого сценария

**Синтаксис:**
```
/tests
```

**Что делает:**
1. Читает SPEC.md
2. Для КАЖДОГО сценария создает тест:
   - Тест называется по сценарию
   - Содержит реальные assertions (не просто assert True)
   - Проверяет все Then и And из сценария
3. Создает `tests/test_main.py` (или `tests/test_app.js`)
4. Запускает тесты (pytest/jest)
5. Делает коммит: `test: add unit tests with assertions`

**Пример тестов:**
```python
# tests/test_main.py
import pytest
from src.main import calculate_compound_interest

def test_basic_calculation():
    """@happy_path: Базовый расчёт"""
    result = calculate_compound_interest(10000, 5, 12)
    assert result['final_amount'] == pytest.approx(10511.62, rel=0.01)
    assert len(result['monthly_data']) == 12
    assert result['monthly_data'][0] == 10000

def test_zero_amount():
    """@edge_case: Нулевая сумма"""
    with pytest.raises(ValueError, match="Сумма должна быть больше нуля"):
        calculate_compound_interest(0, 5, 12)

def test_empty_fields():
    """@error: Пустые поля"""
    with pytest.raises(ValueError, match="Заполните все поля"):
        calculate_compound_interest(None, None, None)
```

**Требования к тестам:**
- ✅ Реальные assertions (не `assert True`)
- ✅ Проверка на точные значения из SPEC.md
- ✅ Все Then и And покрыты
- ✅ 100% сценариев = 100% тестов

**Запуск:**
```bash
# Python
pytest tests/ -v

# Node.js
npm test
```

**Когда использовать:**
- После `/mvp`
- Когда код работает

---

### /feature

**Назначение:** Добавление новой функциональности

**Синтаксис:**
```
/feature [описание фичи]
```

**Что делает:**
1. Добавляет новые сценарии в SPEC.md
2. Реализует фичу
3. Добавляет тесты
4. Делает коммит: `feat: [описание]`

**Пример:**
```
/feature Добавить сравнение двух вкладов
```

**Процесс:**
1. Claude предлагает сценарии
2. Вы подтверждаете
3. Claude реализует
4. Claude добавляет тесты

**Когда использовать:**
- После завершения MVP
- Для расширения функционала

---

### /api

**Назначение:** Добавление REST API endpoints

**Синтаксис:**
```
/api [описание API]
```

**Что делает:**
1. Создает RESTful endpoints
2. Добавляет документацию (Swagger/OpenAPI)
3. Добавляет тесты API
4. Обновляет SPEC.md

**Пример:**
```
/api CRUD для задач
```

**Создает:**
```python
@app.post("/api/tasks")
async def create_task(task: TaskCreate):
    # ...

@app.get("/api/tasks")
async def list_tasks():
    # ...

@app.put("/api/tasks/{task_id}")
async def update_task(task_id: int, task: TaskUpdate):
    # ...

@app.delete("/api/tasks/{task_id}")
async def delete_task(task_id: int):
    # ...
```

**Когда использовать:**
- Когда нужен API для фронтенда
- Для интеграций

---

### /db

**Назначение:** Добавление SQLite базы данных

**Синтаксис:**
```
/db [что хранить]
```

**Что делает:**
1. Создает схему БД (SQLite)
2. Добавляет ORM (SQLAlchemy/Sequelize)
3. Создает migrations
4. Обновляет код для использования БД
5. Добавляет тесты с БД

**Пример:**
```
/db История расчетов пользователя
```

**Создает:**
```python
# models.py
from sqlalchemy import Column, Integer, Float, DateTime
from database import Base

class Calculation(Base):
    __tablename__ = "calculations"

    id = Column(Integer, primary_key=True)
    principal = Column(Float)
    rate = Column(Float)
    months = Column(Integer)
    result = Column(Float)
    created_at = Column(DateTime)
```

**Когда использовать:**
- Когда нужно сохранять данные
- Для истории операций

---

### /ui

**Назначение:** Улучшение UI с Tailwind CSS

**Синтаксис:**
```
/ui
```

**Что делает:**
1. Добавляет Tailwind CSS (через CDN)
2. Улучшает дизайн существующих страниц
3. Добавляет компоненты (кнопки, формы, карточки)
4. Responsive design
5. Dark mode (опционально)

**Пример результата:**
```html
<div class="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100">
  <div class="container mx-auto px-4 py-8">
    <div class="max-w-2xl mx-auto bg-white rounded-xl shadow-lg p-8">
      <h1 class="text-3xl font-bold text-gray-800 mb-6">
        Калькулятор процентов
      </h1>
      <form class="space-y-4">
        <input
          class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500"
          placeholder="Сумма"
        />
      </form>
    </div>
  </div>
</div>
```

**Когда использовать:**
- Когда MVP работает, но UI базовый
- Для улучшения UX

---

### /docker

**Назначение:** Создание Docker конфигурации (если не было в /mvp)

**Синтаксис:**
```
/docker
```

**Что делает:**
1. Создает `dist/Dockerfile`
2. Создает `dist/docker-compose.yml`
3. Добавляет `.dockerignore`
4. Создает инструкцию в `dist/README.md`

**Когда использовать:**
- Если `/mvp` не создал Docker
- Для кастомной конфигурации

---

## Стабилизация

### /tester

**Назначение:** Black-box тестирование без доступа к исходному коду

**Синтаксис:**
```
/tester
```

**⚠️ КРИТИЧНО:** Требует НОВОЙ сессии Claude Code

**Проверка изоляции:**
1. Помнишь ли содержимое `src/`?
2. Видел ли код функций?
3. Знаешь ли какие библиотеки используются?

Если ДА → требуется новая сессия!

**Разрешенный доступ:**
- ✅ `cat SPEC.md`
- ✅ `cat dist/README.md`
- ✅ `docker-compose up`
- ✅ `curl` запросы
- ✅ `gh issue create`

**Запрещенный доступ:**
- ❌ `cat src/*`
- ❌ `cat tests/*`
- ❌ `ls src/`
- ❌ `grep ... src/`

**Процесс:**
1. Читает SPEC.md
2. Запускает `docker-compose up`
3. Для КАЖДОГО сценария:
   - Выполняет Given/When
   - Проверяет Then
   - PASS или FAIL
4. Для каждого FAIL создает GitHub Issue:
   - Номер сценария
   - Приоритет (CRITICAL/HIGH/MEDIUM/LOW)
   - Шаги воспроизведения
   - Ожидание vs Факт

**Пример Issue:**
```markdown
# BUG: Базовый расчёт — неверный результат

## Сценарий из SPEC.md
Scenario: Базовый расчёт
  When вводит сумму 10000, ставку 5%, срок 12 месяцев
  Then видит результат 10511.62

## Приоритет
HIGH

## Воспроизведение
1. docker-compose up -d
2. Открыть http://localhost:8000
3. Ввести: 10000, 5, 12
4. Нажать "Рассчитать"

## Ожидание
10511.62

## Факт
10512.48
```

**Результат:**
```
Проверено сценариев: 8
PASS: 6
FAIL: 2

Issues:
- #1: Неверное округление
- #2: График не отображается
```

**Когда использовать:**
- После `/mvp` и `/tests`
- В НОВОЙ сессии Claude Code

**Обновляет:**
- GitHub Issues
- `SESSION.md`

---

### /fixer

**Назначение:** Исправление багов из GitHub Issues

**Синтаксис:**
```
/fixer
```

**⚠️ РЕКОМЕНДУЕТСЯ:** Новая сессия (но не критично как для /tester)

**Процесс:**
1. Получает список: `gh issue list --label bug,from-tester`
2. Сортирует по приоритету: CRITICAL → HIGH → MEDIUM → LOW
3. Для каждого бага:
   - Читает Issue
   - Исправляет в `src/`
   - Добавляет regression тест в `tests/`
   - Проверяет локально в Docker
   - Делает коммит: `fix: [описание] (#номер)`
   - Закрывает Issue или помечает `needs-verification`

**Правила:**
- ✅ Минимальные изменения
- ❌ НЕ рефакторить "заодно"
- ❌ НЕ добавлять фичи
- ✅ Один баг = один коммит

**Пример коммита:**
```
fix: correct rounding in compound interest calculation (#1)

- Changed Math.round to toFixed(2)
- Added regression test
- Verified in Docker

Closes #1
```

**Результат:**
```
Исправлено: 2
Закрыто: 1
На верификации: 1
Осталось: 0
```

**Когда использовать:**
- После `/tester`
- Когда есть открытые Issues

**Обновляет:**
- `src/` код
- `tests/` тесты
- GitHub Issues
- `SESSION.md`
- `CHANGELOG.md`

---

### /verify

**Назначение:** Проверка исправленных багов

**Синтаксис:**
```
/verify
```

**⚠️ КРИТИЧНО:** Требует НОВОЙ сессии

**Процесс:**
1. Получает issues с `needs-verification`
2. Для каждого:
   - Запускает Docker
   - Повторяет шаги из Issue
   - Проверяет что баг исправлен
   - Закрывает Issue или возвращает `/fixer`

**Доступ:**
- ❌ `src/` (как /tester)
- ✅ `dist/`
- ✅ SPEC.md

**Когда использовать:**
- После `/fixer`
- Когда есть issues с `needs-verification`

---

### /bugs

**Назначение:** Показать статус всех багов

**Синтаксис:**
```
/bugs
```

**Что показывает:**
```
Всего багов: 5

CRITICAL: 0
HIGH: 1
  - #3: Падает при пустом вводе

MEDIUM: 2
  - #5: График обрезается
  - #7: Медленный расчет

LOW: 2
  - #9: Опечатка в тексте
  - #11: Улучшить цвета

Закрыто: 8
```

**Когда использовать:**
- В любой момент для проверки статуса
- Перед релизом

---

## Релиз

### /security

**Назначение:** Аудит безопасности

**Синтаксис:**
```
/security
```

**Что делает:**
1. **Python:**
   - `bandit` - статический анализ
   - `safety check` - уязвимости зависимостей

2. **Node.js:**
   - `npm audit`
   - ESLint security правила

3. **Проверки:**
   - OWASP Top 10
   - SQL injection
   - XSS
   - CSRF
   - Hardcoded secrets
   - Insecure dependencies

4. Создает `SECURITY.md` с отчетом

**Пример отчета:**
```markdown
# Security Audit Report

## Summary
- Critical: 0
- High: 0
- Medium: 1
- Low: 2

## Findings

### Medium: Missing rate limiting
**File:** src/main.py:45
**Description:** API endpoint не имеет rate limiting
**Recommendation:** Добавить slowapi или аналог

### Low: Debug mode enabled
**File:** src/main.py:10
**Recommendation:** Выключить debug в production
```

**Когда использовать:**
- Перед релизом
- После всех исправлений

---

### /release

**Назначение:** Создание релиза на GitHub

**Синтаксис:**
```
/release v1.0
```

**Что делает:**
1. Обновляет `CHANGELOG.md`:
   ```markdown
   ## [1.0.0] - 2026-01-14

   ### Added
   - Compound interest calculator
   - Visualization

   ### Fixed
   - Rounding issue (#1)
   - Chart rendering (#2)
   ```

2. Обновляет версию в коде
3. Создает Git tag: `v1.0.0`
4. Пушит tag
5. Создает GitHub Release

**Пример Release:**
```markdown
# Release v1.0.0

## Features
- ✅ Compound interest calculation
- ✅ Monthly growth chart
- ✅ Input validation
- ✅ Docker deployment

## Testing
- 8/8 scenarios passing
- 0 open bugs
- Security audit passed

## Installation
\`\`\`bash
docker-compose up -d
\`\`\`

Full changelog: CHANGELOG.md
```

**Когда использовать:**
- Когда все баги закрыты
- После security audit
- Для создания версии

---

## Утилиты

### /commit

**Назначение:** Атомарный коммит с правильным форматом

**Синтаксис:**
```
/commit [сообщение]
# или просто
/commit
```

**Формат сообщений:**
```
init: initial project structure
feat: add new feature
fix: fix bug in calculation
test: add unit tests
docs: update README
refactor: extract helper function
style: format code
chore: update dependencies
```

**Правила:**
- Одна строка, max 50 символов
- Без эмодзи
- Lowercase после префикса
- Настоящее время

**Что делает:**
1. Анализирует изменения (`git status`, `git diff`)
2. Предлагает сообщение
3. Делает `git add`
4. Делает `git commit`
5. Автопуш через post-commit hook

**Пример:**
```bash
/commit
```

Claude анализирует и предлагает:
```
feat: add chart visualization for growth tracking

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>
```

**Когда использовать:**
- После каждого логического изменения
- Для атомарных коммитов

---

### /fix

**Назначение:** Исправить конкретную ошибку

**Синтаксис:**
```
/fix [описание ошибки]
```

**Пример:**
```
/fix TypeError: unsupported operand type(s) for +: 'int' and 'str'
```

**Когда использовать:**
- Для быстрого фикса известной ошибки
- В процессе разработки

---

### /refactor

**Назначение:** Улучшение кода без изменения поведения

**Синтаксис:**
```
/refactor [что улучшить]
```

**Пример:**
```
/refactor Вынести логику расчета в отдельный класс
```

**Что делает:**
- Улучшает структуру
- Убирает дублирование
- НЕ меняет функциональность
- Обновляет тесты

**Когда использовать:**
- После завершения MVP
- Когда код работает, но "пахнет"

---

### /readme

**Назначение:** Обновление документации проекта

**Синтаксис:**
```
/readme
```

**Что обновляет:**
- README.md
- API документацию
- Инструкции по установке
- Примеры использования

**Когда использовать:**
- Перед релизом
- После добавления фич

---

### /deploy

**Назначение:** Подготовка к деплою на платформу

**Синтаксис:**
```
/deploy [платформа]
```

**Поддерживаемые платформы:**
- vercel
- heroku
- railway
- render
- fly.io

**Пример:**
```
/deploy vercel
```

**Что создает:**
- Конфигурационные файлы платформы
- Инструкции по деплою
- Environment variables template
- Production настройки

**Когда использовать:**
- После релиза
- Для публикации MVP

---

## Типичный workflow

```bash
# Проектирование
/init my-project
/why [идея]
/spec

# Реализация
/mvp
/tests
/commit

# Стабилизация
[Новая сессия] /tester
[Новая сессия] /fixer
[Новая сессия] /verify

# Релиз
/security
/release v1.0

# Деплой
/deploy vercel
```

---

## Полезные советы

1. **Всегда начинайте с /init**
2. **Не пропускайте /why и /spec**
3. **Новая сессия для /tester обязательна**
4. **Один коммит = одно изменение**
5. **SPEC.md — закон**
6. **Баг не из SPEC.md = feature request**

---

**Подробные примеры:** [TUTORIAL.md](TUTORIAL.md)
**Быстрая справка:** [QUICK_REFERENCE.md](QUICK_REFERENCE.md)
