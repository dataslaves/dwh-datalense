# DataLens + Trino (dwh-metalake)

Контейнеры разворачивают opensource DataLens и подключают их к сети `dwh-platform-net`, в которой уже работает Trino (`cedrus`) из каталога `dwh-metalake`.

## Предварительно
- Docker + Docker Compose
- Сначала поднимите `dwh-metalake` (`docker compose up -d` в его каталоге), чтобы создалась сеть `dwh-platform-net` и запустился Trino.

## Запуск
1. Запустите:
   ```bash
   docker compose up -d
   ```
   UI будет доступен на http://127.0.0.1:6210 (порт можно поменять через `UI_PORT` в `.env`).
2. Первичная авторизация: логин `admin`, пароль `admin` (см. `AUTH_ADMIN_PASSWORD`).

## Подключение к Trino
- В DataLens создайте новое подключение `Trino`.
- Хост: `host.docker.internal` (контейнер Trino в сети `dwh-platform-net`), порт: `6100`.
- Каталог: `dwh`, схема: нужная (например, `default`).
- Пользователь: `superadmin` (пароль не требуется, если в Trino не включена аутентификация).
