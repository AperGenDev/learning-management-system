# Learning Management System

Учебный backend для управления онлайн-курсами. Система включает REST API, сервис рекомендаций и сервис уведомлений в реальном времени.

## Возможности

- Регистрация и вход по email с JWT-аутентификацией и ролями `student`, `teacher`, `admin`.
- Каталог курсов и категорий, управление курсами и учебными модулями.
- Запись студентов на курсы и просмотр списка учащихся.
- Персональные рекомендации через отдельный gRPC-сервис.
- Уведомления о событиях через RabbitMQ и WebSocket.
- PostgreSQL и миграции схемы через Alembic.

## Архитектура

| Сервис | Назначение | Порт на хосте по умолчанию |
|---|---|---:|
| `api-service` | REST API на FastAPI; при старте применяет миграции Alembic | 8000 |
| `grpc-service` | gRPC-сервис рекомендаций | 50051 |
| `notification-service` | WebSocket и потребитель событий RabbitMQ | 8001 |
| `postgres` | База данных PostgreSQL 15 | 5433 |
| `rabbitmq` | Брокер сообщений с панелью управления | 5672, 15672 |

Все сервисы описаны в `docker-compose.yml` и собираются из `Dockerfile.api`, `Dockerfile.grpc` и `Dockerfile.notification`.

Основные каталоги: `backend/` — API и бизнес-логика; `recommendation_service/` — gRPC рекомендации; `notification_service/` — WebSocket уведомления; `notification_client/` — клиент уведомлений; `grpc_contracts/` — protobuf-контракт и сгенерированный код; `migrations/` — миграции БД.

## Требования

- Docker Desktop с Docker Compose.
- Файл `.env` в корне проекта. В текущей версии проекта он используется Compose для настройки контейнеров; не публикуйте его, так как он содержит секреты.

В `.env` должны быть заданы переменные, используемые `docker-compose.yml`: `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `SECRET_KEY`, `ALGORITHM`, `ACCESS_TOKEN_EXPIRE_MINUTES`, `RABBITMQ_USER`, `RABBITMQ_PASSWORD`, `EVENTS_EXCHANGE`, `NOTIFICATION_QUEUE` и переменные опубликованных портов (`DB_PUBLISHED_PORT`, `GRPC_PUBLISHED_PORT`, `RABBITMQ_PUBLISHED_PORT`, `RABBITMQ_MANAGEMENT_PUBLISHED_PORT`, `API_PUBLISHED_PORT`, `NOTIFICATION_PUBLISHED_PORT`). Внутри Docker-сети адреса сервисов настраиваются самим Compose.

## Запуск

Команды выполняются из корня проекта.

1. Убедитесь, что `.env` существует и в нём задан `SECRET_KEY`.
2. Соберите образы и запустите приложение:

   ```powershell
   docker compose up --build -d
   ```

3. Создайте демонстрационные данные:

   ```powershell
   docker compose exec api-service python -m backend.seed_data
   ```

   Скрипт добавляет роли, категории, пользователей, курсы, модули и записи студентов. Если роли уже есть, повторный запуск ничего не меняет.

Проверить состояние контейнеров можно командой `docker compose ps`, а журналы — `docker compose logs -f api-service`.

## Адреса

- Swagger API: <http://localhost:8000/docs>
- OpenAPI JSON: <http://localhost:8000/openapi.json>
- Проверка сервиса уведомлений: <http://localhost:8001/health>
- WebSocket уведомлений: `ws://localhost:8001/ws?token=<JWT>`
- Панель RabbitMQ: <http://localhost:15672> (логин и пароль задаются в `.env`)

Для входа в Swagger вызовите `POST /login`, скопируйте выданный JWT и нажмите **Authorize**.

## Демонстрационные пользователи

Создаются командой `python -m backend.seed_data` (см. запуск через `docker compose exec` выше).

| Роль | Email | Пароль |
|---|---|---|
| Студент | `student@example.com` | `student123` |
| Студент | `student2@example.com` | `student123` |
| Преподаватель | `teacher@example.com` | `teacher123` |
| Администратор | `admin@example.com` | `admin123` |

Это тестовые пароли для локального учебного запуска.

## Основные API-маршруты

| Метод и путь | Назначение |
|---|---|
| `POST /register`, `POST /login`, `GET /me` | Регистрация, вход и текущий пользователь |
| `GET /courses/` | Каталог курсов; поддерживается фильтр `category_id` |
| `GET /courses/{course_id}` | Информация о курсе |
| `POST /courses/`, `PATCH /courses/{course_id}`, `DELETE /courses/{course_id}` | Управление курсами с проверкой прав |
| `GET/POST /courses/{course_id}/modules` | Просмотр и добавление модулей |
| `POST /courses/{course_id}/enroll` | Запись студента на курс |
| `GET /courses/{course_id}/students` | Список студентов курса для преподавателя/администратора |
| `GET/POST /categories/` | Просмотр и создание категорий |
| `GET /recommendations?limit=5` | Рекомендации текущему студенту |
| `GET /me/courses` | Курсы текущего пользователя |

Полный список маршрутов и схем запросов доступен в Swagger.

## Остановка и данные

```powershell
# Остановить контейнеры, сохранив данные PostgreSQL
 docker compose down

# Остановить контейнеры и удалить том PostgreSQL
 docker compose down -v
```

В Compose используется именованный том `postgres_data`. Команда `down -v` удалит данные базы.

## Разработка

Если менялся protobuf-контракт, сгенерируйте Python-файлы из корня проекта:

```powershell
python -m grpc_contracts.generate
```

Для локального запуска Python-компонентов установите зависимости из `requirements.txt`; сами сервисы и инфраструктуру можно запускать отдельно, учитывая адреса и порты из `.env` и `docker-compose.yml`.
