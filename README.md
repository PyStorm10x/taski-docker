# Taski

Спринт-трекер: список задач с возможностью создавать, редактировать, отмечать выполненными и удалять таски.

Учебный проект, развёрнутый на удалённом сервере с CI/CD: после каждого пуша в репозиторий GitHub Actions собирает образы, публикует их на Docker Hub и деплоит проект на сервер.

## Технологии

- Backend: Python, Django, Django REST Framework
- Frontend: React
- База данных: PostgreSQL
- Развёртывание: Docker, Docker Compose, Nginx
- CI/CD: GitHub Actions

## Локальный запуск

Клонируйте репозиторий:

```bash
git clone git@github.com:pystorm10x/taski.git
cd taski
```

Создайте файл `.env` в корне проекта и заполните переменные:

```env
POSTGRES_DB=<название базы>
POSTGRES_USER=<пользователь базы>
POSTGRES_PASSWORD=<пароль базы>

DB_NAME=<название базы>
DB_HOST=db
DB_PORT=5432

SECRET_KEY=<секретный ключ Django>
DEBUG=True
```

Важно: значения переменных не должны содержать символ `$` — Docker Compose интерпретирует его как подстановку переменной и вырежет часть значения.

Соберите и запустите контейнеры:

```bash
docker compose -f docker-compose.yml up -d
```

Проект будет доступен на http://localhost:8080

## Развёртывание на сервере

1. На сервере установите Docker и Docker Compose.

2. Скопируйте файл `docker-compose.production.yml` и `.env` на сервер:

```bash
scp docker-compose.production.yml <user>@<ip>:/home/<user>/taski/
scp .env <user>@<ip>:/home/<user>/taski/
```

3. Запустите проект:

```bash
cd ~/taski
docker compose -f docker-compose.production.yml up -d --build
```

## CI/CD

В файле `.github/workflows/main.yml` реализованы:

- автоматический запуск тестов backend при каждом пуш;
- сборка и публикация образов `taski_backend`, `taski_frontend`, `taski_gateway` на Docker Hub;
- деплой на сервер по SSH: копирование compose-файла и перезапуск контейнеров.

Секреты (домены, логин Docker Hub и т. д.) хранятся в GitHub Secrets репозитория.

## Авторы

- [pystorm10x](https://github.com/pystorm10x)
