# КТ 2. Docker: API в контейнере

Автор: Мамин Марат Сулейманович

## Тема проекта

Сервис онлайн-записи к врачу.

## Описание

REST API на Python, работающее в Docker-контейнере.
Предоставляет информацию о состоянии сервиса,
ошибках и записях к врачу.

## Сборка образа

```bash
docker build -t kt2-api .
```

## Запуск контейнера

```bash
docker run -d --name kt2 -p 8080:3000 --env-file config/app.env kt2-api
```

## Проверка API

```bash
curl http://localhost:8080/health
curl http://localhost:8080/errors
curl http://localhost:8080/appointments
```

## Проверка контейнера и логов

```bash
docker ps
docker logs kt2
```

## Результаты

Все три endpoint возвращают HTTP 200 OK.
Контейнер работает в окружении production.
Файл app.env исключён из Docker-образа.

## Остановка контейнера

```bash
docker stop kt2
```

## Повторный запуск

```bash
docker start kt2
```
