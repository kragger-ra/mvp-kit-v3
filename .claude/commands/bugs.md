---
description: View bug status from GitHub Issues
---

# Статус багов

---

## Все открытые

```bash
gh issue list --label "bug" --state open
```

---

## По статусам

### Новые (ждут исправления)

```bash
gh issue list --label "bug,from-tester" --state open
```

### В работе

```bash
gh issue list --label "in-progress" --state open
```

### Ждут верификации

```bash
gh issue list --label "needs-verification" --state open
```

### Переоткрытые

```bash
gh issue list --label "reopened" --state open
```

---

## Статистика

```bash
echo "=== Bug Status ==="
echo "Open:   $(gh issue list --label bug --state open 2>/dev/null | wc -l)"
echo "Closed: $(gh issue list --label bug --state closed 2>/dev/null | wc -l)"
```

---

## Детали конкретного бага

```bash
gh issue view [номер]
```

---

## Следующий шаг

**Есть открытые баги?**
- Да → `/fixer`
- Нет → `/security` → `/release`
