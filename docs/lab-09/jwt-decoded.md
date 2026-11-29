# Декодовані JWT (лабораторна робота 9)

Токени отримано 2026-11-29 02:04 зі справжньої платформи. Наведено payload (середню частину токена), підпис не показано.

## 1. Auth Service (ASP.NET Identity): користувач admin

Токен видає Auth.Api (HS256), access token живе 15 хвилин. У payload ідентифікатор користувача та його роль. Claim `sub`: присутній.

```json
{
    "sub":  "611a7029-3d8c-404c-90bc-cfcdc999fdf6",
    "unique_name":  "admin",
    "email":  "admin@nota.local",
    "jti":  "fc93ee03-2894-4d74-9d6c-09f6f64f910d",
    "http://schemas.microsoft.com/ws/2008/06/identity/claims/role":  "Admin",
    "nbf":  1795910650,
    "exp":  1795911550,
    "iss":  "https://nota.local/auth",
    "aud":  "nota-api"
}
```

## 2. IdentityServer: Client Credentials (aggregator_service)

Токен сервісу, а не користувача. Claim `sub`: відсутній. Доступ визначається scopes токена.

```json
{
    "iss":  "http://localhost:5100",
    "nbf":  1795910652,
    "iat":  1795910652,
    "exp":  1795914252,
    "aud":  [
                "orders_api",
                "products_api"
            ],
    "scope":  [
                  "orders_api",
                  "orders.read",
                  "products_api",
                  "products.read"
              ],
    "client_id":  "aggregator_service",
    "jti":  "440704CF96DEFD9962667F67F39E9DD4"
}
```

## 3. Keycloak: RPT користувача john.manager для orders-api

Токен отримано UMA-grant. У `authorization.permissions` для resource `orders-api` лежать scopes: orders:read, orders:approve, orders:update.

```json
{
    "exp":  1795911555,
    "iat":  1795910655,
    "jti":  "95ca45fd-5dac-4b10-b380-e9cad1a1eeb8",
    "iss":  "http://localhost:8080/realms/DevRealmDrivers",
    "aud":  "orders-api",
    "sub":  "94a9a311-d442-4f03-8b28-4435f3d6741d",
    "typ":  "Bearer",
    "azp":  "nota-tests",
    "sid":  "a9a57e43-fcf1-4307-8fd7-e6dd4c949227",
    "acr":  "1",
    "realm_access":  {
                         "roles":  [
                                       "manager"
                                   ]
                     },
    "authorization":  {
                          "permissions":  [
                                              {
                                                  "scopes":  [
                                                                 "orders:read",
                                                                 "orders:approve",
                                                                 "orders:update"
                                                             ],
                                                  "rsid":  "357fce1f-e2f0-48ff-b1d6-c287c9fd2039",
                                                  "rsname":  "orders-api"
                                              }
                                          ]
                      },
    "scope":  "profile email",
    "email_verified":  true,
    "name":  "John Manager",
    "preferred_username":  "john.manager",
    "given_name":  "John",
    "family_name":  "Manager",
    "email":  "john.manager@nota.local"
}
```