# Архитектура ML_Metadata_Service

Каталог метаданных ML для источников, датасетов, схем, признаков, экспериментов, моделей и связей происхождения.

## 1. Структура проекта

- [`app/main.py`](app/main.py) — Точка входа, запуск приложения и подключение маршрутов.
- [`app/routers`](app/routers) — HTTP API и серверные представления.
- [`app/models`](app/models) — ORM-модели метаданных, связей и аудита.
- [`app/services`](app/services) — Версионирование, анализ схемы, lineage и аудит.
- [`alembic/versions`](alembic/versions) — История миграций PostgreSQL.
- [`app/templates`](app/templates) — Страницы каталога, сравнения, отчётов и архива.
- [`.github/workflows/ci.yml`](.github/workflows/ci.yml) — Проверки Ruff и pytest в CI.

## 2. Поток данных

HTTP или интерфейс → маршруты и Pydantic → сервисы и SQLAlchemy → PostgreSQL → представление, ответ или audit log.

## 3. Хранение данных

PostgreSQL хранит сущности каталога, версии, связи lineage и аудит. Для части сущностей используется soft delete.

## 4. Интеграции и окружение

FastAPI генерирует спецификацию API. Compose поднимает локальную среду, Alembic управляет схемой.

## 5. Миграции и конфигурация

Схема меняется миграциями [Alembic](alembic/versions). Для локального запуска есть [.env.example](.env.example) и [Compose](docker-compose.yml). Сценарии, меняющие данные, проверяйте на отдельном экземпляре PostgreSQL.

## 6. Разработка и проверка

Python, uv и тестовый PostgreSQL. Создайте локальную конфигурацию по .env.example или запустите стек через Docker Compose по README.

```bash
uv run ruff check .
uv run pytest
```

В текущем checkout каталог тестов `test/` из pyproject.toml отсутствует. Для ручной проверки см. сценарий в [README](README.md).

## 7. Репозиторий

[Quincc/ML_Metadata_Service](https://github.com/Quincc/ML_Metadata_Service) · [Запуск и примеры](README.md) · [Интерфейс](DESIGN.md)
