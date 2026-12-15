# infra

> **Язык / Language:** Русский | [English](i18n/en/README.md)

Инфраструктура проекта: Docker Compose и конфиги для локального и тестового развёртывания Kafka, Redis, Postgres и сервиса payment-processor.

**[Запуск всего POS Term с нуля](docs/quickstart.md)** — стенд, терминал, Android и проверка первого платежа.

## Запуск

```bash
cp .env.example .env
docker compose pull payment-processor
docker compose up -d
curl -fsS http://localhost:8080/readyz
```

Compose скачивает версионированный образ `payment-processor` из GitHub Container Registry. Весь серверный стенд запускается из одного checkout `infra`. Когда процессор соединится с Kafka и PostgreSQL, `/readyz` вернёт `{"status":"ready"}`.

Для приватного пакета выполните `docker login ghcr.io` с токеном GitHub classic с правом `read:packages` и доступом к пакету. Чтобы запустить другую сборку, укажите её полный адрес в `PAYMENT_PROCESSOR_IMAGE` в `.env`. Версию в `docker-compose.yml` обновляют после публикации соответствующего тега процессора.

## Контракты

- [REST API](api/README.md): OpenAPI, Swagger UI на http://localhost:8089
- [Kafka](docs/kafka/README.md): топики и схемы сообщений
- [Метрики](docs/monitoring/README.md): счётчики Prometheus для процессора

> Общая информация по проекту и участниках: https://github.com/pos-term/.github/blob/main/profile/README.md
