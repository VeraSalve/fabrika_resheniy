# FABIKA — AI-агент проверки целевого использования льготных кредитов

REST API сервис для приёма пакета документов, определения типов файлов по имени,
проверки комплектности и хранения истории проверок в PostgreSQL.

> Тестовое задание для стажировки на позицию **Backend-разработчик**.

---

## Возможности

- `POST /api/checks` — приём пакета документов (`multipart/form-data`) и программы
  (`federal` / `regional`), проверка, сохранение результата в БД.
- `GET /api/checks` — список всех проверок (id, дата, программа, статус, кол-во документов).
- `GET /api/checks/{id}` — полный результат конкретной проверки.
- Определение типа документа по имени файла: `contract`, `specification`, `invoice`, `act`, `unknown`.
  Поддержка кириллицы, латиницы (транслит), регистра, «ё/е», опечаток.
- Проверка комплектности:
  - **federal** → договор + спецификация + счёт + акт
  - **regional** → договор + счёт + акт
- Валидации:
  - недопустимый формат (только `pdf`, `docx`, `jpg`, `png`) → **error**
  - размер файла > 20 МБ → **error**
  - нераспознанное имя файла → **warning**
- Итоговый статус: `approved` (нет ошибок) / `rejected` (есть хотя бы одна ошибка) / `check_in_progress`.
- Best-effort извлечение данных из PDF/DOCX: `contractor`, `amount`, `date`, `subject`.
- Полная история проверок в PostgreSQL, доступ через API.

---

## Технологии и почему они выбраны

| Технология | Зачем |
|---|---|
| **Python 3.11** | Требование ТЗ. Современная типизация, производительность. |
| **FastAPI** | Современный async-фреймворк с авто-документацией (OpenAPI), нативной валидацией через Pydantic, лёгкой инъекцией зависимостей. Идеален для REST API. |
| **PostgreSQL** | Требование ТЗ. Надёжная реляционная БД с поддержкой enum, foreign keys, индексов. |
| **SQLAlchemy 2.0** | ORM с типизированным API (`Mapped`, `mapped_column`), зрелая, с отличной поддержкой миграций. |
| **Alembic** | Стандартный инструмент миграций для SQLAlchemy. Позволяет версионировать схему БД. |
| **Pydantic v2** | Валидация входных/выходных данных, сериализация, генерация схемы OpenAPI. |
| **pydantic-settings** | Удобное чтение конфигурации из `.env` с типами и значениями по умолчанию. |
| **python-multipart** | Парсинг `multipart/form-data` (загрузка файлов). |
| **pdfplumber** / **python-docx** | Best-effort извлечение текста из PDF и DOCX для блока `extracted`. |
| **Docker / docker-compose** | Воспроизводимое окружение, запуск одной командой. |
| **pytest** | Лаконичные, мощные тесты. Используется через TestClient FastAPI. |

---

## Архитектура решения

```
┌──────────────┐      HTTP/JSON       ┌────────────────────────────────────┐
│  Клиент / AI │  ──────────────────▶ │            FastAPI app             │
│  модуль /    │                      │  ┌──────────────────────────────┐  │
│  фронтенд    │  ◀────────────────── │  │      routers/checks.py       │  │
└──────────────┘                      │  │  POST/GET /api/checks         │  │
                                      │  └──────────────┬───────────────┘  │
                                      │                 │                  │
                                      │   ┌─────────────▼──────────────┐   │
                                      │   │     services/              │   │
                                      │   │  classifier.py — тип по    │   │
                                      │   │                     имени   │   │
                                      │   │  validator.py   — форматы,  │   │
                                      │   │                   размер,   │   │
                                      │   │                   комплект. │   │
                                      │   │  extractor.py   — best-eff  │   │
                                      │   │                   текста    │   │
                                      │   └─────────────┬──────────────┘   │
                                      │                 │                  │
                                      │   ┌─────────────▼──────────────┐   │
                                      │   │  models.py / schemas.py    │   │
                                      │   │  SQLAlchemy ORM + Pydantic │   │
                                      │   └─────────────┬──────────────┘   │
                                      └─────────────────┼──────────────────┘
                                                        │ psycopg2
                                              ┌─────────▼─────────┐
                                              │   PostgreSQL 16   │
                                              │  checks / docs /  │
                                              │      issues       │
                                              └───────────────────┘
```

