# CrackHash

**Распределённая отказоустойчивая система для взлома MD5-хэша методом перебора (brute-force).**

Система принимает от пользователя MD5-хэш слова и его максимальную длину, разбивает всё пространство возможных слов на равные части и распределяет их между вычислительными воркерами через очередь сообщений RabbitMQ. Воркеры перебирают слова в заданном диапазоне, вычисляют их MD5-хэши и возвращают совпадения менеджеру. Состояние всех задач хранится в реплицированном MongoDB, что гарантирует сохранность данных при отказах компонентов.

## Архитектура

```
                    ┌──────────────────────────────────────────────────────┐
                    │                      RabbitMQ                         │
                    │  ┌────────────────────────┐ ┌───────────────────────┐  │
                    │  │   worker-exchange      │ │   manager-exchange    │  │
                    │  │   (задачи воркерам)    │ │  (ответы менеджеру)   │  │
                    │  └───────────┬────────────┘ └──────────▲────────────┘  │
                    └──────────────┼─────────────────────────┼───────────────┘
                                   │                         │
        ┌───────────────┐          │  tasks                  │  results
        │   Client      │          ▼                         │
        │  (curl / ...) │     ┌─────────────────┐            │     ┌──────────────────┐
        └───────┬───────┘     │    Manager      │            │     │      Worker N     │
                │  REST/JSON  │  (Spring Boot)  │            │     │   (Spring Boot)   │
                ▼             └────────┬────────┘            │     └────────┬─────────┘
        POST /api/hash/crack          │ read/write          │              │
        GET  /api/hash/status         ▼                     │              │
                             ┌────────────────┐             │              │
                             │     MongoDB    │             │              │
                             │  replica set   │◄────────────┼──────────────┘
                             │ 1 primary +    │             │  РЕСТ
                             │ 2 secondary    │             │  HTTP (PATCH /
                             └────────────────┘             │  POST internal)
```

## Возможности

- **Распределение задач** — всё пространство слов делится поровну между воркерами, каждый воркер перебирает только свой диапазон.
- **Отказоустойчивость на всех уровнях:**
  - **Менеджер** — состояние задач сохраняется в MongoDB до отправки в очередь; при рестарте менеджер подхватывает необработанные задачи и продолжает работу.
  - **БД** — MongoDB развёрнута как реплика-сет (1 primary + 2 secondary), запись с `WriteConcern.MAJORITY`; при падении primary-ноды кластер продолжает работу.
  - **Воркеры** — ручной `ack/nack` с requeue: при падении воркера задача переотправляется другому воркеру.
  - **Очередь** — персистентные сообщения, не теряются при рестарте RabbitMQ; при недоступности очереди менеджер сохраняет задачи в БД и рассылает их каждые 5 секунд после восстановления.
- **Таймауты** — задачи, не завершившиеся за отведённое время, переводятся в статус `ERROR` фоновым джобом.
- **Учёт повторной обработки** — логика менеджера учитывает, что после рестарта RabbitMQ одна задача может быть обработана дважды (добавление совпадений через `addToSet`, без дубликатов).

## Стек технологий

| Технология | Назначение |
|---|---|
| Java 25, Spring Boot 4.0.3 | Основной фреймворк сервисов |
| Spring Web (REST) | HTTP-контроллеры менеджера и воркеров |
| Spring AMQP + RabbitMQ | Асинхронное взаимодействие (direct exchange, ручные ack) |
| MongoDB (реплика-сет 1+2) | Хранение состояния задач, отказоустойчивость БД |
| JAXB + XSD (xjc) | Генерация моделей запросов/ответов из XSD-схем |
| combinatoricslib3 | Генерация перестановок с повторениями (итератор, без загрузки в память) |
| commons-codec | Подсчёт MD5-хэшей |
| Gradle 9, Docker Compose | Сборка и оркестрация сервисов |

## REST API

### Создание задачи на взлом

```http
POST /api/hash/crack
Content-Type: application/json
```

```json
{
  "hash": "e2fc714c4727ee9395f324cd2e7f331f",
  "maxLength": 4
}
```

```json
{
  "requestId": "730a04e6-4de9-41f9-9d5b-53b88b17afac"
}
```

### Получение статуса задачи

```http
GET /api/hash/status?requestId=730a04e6-4de9-41f9-9d5b-53b88b17afac
```

