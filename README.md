\# ДЗ 3.1 Docker — PostgreSQL



Приложение `db-api.jar` запущено с СУБД PostgreSQL (образ `postgres:13-alpine`) через Docker Compose.



\## Запуск

1\. `docker compose up -d`

2\. `java -jar db-api.jar`

3\. Открыть http://localhost:9999/api/cards



\## Ответ приложения

!\[Ответ приложения](screenshot.png)

