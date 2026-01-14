---
description: Create unit tests with real assertions for SPEC.md scenarios
---

# Создание тестов

## Принцип

Каждый сценарий из SPEC.md = минимум один тест с **реальными assertions**.

---

## Процесс

### 1. Прочитай SPEC.md

```bash
cat SPEC.md
```

### 2. Создай структуру тестов

```bash
mkdir -p tests
touch tests/__init__.py
touch tests/test_main.py
```

### 3. Для каждого сценария — тест с assertions

**Пример сценария:**
```gherkin
@happy_path
Scenario: Базовый расчёт
  Given сумма 10000, ставка 5%, срок 12 месяцев
  When выполняется расчёт
  Then результат 10511.62
```

**Тест:**
```python
def test_basic_calculation_scenario_1():
    """
    @happy_path
    Scenario: Базовый расчёт
    """
    # Given
    principal = 10000
    rate = 5
    months = 12
    
    # When
    result = calculate(principal, rate, months)
    
    # Then
    assert result == pytest.approx(10511.62, rel=0.01), \
        f"Expected ~10511.62, got {result}"
```

---

## ⛔ Assertions обязательны

**❌ ПЛОХО — нет assertion:**
```python
def test_something():
    result = do_something()
    print(result)  # Тест всегда "проходит"
```

**❌ ПЛОХО — бессмысленный assertion:**
```python
def test_something():
    result = do_something()
    assert True  # Ничего не проверяет
```

**✅ ХОРОШО:**
```python
def test_something():
    result = do_something()
    assert result is not None, "Result should not be None"
    assert isinstance(result, dict), "Result should be dict"
    assert "data" in result, "Result should contain 'data'"
    assert result["data"] > 0, "Data should be positive"
```

---

## Шаблон тестового файла

```python
"""
Tests for [PROJECT]
Based on SPEC.md scenarios

Run: pytest tests/ -v
"""
import pytest
from src.main import *


class TestHappyPath:
    """@happy_path scenarios from SPEC.md"""
    
    def test_scenario_1_basic_flow(self):
        """Scenario: [название]"""
        # Given
        input_data = ...
        
        # When
        result = function_under_test(input_data)
        
        # Then
        assert result == expected, f"Expected {expected}, got {result}"
    
    def test_scenario_2_...(self):
        """Scenario: [название]"""
        ...


class TestEdgeCases:
    """@edge_case scenarios from SPEC.md"""
    
    def test_empty_input_returns_error(self):
        """Scenario: Пустой ввод"""
        # Given
        input_data = ""
        
        # When/Then
        with pytest.raises(ValueError) as exc_info:
            function_under_test(input_data)
        
        assert "cannot be empty" in str(exc_info.value)
    
    def test_zero_value_handled(self):
        """Scenario: Нулевое значение"""
        result = function_under_test(0)
        assert result == 0 or result is None


class TestErrorHandling:
    """@error scenarios from SPEC.md"""
    
    def test_invalid_input_shows_error_message(self):
        """Scenario: Невалидный ввод"""
        result = validate("invalid")
        
        assert result.is_error is True
        assert "Ошибка" in result.message or "Error" in result.message
    
    def test_network_error_graceful(self):
        """Scenario: Сетевая ошибка"""
        # Mock network failure if needed
        ...
```

---

## Запуск

```bash
# Установи pytest если нет
pip install pytest

# Запуск всех тестов
pytest tests/ -v

# С покрытием (опционально)
pip install pytest-cov
pytest tests/ -v --cov=src --cov-report=term-missing
```

---

## После создания тестов

### Убедись что тесты проходят

```bash
pytest tests/ -v
```

Все должны быть **PASSED**. Если есть FAILED — исправь код или тест.

### Коммит

```bash
git add tests/
git commit -m "test: add unit tests"
```

### Обновить SESSION.md

```bash
sed -i 's/- \[ \] \/tests написаны/- [x] \/tests написаны/' SESSION.md
sed -i 's/- \[ \] Все тесты проходят/- [x] Все тесты проходят/' SESSION.md
```

---

## Чеклист качества тестов

- [ ] Каждый сценарий из SPEC.md имеет тест
- [ ] Каждый тест имеет минимум один assert
- [ ] Assert содержит понятное сообщение об ошибке
- [ ] Тесты независимы (можно запускать в любом порядке)
- [ ] `pytest tests/ -v` — все PASSED

---

## Следующий шаг

После того как тесты написаны и проходят:

```
/commit "test: add unit tests"
```

Затем — новая сессия для тестирования:
```
[Закрыть сессию]
[Новая сессия]
/tester
```
