# Финальный отчёт

Pinkmine — кроссплатформенная система управления проектами для небольших команд: веб-клиент (PWA), Android-клиент на Flutter, REST API на Flask, PostgreSQL и MCP-сервер.

## 1. Документы и отчёты

- [Отчёт ЛР1](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/reports/lab1.pdf), [ЛР2](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/reports/lab2.pdf), [ЛР3](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/reports/lab3.pdf), [ЛР4](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/reports/lab4.pdf), [ЛР5](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/reports/lab5.pdf), [ЛР6](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/reports/lab6.pdf), [ЛР7](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/reports/lab7.pdf), [ЛР8](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/reports/lab8.pdf), [ЛР9](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/reports/lab9.pdf)
- Тестовая документация ЛР9: [Тест-план](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/lab9/test-plan.md), [Чек-листы](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/lab9/checklists.md), [Тест-кейсы](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/lab9/test-cases.md), [Трассируемость](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/lab9/traceability.md), [Дефекты](Defects), [Метрики](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/lab9/metrics.md)

## 2. Постановка задачи, дизайн и архитектура

- Постановка задачи и требования: [Функциональные требования](Functional-Requirements), [Спецификация](Specifications), [Дополнительная спецификация](Additional-Specification), [Пользовательские истории](User-Stories)
- Бизнес-процессы и моделирование поведения: [Event Storming](Event-Storming), [Event Modeling](Event-Modeling)
- Архитектура, компоненты, классы и развёртывание: [C4-модель](C4-Model), [Диаграмма файлов и инфраструктуры](Application-File-Diagram)
- Схема базы данных (ERD): [Схема базы данных](Database-Schema)
- Интерфейсы интеграции: [API-проекта](Project-API) (41 маршрут, 53 операции OpenAPI), [MCP-сервер](MCP-Server) (10 tools, 8 resources, 4 prompts)
- Стратегия дизайна и прототипы: руководство по стилям и интерактивные прототипы ЛР5 (цветовая схема 1, mobile-first сетка, Material 3), 19 рекомендаций usability-тестирования ЛР6, реализованных в ЛР8
- Презентация: [Презентация проекта](Project-Presentation)

## 3. Автоматизированное тестирование и качество

- 64 unit-теста веб-клиента (`node:test`, покрытие 89 % строк).
- 49 UI-тестов Playwright (65 passed локально с mobile viewport; в CI production — Chromium и Firefox).
- 122 теста `pytest` на PostgreSQL (включая 21 API-тест ЛР9), 97 контрактных тестов mock и 14 API-тестов Playwright (`e2e/tests/api.spec.js`).
- 49 тестов Flutter (`flutter test`, покрытие 70,9 %) и 25 тестов MCP (`unittest`).
- Покрытие превышает порог 60 % во всех компонентах (backend 89,3 %, frontend 89 %, mobile 70,9 %); во всех репозиториях настроен CI с проверкой качества (SonarQube / `flutter analyze`) до сборки.
- Дефекты: выявлены, оформлены и закреплены регрессионными тестами 3 дефекта (`DEF-01` пагинация, `DEF-02` офлайн-очередь статусов при 409, `DEF-03` валидация несуществующих дат).

## 4. Использование ИИ: методология и выводы

Подробная документация процесса инжиниринга промптов (исходные промпты, анализ вывода, итерации уточнения и финальный верифицированный код) приведена на странице [Проектирование промптов](AI-Prompts) и в [docs/lab9/ai-prompts.md](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/lab9/ai-prompts.md).

**Выводы о целесообразности, преимуществах и ограничениях применения ИИ:**

- **Целесообразность**: генеративные модели хорошо подходят для рутинных заготовок (шаблоны схем сериализации, граничные наборы тестовых данных, базовые заготовки Page Object, расчёт CSS-токенов `clamp()` и контрастности, первичный разбор диагностических сообщений валидаторов и CI-логов).
- **Преимущества**: ускоряют подготовку однотипных позитивных/негативных тест-кейсов и помогают быстрее находить граничные ошибки и нарушения доступности.
- **Ограничения**: модели склонны генерировать хрупкие селекторы (XPath, `waitForTimeout`), нарушать точный контракт кодов ошибок API (например, путать 400/415 или 404/409) и кэшировать лишние маршруты в service worker, поэтому каждый фрагмент требует обязательной критической верификации, ревью и автотестов.

## 5. Итог и готовность к релизу

Программный комплекс Pinkmine развёрнут на сервере `http://62.113.106.49/` и готов к демонстрации. Известные ограничения: сервер работает по HTTP без TLS-сертификата, визуальный baseline зафиксирован для Chromium на Windows, реальные внешние email и push-уведомления логируются вместо внешней рассылки.
