---
description: Add Tailwind CSS styling
---

# UI Стилизация

Применить Tailwind CSS к веб-приложению.

---

## Подключение

В `<head>`:
```html
<script src="https://cdn.tailwindcss.com"></script>
```

---

## Design System

### Layout
```html
<div class="max-w-4xl mx-auto px-4 py-8">
```

### Typography
```html
<h1 class="text-2xl font-semibold text-gray-900">
<p class="text-gray-600">
```

### Buttons
```html
<!-- Primary -->
<button class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-lg">

<!-- Secondary -->
<button class="bg-gray-200 hover:bg-gray-300 text-gray-800 px-4 py-2 rounded-lg">

<!-- Danger -->
<button class="bg-red-600 hover:bg-red-700 text-white px-4 py-2 rounded-lg">
```

### Inputs
```html
<input class="w-full border border-gray-300 rounded-lg px-3 py-2 focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
```

### Cards
```html
<div class="bg-white rounded-lg shadow-sm p-6">
```

### Lists
```html
<ul class="space-y-4">
  <li class="flex items-center justify-between p-4 bg-gray-50 rounded-lg">
```

---

## Шаблон страницы

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>App</title>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 min-h-screen">
    <div class="max-w-4xl mx-auto px-4 py-8">
        <h1 class="text-2xl font-semibold text-gray-900 mb-6">Title</h1>
        
        <!-- Content -->
        
    </div>
</body>
</html>
```

---

## Правила

- Mobile-first
- Сохранить функциональность
- Консистентные отступы (space-y-4, gap-4)
