# Финальный отчёт

Pinkmine: система управления проектами. Веб-клиент, Android-клиент, Flask API, PostgreSQL и MCP-сервер.

## Документы

- [Отчёт ЛР8](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/reports/lab8.pdf)
- [Тест-план ЛР9](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/lab9/test-plan.md)
- [Тест-кейсы ЛР9](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/lab9/test-cases.md)
- [Дефекты](Defects)
- [Метрики](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/lab9/metrics.md)

## Архитектура

- [Спецификация](Specifications)
- [Пользовательские истории](User-Stories)
- [Event Storming](Event-Storming)
- [Event Modeling](Event-Modeling)
- [C4-модель](C4-Model)
- [Схема базы данных](Database-Schema)
- [API-проекта](Project-API)
- [MCP-сервер](MCP-Server)

## Тестирование

- 63 unit-теста веб-клиента.
- 58 UI-тестов Playwright и 4 мобильных viewport-теста.
- 122 pytest и 14 API-тестов ЛР9.
- 49 Flutter-тестов.
- 25 тестов MCP.
- Покрытие: backend 89,3%, web 94,9%, mobile 70,9%.

## ИИ в разработке

Раздел [Проектирование промптов](AI-Prompts) описывает промпты, итерации и проверку. ИИ использовался для шаблонного кода тестов, POM и черновиков документов. Каждый фрагмент проверен линтерами, тестами и CI.

## Выводы

Проект готов к демонстрации. Ограничения: сервер работает по HTTP без TLS, visual baseline только для Chromium, реальные email и push не отправляются.
