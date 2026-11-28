П-311 Давыдова Софья

# TaskFlow API

REST API для управления задачами команды. В API можно создавать проекты, назначать исполнителей, добавлять метки и обсуждать задачи в комментариях.

Стек — Python 3.12, FastAPI, PostgreSQL 16, SQLAlchemy 2, Alembic и Docker Compose. Требования к проекту описаны в [TASK.md](TASK.md).

## Быстрый старт

Для запуска нужны Docker и Docker Compose. Выполните команду из каталога проекта.

```bash
docker compose up --build -d
```

Compose запускает PostgreSQL и API. После готовности базы контейнер `api` применяет миграции (`alembic upgrade head`) и запускает сервер. Чтобы задать свои параметры PostgreSQL или логирования, перед запуском скопируйте `.env.example` в `.env` и отредактируйте его.

Проверьте доступность API через `/health`.

```bash
curl --retry 15 --retry-connrefused --retry-delay 1 -fsS http://localhost:8000/health
```

Рабочий сервис возвращает `{"status":"ok","database":"ok"}`. Если API не отвечает, посмотрите вывод `docker compose logs api db`.

Запросы можно выполнить из [Swagger UI](http://localhost:8000/docs). Схема доступна в [OpenAPI JSON](http://localhost:8000/openapi.json).

`docker compose down` останавливает сервисы и сохраняет данные PostgreSQL в томе `pgdata`. Команда `docker compose down -v` удаляет этот том вместе с данными.

## Примеры запросов

Выполняйте команды в одной сессии терминала. Примеры используют `curl` для запросов и `jq` для чтения ID из ответов API.

Создайте проект и задачу. Оба запроса возвращают `201`, а новая задача получает статус `open`.

```bash
api_url=http://localhost:8000

project_id=$(curl -fsS "$api_url/v1/projects" \
  -H 'Content-Type: application/json' \
  -d '{"name":"Website"}' | jq -er '.id')

task_id=$(curl -fsS "$api_url/v1/tasks" \
  -H 'Content-Type: application/json' \
  -d "{\"project_id\":$project_id,\"title\":\"Fix login\",\"priority\":\"high\"}" | jq -er '.id')
```

Получите открытые задачи проекта, затем переведите созданную задачу в `done`.

```bash
curl -fsS "$api_url/v1/tasks?project_id=$project_id&status=open"

curl -fsS -X PATCH "$api_url/v1/tasks/$task_id" \
  -H 'Content-Type: application/json' \
  -d '{"status":"done"}'
```

Удалите созданный проект вместе с его задачами и комментариями к ним. При удалении API возвращает `204` без тела.

```bash
curl -fsSi -X DELETE "$api_url/v1/projects/$project_id"
```

## Эндпоинты

`{resource}` принимает значения `users`, `projects`, `labels`, `tasks` и `comments`.

| Метод | URL | Успешный ответ |
|---|---|---|
| `GET` | `/v1/{resource}` | `200`, список записей |
| `GET` | `/v1/{resource}/{id}` | `200`, одна запись |
| `POST` | `/v1/{resource}` | `201`, созданная запись |
| `PATCH` | `/v1/{resource}/{id}` | `200`, обновлённая запись |
| `DELETE` | `/v1/{resource}/{id}` | `204`, без тела |

- `GET /v1/tasks` принимает необязательные фильтры `project_id` и `status`. Их можно использовать по отдельности или вместе.
- `GET /v1/comments` принимает необязательный фильтр `task_id`.
- `GET /health` возвращает `200`, если БД доступна, и `503` с `{"status":"error","database":"unavailable"}`, если запрос к БД завершился ошибкой.
- `404` означает, что запись не найдена. `422` означает ошибку входных данных, например неверный статус или лишнее поле `id`. `409` означает конфликт, например повторяющийся `email` или ссылку на несуществующий проект.

## Модель данных

| Таблица | Назначение |
|---|---|
| `users` | Пользователи с ролями `operator` и `admin` |
| `projects` | Проекты, при удалении которых удаляются их задачи и комментарии к ним |
| `labels` | Метки с цветом `#RRGGBB` |
| `tasks` | Задачи проекта со статусами `open`, `in_progress`, `done` и приоритетами `low`, `medium`, `high` |
| `comments` | Комментарии к задаче, которые удаляются вместе с ней |

При удалении исполнителя или метки соответствующее поле задачи становится `null`. Удаление автора с комментариями возвращает `409`.

## Запуск без Docker

Нужны Python 3.12 и запущенный PostgreSQL 16. Подготовьте базу и пользователя с правами на создание таблиц, затем подставьте их параметры в `DATABASE_URL`.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

export DATABASE_URL=postgresql+psycopg://taskflow:change_me@localhost:5432/taskflow
alembic upgrade head
uvicorn app.main:app --reload
```

## Миграции

Схема создаётся миграциями из [alembic/versions](alembic/versions). Для ручного применения используйте `alembic upgrade head` с переменной окружения `DATABASE_URL` или `docker compose exec api alembic upgrade head` в запущенном Compose.

Чтобы проверить откат, укажите в `DATABASE_URL` отдельную тестовую базу. `alembic downgrade base` удаляет таблицы приложения и их данные.

```bash
alembic upgrade head
alembic downgrade base
alembic upgrade head
```

## Тесты и CI

Для тестов нужен работающий Docker. `pytest` запускает одноразовый PostgreSQL 16 через `testcontainers` и применяет миграции к этой отдельной базе.

Сценарий GitHub Actions выполняет линтинг, проверку типов и тесты на `push` и `pull_request`. Те же проверки можно запустить из виртуального окружения. [Конфигурация CI](.github/workflows/ci.yml).

```bash
pip install -r requirements-dev.txt
ruff check . && ruff format --check .
mypy app
pytest -v
```

## Логирование

Логи пишутся в `stderr`. При локальном запуске `LOG_FILE` позволяет дублировать их в файл. Базовый `docker-compose.yml` передаёт в контейнер `api` переменные `LOG_LEVEL`, `LOG_FORMAT` и `LOG_SQL`.

| Переменная | Значения | По умолчанию | Назначение |
|---|---|---|---|
| `LOG_LEVEL` | `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL` | `INFO` | Минимальный уровень сообщений |
| `LOG_FORMAT` | `text`, `json` | `text` | Формат строки лога |
| `LOG_SQL` | `true`, `false` | `false` | Логировать SQL-запросы SQLAlchemy |
| `LOG_FILE` | путь | пусто | Дополнительно писать логи в файл |

Состав логов зависит от уровня.

- `DEBUG` — поиск записей, применяемые поля PATCH, параметры фильтров, проверка БД при старте.
- `INFO` — запуск и остановка, создание, изменение и удаление записей, успешный `/health`, успешные запросы (2xx, 3xx).
- `WARNING` — `404`, `409`, `422` и другие ответы `4xx`.
- `ERROR` — недоступная БД в `/health`, ответы `5xx` и необработанные исключения.
- `CRITICAL` — остановка приложения при недоступности БД во время запуска.

Чтобы включить подробные логи в формате JSON, запустите Compose с такими параметрами.

```bash
LOG_LEVEL=DEBUG LOG_FORMAT=json docker compose up --build
```

## Структура проекта

```text
.
├── app/
│   ├── routers/          # эндпоинты по ресурсам
│   ├── models.py         # модели SQLAlchemy
│   └── schemas.py        # Pydantic-модели запросов и ответов
├── alembic/versions/     # миграции схемы PostgreSQL
├── tests/               # интеграционные тесты API и логирования
├── .github/workflows/   # проверки CI
└── docker-compose.yml   # сервисы API и PostgreSQL
```
