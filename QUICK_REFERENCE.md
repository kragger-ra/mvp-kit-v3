# Quick Reference

## Полный флоу

```
/init my-project        # Создать проект
/why Калькулятор        # Понять задачу
/spec                   # Написать сценарии
/mvp                    # Реализовать
/tests                  # Написать тесты
/commit "feat: MVP"     # Закоммитить

[Новая сессия]
/tester                 # Протестировать

[Новая сессия]  
/fixer                  # Исправить баги

[Новая сессия]
/verify                 # Проверить фиксы

/security               # Аудит
/release v1.0           # Релиз
```

---

## Команды по этапам

### Проектирование
| Команда | Что делает |
|---------|------------|
| `/init [name]` | Создаёт проект со всей документацией |
| `/why [idea]` | 3 итерации уточнения |
| `/spec` | SPEC.md с Gherkin |

### Реализация
| Команда | Что делает |
|---------|------------|
| `/mvp` | Код по SPEC.md |
| `/tests` | Unit-тесты |
| `/feature [x]` | Добавить фичу |
| `/api [x]` | REST API |
| `/db [x]` | SQLite |
| `/ui` | Tailwind |
| `/docker` | Docker config |
| `/commit "msg"` | Атомарный коммит |

### Стабилизация
| Команда | Что делает |
|---------|------------|
| `/tester` | Black-box тест → Issues |
| `/fixer` | Исправления |
| `/verify` | Проверка фиксов |
| `/bugs` | Статус issues |

### Релиз
| Команда | Что делает |
|---------|------------|
| `/security` | Аудит |
| `/release v1.0` | Тег + changelog |

### Утилиты
| Команда | Что делает |
|---------|------------|
| `/fix [error]` | Исправить ошибку |
| `/refactor` | Улучшить код |
| `/readme` | Обновить документацию |
| `/deploy [platform]` | Подготовить к деплою |

---

## Изоляция

```
⚠️ Новая сессия = закрыть терминал + открыть новый + claude

/tester → [НОВАЯ СЕССИЯ] → /fixer → [НОВАЯ СЕССИЯ] → /verify
```

---

## Формат коммитов

**Одна строка, max 50 символов, без эмодзи:**

```
init: project structure
feat: add calculation
fix: handle empty input
test: add unit tests
docs: update README
refactor: extract function
```

---

## Файлы проекта

```
README.md       — Описание + "Для проверяющих"
CLAUDE.md       — AI-конфигурация
AGENTS.md       — Роли агентов
WORKFLOW.md     — Методология
SESSION.md      — Чеклист прогресса
SPEC.md         — BDD-сценарии
CHANGELOG.md    — История изменений
```