### Слои

1. **Routers** (`app/routers/checks.py`) — HTTP-эндпоинты, маппинг в/из Pydantic-схем,
   обработка ошибок (400/404/422).
2. **Services** (`app/services/`) — бизнес-логика:
   - `classifier.py` — определение типа документа по имени файла (чистая функция, без БД).
   - `validator.py` — проверка расширений, размеров, комплектности, формирование итогового статуса.
   - `extractor.py` — best-effort извлечение `contractor`/`amount`/`date`/`subject` из PDF/DOCX.
3. **Models** (`app/models.py`) — ORM SQLAlchemy: `Check`, `Document`, `Issue`.
4. **Schemas** (`app/schemas.py`) — Pydantic-схемы запросов и ответов.
5. **DB** (`app/db.py`) — engine, session, Base. Зависимость `get_db()` для FastAPI.
6. **Config** (`app/config.py`) — настройки из `.env` через `pydantic-settings`.
7. **Migrations** (`alembic/`) — версионирование схемы БД. Применяются автоматически при старте контейнера.

### Модель данных

- `checks`: `id (uuid)`, `program`, `status`, `status_label`, `reason`, `documents_count`,
  `extracted (json)`, `checked_at`.
- `documents`: `id`, `check_id (FK)`, `name`, `detected_type`, `size_kb`.
- `issues`: `id`, `check_id (FK)`, `level (error|warning)`, `message`.

Каскадное удаление: при удалении `check` автоматически удаляются его `documents` и `issues`.

---

## Запуск проекта

### Вариант 1: Docker Compose (рекомендуется)

```bash
# 1. Скопировать .env.example → .env (опционально, есть дефолты)
cp .env.example .env

# 2. Поднять сервисы
docker compose up --build
```

После старта:
- API: http://localhost:8000
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc
- PostgreSQL: `localhost:5433` (user/pass/db = `fabika`/`fabika`/`fabika`)

При старте контейнера `app` **автоматически применяются миграции** Alembic (`alembic upgrade head`).

### Вариант 2: локальный запуск (для разработки)

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# Поднимите PostgreSQL (например, через docker run или установите локально)
# Укажите DATABASE_URL в .env

# Применить миграции
alembic upgrade head

# Запустить
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

---

## Запуск тестов

### В Docker

```bash
docker compose exec app pytest
```

### Локально

```bash
pip install -r requirements.txt
pytest -v
```

Тесты используют **SQLite in-memory** + **TestClient FastAPI**, поэтому PostgreSQL
для них не требуется. Покрыты:
- классификация по имени файла (рус/лат/транслит/`ё-е`/`unknown`);
- комплектность для `federal` и `regional` (approved/rejected);
- валидации (формат, размер, warning за unknown);
- формирование итогового статуса и `reason`;
- сквозные тесты API: `POST`, `GET` список, `GET` по id, `404`, `422`.

---

## Переменные окружения (`.env.example`)

| Переменная | По умолчанию | Описание |
|---|---|---|
| `POSTGRES_USER` | `fabika` | Пользователь БД |
| `POSTGRES_PASSWORD` | `fabika` | Пароль БД |
| `POSTGRES_DB` | `fabika` | Имя БД |
| `POSTGRES_HOST` | `postgres` | Хост БД (в docker — `postgres`, локально — `localhost`) |
| `POSTGRES_PORT` | `5432` | Порт БД |
| `DATABASE_URL` | (собирается из частей) | Полный DSN. Если задан — используется в приоритете |
| `APP_HOST` | `0.0.0.0` | Хост uvicorn |
| `APP_PORT` | `8000` | Порт uvicorn |
| `APP_DEBUG` | `false` | Режим отладки (echo SQL) |
| `MAX_FILE_MB` | `20` | Макс. размер файла, МБ |
| `ALLOWED_EXTENSIONS` | `pdf,docx,jpg,jpeg,png` | Разрешённые расширения (через запятую) |
| `CORS_ORIGINS` | `*` | Разрешённые origins для CORS |
| `LOG_LEVEL` | `INFO` | Уровень логирования |

