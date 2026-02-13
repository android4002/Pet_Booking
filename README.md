# Pet Booking

Сервис бронирования pet-friendly отелей на FastAPI.

## Что делает проект
- Регистрация и авторизация пользователей (JWT в cookie)
- Поиск отелей по локации и датам
- Получение списка номеров в отеле с расчетом стоимости и доступности
- Создание, просмотр и удаление бронирований
- Админ-панель (`sqladmin`)
- Импорт данных из CSV
- Фоновые задачи (Celery)
- Мониторинг через Prometheus + Grafana

## Технологии
- Python 3.9
- FastAPI
- SQLAlchemy (async) + asyncpg
- PostgreSQL
- Alembic
- Redis + fastapi-cache2
- Celery + Flower
- Prometheus + Grafana
- Pytest + httpx
- Docker / Docker Compose

## Структура проекта
```text
app/
  admin/         # auth и views для админки
  bookings/      # бизнес-логика бронирований
  dao/           # базовый DAO слой
  hotels/        # отели и номера
  images/        # загрузка изображений
  importer/      # импорт CSV в БД
  migrations/    # alembic миграции
  pages/         # server-side страницы (Jinja2)
  prometheus/    # тестовые endpoint'ы для метрик
  tasks/         # celery задачи
  tests/         # unit/integration тесты
  users/         # auth, users, dependencies
  main.py        # точка входа FastAPI
```

## Запуск через Docker (рекомендуется)

### 1. Подготовь env-файл
Создай файл `.env-non-dev` в корне проекта (можно взять `.env-example` как шаблон) и заполни значения.

### 2. Подними сервисы
```bash
docker compose up --build
```

После запуска:
- API: `http://localhost:7777`
- Swagger: `http://localhost:7777/docs`
- Flower: `http://localhost:5555`
- Prometheus: `http://localhost:9090`
- Grafana: `http://localhost:3000`

## Локальный запуск (без Docker)

### 1. Установи зависимости
```bash
python3.9 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Создай `.env`
Скопируй `.env-example` в `.env` и заполни значения.

### 3. Прогони миграции
```bash
alembic upgrade head
```

### 4. Запусти API
```bash
uvicorn app.main:app --reload
```

## Переменные окружения
Минимально нужны:
- `MODE` (`DEV` / `TEST` / `PROD`)
- `LOG_LEVEL`
- `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASS`, `DB_NAME`
- `TEST_DB_HOST`, `TEST_DB_PORT`, `TEST_DB_USER`, `TEST_DB_PASS`, `TEST_DB_NAME`
- `REDIS_HOST`, `REDIS_PORT`
- `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`
- `SENTRY_DSN`
- `SECRET_KEY`, `ALGORITHM`

## Основные endpoint'ы
Базовый префикс API: `/api/v1`

- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/logout`
- `GET /users/me`
- `GET /hotels/{location}`
- `GET /hotels/{hotel_id}/rooms`
- `GET /bookings`
- `POST /bookings`
- `DELETE /bookings/{booking_id}`
- `POST /import/{table_name}`
- `POST /images/hotels`

## Тесты
```bash
pytest -q
```

Примечание: проект зафиксирован на `pydantic==1.x` (см. `requirements.txt`).

## Полезные заметки
- Статика находится в `app/static`
- HTML-шаблоны в `app/templates`
- Celery конфиг: `app/tasks/celery.py`
- Docker-команды запуска приложения/воркера: `docker/app.sh`, `docker/celery.sh`
