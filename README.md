# Kittygram

Учебный проект: веб-приложение для публикации фотографий котиков и их достижений.
Бэкенд на Django REST Framework, фронтенд на React, база PostgreSQL.
Контейнеры запускаются через Docker Compose, Nginx раздаёт статику и медиа,
проксирует API и админку. GitHub Actions проверяет код, запускает тесты,
публикует три образа в Docker Hub и отправляет уведомление в Telegram.

## Локальный запуск

Установите и запустите Docker Desktop. В корне репозитория выполните:

```bash
cp .env.example .env
docker compose up --build -d
docker compose ps -a
```

Миграции и сбор статики выполняются при запуске backend. Контейнер frontend
копирует собранные файлы в общий volume и завершается с кодом 0.
Приложение: http://localhost:9000/; админка: http://localhost:9000/admin/.
Создание администратора и проверка бэкенда:

```bash
docker compose exec backend python manage.py createsuperuser
docker compose exec backend python manage.py test
```

Остановка: `docker compose down` (данные сохраняются в volumes).

## CI/CD

В Settings → Secrets and variables → Actions создайте Repository secrets:

- `DOCKER_USERNAME`: логин Docker Hub;
- `DOCKER_PASSWORD`: токен доступа Docker Hub с правом записи;
- `TELEGRAM_TOKEN`: токен Telegram-бота;
- `TELEGRAM_TO`: ID чата с ботом (сначала отправьте ему сообщение).

Создайте три публичных репозитория образов на Docker Hub:
`kittygram_backend`, `kittygram_frontend`, `kittygram_gateway`.
Пуш в `main` запускает `.github/workflows/main.yml`: Ruff и Django tests,
React tests, затем сборку и публикацию всех трёх образов. Уведомление
отправляется после успешного завершения всех сборок. Копия workflow
находится в `kittygram_workflow.yml`.

## Конфигурация сервера (при необходимости)

`docker-compose.production.yml` использует опубликованные образы без `build`.
Перед запуском установите реальные `DOCKERHUB_USERNAME`, `SECRET_KEY`,
`POSTGRES_PASSWORD`, `ALLOWED_HOSTS` и `CSRF_TRUSTED_ORIGINS` в `.env`.
Не публикуйте `.env` и токены. Для Django 3.2 список доверенных CSRF-хостов
указывается без схемы. На сервере внешний Nginx с HTTPS должен направлять
запросы домена Kittygram на `127.0.0.1:9000`, передавая исходные Host и
X-Forwarded-Proto. Taski должен иметь отдельный адрес на том же сервере.

```bash
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d
```

Обновление контейнеров на удалённом сервере этой версией workflow не
автоматизируется: по заданию на публикацию образов настроен CI/CD до Docker Hub.
Для публичного продакшена следует обновить устаревшие зависимости и образы,
которые сохранены для совместимости с учебным проектом.

## Тестирование

Внутренние тесты бэкенда: `python manage.py test` из `backend/`.
Фронтенд: `npm ci` и `npm test -- --watchAll=false --runInBand` из `frontend/`.
Ruff: `ruff check backend` из корня проекта.

Оригинальные интеграционные тесты из `tests/` дополнительно проверяют
публичные HTTPS-адреса Taski и Kittygram на одном сервере и наличие образов.
После реального размещения создайте `tests.yml` по `tests.yml.example`,
заполните его фактическими адресами и логином Docker Hub, установите зависимости
из `backend/requirements.txt` в Python 3.10 и запустите `pytest` в корне.
Без внешних сервисов полный набор интеграционных тестов не пройдёт.
