# AGENTS.md

## Окружение и запуск

Python, uv и тестовый PostgreSQL. Создайте локальную конфигурацию по .env.example или запустите стек через Docker Compose по README.

```bash
uv sync
uv run alembic upgrade head
```

После применения миграций запустите API.

```bash
uv run uvicorn app.main:app --reload
```

## Где начать

[`app/main.py`](app/main.py), [`app/routers`](app/routers), [`app/models`](app/models). Полная карта в [ARCHITECTURE.md](ARCHITECTURE.md). Сценарии взаимодействия описаны в [DESIGN.md](DESIGN.md).

## Правила изменений

- Согласуйте изменения схемы БД с Alembic, моделями и схемами API. При изменении CRUD проверьте lineage, soft delete и записи аудита.
- Если изменился запуск, внешний контракт или поток данных, обновите соответствующие разделы [README](README.md) или [архитектуры](ARCHITECTURE.md).

## Проверки

```bash
uv run ruff check .
uv run pytest
```

CI вызывает pytest, но в этой ветке нет отслеживаемых тестов в каталоге `test/`, заданном в pyproject.toml. Для ручной проверки используйте тестовый PostgreSQL и сценарий из README.
