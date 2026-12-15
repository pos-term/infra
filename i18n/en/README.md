# infra

> **Language:** English | [Русский](../../README.md)

Project infrastructure: Docker Compose and configs for local and test deployment of Kafka, Redis, Postgres, and the payment-processor service.

**[Start the complete POS Term project](../../docs/quickstart.md)** — bring up the stack, run the terminal and Android app, and verify a payment (in Russian).

## Running

```bash
cp .env.example .env
docker compose pull payment-processor
docker compose up -d
curl -fsS http://localhost:8080/readyz
```

Compose pulls a versioned `payment-processor` image from GitHub Container Registry. The complete backend stack runs from a single `infra` checkout. Once the processor can reach Kafka and PostgreSQL, `/readyz` returns `{"status":"ready"}`.

For a private package, run `docker login ghcr.io` with a GitHub classic token that has `read:packages` and access to the package. To run a different build, set `PAYMENT_PROCESSOR_IMAGE` in `.env` to its full image reference. Update the version pinned in `docker-compose.yml` after the corresponding processor tag has been published.

## Contracts

- [REST API](../../api/i18n/en/README.md): OpenAPI, Swagger UI at http://localhost:8089
- [Kafka](../../docs/kafka/i18n/en/README.md): topics and message schemas
- [Metrics](../../docs/monitoring/i18n/en/README.md): processor counters for Prometheus

> General project information and participants: https://github.com/pos-term/.github/blob/main/i18n/README_EN.md
