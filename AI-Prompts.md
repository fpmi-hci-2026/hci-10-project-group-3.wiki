# Проектирование промптов

Раздел документации по требованию ЛР8: принципы работы команды с генеративными моделями ИИ, примеры исходных промптов, анализ вывода, итерации уточнения и верифицированные фрагменты кода. Краткая сводка также приведена в разделе 14 отчёта ЛР8.

## Правила работы с ИИ

| Принцип | Как соблюдается в проекте |
|---|---|
| Критическая верификация | Ни один сгенерированный фрагмент не переносится в репозиторий без ревью и прогона проверок: `ruff`, `pytest` на PostgreSQL, контрактные тесты API, `node --test`, `flutter analyze` и `flutter test`, CI в GitHub Actions с SonarQube, Lighthouse, W3C Validator и ручная проверка сценариев |
| Конфиденциальность | В запросы не передаются `SECRET_KEY`, SSH-ключ деплоя, пароли рабочей БД, токены и персональные данные, используются только обезличенные схемы и демо-данные (`flask seed`) |
| Итеративное уточнение | При несоответствии контракту или падении проверок в следующий запрос добавляются текст ошибки, конкретные ограничения проекта и критерий готовности |

Рабочий шаблон промпта, сформированный в ходе лабораторной работы:

```text
Контекст: <модуль, ссылка на спецификацию api/openapi.yaml или требование ЛР8>.
Задача: <небольшой рутинный фрагмент: шаблон схемы, набор тест-кейсов, расчёт CSS-токенов>.
Ограничения: сохранять формат Error и коды ответов из openapi.yaml; без новых зависимостей;
mobile-first и БЭМ для веба; Material 3 и lib/theme.dart для Flutter.
Критерий проверки: <какие автотесты и валидаторы должны пройти>.
```

## Область применения

Архитектура приложения, схема БД, спецификация OpenAPI, бизнес-логика серверных и клиентских модулей, основная вёрстка экранов и отчёт разрабатывались командой. Генеративные модели использовались точечно для рутинных вспомогательных фрагментов:

- шаблоны схем сериализации `marshmallow` и однотипные граничные тест-кейсы (`pytest`, моки `fetch` в `node:test`, заготовки `MockClient` и виджет-тестов Flutter);
- расчёт формул резиновой типографики `clamp()` и подбор цветовых токенов тёмной темы с проверкой контраста WCAG ≥ 4,5:1;
- базовая заготовка service worker (`src/sw.js`) и манифеста PWA (`src/manifest.webmanifest`);
- разбор отдельных диагностических сообщений W3C Validator и рекомендаций Lighthouse.

## Итерации проектирования промптов

| Область | Исходный промпт | Анализ вывода и уточнения | Верификация |
|---|---|---|---|
| Схемы и тест-кейсы API | Сформировать шаблоны схем `marshmallow` и граничные кейсы `pytest` для избранного, поиска по проектам и удаления задачи по `openapi.yaml` | Первая версия предлагала лишние поля ответа и код `404` для архивного проекта. Уточнили ограничения: единый формат `Error`, код `409` для архивного проекта, добавление права `task.delete` в перечень прав | `pytest` (108/108), `ruff`, контрактные тесты (97/97) |
| Типографика и тёмная тема | Рассчитать значения `clamp()` для пяти уровней шрифта (320–1920 px) и палитру `prefers-color-scheme: dark` по базовым цветам схемы 1 | Часть предложенных вторичных оттенков не проходила порог контраста 4,5:1, а медиазапросы содержали `max-width`. Пересчитали токены и закрепили брейкпоинты строго на `min-width` | Расчёт контраста WCAG, `tests/a11y.test.js`, Lighthouse Accessibility 100 |
| Service worker для PWA | Подготовить базовый `sw.js` для кэширования оболочки приложения на vanilla JS без сборщика | Первый вариант кэшировал все GET-запросы, включая `/api/*`, из-за чего доска отдавала устаревшие задачи. Добавили исключение для путей `/api/`, стратегию network-first для HTML/JS/CSS и `Cache-Control: no-cache` в `nginx` | DevTools Application, офлайн-проверка, Lighthouse |
| Виджет-тесты Flutter | Подготовить шаблоны `MockClient` и виджет-тестов для диалога удаления, конфликта `409` и экрана профиля | При прогоне тест карточки не находил блок вложений в ленивом `ListView`. Уточнили сценарий прокруткой через `dragUntilVisible` и очисткой состояния после выхода | `flutter analyze` (0 замечаний), `flutter test` (48/48, покрытие 70,9 %) |
| Валидация W3C и Lighthouse | Разобрать предупреждения W3C Validator по разметке доски и причины низкого FCP в мобильном Lighthouse | По результатам проверки убрали избыточный `aria-label` у контейнера `div` и заменили загрузку внешних шрифтов на системный стек, добавив сжатие gzip в конфигурации `nginx` | W3C Validator (0 ошибок), Lighthouse Performance 100 локально (93 на сервере) |

## Финальный верифицированный код

Проверенные фрагменты, прошедшие ревью и автоматические проверки в CI:

- **Service worker (`hci-10-frontend-group-9`, `src/sw.js`)**: кэширование оболочки приложения с явным исключением `/api/*`:

```javascript
self.addEventListener("fetch", (event) => {
    const request = event.request;
    const url = new URL(request.url);
    if (request.method !== "GET" || url.origin !== self.location.origin || url.pathname.startsWith("/api/")) return;

    if (url.pathname.startsWith("/img/") || url.pathname.startsWith("/icons/")) {
        event.respondWith(
            caches.match(request).then(
                (cached) =>
                    cached ||
                    fetch(request).then((response) => {
                        const copy = response.clone();
                        caches.open(VERSION).then((cache) => cache.put(request, copy));
                        return response;
                    }),
            ),
        );
        return;
    }
    event.respondWith(
        fetch(request)
            .then((response) => {
                if (response.ok) {
                    const copy = response.clone();
                    caches.open(VERSION).then((cache) => cache.put(request, copy));
                }
                return response;
            })
            .catch(() =>
                caches.match(request).then((cached) => cached || (request.mode === "navigate" ? caches.match("index.html") : undefined)),
            ),
    );
});
```

- **Токены типографики и тёмной темы**: [src/styles.css](https://github.com/fpmi-hci-2026/hci-10-frontend-group-9/blob/production/src/styles.css) (блок `:root` и `@media (prefers-color-scheme: dark)`).
- **Граничные тест-кейсы API**: [tests/test_favorites_search.py](https://github.com/fpmi-hci-2026/hci-10-backend-api-group-9/blob/production/tests/test_favorites_search.py).
- **Статические проверки доступности и вёрстки**: [tests/a11y.test.js](https://github.com/fpmi-hci-2026/hci-10-frontend-group-9/blob/production/tests/a11y.test.js).
- **Виджет-тесты Flutter**: [test/lab6_recommendations_test.dart](https://github.com/fpmi-hci-2026/hci-10-mobile-group-9/blob/production/test/lab6_recommendations_test.dart).
