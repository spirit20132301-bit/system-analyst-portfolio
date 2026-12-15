# Lucky: API страхования животных

## Контекст
Архитектура и программные интерфейсы сервиса LUCKY: диаграмма контейнеров и API микросервиса страхования.

## Артефакты
- `Диаграмма контейнеров для LUCKY.drawio` — масштаб C4 «Контейнеры»: мобильное приложение, API Gateway (REST), сервисы User, Store, Films, Insurance, Shopping cart, Payment, Shipping, AuthServer, брокеры Kafka и RabbitMQ, хранилища (MySQL, MongoDB, Redis, ElasticSearch, Amazon S3), внешние системы PAY-PAY и SHIP-SHIP
- `openapi для LUCKY.yaml` — спецификация OpenAPI 3.0 «Сервис Lucky Insurance»: метод `GET /insurance/products` (список страховых продуктов для питомцев: вид питомца, цена, валюта, период, описание), ответы 200, 400, 401, 500, mock-сервер Postman
- `Моделирование профиля API.docx`
