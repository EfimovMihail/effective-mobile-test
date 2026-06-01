# Effective Mobile DevOps Test Task

Простое веб-приложение с backend на Python и Nginx в роли reverse proxy.  
Проект запускается в Docker-контейнерах через Docker Compose.

# Архитектура

Проект состоит из двух сервисов:

- backend — простой HTTP-сервер на Python, слушает порт - 8080
- nginx — reverse proxy, принимает HTTP-запросы на порт - 80

Схема работы:

юзер - nginx:80 - Backend:8080

Backend не публикует порт наружу и доступен только внутри Docker-сети.
Наружу проброшен только порт 80 сервиса Nginx.

# Структура проекта
.
├── backend/
│   ├── Dockerfile
│   └── app.py
├── nginx/
│   └── nginx.conf
├── docker-compose.yml
├── README.md
└── .gitignore

# Требования

Для запуска необходимы:

Docker
Docker Compose

# Запуск проекта

Выполните команду из корневой директории проекта:

docker compose up --build

При желании для запуска в фоновом режиме можно добавить ключ -d

docker compose up --build -d
Проверка работы

После запуска выполните:

curl http://localhost

Ожидаемый ответ:

Hello from Effective Mobile!

# Остановка проекта

ctrl+ c

или

docker compose down

# Как это работает

Docker Compose поднимает два контейнера в одной Docker-сети:

backend запускает python HTTP-сервер на порту 8080.
nginx принимает запросы на порту 80.
Nginx прксирует запросы на backend по имени сервиса внутри Docker-сети:
backend:8080

Порт backend не пробрасывается на хост, поэтому напрямую через localhost:8080 он недоступен.
Доступ снаружи осуществляется только через Nginx.
