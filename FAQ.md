# FAQ - Частые вопросы

## Общие вопросы

### Что такое MVP Kit v3?

Набор из 17+ специализированных команд для Claude Code, автоматизирующих полный цикл разработки MVP от идеи до релиза.

### Сколько времени занимает создание MVP?

- Простой проект: 60-90 минут
- Средний проект: 90-120 минут
- Сложный проект: 120-180 минут

### Нужен ли опыт программирования?

Базовый опыт желателен. MVP Kit автоматизирует workflow, но понимание основ программирования поможет.

---

## Установка и настройка

### Как установить MVP Kit?

```bash
git clone https://github.com/YOUR_USERNAME/mvp-kit-v3.git
cd mvp-kit-v3
claude
```

Подробнее: [INSTALLATION.md](INSTALLATION.md)

### GitHub CLI не авторизован

```bash
gh auth login
```

Выберите GitHub.com → Login with browser

### Claude Code не видит команды

Убедитесь что находитесь в директории с `.claude/`:
```bash
ls .claude/commands/
```

---

## Workflow

### Зачем нужна новая сессия для /tester?

**Изоляция контекста.** Если тестер "помнит" исходный код, он не найдет очевидные баги. Новая сессия = честный black-box тест.

**Как создать новую сессию:**
```bash
exit           # Выйти из Claude Code
# Закрыть терминал
# Открыть новый терминал
claude         # Запустить заново
```

### Можно ли пропустить /why или /spec?

**Не рекомендуется.** SPEC.md — контракт поведения. Без него:
- Неясный scope
- Отсутствие критериев тестирования
- Сложно проверить что готово

### Что делать если /mvp не работает?

Проверьте:
1. Есть ли SPEC.md с сценариями
2. Выполнен ли /spec
3. Есть ли в SPEC.md минимум 3-4 сценария

---

## Технические вопросы

### Работает ли с Node.js/Go/Rust?

Да! Добавьте разрешения в `.claude/settings.json`:

```json
"Bash(node *)",
"Bash(npm *)",
"Bash(go *)",
"Bash(cargo *)"
```

### Можно ли использовать без Docker?

Да, но Docker критичен для `/tester` - обеспечивает изоляцию от исходного кода.

### Как добавить свою команду?

1. Создайте файл `.claude/commands/mycommand.md`
2. Добавьте frontmatter:
```markdown
---
description: Описание команды
---

# Моя команда
...
```

### Автопуш не работает

Проверьте hook:
```bash
ls -l .git/hooks/post-commit
chmod +x .git/hooks/post-commit
```

---

## Проблемы при работе

### Tests failing после /tests

1. Проверьте что код реализует все сценарии SPEC.md
2. Запустите вручную: `pytest tests/ -v`
3. Проверьте assertions в тестах

### Docker не запускается

```bash
# Проверка Docker
docker --version
docker-compose --version

# Для Linux
sudo systemctl start docker

# Пересборка
cd dist
docker-compose up -d --build
```

### GitHub Issue не создается

```bash
# Проверка прав
gh auth status

# Включить Issues
gh repo edit --enable-issues
```

---

## Best Practices

### Как часто делать коммиты?

**Атомарные коммиты:** одно логическое изменение = один коммит.

Хорошо:
```
feat: add input validation
test: add validation tests
fix: handle edge case in validation
```

Плохо:
```
feat: add everything (validation, tests, fixes)
```

### Когда использовать /feature vs /mvp?

- `/mvp` - первая реализация по SPEC.md
- `/feature` - добавление новой функциональности после MVP

### Нужно ли обновлять CHANGELOG.md вручную?

Нет, команды `/commit`, `/fixer`, `/release` автоматически обновляют CHANGELOG.

---

## Debugging

### Как посмотреть что делает команда?

Откройте файл команды:
```bash
cat .claude/commands/mvp.md
```

### Команда зависла

Ctrl+C для отмены, затем попробуйте снова.

### Неожиданный результат команды

1. Проверьте SPEC.md
2. Проверьте SESSION.md для контекста
3. Попробуйте в новой сессии

---

## Продвинутые вопросы

### Можно ли использовать с приватным GitHub?

Да, работает с GitHub Enterprise. Настройте `gh`:
```bash
gh auth login --hostname github.company.com
```

### Как кастомизировать workflow?

Отредактируйте команды в `.claude/commands/` под свои нужды.

### Поддержка монорепозиториев?

Да, запускайте Claude Code в корне монорепо, `/init` создаст проект в поддиректории.

### Интеграция с CI/CD?

Добавьте `.github/workflows/` после создания проекта:
```yaml
name: Tests
on: [push]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: pytest tests/
```

---

## Поддержка

### Где задать вопрос?

- GitHub Issues: https://github.com/YOUR_USERNAME/mvp-kit-v3/issues
- Документация: [README.md](README.md), [TUTORIAL.md](TUTORIAL.md)

### Как сообщить об ошибке?

Создайте issue с:
- Командой которая вызвала проблему
- Ожидаемое поведение
- Фактическое поведение
- Версия Claude Code

### Как предложить улучшение?

Pull Request в репозиторий MVP Kit с описанием изменений.

---

## Ссылки

- [README.md](README.md) - Обзор
- [INSTALLATION.md](INSTALLATION.md) - Установка
- [TUTORIAL.md](TUTORIAL.md) - Туториал
- [COMMANDS.md](COMMANDS.md) - Справочник команд
- [QUICK_REFERENCE.md](QUICK_REFERENCE.md) - Шпаргалка
