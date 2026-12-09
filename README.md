# Kittygram

Kittygram — социальная сеть для любителей котиков. Проект состоит из
React-фронтенда, Django REST API и PostgreSQL, разворачивается в Docker-контейнерах
за Nginx. Настроен CI/CD: при пуше в `main` запускаются линтер и тесты,
собираются и публикуются образы на Docker Hub, после чего приходит уведомление
в Telegram.

## Структура проекта

```
kittygram_final/
├── .env.example
├── .github/workflows/main.yml
├── backend/                 # Django REST API
│   ├── Dockerfile
│   ├── cats/
│   ├── kittygram_backend/
│   ├── manage.py
│   └── requirements.txt
├── docker-compose.yml            # Локальная сборка контейнеров
├── docker-compose.production.yml # Запуск готовых образов
├── frontend/                # React-приложение
├── nginx/                   # Gateway: раздача статики и проксирование API
├── kittygram_workflow.yml   # Копия workflow для проверки
├── tests.yml                # Данные для проверки проекта
└── README.md
```

## Технологии

- Python 3.9, Django 3.2, Django REST Framework, djoser;
- PostgreSQL 13;
- Node.js 18, React;
- Nginx, Docker, Docker Compose;
- GitHub Actions, Docker Hub, Telegram Bot API.

## Запуск локально

1. Создайте файл `.env` на основе `.env.example`:

   ```bash
   cp .env.example .env
   ```

2. Соберите и запустите контейнеры:

   ```bash
   docker compose up --build -d
   ```

3. Проект будет доступен по адресу <http://localhost:9000/>.
   - API: <http://localhost:9000/api/>
   - Админка: <http://localhost:9000/admin/>

4. Создайте суперпользователя:

   ```bash
   docker compose exec backend python manage.py createsuperuser
   ```

Миграции и сбор статики выполняются автоматически при старте backend.

Остановить контейнеры:

```bash
docker compose down
```

Удалить контейнеры вместе с данными:

```bash
docker compose down -v
```

## Переменные окружения

| Переменная | Назначение |
|------------|------------|
| `POSTGRES_DB` | имя базы данных |
| `POSTGRES_USER` | пользователь PostgreSQL |
| `POSTGRES_PASSWORD` | пароль PostgreSQL |
| `DB_HOST` | хост базы (в compose — `db`) |
| `DB_PORT` | порт базы (5432) |
| `SECRET_KEY` | секретный ключ Django |
| `DEBUG` | режим отладки (`True`/`False`) |
| `ALLOWED_HOSTS` | разрешённые хосты через запятую |

## Docker volumes

- `pg_data` — данные PostgreSQL;
- `static` — статика админки и собранный фронтенд; подключена к backend,
  frontend и gateway;
- `media` — загруженные пользователями файлы; подключена к backend и gateway.

## Запуск готовых образов

Для сервера используется `docker-compose.production.yml` с образами
`ivs-ya/kittygram_backend`, `ivs-ya/kittygram_frontend`,
`ivs-ya/kittygram_gateway`:

```bash
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d
```

## CI/CD

Workflow `.github/workflows/main.yml` запускается при пуше в `main` и:

1. проверяет backend линтером `ruff`;
2. запускает тесты backend;
3. запускает тесты frontend;
4. собирает и публикует на Docker Hub образы:
   - `ivs-ya/kittygram_backend`;
   - `ivs-ya/kittygram_frontend`;
   - `ivs-ya/kittygram_gateway`;
5. отправляет сообщение в Telegram.

Перед первым запуском добавьте в GitHub-репозиторий секреты
(`Settings → Secrets and variables → Actions`):

| Секрет | Значение |
|--------|----------|
| `DOCKER_PASSWORD` | пароль или access token Docker Hub |
| `TELEGRAM_TOKEN` | токен Telegram-бота |
| `TELEGRAM_TO` | id чата, куда отправлять уведомление |

## Тесты

Backend:

```bash
python backend/manage.py test
```

Frontend:

```bash
cd frontend
npm test -- --watchAll=false
```

Линтер:

```bash
ruff check backend
```

## API

Регистрация пользователя:

```http
POST /api/users/
Content-Type: application/json

{
    "username": "cat_lover",
    "password": "strong_password"
}
```

Получение токена:

```http
POST /api/token/login/
Content-Type: application/json

{
    "username": "cat_lover",
    "password": "strong_password"
}
```

Дальше токен передаётся в заголовке `Authorization: Token <токен>`.

Основные эндпоинты:

- `GET /api/cats/` — список котиков с пагинацией;
- `POST /api/cats/` — добавить котика;
- `GET /api/cats/{id}/` — информация о котике;
- `PATCH /api/cats/{id}/` — изменить котика;
- `DELETE /api/cats/{id}/` — удалить котика;
- `GET /api/achievements/` — список достижений.

## `tests.yml`

Файл `tests.yml` заполнен значениями для локальной проверки:

```yaml
repo_owner: IVS-ya
kittygram_domain: https://localhost
taski_domain: https://localhost
dockerhub_username: ivs-ya
```

Для проверки на реальном сервере замените `kittygram_domain` и `taski_domain`
на публичные HTTPS-адреса проектов.
