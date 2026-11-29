# Перевірка матриці прав (лабораторна робота 9, частина 3)

Перевірено 2026-11-28 на запущеній платформі: Keycloak (realm `DevRealmDrivers`), Gateway `http://localhost:5000`.
Користувачі `john.admin`, `john.manager`, `john.user`, `john.guest` мають ролі `admin`, `manager`, `user`, `guest`.
Для кожного resource server користувач отримує RPT через UMA-grant (`audience=orders-api | products-api | payments-api`).
Якщо в ролі немає жодного permission на сервері, Keycloak RPT не видає, і запит надсилається зі звичайним access token.

Як читати коди: **403 означає заборонено**. Будь-який інший код означає, що авторизація пройшла, а код дав сам сервіс.
Запити надсилалися з порожнім тілом `{}` і неіснуючим id `999999`, тому дозволені дії дають 400 (валідація) або 404 (не знайдено).

## Таблиця 3.3.1: Orders

| Endpoint | Permission | admin | manager | user | guest |
|---|---|---|---|---|---|
| GET `/api/orders/{id}` | `orders:read` | 404 | 404 | 404 | 403 |
| POST `/api/orders` | `orders:create` | 400 | 403 | 400 | 403 |
| PUT `/api/orders/{id}` | `orders:update` | 400 | 400 | 403 | 403 |
| DELETE `/api/orders/{id}` | `orders:delete` | 404 | 403 | 403 | 403 |
| POST `/api/orders/{id}/approve` | `orders:approve` | 404 | 404 | 403 | 403 |

## Таблиця 3.3.2: Products (Catalog)

| Endpoint | Permission | admin | manager | user | guest |
|---|---|---|---|---|---|
| GET `/api/perfumes` | `products:read` | 200 | 200 | 200 | 200 |
| POST `/api/perfumes` | `products:create` | 400 | 403 | 403 | 403 |
| PUT `/api/perfumes/{id}` | `products:update` | 400 | 400 | 403 | 403 |
| DELETE `/api/perfumes/{id}` | `products:delete` | 404 | 403 | 403 | 403 |
| POST `/api/perfumes/{id}/publish` | `products:publish` | 404 | 404 | 403 | 403 |

## Таблиця 3.3.3: Payments

| Endpoint | Permission | admin | manager | user | guest |
|---|---|---|---|---|---|
| GET `/api/payments` | `payments:read` | 200 | 403 | 403 | 403 |
| POST `/api/payments/process` | `payments:process` | 400 | 403 | 403 | 403 |
| POST `/api/payments/refund` | `payments:refund` | 404 | 403 | 403 | 403 |

Без токена кожен із цих endpoints повертає 401.

## Контрольні точки методички

| Перевірка | Результат |
|---|---|
| manager: PUT `/api/orders/{id}` для реального замовлення | 200 |
| manager: DELETE `/api/orders/{id}` | 403 (не 500) |
| user: будь-який endpoint payments | 403 |
| admin: POST `/api/payments/process` з коректним тілом | 200, платіж зі статусом `Processed` |
| admin: POST `/api/payments/refund` для цього платежу, потім повторно | 200, потім 409 |

## Permissions у токені

RPT користувача `john.manager` для `orders-api` містить `authorization.permissions` зі scopes `orders:read`, `orders:approve`,
`orders:update` для resource `orders-api`. Повний декодований токен наведено в `jwt-decoded.md`.
