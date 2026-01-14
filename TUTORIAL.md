# Туториал: Создание первого MVP с Claude Code

Пошаговое руководство по созданию полноценного MVP от идеи до релиза.

**Что создадим:** Калькулятор сложных процентов
**Время:** ~90 минут
**Сложность:** Начальная

---

## Содержание

1. [Подготовка](#подготовка)
2. [Этап 1: Проектирование (15 мин)](#этап-1-проектирование)
3. [Этап 2: Реализация (45 мин)](#этап-2-реализация)
4. [Этап 3: Стабилизация (20 мин)](#этап-3-стабилизация)
5. [Этап 4: Релиз (10 мин)](#этап-4-релиз)

---

## Подготовка

### Убедитесь что установлено

```bash
# Проверка зависимостей
git --version
gh auth status
docker --version
python --version  # или node --version
```

### Перейдите в директорию с MVP Kit

```bash
cd ~/claude-workspace/mvp-kit-v3
```

### Запустите Claude Code

```bash
claude
```

Вы должны увидеть приглашение Claude Code.

---

## Этап 1: Проектирование

**Время:** 10-15 минут
**Цель:** Создать структуру проекта и четкую спецификацию

### Шаг 1.1: Инициализация проекта

В Claude Code выполните:

```
/init compound-calculator
```

**Что происходит:**
- Создается директория `compound-calculator/`
- Создаются все необходимые файлы документации
- Инициализируется Git репозиторий
- Создается GitHub репозиторий (private)
- Настраивается auto-push hook
- Делается первый коммит

**Ожидаемый вывод:**

```
✅ Проект compound-calculator создан

📁 Структура:
README.md, CLAUDE.md, AGENTS.md, SPEC.md, SESSION.md...

🔗 GitHub: https://github.com/YOUR_USERNAME/compound-calculator

🪝 Git Hooks:
✓ Auto-push hook установлен

📋 Следующий шаг: /why [описание идеи]
```

### Шаг 1.2: Уточнение концепции

```
/why Калькулятор сложных процентов для студентов
```

**Claude спросит** (Итерация 1):
- Какую боль решаем?
- Для кого?
- Как справляются сейчас?

**Ваш ответ (пример):**

```
Студенты финансовых специальностей постоянно считают сложные проценты
вручную или в Excel. Это долго и нет визуализации роста вклада.
```

**Claude спросит** (Итерация 2):
- Что делает MVP?
- Что НЕ делает?
- Как выглядит успех?

**Ваш ответ (пример):**

```
MVP: вводишь сумму, процент, срок → получаешь результат и график.
НЕ делает: сравнение банков, экспорт, сложные схемы начисления.
Успех: за 30 секунд посчитал и увидел график.
```

**Claude спросит** (Итерация 3):
- Правильно понял?
- Главный риск?
- Готов?

**Ваш ответ:**

```
Да, все верно. Риск - что график будет непонятный. Готов!
```

**Результат:** Claude создаст MVP Summary в начале SPEC.md.

### Шаг 1.3: Написание спецификации

```
/spec
```

**Что происходит:**
- Claude берет MVP Summary из предыдущего шага
- Создает 6-8 Gherkin-сценариев:
  - 2-3 @happy_path (успешные кейсы)
  - 2-3 @edge_case (граничные случаи)
  - 1-2 @error (обработка ошибок)
- Сохраняет в SPEC.md
- Делает коммит: `docs: add BDD specification`

**Созданный SPEC.md (пример):**

```gherkin
# Спецификация: Калькулятор сложных процентов

## MVP Summary
**Проблема**: Студенты тратят много времени на расчеты в Excel
**Пользователь**: Студенты финансовых специальностей
**Решение**: Веб-калькулятор с графиком
**Не делает**: Сравнение вкладов, экспорт, история
**Готов когда**: Расчет за 30 секунд с визуализацией

---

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

**Проверка:**

```bash
cat compound-calculator/SPEC.md
```

---

## Этап 2: Реализация

**Время:** 30-60 минут
**Цель:** Реализовать все сценарии из SPEC.md

### Шаг 2.1: Создание MVP

```
/mvp
```

**Что происходит:**
1. Claude читает ВСЕ сценарии из SPEC.md
2. Реализует каждый сценарий:
   - Создает `src/main.py` (или `src/app.js`)
   - Реализует веб-интерфейс (Tailwind CSS)
   - Добавляет обработку всех edge cases
   - Добавляет валидацию и error handling
3. Создает Docker-конфигурацию:
   - `dist/Dockerfile`
   - `dist/docker-compose.yml`
   - `dist/README.md` (только инструкция запуска)
4. Делает коммит: `feat: implement MVP`

**Созданные файлы:**

```
compound-calculator/
├── src/
│   └── main.py          # FastAPI приложение
├── dist/
│   ├── Dockerfile
│   ├── docker-compose.yml
│   └── README.md        # Только "docker-compose up"
├── requirements.txt
└── SPEC.md
```

**Проверка работы:**

```bash
cd compound-calculator/dist
docker-compose up -d
```

Откройте http://localhost:8000 в браузере.

### Шаг 2.2: Создание тестов

```
/tests
```

**Что происходит:**
1. Claude создает `tests/test_main.py`
2. Для КАЖДОГО сценария из SPEC.md создается тест с assertions:
   - `test_basic_calculation()` → проверяет 10000 * 1.05^12
   - `test_zero_amount()` → проверяет error message
   - `test_empty_fields()` → проверяет validation
3. Делает коммит: `test: add unit tests with assertions`

**Созданные тесты (пример):**

```python
# tests/test_main.py
import pytest
from src.main import calculate_compound_interest

def test_basic_calculation():
    result = calculate_compound_interest(10000, 5, 12)
    assert result['final_amount'] == pytest.approx(10511.62, rel=0.01)
    assert len(result['monthly_data']) == 12

def test_zero_amount():
    with pytest.raises(ValueError, match="Сумма должна быть больше нуля"):
        calculate_compound_interest(0, 5, 12)
```

**Запуск тестов:**

```bash
cd compound-calculator
pytest tests/ -v
```

**Ожидаемый вывод:**

```
tests/test_main.py::test_basic_calculation PASSED
tests/test_main.py::test_zero_amount PASSED
tests/test_main.py::test_empty_fields PASSED
...
========== 8 passed in 0.42s ==========
```

### Шаг 2.3: Коммит изменений

```
/commit "feat: add calculation logic and tests"
```

**Что происходит:**
- Claude анализирует изменения
- Создает коммит с правильным префиксом (feat/fix/test/docs)
- Автоматически пушит в GitHub (через post-commit hook)

---

## Этап 3: Стабилизация

**Время:** 20-30 минут
**Цель:** Найти и исправить баги через изолированное тестирование

### Шаг 3.1: Закрыть текущую сессию

**ВАЖНО:** Для честного тестирования нужна новая сессия Claude Code.

```bash
# В Claude Code
exit

# Закройте терминал полностью
# Откройте новый терминал
```

### Шаг 3.2: Тестирование (новая сессия)

```bash
# В новом терминале
cd ~/claude-workspace/mvp-kit-v3
claude
```

В новой сессии Claude:

```
/tester
```

**Что происходит:**

1. **Проверка изоляции:**
   - Claude проверяет, что не помнит код из `src/`
   - Если помнит → требует новую сессию

2. **Black-box тестирование:**
   - Читает только `SPEC.md` и `dist/README.md`
   - НЕ читает `src/` или `tests/`
   - Запускает `docker-compose up`
   - Тестирует КАЖДЫЙ сценарий из SPEC.md

3. **Создание Issues:**
   - Для каждого FAIL создает GitHub Issue:
     - Номер сценария из SPEC.md
     - Шаги воспроизведения
     - Ожидаемое vs фактическое
     - Приоритет (CRITICAL/HIGH/MEDIUM/LOW)

**Пример найденного бага:**

```
# GitHub Issue #1
BUG: Базовый расчёт — неверный результат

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
10512.48 (округление неправильное)
```

**Результат тестирования:**

```
Проверено сценариев: 8
PASS: 6
FAIL: 2

Созданные issues:
- #1: Неверное округление
- #2: График не отображается для срока > 100 месяцев
```

### Шаг 3.3: Исправление багов (новая сессия)

```bash
# Закрыть текущую сессию
exit

# Новый терминал
cd ~/claude-workspace/mvp-kit-v3
claude
```

В новой сессии:

```
/fixer
```

**Что происходит:**

1. Получает список багов: `gh issue list --label bug,from-tester`
2. Для каждого бага (по приоритету):
   - Читает issue
   - Исправляет код в `src/`
   - Добавляет regression тест в `tests/`
   - Проверяет локально в Docker
   - Делает коммит: `fix: correct rounding in calculation (#1)`
   - Закрывает issue или помечает как needs-verification

**Результат:**

```
Исправлено: 2
Закрыто: 2
На верификации: 0
Осталось: 0
```

### Шаг 3.4: Верификация (опционально)

Если есть issues с меткой `needs-verification`:

```bash
# Новая сессия
exit
cd ~/claude-workspace/mvp-kit-v3
claude
```

```
/verify
```

Claude повторно проверит исправленные баги без доступа к `src/`.

---

## Этап 4: Релиз

**Время:** 5-10 минут
**Цель:** Провести аудит и создать релиз

### Шаг 4.1: Аудит безопасности

```
/security
```

**Что происходит:**
- Запускает `bandit` (Python) или `npm audit` (Node.js)
- Проверяет зависимости на уязвимости
- Проверяет код на OWASP top 10
- Создает отчет в `SECURITY.md`

**Результат:**

```
✅ Security Audit Complete

Vulnerabilities: 0 critical, 0 high, 1 medium
Medium: Missing rate limiting (не критично для MVP)

Рекомендации сохранены в SECURITY.md
```

### Шаг 4.2: Создание релиза

```
/release v1.0
```

**Что происходит:**

1. Обновляет `CHANGELOG.md`:
   ```markdown
   ## [1.0.0] - 2026-01-14

   ### Added
   - Compound interest calculator
   - Monthly growth visualization
   - Input validation
   - Docker deployment

   ### Fixed
   - Calculation rounding (#1)
   - Chart rendering for long periods (#2)
   ```

2. Создает Git tag: `v1.0.0`
3. Пушит tag в GitHub
4. Создает GitHub Release с описанием

**Результат:**

```
✅ Release v1.0.0 created

🔗 GitHub Release: https://github.com/YOUR_USERNAME/compound-calculator/releases/tag/v1.0.0

📋 CHANGELOG updated
🏷️ Tag v1.0.0 pushed
```

---

## Проверка результата

### Локальная проверка

```bash
cd compound-calculator/dist
docker-compose up -d
```

Откройте http://localhost:8000

### GitHub проверка

```bash
gh repo view --web
```

**Что должно быть на GitHub:**

- ✅ Все коммиты с понятными сообщениями
- ✅ Все issues закрыты
- ✅ Release v1.0.0 создан
- ✅ Полная документация (README, SPEC, CLAUDE, AGENTS, WORKFLOW)
- ✅ Тесты с 100% pass rate
- ✅ Docker работает

---

## История коммитов (пример)

```bash
git log --oneline
```

```
a3f8d1c (tag: v1.0.0) release: v1.0.0
8d2e5c9 docs: update CHANGELOG
7b1a9f3 fix: chart rendering for long periods (#2)
6a4c8e2 fix: correct rounding in calculation (#1)
5d3f7b1 test: add unit tests with assertions
4c2e6a9 feat: implement MVP
3b1d5c8 docs: add BDD specification
2a9e4b7 docs: update MVP summary
1f8c3d6 init: project structure
```

---

## Что дальше?

### Добавить новую фичу

```
/feature Добавить сравнение двух вкладов
```

### Добавить REST API

```
/api
```

### Добавить базу данных

```
/db История расчетов пользователя
```

### Улучшить UI

```
/ui
```

### Деплой

```
/deploy vercel
# или
/deploy heroku
```

---

## Полезные команды

### Проверка статуса

```
/bugs
```

Показывает все открытые issues.

### Рефакторинг

```
/refactor Вынести логику расчета в отдельный класс
```

### Обновление документации

```
/readme
```

---

## Таймлайн проекта

```
00:00 - Запуск Claude Code
00:05 - /init compound-calculator
00:10 - /why уточнение концепции
00:15 - /spec создание спецификации
00:20 - /mvp реализация
00:50 - /tests написание тестов
00:55 - /commit первый коммит с кодом
01:00 - [НОВАЯ СЕССИЯ] /tester
01:15 - [НОВАЯ СЕССИЯ] /fixer
01:25 - /security аудит
01:30 - /release v1.0
```

**Итого:** ~90 минут от идеи до релиза.

---

## Чеклист успешного MVP

- [ ] SPEC.md создан с 6+ сценариями
- [ ] Все сценарии реализованы
- [ ] Тесты покрывают все сценарии
- [ ] Все тесты проходят (100% pass)
- [ ] Docker запускается и работает
- [ ] Black-box тестирование пройдено
- [ ] Все баги исправлены
- [ ] Security audit пройден
- [ ] CHANGELOG заполнен
- [ ] Release создан на GitHub
- [ ] Документация полная (README, CLAUDE, AGENTS, WORKFLOW)
- [ ] История коммитов понятная и атомарная

---

## Частые ошибки

### 1. Пропуск /why

**Ошибка:** Сразу `/spec` без уточнения концепции
**Последствие:** Неясная спецификация, переделки
**Решение:** Всегда делайте `/why` → `/spec` → `/mvp`

### 2. Не создание новой сессии для /tester

**Ошибка:** `/tester` в той же сессии где был `/mvp`
**Последствие:** Тестер "знает" код, тесты необъективны
**Решение:** **ВСЕГДА** новая сессия (закрыть терминал → новый терминал → claude)

### 3. Игнорирование SPEC.md

**Ошибка:** Добавление фич не из SPEC.md
**Последствие:** Scope creep, непредсказуемость
**Решение:** SPEC.md — закон. Хочешь добавить → сначала обнови SPEC.md

### 4. Большие коммиты

**Ошибка:** Один коммит со всем кодом
**Последствие:** Непонятная эволюция проекта
**Решение:** Используйте `/commit` для атомарных коммитов

---

## Дополнительные ресурсы

- [QUICK_REFERENCE.md](QUICK_REFERENCE.md) - шпаргалка по командам
- [COMMANDS.md](COMMANDS.md) - подробное описание всех команд
- [FAQ.md](FAQ.md) - частые вопросы
- [README.md](README.md) - обзор MVP Kit

---

**Готовы создать свой первый MVP? Запустите Claude Code и начните с `/init`!**