---

## Примеры запросов

### POST /api/checks

```bash
curl -X POST http://localhost:8000/api/checks \
  -F "program=federal" \
  -F "files=@Договор_47.pdf" \
  -F "files=@Спецификация.pdf" \
  -F "files=@Счёт_123.pdf" \
  -F "files=@Акт.pdf"
```

**Ответ (200):**
```json
{
  "check_id": "abc123",
  "status": "approved",
  "status_label": "Документы можно заявлять в банк",
  "reason": "",
  "issues": [],
  "documents": [
    { "name": "Договор_47.pdf", "detected_type": "contract", "size_kb": 142 },
    { "name": "Спецификация.pdf", "detected_type": "specification", "size_kb": 80 },
    { "name": "Счёт_123.pdf", "detected_type": "invoice", "size_kb": 40 },
    { "name": "Акт.pdf", "detected_type": "act", "size_kb": 30 }
  ],
  "extracted": { "contractor": null, "amount": null, "date": null, "subject": null },
  "checked_at": "2025-07-14T18:00:00Z"
}
```

### POST /api/checks с ошибкой комплектности

Если в пакете `federal` отсутствует спецификация, ответ будет `rejected`
с `reason` и массивом `issues`.

### GET /api/checks

```bash
curl http://localhost:8000/api/checks
```

```json
{
  "items": [
    {
      "id": "abc123",
      "checked_at": "2025-07-14T18:00:00Z",
      "program": "federal",
      "status": "approved",
      "documents_count": 4
    }
  ],
  "total": 1
}
```

### GET /api/checks/{id}

```bash
curl http://localhost:8000/api/checks/abc123
```

Возвращает полный результат (тот же формат, что и `POST`).

### Коды ошибок

| Код | Случай |
|---|---|
| `400` | Не передано ни одного файла |
| `404` | Проверка с указанным `id` не найдена |
| `422` | Недопустимое значение `program` (не `federal`/`regional`); невалидный `limit`/`offset` |

---

## Что не вошло в MVP (потенциальные расширения)

- **Аутентификация и роли** (специалист казначейства / руководитель / AI-модуль) —
  упоминаются в бизнес-кейсе, но не требуются в ядре ТЗ.
- **Версионность документов** — заложена структура моделей (можно добавить `parent_id`
  и таблицу `document_versions`), но полная реализация не входила в задание.
- **Асинхронная проверка** (`check_in_progress`) — статус зарезервирован, но текущая
  реализация выполняет проверку синхронно в рамках запроса. Переход на Celery/RQ тривиален.
- **Очередь AI-анализа** — интеграция с реальной ML-моделью для извлечения данных из сканов (OCR).

---

## Структура проекта

```
fabika/
├── app/
│   ├── __init__.py
│   ├── main.py              # FastAPI app
│   ├── config.py            # настройки (.env)
│   ├── db.py                # SQLAlchemy engine, session
│   ├── models.py            # ORM: Check, Document, Issue
│   ├── schemas.py           # Pydantic-схемы
│   ├── exceptions.py        # AppException + handlers (400/404/422)
│   ├── routers/
│   │   └── checks.py        # POST/GET /api/checks
│   └── services/
│       ├── classifier.py    # тип по имени файла
│       ├── validator.py     # форматы/размер/комплектность/статус
│       └── extractor.py     # best-effort извлечение contractor/amount/...
├── alembic/
│   ├── env.py
│   ├── script.py.mako
│   └── versions/
│       └── 0001_initial.py  # начальная миграция
├── tests/
│   └── test_checks.py       # pytest, ≥20 кейсов
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── alembic.ini
├── pytest.ini
├── .env.example
├── .gitignore
├── README.md
└── MOTIVATION.md
```

---

## Лицензия

Тестовое задание. Все права на бизнес-сценарий принадлежат заказчику.
