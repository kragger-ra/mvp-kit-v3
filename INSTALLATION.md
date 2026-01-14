# Установка MVP Kit v3

Подробная инструкция по установке и настройке MVP Kit для Claude Code.

---

## Системные требования

### Обязательные

- **Git** 2.30+
- **GitHub CLI** (`gh`) последней версии
- **Claude Code CLI** - установлен и настроен
- **Один из языков программирования:**
  - Python 3.8+ (рекомендуется 3.11+)
  - Node.js 18+ (рекомендуется 20+)

### Рекомендуемые

- **Docker Desktop** 4.0+ (для изолированного тестирования)
- **Git Bash** (для Windows пользователей)

---

## Установка зависимостей

### Windows

```bash
# GitHub CLI
winget install GitHub.cli

# Python (через winget)
winget install Python.Python.3.11

# Или Node.js
winget install OpenJS.NodeJS.LTS

# Docker Desktop
winget install Docker.DockerDesktop

# Git (если еще не установлен)
winget install Git.Git
```

### macOS

```bash
# GitHub CLI
brew install gh

# Python
brew install python@3.11

# Или Node.js
brew install node@20

# Docker Desktop
brew install --cask docker

# Git (обычно уже установлен)
brew install git
```

### Linux (Ubuntu/Debian)

```bash
# GitHub CLI
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update
sudo apt install gh

# Python
sudo apt install python3.11 python3-pip

# Или Node.js
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install nodejs

# Docker
sudo apt install docker.io docker-compose
sudo usermod -aG docker $USER

# Git
sudo apt install git
```

---

## Настройка GitHub CLI

### Первая авторизация

```bash
# Запустить процесс авторизации
gh auth login

# Выбрать:
# ? What account do you want to log into? GitHub.com
# ? What is your preferred protocol for Git operations? HTTPS
# ? Authenticate Git with your GitHub credentials? Yes
# ? How would you like to authenticate GitHub CLI? Login with a web browser
```

### Проверка авторизации

```bash
# Проверить статус
gh auth status

# Должно вывести:
# ✓ Logged in to github.com as YOUR_USERNAME
```

### Настройка Git

```bash
# Установить имя и email (если еще не установлены)
git config --global user.name "Ваше Имя"
git config --global user.email "your.email@example.com"

# Проверка
git config --global --list | grep user
```

---

## Установка Claude Code

### Проверка установки

```bash
# Проверить что Claude Code установлен
claude --version

# Если не установлен, следуйте официальной документации:
# https://github.com/anthropics/claude-code
```

---

## Установка MVP Kit v3

### Вариант 1: Клонирование из GitHub (рекомендуется)

```bash
# Создать рабочую директорию
mkdir ~/claude-workspace
cd ~/claude-workspace

# Клонировать MVP Kit
git clone https://github.com/YOUR_USERNAME/mvp-kit-v3.git
cd mvp-kit-v3

# Проверить структуру
ls -la .claude/
```

### Вариант 2: Распаковка архива

```bash
# Создать рабочую директорию
mkdir ~/claude-workspace
cd ~/claude-workspace

# Распаковать kit
unzip mvp-kit-v3.zip
cd mvp-kit-v3

# Проверить структуру
ls -la .claude/
```

### Вариант 3: Копирование в существующий проект

```bash
# Если у вас уже есть workspace
cd ~/your-existing-workspace

# Скопировать только .claude директорию
cp -r /path/to/mvp-kit-v3/.claude .

# Опционально скопировать документацию
cp /path/to/mvp-kit-v3/README.md ./MVP_KIT_README.md
cp /path/to/mvp-kit-v3/QUICK_REFERENCE.md .
```

---

## Проверка установки

### Тест всех компонентов

```bash
# 1. Git
git --version
# Ожидается: git version 2.x.x

# 2. GitHub CLI
gh --version
# Ожидается: gh version 2.x.x

# 3. Python (если используете)
python --version
# Ожидается: Python 3.8+

# 4. Node.js (если используете)
node --version
# Ожидается: v18.x.x или выше

# 5. Docker (опционально)
docker --version
# Ожидается: Docker version 24.x.x

# 6. Claude Code
claude --version
# Ожидается: версия Claude Code CLI

# 7. GitHub авторизация
gh auth status
# Ожидается: ✓ Logged in to github.com

# 8. MVP Kit
ls .claude/commands/ | wc -l
# Ожидается: 17 или больше файлов
```

