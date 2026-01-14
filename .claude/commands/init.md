---
description: Initialize project with full documentation structure
---

# Инициализация проекта

**Название:** $ARGUMENTS

---

## Шаг 1: Структура

```bash
mkdir -p $ARGUMENTS
cd $ARGUMENTS

# Код
mkdir -p src
mkdir -p tests
mkdir -p dist

# Создать все файлы документации
touch README.md CLAUDE.md AGENTS.md CONTRIBUTING.md CHANGELOG.md VERSIONING.md WORKFLOW.md SPEC.md SESSION.md .gitignore
```

---

## Шаг 2: Заполнить файлы

### README.md

```markdown
# $ARGUMENTS

> [Краткое описание — заполнится после /why]

## Статус

🚧 В разработке

## Quick Start

\`\`\`bash
# Docker (рекомендуется)
cd dist && docker-compose up

# Или напрямую
cd src && python main.py
\`\`\`

## Структура проекта

\`\`\`
├── src/           # Исходный код
├── tests/         # Unit-тесты
├── dist/          # Docker-конфигурация
├── SPEC.md        # BDD-спецификация (Gherkin)
├── CLAUDE.md      # Инструкции для AI-агента
├── AGENTS.md      # Роли агентов и изоляция
├── WORKFLOW.md    # Методология AI-разработки
├── SESSION.md     # Чеклист текущей сессии
└── CHANGELOG.md   # История изменений
\`\`\`

## Для проверяющих

Ключевые файлы для оценки AI-методологии:
- \`WORKFLOW.md\` — полный процесс разработки с AI
- \`AGENTS.md\` — изоляция ролей (coder/tester/fixer)
- \`CHANGELOG.md\` — эволюция проекта
- \`SESSION.md\` — состояние текущей сессии
- \`tests/\` — unit-тесты с assertions

## Лицензия

MIT
```

### CLAUDE.md

```markdown
# AI Agent Configuration

## Роль

AI-ассистент для разработки $ARGUMENTS.

## Принципы

1. **Spec-first**: Код реализует SPEC.md, не наоборот
2. **Изоляция**: Разные роли — разные сессии
3. **Эволюция**: Частые атомарные коммиты
4. **Тесты**: Каждый сценарий покрыт assertions
5. **Auto-sync**: Каждый коммит автоматически пушится в GitHub

## Структура доступа

| Директория | Coder | Tester | Fixer |
|------------|-------|--------|-------|
| src/       | ✅    | ❌     | ✅    |
| tests/     | ✅    | ❌     | ✅    |
| dist/      | ✅    | ✅     | ✅    |
| SPEC.md    | ✅    | ✅     | ✅    |

## Команды

\`\`\`bash
# Разработка
python src/main.py

# Тесты
pytest tests/ -v

# Docker
cd dist && docker-compose up -d

# Git (автопуш включен)
git commit -m "type: description"  # автоматически делает push
\`\`\`

## Запреты

- Не пропускай написание тестов
- Не делай большие коммиты — разбивай на атомарные
- Не игнорируй SPEC.md

## Git Workflow

Проект настроен с **post-commit hook** — каждый коммит автоматически пушится в GitHub.
Это критично для работы /tester, который клонирует свежую версию в изолированной сессии.
```

### AGENTS.md

```markdown
# AI Agents Architecture

## Роли и ответственность

### 🔨 Coder
- **Доступ**: src/, tests/, SPEC.md
- **Задача**: Реализация сценариев из SPEC.md
- **Выход**: Работающий код + unit-тесты
- **Команды**: /mvp, /feature, /tests

### 🧪 Tester  
- **Доступ**: dist/, SPEC.md (только чтение)
- **Запрет**: src/, tests/
- **Задача**: Black-box тестирование по SPEC.md
- **Выход**: GitHub Issues с багами
- **Команды**: /tester

### 🔧 Fixer
- **Доступ**: src/, tests/, GitHub Issues
- **Задача**: Исправление багов из issues
- **Выход**: Закрытые issues, исправленный код
- **Команды**: /fixer

### ✅ Verifier
- **Доступ**: dist/, GitHub Issues
- **Запрет**: src/
- **Задача**: Проверка что баги исправлены
- **Команды**: /verify

## Изоляция сессий

\`\`\`
┌─────────────────────────────────────┐
│ CODER SESSION                       │
│ Видит: src/, tests/, SPEC.md        │
│ Делает: код, тесты, коммиты         │
└──────────────┬──────────────────────┘
               │ git push
               ▼
┌─────────────────────────────────────┐
│ TESTER SESSION (новая сессия!)      │
│ Видит: dist/, SPEC.md               │
│ НЕ видит: src/, tests/              │
│ Делает: тесты → GitHub Issues       │
└──────────────┬──────────────────────┘
               │ issues созданы
               ▼
┌─────────────────────────────────────┐
│ FIXER SESSION (новая сессия!)       │
│ Видит: src/, issues                 │
│ Делает: исправления → close issues  │
└─────────────────────────────────────┘
\`\`\`

## Agent Memory

Контекст между сессиями передаётся через файлы:
- \`SESSION.md\` — текущий статус и прогресс
- \`SPEC.md\` — что должно работать
- \`GitHub Issues\` — что сломано
- \`CHANGELOG.md\` — что менялось
```

### WORKFLOW.md

