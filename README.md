# wordpress-horbachevska

Розрахунково-графічна робота з дисципліни «Операційні системи» — розгортання WordPress за допомогою Docker Compose.

Горбачевська Анна, група ПП-21, НУ «Львівська політехніка».

## Склад

- `docker-compose.yml` — сервіси `db-horbachevska` (MySQL 8.0), `wordpress-horbachevska` (WordPress 5.1.1-fpm-alpine), `webserver-horbachevska` (Nginx 1.15.12-alpine), томи `wordpress`, `dbdata`, мережа `app-network`.
- `nginx-conf/nginx.conf` — HTTP → HTTPS редирект і проксування PHP у контейнер WordPress.
- `.dockerignore`, `.gitignore` — файл `.env` з паролями в репозиторій не додається.

## Запуск

1. Додати в hosts: `127.0.0.1 anna-horbachevska.local www.anna-horbachevska.local`
2. Згенерувати сертифікат у `nginx-conf/`:
   `openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout anna-horbachevska.key -out anna-horbachevska.crt -subj "/CN=anna-horbachevska.local"`
3. Створити `.env` (MYSQL_DATABASE, MYSQL_ROOT_PASSWORD, MYSQL_USER, MYSQL_PASSWORD).
4. `docker compose up -d` і відкрити https://anna-horbachevska.local
