# MCP-сервер Pinkmine

MCP-сервер (спроектирован в ЛР4, задание 5; в ЛР8 переведён на общую базу проекта, задача №17) даёт AI-ассистенту доступ к проектам и задачам Pinkmine по протоколу Model Context Protocol. Агент работает от имени пользователя Pinkmine, с его правами и по тем же бизнес-правилам, что и REST API.

- Код и инструкция: [mcp-server/README.md](https://github.com/fpmi-hci-2026/hci-10-backend-api-group-9/blob/production/mcp-server/README.md)
- SDK: MCP Python SDK 2.x (`MCPServer`)
- Хранилище: та же PostgreSQL 16, что у REST API (`DATABASE_URL`, схема [Схемы базы данных](Database-Schema)), плюс таблица `agent_audit_log`. Данные, созданные в вебе или мобильном приложении, сразу видны агенту, и наоборот
- Транспорт: stdio или Streamable HTTP
- Проверка: официальный MCP Inspector (вызов `list_projects` вернул проекты общей базы), 25 автотестов
- В веб-приложении в подвале есть кнопка «ИИ-агент» с инструкцией по подключению

## Архитектура

```mermaid
flowchart LR
    U([Пользователь]) --> C["LLM-клиент: Claude Desktop, Cursor, MCP Inspector"]
    C <-->|"MCP: stdio или Streamable HTTP"| S
    subgraph S["Pinkmine MCP Server"]
        T["Tools: 10"]
        R["Resources: 8"]
        P["Prompts: 4"]
    end
    T --> V["PinkmineService: права, правила H1–H5, версии, уведомления, журнал"]
    R --> V
    V --> D[("PostgreSQL REST API + agent_audit_log")]
```

## Инструменты

| Инструмент | Тип | Аргументы | Ошибки |
|---|---|---|---|
| `list_projects` | чтение | `include_archived` | |
| `list_members` | чтение | `project_id` | `PROJECT_NOT_FOUND` |
| `search_tasks` | чтение | `project_id`, `status[]`, `type[]`, `assignee`, `overdue`, `query`, `limit` | |
| `get_task` | чтение | `task_id` | `TASK_NOT_FOUND` |
| `create_task` | создание | `project_id`, `title`, `description`, `type`, `assignee_login`, `due_date` | `ASSIGNEE_NOT_MEMBER`, `DUE_DATE_IN_PAST`, `PROJECT_ARCHIVED`, `TASK_ASSIGN_FORBIDDEN` |
| `change_task_status` | изменение | `task_id`, `status`, `expected_version`, `reason_comment_id` | `TASK_CLOSE_FORBIDDEN`, `TASK_REVIEW_FORBIDDEN`, `REASON_COMMENT_REQUIRED`, `TASK_VERSION_CONFLICT`, `AGENT_REOPEN_FORBIDDEN` |
| `assign_task` | изменение | `task_id`, `assignee_login`, `expected_version` | `TASK_ASSIGN_FORBIDDEN`, `ASSIGNEE_NOT_MEMBER` |
| `set_due_date` | изменение | `task_id`, `due_date`, `expected_version` | `TASK_DEADLINE_FORBIDDEN`, `DUE_DATE_IN_PAST` |
| `add_comment` | создание | `task_id`, `body` | `VALIDATION_ERROR` |
| `return_task_for_rework` | изменение | `task_id`, `reason`, `expected_version` | `INVALID_TRANSITION`, `TASK_REVIEW_FORBIDDEN` |

JSON-схема аргументов строится из аннотаций типов (pydantic) и публикуется в `inputSchema`, схема результата в `outputSchema`. Инструменты чтения помечены `readOnlyHint`.

## Ресурсы

| URI | Содержимое |
|---|---|
| `pinkmine://me` | пользователь, роль, права, текущая дата |
| `pinkmine://dictionaries` | статусы, типы, роли |
| `pinkmine://projects` | проекты со счётчиками |
| `pinkmine://rules/task-workflow` | правила жизненного цикла задачи (Markdown) |
| `pinkmine://audit/recent` | последние 50 действий агента |
| `pinkmine://projects/{project_id}/board` | Канбан-доска |
| `pinkmine://projects/{project_id}/overdue` | просроченные задачи |
| `pinkmine://tasks/{task_id}` | карточка с комментариями и историей |

## Шаблоны промптов

| Промпт | Аргументы | Сценарий |
|---|---|---|
| `daily_standup` | `project_id` | сводка по исполнителям, только чтение |
| `review_task` | `task_id` | правила → карточка → «принять или вернуть» → `change_task_status(done)` или `return_task_for_rework` |
| `overdue_triage` | `project_id` | таблица просрочек и новых сроков, `set_due_date` после подтверждения |
| `task_from_message` | `project_id`, `message` | сообщение из чата → поля задачи → `create_task` после подтверждения |

## Валидация и безопасность

- Права по `role_permissions` глобальной роли и роли в проекте: закрывает задачу только менеджер (H2), принимает и возвращает только менеджер.
- Каждое изменение требует `expected_version`, при конфликте агент перечитывает задачу (H3).
- Возврат на доработку только с причиной, исполнитель только из проекта, срок не в прошлом, архив только для чтения.
- Агент не может переоткрыть закрытую задачу (`AGENT_REOPEN_FORBIDDEN`), удаление проектов, исключение участников и изменение прав через MCP не предоставляются.
- Все вызовы пишутся в `agent_audit_log` и доступны в `pinkmine://audit/recent`.

## Запуск и подключение

Нужна запущенная база проекта (`docker compose up` в [hci-10-project-group-3](https://github.com/fpmi-hci-2026/hci-10-project-group-3)).

```bash
cd hci-10-backend-api-group-9/mcp-server
pip install -r requirements.txt
export DATABASE_URL=postgresql://pinkmine:pinkmine@localhost:5432/pinkmine
python -m pinkmine_mcp --reset          # демо-данные в общей базе (необязательно)
npx @modelcontextprotocol/inspector python -m pinkmine_mcp
```

Claude Desktop (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "pinkmine": {
      "command": "python",
      "args": ["-m", "pinkmine_mcp"],
      "env": {
        "PYTHONPATH": "<путь к mcp-server>",
        "PINKMINE_USER": "jessica",
        "DATABASE_URL": "postgresql://pinkmine:pinkmine@localhost:5432/pinkmine"
      }
    }
  }
}
```

## Примеры запросов от лица пользователя

| Пользователь | Ассистент |
|---|---|
| «Что просрочено в Pinkmine Mobile?» | `resources/read pinkmine://projects/7/overdue` |
| «Перенеси срок офлайн-очереди на 28 октября» | `search_tasks(query="офлайн")` → `set_due_date(43, "2026-10-28", expected_version=3)` |
| «Проверь задачу 42» | `prompts/get review_task(42)` |
| «Верни Райану, фильтр показывает готовые задачи» | `return_task_for_rework(42, reason, expected_version=5)` |
| «Заведи баг на Анну до пятницы» | `create_task(7, type="bug", assignee_login="anna", due_date="2026-10-23")` |

## Тестирование

- `python -m unittest tests.test_server -v`: 25 тестов через клиент MCP SDK, все пройдены.
- `python tests/stdio_session.py`: сеанс из 16 шагов по stdio, протокол в `tests/results/stdio_session.md`.
