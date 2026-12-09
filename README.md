# Kittygram

Kittygram — социальная сеть для любителей котиков. Пользователи регистрируются,
добавляют котиков с фотографиями, указывают достижения и смотрят чужие профили.
Проект состоит из React-фронтенда, Django REST API и PostgreSQL, запускается в
Docker-контейнерах за Nginx. Настроен CI/CD: при пуше запускаются линтеры и
тесты, а при пуше в `main`/`master` собираются и публикуются образы Docker Hub,
после чего в Telegram приходит уведомление.

## Возможности

- регистрация и авторизация по токену;
- создание, редактирование и удаление котиков;
- загрузка фотографий котиков;
- достижения котиков;
- пагинация списка котиков;
- админка Django;
- раздача статики и медиа через Nginx;
- автоматические тесты backend и frontend;
- CI/CD через GitHub Actions и Docker Hub.

## Стек

- Python 3.9, Django 3.2, Django REST Framework, djoser;
- PostgreSQL 13;
- Node.js 18, React;
- Nginx, Docker, Docker Compose;
- pytest, pytest-django, ruff, pycodestyle, pre-commit;
- GitHub Actions, Docker Hub, Telegram Bot API.

## Структура проекта

```text
kittygram_final/
├── .env.example
├── .github/workflows/main.yml
├── .pre-commit-config.yaml
├── backend/
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── cats/
│   ├── kittygram_backend/
│   ├── manage.py
│   └── requirements.txt
├── docker-compose.yml
├── docker-compose.production.yml
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   └── src/
├── nginx/
│   ├── Dockerfile
│   └── nginx.conf
├── kittygram_workflow.yml
├── README.md
├── setup.cfg
└── tests.yml
```

## Запуск локально

1. Создайте `.env` на основе примера:

   ```bash
   cp .env.example .env
   ```

2. Запустите контейнеры:

   ```bash
   docker compose up --build -d
   ```

3. Откройте <http://localhost:9000/>.
   - API: <http://localhost:9000/api/>
   - Админка: <http://localhost:9000/admin/>

4. Создайте суперпользователя:

   ```bash
   docker compose exec backend python manage.py createsuperuser
   ```

При старте backend автоматически ждёт PostgreSQL, выполняет миграции,
собирает статику и запускает gunicorn.

Остановка:

```bash
docker compose down
```

Остановка с удалением данных:

```bash
docker compose down -v
```

## Переменные окружения

Файл `.env` подключается к контейнерам `db` и `backend` через `env_file`.

| Переменная | Назначение |
|------------|------------|
| `POSTGRES_DB` | имя базы данных |
| `POSTGRES_USER` | пользователь PostgreSQL |
| `POSTGRES_PASSWORD` | пароль PostgreSQL |
| `DB_NAME` | альтернативное имя базы для Django |
| `DB_HOST` | хост базы, в compose — `db` |
| `DB_PORT` | порт базы, обычно `5432` |
| `USE_SQLITE` | `True` — SQLite для локальных тестов, `False` — PostgreSQL |
| `SECRET_KEY` | секретный ключ Django |
| `DEBUG` | `True`/`False` |
| `ALLOWED_HOSTS` | разрешённые хосты через запятую |
| `TIME_ZONE` | часовой пояс, например `Europe/Moscow` |
| `DOCKERHUB_USERNAME` | логин Docker Hub для production-compose |

Пример для локального запуска:

```dotenv
POSTGRES_DB=kittygram
POSTGRES_USER=kittygram_user
POSTGRES_PASSWORD=kittygram_password
DB_NAME=kittygram
DB_HOST=db
DB_PORT=5432
USE_SQLITE=False
SECRET_KEY=change-me
DEBUG=False
ALLOWED_HOSTS=localhost,127.0.0.1
TIME_ZONE=Europe/Moscow
DOCKERHUB_USERNAME=ivs-ya
```

Для production обязательно замените `SECRET_KEY`, пароль PostgreSQL и добавьте
домен в `ALLOWED_HOSTS`.

## Docker volumes

- `pg_data` — данные PostgreSQL, подключён к `db`;
- `static` — статика Django (админка, DRF) и собранный frontend; подключён к
  `backend`, `frontend` и `gateway`;
- `media` — загруженные пользователями файлы; подключён к `backend` и
  `gateway`.

