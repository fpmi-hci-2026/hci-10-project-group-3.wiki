# Тестирование Pinkmine

ЛР9: автоматизированное тестирование веб-приложения.

## Что проверяется

- 30+ UI-тестов Playwright: вход, задачи, поиск, формы, права, состояния, адаптивность.
- 10+ API-тестов: коды ответов, JSON-схемы, пагинация, права, конфликт версии.
- Модульные тесты: pytest, node:test, flutter_test.
- Доступность: axe-core на входе, доске и модальном окне.
- Визуальная регрессия: скриншоты Playwright.
- PWA и тёмная тема.
- Нагрузочный smoke k6.

## Запуск

```bash
cd hci-10-project-group-3
docker compose up -d --build
docker compose exec backend python -m flask --app wsgi seed
cd ../hci-10-frontend-group-9
npm ci
npx playwright install chromium firefox
npx playwright test
```

## Документы

- [Тест-план](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/lab9/test-plan.md)
- [Чек-листы](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/lab9/checklists.md)
- [Тест-кейсы](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/lab9/test-cases.md)
- [Трассируемость](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/lab9/traceability.md)
- [Дефекты](Defects)
- [Метрики](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/docs/lab9/metrics.md)

## CI

В веб-репозитории добавлена job `E2E Playwright`. Она поднимает Docker Compose, устанавливает Chromium и Firefox, запускает тесты и публикует HTML/JUnit-отчёт.
