# Pinkmine

Pinkmine — это кроссплатформенная система управления проектами, созданная для повышения прозрачности и эффективности командной работы.

Основные возможности:
- Создание проектов и управление составом участников команды с ролями: администратор системы, менеджер проекта, участник команды.
- Постановка и отслеживание задач в двух форматах: классический список и визуальная Канбан-доска.
- Фильтрация задач по статусу (новая, в работе, на проверке, отложена, готова, закрыта), типу, сроку выполнения, исполнителю и тегу.
- Проверка задач менеджером, комментарии и вложения, уведомления о назначении и просрочке.
- Работа с задачами через AI-ассистента по протоколу MCP.

Архитектура и технологии:
Программный комплекс состоит из веб-клиента, мобильного Android-приложения (разработано на Flutter) и единого сервера с REST API (написан на Python с использованием фреймворка Flask, база данных PostgreSQL). MCP-сервер даёт AI-ассистенту доступ к проектам и задачам.

## Структура wiki

- [Функциональные требования](Functional-Requirements)
- [Спецификация](Specifications)
- [Пользовательские истории](User-Stories)
- [Event Storming](Event-Storming)
- [Event Modeling](Event-Modeling)
- [Архитектура C4](C4-Model)
- [Диаграмма файлов приложения](Application-File-Diagram)
- [Дополнительная спецификация](Additional-Specification)
- [Схема базы данных](Database-Schema)
- [API-проекта](Project-API)
- [MCP-сервер](MCP-Server)
- [Проектирование промптов (ИИ в разработке)](AI-Prompts)
- [Тестирование](Testing)
- [Дефекты ЛР9](Defects)
- [Финальный отчёт](Final-Report)
- [Презентация проекта](Project-Presentation)

## Репозитории

- [hci-10-project-group-3](https://github.com/fpmi-hci-2026/hci-10-project-group-3): документация и отчёты
- [hci-10-backend-api-group-9](https://github.com/fpmi-hci-2026/hci-10-backend-api-group-9): сервер, REST API, MCP-сервер
- [hci-10-frontend-group-9](https://github.com/fpmi-hci-2026/hci-10-frontend-group-9): веб-клиент
- [hci-10-mobile-group-9](https://github.com/fpmi-hci-2026/hci-10-mobile-group-9): мобильное приложение

## Развёрнутое приложение

- Веб-клиент: http://62.113.106.49/ (демо-вход `anna@pinkmine.by` / `pinkmine`)
- Swagger UI: http://62.113.106.49/api/docs, проверка состояния: http://62.113.106.49/api/health
- Локальный запуск: `docker compose up --build` в [hci-10-project-group-3](https://github.com/fpmi-hci-2026/hci-10-project-group-3)
