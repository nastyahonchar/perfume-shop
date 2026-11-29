# Ручне розгортання в Kubernetes

У цій теці лежать власні маніфести для `catalog-api` і `gateway` (Лабораторна робота № 10, частина 2):

| Файл | Призначення |
|---|---|
| `catalog-api-deployment.yaml`, `gateway-deployment.yaml` | Deployment з двома репліками, `imagePullPolicy: IfNotPresent`, `containerPort: 8080`, liveness-проба `/health/live`, readiness-проба `/health/ready` |
| `catalog-api-service.yaml`, `gateway-service.yaml` | Service типу ClusterIP: `port: 80` → `targetPort: 8080`, ім'я Service стає DNS-іменем (`http://catalog-api`) |
| `configmap.yaml` | ConfigMap `gateway-config` (адреси сервісів у форматі `services__<ім'я>__http__0`, налаштування JWT без ключа) і `catalog-config` |

Залежності (SQL Server, Redis, RabbitMQ), потрібні `catalog-api` для старту, описано в теці `deploy/infra/`. Вони лежать окремо, бо це не сервіси платформи, а допоміжні контейнери для локального запуску.

## Secrets не зберігаються в репозиторії

Паролі, рядки підключення та ключ підпису JWT у YAML не потрапляють: Secrets створюються командою `kubectl create secret` напряму в кластері. У маніфестах Deployment вони підключаються через `envFrom` → `secretRef`, а налаштування без секретів через `configMapRef`.

| Secret | Ключі | Хто використовує |
|---|---|---|
| `sql-secrets` | `MSSQL_SA_PASSWORD` | `sql` |
| `catalog-secrets` | `ConnectionStrings__CatalogDb`, `ConnectionStrings__messaging`, `Jwt__SecretKey` | `catalog-api` |
| `gateway-secrets` | `Jwt__SecretKey` | `gateway` |

Без `Jwt__SecretKey` сервіс не обробляє жодного запиту, зокрема й проби Kubernetes (відповідь `500`), тому ключ підпису (той самий, що в Лабораторній роботі № 09) обов'язковий.

## Порядок розгортання (PowerShell, з кореня репозиторію)

Спочатку зберіть образи й увімкніть Kubernetes у Docker Desktop (контекст `docker-desktop`):

```powershell
docker build -t catalog-api:v1 -f Services/Catalog/Catalog.Api/Dockerfile .
docker build -t gateway:v1 -f Platform.ApiGateway/Dockerfile .
kubectl config use-context docker-desktop
```

Створіть Secrets (значення підставте свої, у репозиторій вони не потрапляють):

```powershell
$sqlPassword = "<пароль SA для SQL Server>"
$jwtKey = "<ключ підпису JWT з Лаб. 09, щонайменше 32 символи>"

kubectl create secret generic sql-secrets --from-literal=MSSQL_SA_PASSWORD="$sqlPassword"

kubectl create secret generic catalog-secrets `
  --from-literal=ConnectionStrings__CatalogDb="Server=sql,1433;Database=PerfumeCatalogDb;User Id=sa;Password=$sqlPassword;TrustServerCertificate=True" `
  --from-literal=ConnectionStrings__messaging="amqp://guest:guest@messaging:5672" `
  --from-literal=Jwt__SecretKey="$jwtKey"

kubectl create secret generic gateway-secrets --from-literal=Jwt__SecretKey="$jwtKey"
```

Застосуйте маніфести (залежності, потім конфігурація, потім сервіси):

```powershell
kubectl apply -f deploy/infra
kubectl wait --for=condition=Available deployment/sql deployment/redis deployment/messaging --timeout=300s
kubectl apply -f deploy/k8s/configmap.yaml
kubectl apply -f deploy/k8s/catalog-api-deployment.yaml -f deploy/k8s/catalog-api-service.yaml
kubectl apply -f deploy/k8s/gateway-deployment.yaml -f deploy/k8s/gateway-service.yaml
kubectl get pods,services
```

`catalog-api` при старті сам створює базу `PerfumeCatalogDb` і застосовує міграції, тому якщо SQL Server ще не готовий, под перезапускається, доки база не відповість. Це нормально для першого запуску. Обидві репліки одночасно створюють базу, тому одна з них може один раз перезапуститися через таймаут `ALTER DATABASE`; після цього вона стартує нормально.

## Перевірка

```powershell
kubectl port-forward service/gateway 8080:80
```

У другому вікні PowerShell:

```powershell
curl.exe -i http://localhost:8080/api/perfumes
kubectl logs deploy/gateway
kubectl describe pod -l app=catalog-api
```

Запит без токена повертає `401`: Gateway сам перевіряє JWT. З дійсним токеном запит іде в `catalog-api` за DNS-ім'ям `http://catalog-api`, яке Kubernetes перетворює на адресу Service.

Видалення одного пода: `kubectl delete pod <ім'я>`, Deployment одразу створює новий. Поведінка readiness: `kubectl scale deployment/sql --replicas=0`, після цього `catalog-api` лишається `Running`, але стає `NotReady` і не отримує трафіку (`/health/ready` повертає 503); liveness не перезапускає под, бо `/health/live` не залежить від бази. Повернути базу: `kubectl scale deployment/sql --replicas=1`, дочекатися `Available` у SQL Server і перезапустити `catalog-api` командою `kubectl rollout restart deployment/catalog-api`. Дані SQL Server у цьому навчальному розгортанні не зберігаються між перезапусками контейнера (том не підключено), тому після повернення бази `catalog-api` сам не одужує й створює базу заново лише після перезапуску.

Зміни в ConfigMap контейнер бачить лише після `kubectl rollout restart deployment/gateway`.

## Очищення

```powershell
kubectl delete -f deploy/k8s/gateway-deployment.yaml -f deploy/k8s/gateway-service.yaml
kubectl delete -f deploy/k8s/catalog-api-deployment.yaml -f deploy/k8s/catalog-api-service.yaml
kubectl delete -f deploy/k8s/configmap.yaml
kubectl delete -f deploy/infra
kubectl delete secret sql-secrets catalog-secrets gateway-secrets
```
