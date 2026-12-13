# Диаграмма файлов приложения

Pinkmine разделён на четыре репозитория:
- [hci-10-project-group-3](https://github.com/fpmi-hci-2026/hci-10-project-group-3) (основной): документация, схема БД, спецификация API, запуск всего стека через Docker Compose;
- [hci-10-backend-api-group-9](https://github.com/fpmi-hci-2026/hci-10-backend-api-group-9): REST API на Flask, спецификация OpenAPI с mock-сервером и тестами, MCP-сервер;
- [hci-10-frontend-group-9](https://github.com/fpmi-hci-2026/hci-10-frontend-group-9): веб-клиент;
- [hci-10-mobile-group-9](https://github.com/fpmi-hci-2026/hci-10-mobile-group-9): Android-приложение на Flutter.

В репозиториях backend, frontend и mobile есть ветки `production` (релиз) и `development` (тестовая версия). Правила работы с ветками описаны в `CONTRIBUTING.md` основного репозитория.

## 1. Структура файлов

```text
hci-10-project-group-3/            основной: документация и запуск всего стека
├── README.md                      описание, установка, подмодули, использование, авторы
├── CONTRIBUTING.md                правила работы с ветками и задачами
├── docker-compose.yml             локальное окружение: db + backend + web
├── .env.example                   пути к репозиториям, параметры PostgreSQL
├── docs/
│   ├── pinkmine_schema.sql        схема БД PostgreSQL (задание 2)
│   ├── api/openapi.yaml           спецификация API (задание 4)
│   ├── api/index.html             Swagger UI
│   └── reports/                   отчёты по лабораторным работам
└── infra/sonarqube/
    ├── docker-compose.yml         локальный SonarQube
    └── scan.sh                    запуск sonar-scanner-cli для репозитория

hci-10-backend-api-group-9/        сервер: REST API и MCP-сервер (Python, Flask)
├── app/
│   ├── __init__.py                фабрика приложения, настройки OpenAPI и Swagger UI
│   ├── auth.py, db.py, errors.py  аутентификация Bearer, PostgreSQL (psycopg 3), ошибки Error
│   ├── schemas.py, serializers.py схемы marshmallow и сериализация camelCase
│   ├── worker.py, delivery.py     фоновая обработка просрочек и доставка уведомлений
│   └── api/                       12 модулей (auth, projects, members, roles, invites, tasks, comments, attachments, tags, notifications, dictionaries, health)
├── tests/                         модульные и live-контрактные тесты Flask (pytest, 108 + 16 тестов)
├── api/
│   ├── openapi.yaml               спецификация: 41 маршрут, 53 операции, 57 схем
│   ├── mock/                      mock-сервер и проверка спецификации
│   ├── tests/                     97 контрактных запросов (mock и --live)
│   └── bruno/                     коллекция Bruno (13 папок, 97 запросов)
├── mcp-server/                    MCP-сервер на общей PostgreSQL (10 tools, 8 resources, 4 prompts, 25 тестов)
├── Dockerfile                     образ python:3.12-slim + gunicorn
├── deploy/
│   ├── docker-compose.yml         production-окружение на сервере: API, веб и PostgreSQL
│   └── migrations/                идемпотентные SQL-миграции поверх схемы БД
├── sonar-project.properties       настройки анализа SonarQube
└── .github/workflows/ci.yml       test → sonar, openapi → build → deploy (сервер)

hci-10-frontend-group-9/           веб-клиент (PWA, mobile-first)
├── src/                           index.html, styles.css, app.js, api.js, board.js, validation.js, sw.js, manifest.webmanifest, icons/, img/
├── tests/                         тесты node:test (api, board, validation, a11y — 63 сценария)
├── nginx/default.conf.template    раздача статики (gzip, кэш), прокси /api на backend
├── Dockerfile                     образ nginx:1.27-alpine
├── sonar-project.properties       настройки анализа
└── .github/workflows/ci.yml       test → sonar → build → deploy (сервер)

hci-10-mobile-group-9/             Android-приложение (Flutter)
├── lib/
│   ├── main.dart, theme.dart      точка входа и тема Material 3 (схема 1)
│   ├── api/api_client.dart        клиент REST API (package:http)
│   ├── models/                    10 доменных моделей
│   ├── screens/                   8 экранов (вход, задачи, карточка, создание, проекты, календарь, уведомления, профиль, справка)
│   ├── offline/                   офлайн-очередь статусов и локальное хранилище
│   └── widgets/                   карточки задач и прогресса
├── test/                          unit- и widget-тесты (48 тестов, покрытие ~71 %)
├── pubspec.yaml                   зависимости
└── .github/workflows/ci.yml       dart format, flutter analyze → flutter test (≥ 60 %) → сборка APK
```

## 2. Связи между файлами

![Связи ключевых файлов репозиториев](images/files_repos.png)

- **Docker Compose.** `docker-compose.yml` в основном репозитории собирает образы из Dockerfile репозиториев backend и frontend. При первом запуске PostgreSQL он применяет `docs/pinkmine_schema.sql`.
- **Веб-клиент.** Образ frontend подставляет адрес backend в шаблон nginx. nginx проксирует запросы `/api/*` в Flask-приложение из `app/`.
- **Mock-сервер.** Mock-сервер и контрактные тесты в `api/` строятся по спецификации `api/openapi.yaml`.
- **CI.** Конвейер backend (`ci.yml`):
  - берёт схему БД из основного репозитория;
  - проверяет спецификацию;
  - прогоняет 97 контрактных тестов на mock-сервере, 16 live-сценариев и тесты MCP-сервера;
  - запускает SonarQube в контейнере и анализирует код по `sonar-project.properties`;
  - собирает образ по `Dockerfile`;
  - передаёт Docker-образ на сервер по SSH и запускает его через `deploy/docker-compose.yml`.
- **Сервер.** `deploy/docker-compose.yml` описывает production-окружение на сервере: веб-клиент на nginx, API из того же `Dockerfile` и PostgreSQL со схемой `docs/pinkmine_schema.sql` и миграциями `deploy/migrations/`.
- **Локальный SonarQube.** Скрипт `scan.sh` анализирует репозиторий с теми же `sonar-project.properties`.

## 3. Инфраструктура

![Инфраструктура на основе Docker](images/infra_docker.png)

Локально стек запускается тремя контейнерами в одной сети Docker Compose: `web` (nginx), `backend` (gunicorn + Flask) и `db` (PostgreSQL 16 с томом `pgdata`). На сервере (VPS с Docker, http://62.113.106.49) в Docker Compose работают веб-клиент на nginx (порт 80, проксирует `/api/*`), API и PostgreSQL (`deploy/docker-compose.yml` бэкенда). Деплой запускает GitHub Actions при push в production после тестов и проверки качества кода в SonarQube: образы передаются на сервер по SSH, затем применяются SQL-миграции из `deploy/migrations` и проверяется `/api/health`.

## 4. Конвейер CI/CD

![Конвейер CI/CD backend](images/cicd_pipeline.png)

## 5. Правила работы с ветками

![Правила работы с ветками](images/branching.png)

## Исходный код диаграмм

<details><summary>files_repos.puml</summary>

```plantuml
@startuml files_repos
!pragma layout smetana
title Pinkmine. Связи ключевых файлов репозиториев
skinparam defaultFontName Arial
skinparam shadowing false
left to right direction

package "hci-10-project-group-3" as main {
  file "docker-compose.yml" as compose
  file "docs/pinkmine_schema.sql" as schema
  file "infra/sonarqube/\ndocker-compose.yml" as sonarlocal
}

package "hci-10-backend-api-group-9" as be {
  file ".github/workflows/ci.yml" as beci
  file "Dockerfile" as bedf
  file "app/" as app
  file "api/openapi.yaml" as spec
  file "api/mock, api/tests" as mock
  file "mcp-server/" as mcp
  file "sonar-project.properties" as besonar
  file "deploy/docker-compose.yml" as render
}

package "hci-10-frontend-group-9" as wb {
  file "Dockerfile" as wbdf
  file "nginx/default.conf.template" as nginx
}

node "Сервер (VPS, Docker)" as rnd
node "SonarQube\n(контейнер в GitHub Actions)" as sc

compose --> bedf : build backend
compose --> wbdf : build web
compose --> schema : init PostgreSQL
wbdf --> nginx : шаблон конфигурации
nginx ..> app : proxy /api
bedf --> app : COPY
mock --> spec : по спецификации
beci --> schema : psql в задаче test
beci --> mock : проверка спецификации,\n97 контрактных тестов
beci --> mcp : тесты MCP
beci --> besonar : задача sonar
beci --> bedf : задача build
besonar --> sc
sonarlocal ..> besonar : scan.sh
beci --> rnd : образ по SSH
render --> rnd : запуск API и БД
@enduml
```
</details>

<details><summary>infra_docker.puml</summary>

```plantuml
@startuml infra_docker
!pragma layout smetana
title Pinkmine. Инфраструктура на основе Docker
skinparam defaultFontName Arial
skinparam shadowing false

actor "Разработчик" as dev
actor "Пользователь" as user

node "Компьютер разработчика (Docker Engine)" as host {
  frame "docker compose: pinkmine" as compose {
    node "web\nnginx:1.27-alpine\n:8080 → 80" as web
    node "backend\npython:3.12-slim + gunicorn\n:8000" as api
    database "db\npostgres:16-alpine\n:5432" as db
    storage "volume pgdata" as vol
  }
  frame "docker compose: pinkmine-sonar" as sonarc {
    node "sonarqube:10.6-community\n:9000" as sq
  }
}

cloud "GitHub" as gh {
  rectangle "Репозитории\nproject-group-3, backend-api,\nfrontend, mobile\n(ветки development, production)" as repos
  rectangle "GitHub Actions\nтесты → SonarQube → Swagger → docker build" as actions
  rectangle "GitHub Projects" as projects
}

node "SonarQube\n(контейнер в GitHub Actions)" as sc
node "Сервер (VPS, Docker)\n62.113.106.49" as render {
  frame "docker compose: /opt/pinkmine" as prod {
    node "web\npinkmine-web (nginx)\n:80" as rweb
    node "api\npinkmine-api\n:8000" as rapi
    database "db\npostgres:16-alpine" as rdb
  }
}

dev --> web : http://localhost:8080
dev --> sq : анализ кода
web --> api : /api/* (proxy_pass)
api --> db : SQL
db -- vol
dev --> repos : git push / PR
repos --> actions : push, pull_request
actions --> sc : анализ, quality gate
actions --> render : образ по SSH\n(ветка production)
user --> rweb : HTTP
rweb --> rapi : /api/* (proxy_pass)
rapi --> rdb : SQL
@enduml
```
</details>

<details><summary>cicd_pipeline.puml</summary>

```plantuml
@startuml cicd_pipeline
title Pinkmine. Конвейер CI/CD backend (GitHub Actions)
skinparam defaultFontName Arial
skinparam shadowing false

start
:push или pull request\nв development / production;
partition "test" {
  :поднять PostgreSQL 16 (service-контейнер);
  :применить docs/pinkmine_schema.sql\nиз основного репозитория;
  :ruff check;
  :pytest + покрытие (coverage.xml);
  :проверка api/openapi.yaml;
  :97 контрактных тестов на mock-сервере;
  :25 тестов MCP-сервера;
}
if (тесты прошли?) then (нет)
  #pink:сборка остановлена;
  stop
endif
fork
  partition "sonar" {
    :SonarQube в контейнере: анализ кода и покрытия;
    :ожидание quality gate;
  }
fork again
  partition "openapi" {
    :проверка api/openapi.yaml;
    :flask openapi write → openapi.json;
    :артефакт swagger-ui\n(index.html + openapi.yaml);
  }
end fork
if (quality gate пройден?) then (нет)
  #pink:сборка остановлена;
  stop
endif
partition "build" {
  :docker build;
  :smoke-тест контейнера (/api/hello);
}
if (push в production?) then (да)
  partition "deploy" {
    :docker build, передача образа\nна сервер по SSH;
    :docker compose up на сервере;
    :проверка /api/health;
  }
else (нет)
endif
stop
@enduml
```
</details>

<details><summary>branching.puml</summary>

```plantuml
@startuml branching
title Pinkmine. Правила работы с ветками
skinparam defaultFontName Arial
skinparam shadowing false

|GitHub Projects|
start
:issue в колонке To do;
:перенос в In progress;
|Разработчик|
:ветка feature/<issue>-<кратко>\nот development;
:коммиты «#<issue> что сделано»;
:PR в development\n(Closes #<issue>);
|GitHub Projects|
:перенос в To check;
|CI и ревьюер|
:CI: тесты, SonarQube, docker build;
:ревью другим участником;
if (замечания?) then (да)
  |Разработчик|
  :исправления в той же ветке;
  |CI и ревьюер|
endif
:merge в development;
|GitHub Projects|
:перенос в Done;
|Тимлид|
:PR development → production;
:merge после зелёного CI;
:автоматический деплой на сервер;
stop
@enduml
```
</details>