В `backend` статика монтируется в `/app/static` (`STATIC_ROOT = BASE_DIR / 'static'`),
медиа — в `/app/media` (`MEDIA_ROOT = BASE_DIR / 'media'`). Backend зависит от
`db`. Gateway монтирует `static` в `/static`, `media` — в `/media` и зависит от
`backend`.

## Nginx

`nginx/nginx.conf`:

- проксирует `/api/` и `/admin/` на `backend:8000`;
- раздаёт `/media/` из volume `media`;
- раздаёт статику админки и DRF из `/static/`;
- раздаёт собранный frontend из `location /`;
- скрывает версию Nginx (`server_tokens off`);
- разрешает загрузку файлов до 10 МБ (`client_max_body_size 10M`).

Если проект стоит за внешним Nginx на сервере, добавьте проксирование с
сохранением `Host`, иначе Django может сформировать неправильные ссылки на
картинки:

```nginx
server {
    listen 80;
    server_name kittygram.example.com;

    location / {
        proxy_set_header Host $http_host;
        proxy_pass http://127.0.0.1:9000;
    }
}
```

## Запуск готовых образов

Образы собираются workflow и публикуются в Docker Hub под логином из секрета
`DOCKER_USERNAME`. Для запуска на сервере:

```bash
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d
```

В `.env` должен быть указан `DOCKERHUB_USERNAME`, например:

```dotenv
DOCKERHUB_USERNAME=ivs-ya
```

## CI/CD

Workflow `.github/workflows/main.yml`:

1. запускается при пуше в любую ветку;
2. проверяет форматирование `ruff format --check backend`;
3. проверяет код `ruff check backend`;
4. проверяет стиль `pycodestyle backend`;
5. запускает тесты backend на Python 3.9 и 3.10 (matrix);
6. запускает тесты frontend;
7. только для `main`/`master` собирает и публикует образы:
   - `${DOCKER_USERNAME}/kittygram_backend`;
   - `${DOCKER_USERNAME}/kittygram_frontend`;
   - `${DOCKER_USERNAME}/kittygram_gateway`;
8. отправляет уведомление в Telegram с автором пуша, сообщением коммита и
   ссылкой на коммит.

Для работы добавьте секреты в GitHub → `Settings → Secrets and variables →
Actions`:

| Секрет | Значение |
|--------|----------|
| `DOCKER_USERNAME` | логин Docker Hub |
| `DOCKER_PASSWORD` | пароль или access token Docker Hub |
| `TELEGRAM_TOKEN` | токен Telegram-бота |
| `TELEGRAM_TO` | id чата для уведомлений |

`kittygram_workflow.yml` в корне — копия workflow для проверки.

## Тесты и линтеры

Backend:

```bash
USE_SQLITE=True python backend/manage.py test cats
```

Frontend:

```bash
cd frontend
npm test -- --watchAll=false
```

Установка линтеров и проверки кода:

```bash
pip install ruff==0.17.6 pycodestyle==2.11.1
ruff format --check backend
ruff check backend
pycodestyle backend
```

`pycodestyle` читает настройки из `setup.cfg` (максимальная длина строки 120,
миграции исключены).

## Pre-commit

Установка и включение хуков:

```bash
pip install pre-commit
pre-commit install
```

Ручной запуск:

```bash
pre-commit run --all-files
```

Хуки автоматически форматируют код через `ruff`, проверяют его через `ruff` и
`pycodestyle` перед каждым коммитом.

## API

Регистрация:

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

Далее токен передаётся в заголовке `Authorization: Token <токен>`.

Основные эндпоинты:

- `GET /api/cats/` — список котиков с пагинацией;
- `POST /api/cats/` — добавить котика;
- `GET /api/cats/{id}/` — информация о котике;
- `PATCH /api/cats/{id}/` — изменить котика;
- `DELETE /api/cats/{id}/` — удалить котика;
- `GET /api/achievements/` — список достижений.

## tests.yml

Для локальной проверки:

```yaml
repo_owner: IVS-ya
kittygram_domain: https://localhost
taski_domain: https://localhost
dockerhub_username: ivs-ya
```

Перед финальной проверкой курса замените `kittygram_domain` и `taski_domain`
на публичные HTTPS-адреса проектов. Тесты курса проверяют живой деплой и
публичные образы Docker Hub, поэтому с `localhost` они не проходят.
