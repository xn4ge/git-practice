# API Documentation

Базовый URL: https://api.example.com

Аутентификация: заголовок Authorization: Bearer <token>

## GET /api/tasks

Получить список задач.

Параметры:
- status (string): done или pending
- limit (number): максимум задач, по умолчанию 10

Ответ 200 OK:
{
  "tasks": [
    {"id": 1, "title": "Купить молоко", "status": "done"},
    {"id": 2, "title": "Сделать ДЗ", "status": "pending"}
  ],
  "total": 2
}

Коды ответов:
- 200 — успех
- 401 — нет токена
- 404 — не найдено

Пример curl:
curl -X GET "https://api.example.com/api/tasks?status=done" -H "Authorization: Bearer mytoken123"

## POST /api/tasks

Создать задачу.

Тело запроса:
{
  "title": "Новая задача",
  "description": "Описание",
  "priority": "high"
}

Ответ 201 Created:
{
  "id": 3,
  "title": "Новая задача",
  "status": "pending",
  "created_at": "2026-11-27T10:00:00Z"
}

Коды ответов:
- 201 — создано
- 400 — неверный JSON
- 401 — нет токена

Пример curl:
curl -X POST "https://api.example.com/api/tasks" -H "Authorization: Bearer mytoken123" -H "