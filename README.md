# Контейнеризованное веб-приложение

Итоговый проект по контейнеризации, наблюдаемости, безопасности, CI/CD и основам Kubernetes.

## Стек
- **API:** Flask (`app/app.py`, 2 реплики `api-1`, `api-2`)
- **База данных:** PostgreSQL 16 (с постоянным томом `pg_data`)
- **Хранилище файлов:** MinIO S3 (бакет `posters`, инициализация через `minio-init`)
- **Балансировщик:** Nginx (порт `8080`)
- **CI/CD:** GitHub Actions (`.github/workflows/ci.yml`)
- **Kubernetes:** `k8s/deployment-and-service.yaml` (`ConfigMap`, `Deployment`, `Service`)

## Безопасность и логирование
- Контейнер API работает от непривилегированного пользователя `appuser` (UID `10001`).
- В `docker-compose.yml` включены `cap_drop: [ALL]`, `security_opt: [no-new-privileges:true]` и `healthcheck`.
- Логи пишутся в `stdout` в формате JSON без секретов.

## Быстрый запуск

```bash
cp .env.example .env
docker compose up -d --build
docker compose ps
```

## Проверка работы

```bash
curl -s http://localhost:8080/health && echo
docker compose exec api-1 id
docker compose logs api-1
```

## Эндпоинты
- `GET /health` — проверка готовности PostgreSQL и MinIO
- `GET /entries` — список заявок
- `POST /entries` — создание заявки (поля `title` и файл `poster`)

## Kubernetes

```bash
kubectl apply -f k8s/deployment-and-service.yaml
kubectl get deploy,pods,svc
```
