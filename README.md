# Practical 23 — Django News

Веб-приложение для публикации новостей на Django (SQLite), с использованием uv.

## Требования
- Python 3.10+
- uv

## Настройка переменных окружения
Создайте файл `.env` в корне проекта:

DJANGO_SECRET_KEY=dev-secret-key-change-me  
DJANGO_DEBUG=1  
DJANGO_ALLOWED_HOSTS=127.0.0.1,localhost  

## Установка и запуск

1) Установить зависимости:
```bash
uv sync