Ответ, пока задача выполняется:

```json
{
  "status": "IN_PROGRESS",
  "data": null
}
```

Ответ после завершения:

```json
{
  "status": "READY",
  "data": ["abcd"]
}
```

Возможные статусы: `IN_PROGRESS`, `READY`, `ERROR`.

## Внутренний протокол

- **Менеджер → воркер** — `CrackHashManagerRequest` (XSD `CrackHashManagerSchema.xsd`): `RequestId`, `PartNumber`, `PartCount`, `Hash`, `MaxLength`, `Alphabet`.
- **Воркер → менеджер** — `CrackHashWorkerResponse` (XSD `CrackHashWorkerSchema.xsd`): `RequestId`, `PartNumber`, `Answers`.
- **HTTP-эндпоинты воркера**: `POST /internal/api/worker/hash/crack/task` — приём задачи; `PATCH /internal/api/manager/hash/crack/request` — отправка результата.

## Структура проекта

```
.
├── manager-service/          # Менеджер: REST API, рассылка задач, трекинг статусов
│   ├── config/               # Конфигурация RabbitMQ, MongoDB, AppProperties
│   ├── controllers/          # Пользовательский REST API
│   ├── service/              # Создание задач, рассылка, трекинг, приём результатов
│   ├── model/                # MongoDB-документы (CracksDocument, TasksDocument)
│   └── resources/            # application.yaml, XSD-схемы
├── worker-service/           # Воркер: приём задач, перебор, отправка результатов
│   ├── config/               # Конфигурация RabbitMQ, RestClient
│   ├── services/             # Слушатель очереди, перебор слов, расчёт диапазонов
│   └── resources/            # application.yaml, XSD-схемы
└── compose.yaml              # Оркестрация: RabbitMQ + сервисы + MongoDB-реплика-сет
```

## Конфигурация

Основные переменные окружения (`.env`):

| Переменная | Описание                               |
|---|----------------------------------------|
| `RABBITMQ_DEFAULT_USER` / `RABBITMQ_DEFAULT_PASSWORD` | Учётные данные RabbitMQ                |
| `RABBITMQ_WORKER_QUEUE` / `RABBITMQ_WORKER_EXCHANGE` / `RABBITMQ_WORKER_ROUTING_KEY` | Очередь задач воркерам                 |
| `RABBITMQ_MANAGER_QUEUE` / `RABBITMQ_MANAGER_EXCHANGE` / `RABBITMQ_MANAGER_ROUTING_KEY` | Очередь ответов менеджеру              |
| `MONGO_INITDB_DATABASE` | Название БД MongoDB                    |
| `MONGO_INITDB_TASKS_COLLECTION` / `MONGO_INITDB_CRACKS_COLLECTION` | Коллекции задач и статусов             |
| `WORKER_SERVICE_COUNT` | Количество воркеров                    |
| `CONCURRENCY_PER_WORKER` | Кол-во потоков обработки на один воркер |
| `TASK_TIMEOUT_DURATION_MINUTES` | Таймаут задачи (перевод в `ERROR`)     |
| `MANAGER_SERVICE_EXTERNAL_PORT` / `MANAGER_SERVICE_INTERNAL_PORT` | Порты менеджера                        |

Алфавит перебора (цифры и строчные латинские буквы по умолчанию) задаётся в `app.alphabet` в `application.yaml` менеджера.


## Запуск

### Требования

- Docker compose
- Переменные окружения в `.env` (см. секцию конфигурации)

### Сборка и запуск

```bash
docker compose up -d
```

Команда поднимет:
- `rabbitmq` — брокер сообщений (management UI на `:15672`);
- `manager-service` — REST API менеджера;
- `worker-service` — воркеры (реплицируемый сервис, количество задаётся через `WORKER_SERVICE_COUNT`);
- `mongodb1..3` + `mongo-init` — реплика-сет MongoDB (инициализируется автоматически).

### Пример использования

```bash
# Создать задачу
curl -X POST http://localhost:8080/api/hash/crack \
  -H "Content-Type: application/json" \
  -d '{"hash":"e2fc714c4727ee9395f324cd2e7f331f","maxLength":4}'

# Проверить статус (подставить полученный requestId)
curl "http://localhost:8080/api/hash/status?requestId=730a04e6-4de9-41f9-9d5b-53b88b17afac"
```
