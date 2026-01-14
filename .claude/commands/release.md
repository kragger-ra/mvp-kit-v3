---
description: Create release with tag and changelog
---

# Релиз версии

**Версия:** $ARGUMENTS

---

## Предварительные проверки

### 1. Все баги закрыты?

```bash
open_bugs=$(gh issue list --label "bug" --state open | wc -l)
if [ "$open_bugs" -gt 0 ]; then
    echo "❌ Есть открытые баги: $open_bugs"
    echo "Сначала: /fixer → /verify"
    gh issue list --label "bug" --state open
else
    echo "✅ Все баги закрыты"
fi
```

### 2. Security audit пройден?

Если не делал `/security` — сделай сначала.

### 3. Тесты проходят?

```bash
pytest tests/ -v || npm test
```

---

## Процесс релиза

### Шаг 1: Обновить CHANGELOG.md

```markdown
## [$ARGUMENTS] - $(date +%Y-%m-%d)

### Added
- [Что добавлено]

### Fixed
- [Что исправлено] (#issue)

### Changed
- [Что изменено]
```

Собери информацию:
```bash
# Коммиты с начала
git log --oneline

# Закрытые issues
gh issue list --state closed
```

### Шаг 2: Обновить VERSIONING.md

Добавь строку в таблицу версий.

### Шаг 3: Обновить README.md

- Убери "🚧 В разработке"
- Добавь бейдж версии если нужно

### Шаг 4: Финальный коммит

```bash
git add -A
git commit -m "release: $ARGUMENTS"
```

### Шаг 5: Создать тег

```bash
git tag -a $ARGUMENTS -m "Release $ARGUMENTS"
git push origin main
git push origin $ARGUMENTS
```

### Шаг 6: GitHub Release

```bash
gh release create $ARGUMENTS \
  --title "Release $ARGUMENTS" \
  --notes "## Что нового

[Краткое описание]

## Изменения

См. CHANGELOG.md

## Установка

\`\`\`bash
git clone [repo]
cd dist && docker-compose up
\`\`\`"
```

---

## Обновить SESSION.md

```bash
sed -i 's/- \[ \] \/release/- [x] \/release/' SESSION.md
echo "Release: $ARGUMENTS ($(date))" >> SESSION.md
```

---

## Чеклист

- [ ] Все issues закрыты
- [ ] Security audit: Grade A или B
- [ ] Тесты проходят
- [ ] CHANGELOG.md обновлён
- [ ] VERSIONING.md обновлён
- [ ] README.md актуален
- [ ] Коммит release
- [ ] Тег создан и запушен
- [ ] GitHub Release создан

---

## Результат

```
✅ Release $ARGUMENTS

Tag: $ARGUMENTS
Commit: $(git rev-parse --short HEAD)
GitHub: $(gh repo view --json url -q .url)/releases/tag/$ARGUMENTS

Проект готов к:
- Деплою: /deploy
- Следующей версии: /feature [новое]
```