```markdown
# AI Development Workflow

## Методология

Spec-driven development с изолированными AI-агентами.

## Этапы

### Этап 1: Проектирование (10-15 мин)

\`\`\`
/init [название]     → Структура + документация
/why [идея]         → Уточнение концепции  
/spec               → SPEC.md с Gherkin-сценариями
\`\`\`

**Результат**: SPEC.md — контракт поведения

### Этап 2: Реализация (30-60 мин)

\`\`\`
/mvp                → Код по SPEC.md
/tests              → Unit-тесты с assertions
/commit             → Атомарные коммиты
\`\`\`

**Результат**: Работающий код + тесты

### Этап 3: Стабилизация (20-30 мин)

\`\`\`
[ЗАКРЫТЬ СЕССИЮ, ОТКРЫТЬ НОВУЮ]
/tester             → Black-box тест → Issues

[ЗАКРЫТЬ СЕССИЮ, ОТКРЫТЬ НОВУЮ]  
/fixer              → Исправления

[ЗАКРЫТЬ СЕССИЮ, ОТКРЫТЬ НОВУЮ]
/verify             → Проверка фиксов
\`\`\`

**Результат**: 0 открытых багов

### Этап 4: Релиз

\`\`\`
/security           → Аудит безопасности
/release v1.0       → Тег + CHANGELOG
\`\`\`

## Коммиты

| Type | Описание |
|------|----------|
| init | Начальная структура |
| feat | Новый функционал |
| fix | Исправление бага |
| test | Тесты |
| docs | Документация |
| refactor | Рефакторинг |

## Пример истории коммитов

\`\`\`
init: project structure with documentation
feat: implement basic calculation (scenario #1)
test: add tests for basic calculation
feat: implement input validation (scenario #2)
test: add edge case tests
fix: handle empty input (#1)
docs: update CHANGELOG
release: v1.0.0
\`\`\`
```

### CONTRIBUTING.md

```markdown
# Contributing

## Для AI-агентов

1. Прочитай SPEC.md перед любыми изменениями
2. Один коммит = одно логическое изменение
3. Тесты обязательны для нового кода
4. Обнови CHANGELOG.md после значимых изменений

## Для людей

1. Fork репозитория
2. Создай feature branch
3. Следуй WORKFLOW.md
4. Открой Pull Request

## Code Style

- Python: PEP8, type hints
- JavaScript: ESLint + Prettier
- Максимум 300 строк на файл
- Понятные имена переменных
```

### VERSIONING.md

```markdown
# Versioning

## Semantic Versioning

Формат: \`MAJOR.MINOR.PATCH\`

- **MAJOR**: Несовместимые изменения API
- **MINOR**: Новый функционал (совместимый)
- **PATCH**: Исправления багов

## История версий

| Версия | Дата | Описание |
|--------|------|----------|
| 0.1.0 | - | MVP |
| 1.0.0 | - | Первый стабильный релиз |

## Ветки

- \`main\` — стабильный код
- \`develop\` — текущая разработка  
- \`feature/*\` — новые фичи
- \`fix/*\` — исправления
```

### CHANGELOG.md

```markdown
# Changelog

Формат основан на [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Added
- Начальная структура проекта
- Документация: CLAUDE.md, AGENTS.md, WORKFLOW.md
- AI development workflow

---

## [0.1.0] - TBD

### Added
- MVP функционал
- Unit-тесты
- Docker-конфигурация
```

### SESSION.md

```markdown
# Session Checklist

## Текущее состояние

**Этап**: Проектирование
**Роль**: Coder  
**Сессия #**: 1

---

## Прогресс

### ✅ Проектирование
- [x] /init выполнен
- [ ] /why завершён
- [ ] /spec завершён

### ⬜ Реализация
- [ ] /mvp выполнен
- [ ] /tests написаны
- [ ] Все тесты проходят

### ⬜ Стабилизация
- [ ] /tester (сессия #2)
- [ ] /fixer (сессия #3)
- [ ] /verify (сессия #4)

### ⬜ Релиз
- [ ] /security
- [ ] /release

---

## Последнее действие

/init $ARGUMENTS

## Следующий шаг

/why [описание идеи]
```

### .gitignore

```
__pycache__/
*.pyc
*.pyo
.env
*.db
*.sqlite
node_modules/
.DS_Store
dist/data/
.pytest_cache/
.coverage
htmlcov/
*.egg-info/
venv/
.venv/
```

---

## Шаг 3: Git + GitHub

```bash
cd $ARGUMENTS
git init

# Создать post-commit hook для автопуша
cat > .git/hooks/post-commit << 'HOOK_EOF'
#!/bin/sh
# Auto-push after every commit
if git remote get-url origin > /dev/null 2>&1; then
  echo "🔄 Auto-pushing to remote..."
  git push origin HEAD
fi
HOOK_EOF

# Сделать хук исполняемым
chmod +x .git/hooks/post-commit

git add -A
git commit -m "init: project structure"

gh repo create $ARGUMENTS --private --source=. --push
gh repo edit --enable-issues
```

---

## Шаг 4: Проверка

```bash
echo ""
echo "✅ Проект $ARGUMENTS создан"
echo ""
echo "📁 Структура:"
ls -la
echo ""
echo "📄 Документация:"
ls *.md
echo ""
echo "🔗 GitHub: $(gh repo view --json url -q .url)"
echo ""
echo "🪝 Git Hooks:"
ls -lh .git/hooks/post-commit 2>/dev/null && echo "✓ Auto-push hook установлен" || echo "⚠ Hook не найден"
echo ""
echo "📋 Следующий шаг: /why [описание идеи]"
```
