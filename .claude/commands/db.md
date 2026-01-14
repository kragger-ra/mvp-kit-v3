---
description: Add SQLite database persistence
---

# База данных

**Сущность:** $ARGUMENTS

---

## SQLite (Python)

### Создание таблицы

```python
import sqlite3

def init_db():
    conn = sqlite3.connect('data.db')
    conn.execute('''
        CREATE TABLE IF NOT EXISTS $ARGUMENTS (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            -- поля
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        )
    ''')
    conn.commit()
    conn.close()
```

### CRUD операции

```python
def create(data):
    conn = sqlite3.connect('data.db')
    cursor = conn.execute(
        'INSERT INTO $ARGUMENTS (field) VALUES (?)',
        (data['field'],)
    )
    id = cursor.lastrowid
    conn.commit()
    conn.close()
    return id

def get_all():
    conn = sqlite3.connect('data.db')
    conn.row_factory = sqlite3.Row
    rows = conn.execute('SELECT * FROM $ARGUMENTS').fetchall()
    conn.close()
    return [dict(row) for row in rows]

def get_by_id(id):
    conn = sqlite3.connect('data.db')
    conn.row_factory = sqlite3.Row
    row = conn.execute(
        'SELECT * FROM $ARGUMENTS WHERE id = ?', (id,)
    ).fetchone()
    conn.close()
    return dict(row) if row else None

def update(id, data):
    conn = sqlite3.connect('data.db')
    conn.execute(
        'UPDATE $ARGUMENTS SET field = ? WHERE id = ?',
        (data['field'], id)
    )
    conn.commit()
    conn.close()

def delete(id):
    conn = sqlite3.connect('data.db')
    conn.execute('DELETE FROM $ARGUMENTS WHERE id = ?', (id,))
    conn.commit()
    conn.close()
```

---

## Важно

- Используй параметризованные запросы (?, не f-string)
- Добавь data.db в .gitignore
- Инициализируй БД при старте приложения

---

## Проверка

```bash
# Создать БД
python -c "from main import init_db; init_db()"

# Проверить
sqlite3 data.db ".tables"
sqlite3 data.db "SELECT * FROM $ARGUMENTS"
```