### Быстрый тест команды

```bash
# Запустить Claude Code в директории с kit
cd ~/claude-workspace/mvp-kit-v3
claude

# В Claude Code выполнить:
# /help
# Должны увидеть доступные команды включая /init, /spec, /mvp и т.д.
```

---

## Структура установленного kit

```
mvp-kit-v3/
├── .claude/
│   ├── commands/              # 17+ команд
│   │   ├── init.md
│   │   ├── why.md
│   │   ├── spec.md
│   │   ├── mvp.md
│   │   ├── tests.md
│   │   ├── tester.md
│   │   ├── fixer.md
│   │   ├── verify.md
│   │   ├── commit.md
│   │   ├── feature.md
│   │   ├── api.md
│   │   ├── db.md
│   │   ├── ui.md
│   │   ├── docker.md
│   │   ├── security.md
│   │   ├── release.md
│   │   └── ... (еще команды)
│   └── settings.json          # Разрешения
├── README.md                  # Описание kit
├── QUICK_REFERENCE.md         # Шпаргалка
├── INSTALLATION.md            # Этот файл
├── TUTORIAL.md                # Пошаговый туториал
├── COMMANDS.md                # Справочник команд
├── FAQ.md                     # Частые вопросы
├── .gitignore                 # Git ignore
└── LICENSE                    # Лицензия
```

---

## Настройка разрешений (опционально)

Файл `.claude/settings.json` содержит предустановленные разрешения для команд.

### Просмотр текущих разрешений

```bash
cat .claude/settings.json
```

### Добавление дополнительных разрешений

Если вы используете дополнительные инструменты (например, `rust`, `go`, `make`), добавьте их в `settings.json`:

```json
{
  "permissions": {
    "allow": [
      "Read",
      "Write",
      "Bash(npm install *)",
      // ... существующие разрешения ...
      "Bash(cargo *)",     // Для Rust
      "Bash(go *)",        // Для Go
      "Bash(make *)"       // Для Make
    ]
  }
}
```

---

## Решение проблем

### GitHub CLI не авторизован

```bash
# Проблема: gh: not logged in
# Решение:
gh auth login
```

### Claude Code не находит команды

```bash
# Проблема: команды /init, /spec не работают
# Решение: убедитесь что вы в директории с .claude/
pwd
ls .claude/commands/

# Или перезапустите Claude Code
exit
claude
```

### Docker не запускается

```bash
# Проблема: docker-compose: command not found
# Решение для Linux:
sudo apt install docker-compose

# Для macOS/Windows: установите Docker Desktop
```

### Git post-commit hook не работает

```bash
# Проблема: автопуш не срабатывает
# Решение: проверить права на hook
ls -l .git/hooks/post-commit

# Должно быть: -rwxr-xr-x (исполняемый)
# Если нет:
chmod +x .git/hooks/post-commit
```

### Python/Node.js версия слишком старая

```bash
# Для Python - использовать pyenv:
curl https://pyenv.run | bash
pyenv install 3.11
pyenv global 3.11

# Для Node.js - использовать nvm:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 20
nvm use 20
```

---

## Следующие шаги

После успешной установки:

1. Прочитайте [TUTORIAL.md](TUTORIAL.md) для пошагового примера
2. Изучите [QUICK_REFERENCE.md](QUICK_REFERENCE.md) для быстрого доступа к командам
3. Просмотрите [COMMANDS.md](COMMANDS.md) для подробного описания всех команд
4. Начните свой первый проект:

```bash
# В директории с MVP Kit
claude

# В Claude Code:
/init my-first-project
```

---

## Обновление MVP Kit

### Если установлено через Git

```bash
cd ~/claude-workspace/mvp-kit-v3
git pull origin main
```

### Если установлено через архив

```bash
# Скачать новую версию и заменить .claude/
# Сохраните свои изменения если есть!
cp -r /path/to/new-mvp-kit-v3/.claude .
```

---

## Деинсталляция

```bash
# Удалить kit
rm -rf ~/claude-workspace/mvp-kit-v3

# Опционально: удалить все зависимости
# (осторожно, может затронуть другие проекты!)
# gh auth logout
# docker system prune -a
```

---

## Поддержка

- **Документация**: [README.md](README.md)
- **Вопросы**: [FAQ.md](FAQ.md)
- **GitHub Issues**: https://github.com/YOUR_USERNAME/mvp-kit-v3/issues
