# Схема базы данных

Физическая модель данных Pinkmine для PostgreSQL построена по доменной модели (см. [Спецификация](Specifications), §8), агрегатам и противоречиям H1–H5 из [Event Storming](Event-Storming) и пользовательским историям. Все таблицы находятся в схеме `pinkmine`. Статусы и типы задач вынесены в справочники, связь задач и тегов «многие ко многим» реализована таблицей `task_tags`. Поле `tasks.version` служит для оптимистической блокировки при офлайн-синхронизации (H3). Структура БД на SQL приведена в разделе 3.

## Логическая схема

Логическая схема описывает сущности и поля с их смыслом. Типы соответствуют физической модели из раздела 1 и SQL из раздела 3.

| Сущность | Таблица БД | Поле | Смысл поля | Тип данных |
|---|---|---|---|---|
| Роль | roles | id | уникальный идентификатор | SMALLINT |
| | | code | код (уникальный) | TEXT |
| | | name | название | TEXT |
| Право | permissions | id | уникальный идентификатор | SMALLINT |
| | | code | код (уникальный) | TEXT |
| | | description | описание | TEXT |
| Право роли | role_permissions | role_id | роль | SMALLINT |
| | | permission_id | право | SMALLINT |
| Статус задачи | task_statuses | id | уникальный идентификатор | SMALLINT |
| | | code | код (уникальный) | TEXT |
| | | name | название | TEXT |
| | | sort_order | порядок колонки на доске | SMALLINT |
| | | is_completed | завершённый статус (Готова, Закрыта) | BOOLEAN |
| Тип задачи | task_types | id | уникальный идентификатор | SMALLINT |
| | | code | код (уникальный) | TEXT |
| | | name | название | TEXT |
| Пользователь | users | id | уникальный идентификатор | BIGINT |
| | | login | логин (уникален без учёта регистра) | TEXT |
| | | email | электронная почта (уникальна без учёта регистра) | TEXT |
| | | password_hash | хеш пароля | TEXT |
| | | first_name | имя | TEXT |
| | | last_name | фамилия | TEXT |
| | | role_id | роль | SMALLINT |
| | | email_confirmed_at | время подтверждения email | TIMESTAMPTZ |
| | | created_at | время создания | TIMESTAMPTZ |
| | | updated_at | время изменения | TIMESTAMPTZ |
| Токен пользователя | user_tokens | id | уникальный идентификатор | BIGINT |
| | | user_id | пользователь | BIGINT |
| | | purpose | назначение: подтверждение email или сброс пароля | TEXT |
| | | token_hash | хеш токена | TEXT |
| | | created_at | время создания | TIMESTAMPTZ |
| | | expires_at | срок действия | TIMESTAMPTZ |
| | | used_at | время использования | TIMESTAMPTZ |
| Токен устройства | device_tokens | id | уникальный идентификатор | BIGINT |
| | | user_id | пользователь | BIGINT |
| | | platform | платформа устройства | TEXT |
| | | token | токен FCM | TEXT |
| | | created_at | время создания | TIMESTAMPTZ |
| | | last_seen_at | время последней активности | TIMESTAMPTZ |
| Рабочее пространство | workspaces | id | уникальный идентификатор | BIGINT |
| | | name | название | TEXT |
| | | owner_id | владелец | BIGINT |
| | | created_at | время создания | TIMESTAMPTZ |
| Проект | projects | id | уникальный идентификатор | BIGINT |
| | | workspace_id | рабочее пространство | BIGINT |
| | | name | название | TEXT |
| | | description | описание | TEXT |
| | | created_by | автор проекта | BIGINT |
| | | created_at | время создания | TIMESTAMPTZ |
| | | archived_at | время архивации (NULL — проект активен) | TIMESTAMPTZ |
| Участник проекта | project_members | project_id | проект | BIGINT |
| | | user_id | пользователь | BIGINT |
| | | role_id | роль | SMALLINT |
| | | joined_at | время вступления в проект | TIMESTAMPTZ |
| Приглашение | invitations | id | уникальный идентификатор | BIGINT |
| | | project_id | проект | BIGINT |
| | | email | электронная почта | TEXT |
| | | role_id | роль | SMALLINT |
| | | token_hash | хеш токена | TEXT |
| | | invited_by | кто пригласил | BIGINT |
| | | created_at | время создания | TIMESTAMPTZ |
| | | expires_at | срок действия | TIMESTAMPTZ |
| | | accepted_at | время принятия | TIMESTAMPTZ |
| | | accepted_by | кто принял | BIGINT |
| | | revoked_at | время отзыва | TIMESTAMPTZ |
| Задача | tasks | id | уникальный идентификатор | BIGINT |
| | | project_id | проект | BIGINT |
| | | title | название задачи | TEXT |
| | | description | описание | TEXT |
| | | status_id | статус | SMALLINT |
| | | type_id | тип | SMALLINT |
| | | author_id | автор | BIGINT |
| | | assignee_user_id | исполнитель (участник того же проекта) | BIGINT |
| | | due_date | срок выполнения | DATE |
| | | overdue_notified_at | время напоминания о просрочке | TIMESTAMPTZ |
| | | version | версия для оптимистической блокировки | INTEGER |
| | | created_at | время создания | TIMESTAMPTZ |
| | | updated_at | время изменения | TIMESTAMPTZ |
| Тег | tags | id | уникальный идентификатор | BIGINT |
| | | project_id | проект | BIGINT |
| | | name | название | TEXT |
| | | color | цвет в формате #RRGGBB | TEXT |
| Тег задачи | task_tags | project_id | проект | BIGINT |
| | | task_id | задача | BIGINT |
| | | tag_id | тег | BIGINT |
| Комментарий | comments | id | уникальный идентификатор | BIGINT |
| | | task_id | задача | BIGINT |
| | | author_id | автор | BIGINT |
| | | body | текст | TEXT |
| | | created_at | время создания | TIMESTAMPTZ |
| | | edited_at | время правки | TIMESTAMPTZ |
| Вложение | attachments | id | уникальный идентификатор | BIGINT |
| | | task_id | задача | BIGINT |
| | | author_id | автор | BIGINT |
| | | file_name | имя файла | TEXT |
| | | content_type | MIME-тип | TEXT |
| | | size_bytes | размер в байтах | BIGINT |
| | | storage_key | ключ файла во внешнем хранилище | TEXT |
| | | created_at | время создания | TIMESTAMPTZ |
| Запись истории | task_history | id | уникальный идентификатор | BIGINT |
| | | task_id | задача | BIGINT |
| | | task_version | версия задачи после изменения | INTEGER |
| | | author_id | автор | BIGINT |
| | | field | изменённое поле | TEXT |
| | | old_value | прежнее значение | TEXT |
| | | new_value | новое значение | TEXT |
| | | reason_comment_id | комментарий с причиной возврата | BIGINT |
| | | created_at | время создания | TIMESTAMPTZ |
| Уведомление | notifications | id | уникальный идентификатор | BIGINT |
| | | recipient_id | получатель | BIGINT |
| | | task_id | задача | BIGINT |
| | | event_type | тип события | TEXT |
| | | channel | канал: push, email, in_app | TEXT |
| | | body | текст | TEXT |
| | | delivery_status | статус доставки: pending, sent, failed | TEXT |
| | | attempts | число попыток отправки | SMALLINT |
| | | last_error | последняя ошибка доставки | TEXT |
| | | created_at | время создания | TIMESTAMPTZ |
| | | sent_at | время отправки | TIMESTAMPTZ |
| | | read_at | время прочтения | TIMESTAMPTZ |

## 1. ER-диаграмма

![ER-диаграмма](images/erd_pinkmine.png)

- **Состав.** 19 таблиц покрывают объекты доменной модели и токены, которые нужны US-1, US-6 и US-13.
- **Исполнитель задачи.** Задаётся составным внешним ключом `(project_id, assignee_user_id)` → `project_members`. Поэтому назначить можно только участника того же проекта: правило US-2 обеспечивает сама БД, а не только приложение.
- **Теги.** `task_tags` по той же схеме не даёт привязать к задаче тег из чужого проекта.
- **Приглашения.** Частичный уникальный индекс допускает только одно активное приглашение на email в проекте (US-9).
- **Просрочка.** Не хранится, а вычисляется по сроку и признаку `is_completed` статуса. `overdue_notified_at` фиксирует только факт отправленного напоминания (H5).
- **История.** `task_history` хранит изменения полей вместе с версией задачи. Уникальность `(task_id, task_version, field)` защищает от дублей при повторной отправке из офлайн-очереди (H3).
- **Уведомления.** `notifications` хранит и статус доставки (`pending` / `sent` / `failed`) — такой статус есть в агрегате «Уведомление» Event Storming.
- **Удаление.** Физически проект удаляет только администратор (H4), тогда каскадом удаляются его задачи и связанные данные. Пользователи физически не удаляются, ссылки на них защищены `RESTRICT`.

```plantuml
@startuml erd_pinkmine
title Pinkmine. ERD (PostgreSQL, схема pinkmine)
hide circle
skinparam linetype ortho

entity "roles" as roles {
  *id : smallint <<PK>>
  --
  *code : text <<UQ>>
  *name : text
}
entity "permissions" as permissions {
  *id : smallint <<PK>>
  --
  *code : text <<UQ>>
  description : text
}
entity "role_permissions" as role_permissions {
  *role_id : smallint <<PK, FK>>
  *permission_id : smallint <<PK, FK>>
}
entity "task_statuses" as task_statuses {
  *id : smallint <<PK>>
  --
  *code : text <<UQ>>
  *name : text
  *sort_order : smallint <<UQ>>
  *is_completed : boolean
}
entity "task_types" as task_types {
  *id : smallint <<PK>>
  --
  *code : text <<UQ>>
  *name : text
}
entity "users" as users {
  *id : bigint <<PK>>
  --
  *login : text <<UQ lower>>
  *email : text <<UQ lower>>
  *password_hash : text
  *first_name : text
  *last_name : text
  *role_id : smallint <<FK>>
  email_confirmed_at : timestamptz
  *created_at : timestamptz
  *updated_at : timestamptz
}
entity "user_tokens" as user_tokens {
  *id : bigint <<PK>>
  --
  *user_id : bigint <<FK>>
  *purpose : text
  *token_hash : text <<UQ>>
  *created_at : timestamptz
  *expires_at : timestamptz
  used_at : timestamptz
}
entity "device_tokens" as device_tokens {
  *id : bigint <<PK>>
  --
  *user_id : bigint <<FK>>
  *platform : text
  *token : text <<UQ>>
  *created_at : timestamptz
  *last_seen_at : timestamptz
}
entity "workspaces" as workspaces {
  *id : bigint <<PK>>
  --
  *name : text
  *owner_id : bigint <<FK>>
  *created_at : timestamptz
}
entity "projects" as projects {
  *id : bigint <<PK>>
  --
  *workspace_id : bigint <<FK>>
  *name : text
  description : text
  *created_by : bigint <<FK>>
  *created_at : timestamptz
  archived_at : timestamptz
}
entity "project_members" as project_members {
  *project_id : bigint <<PK, FK>>
  *user_id : bigint <<PK, FK>>
  --
  *role_id : smallint <<FK>>
  *joined_at : timestamptz
}
entity "invitations" as invitations {
  *id : bigint <<PK>>
  --
  *project_id : bigint <<FK>>
  *email : text
  *role_id : smallint <<FK>>
  *token_hash : text <<UQ>>
  *invited_by : bigint <<FK>>
  *created_at : timestamptz
  *expires_at : timestamptz
  accepted_at : timestamptz
  accepted_by : bigint <<FK>>
  revoked_at : timestamptz
  ..
  UQ(project_id, lower(email)) для активных
}
entity "tasks" as tasks {
  *id : bigint <<PK>>
  --
  *project_id : bigint <<FK>>
  *title : text
  description : text
  *status_id : smallint <<FK>>
  *type_id : smallint <<FK>>
  *author_id : bigint <<FK>>
  assignee_user_id : bigint <<FK>>
  due_date : date
  overdue_notified_at : timestamptz
  *version : integer
  *created_at : timestamptz
  *updated_at : timestamptz
  ..
  FK (project_id, assignee_user_id)
  → project_members
}
entity "tags" as tags {
  *id : bigint <<PK>>
  --
  *project_id : bigint <<FK>>
  *name : text
  *color : text
}
entity "task_tags" as task_tags {
  *task_id : bigint <<PK, FK>>
  *tag_id : bigint <<PK, FK>>
  --
  *project_id : bigint <<FK>>
}
entity "comments" as comments {
  *id : bigint <<PK>>
  --
  *task_id : bigint <<FK>>
  *author_id : bigint <<FK>>
  *body : text
  *created_at : timestamptz
  edited_at : timestamptz
}
entity "attachments" as attachments {
  *id : bigint <<PK>>
  --
  *task_id : bigint <<FK>>
  *author_id : bigint <<FK>>
  *file_name : text
  *content_type : text
  *size_bytes : bigint
  *storage_key : text <<UQ>>
  *created_at : timestamptz
}
entity "task_history" as task_history {
  *id : bigint <<PK>>
  --
  *task_id : bigint <<FK>>
  *task_version : integer
  *author_id : bigint <<FK>>
  *field : text
  old_value : text
  new_value : text
  reason_comment_id : bigint <<FK>>
  *created_at : timestamptz
  ..
  UQ(task_id, task_version, field)
}
entity "notifications" as notifications {
  *id : bigint <<PK>>
  --
  *recipient_id : bigint <<FK>>
  task_id : bigint <<FK>>
  *event_type : text
  *channel : text
  *body : text
  *delivery_status : text
  *attempts : smallint
  last_error : text
  *created_at : timestamptz
  sent_at : timestamptz
  read_at : timestamptz
}

roles ||--o{ role_permissions
permissions ||--o{ role_permissions
roles ||--o{ users : глобальная роль
users ||--o{ user_tokens
users ||--o{ device_tokens
users ||--o{ workspaces : owner
workspaces ||--o{ projects
users ||--o{ projects : created_by
projects ||--|{ project_members
users ||--o{ project_members
roles ||--o{ project_members : роль в проекте
projects ||--o{ invitations
roles ||--o{ invitations
users ||--o{ invitations : invited_by / accepted_by
projects ||--o{ tasks
task_statuses ||--o{ tasks
task_types ||--o{ tasks
users ||--o{ tasks : author
project_members |o--o{ tasks : исполнитель
projects ||--o{ tags
tasks ||--o{ task_tags
tags ||--o{ task_tags
tasks ||--o{ comments
users ||--o{ comments
tasks ||--o{ attachments
users ||--o{ attachments
tasks ||--o{ task_history
users ||--o{ task_history
comments |o--o{ task_history : причина возврата
users ||--o{ notifications : получатель
tasks |o--o{ notifications
@enduml
```

```mermaid
erDiagram
  ROLES {
    smallint id PK
    text code UK
    text name
  }
  PERMISSIONS {
    smallint id PK
    text code UK
    text description
  }
  ROLE_PERMISSIONS {
    smallint role_id PK, FK
    smallint permission_id PK, FK
  }
  TASK_STATUSES {
    smallint id PK
    text code UK
    text name
    smallint sort_order UK
    boolean is_completed
  }
  TASK_TYPES {
    smallint id PK
    text code UK
    text name
  }
  USERS {
    bigint id PK
    text login UK
    text email UK
    text password_hash
    text first_name
    text last_name
    smallint role_id FK
    timestamptz email_confirmed_at
  }
  USER_TOKENS {
    bigint id PK
    bigint user_id FK
    text purpose
    text token_hash UK
    timestamptz expires_at
    timestamptz used_at
  }
  DEVICE_TOKENS {
    bigint id PK
    bigint user_id FK
    text platform
    text token UK
  }
  WORKSPACES {
    bigint id PK
    text name
    bigint owner_id FK
  }
  PROJECTS {
    bigint id PK
    bigint workspace_id FK
    text name
    text description
    bigint created_by FK
    timestamptz archived_at
  }
  PROJECT_MEMBERS {
    bigint project_id PK, FK
    bigint user_id PK, FK
    smallint role_id FK
    timestamptz joined_at
  }
  INVITATIONS {
    bigint id PK
    bigint project_id FK
    text email
    smallint role_id FK
    text token_hash UK
    bigint invited_by FK
    timestamptz expires_at
    timestamptz accepted_at
    bigint accepted_by FK
    timestamptz revoked_at
  }
  TASKS {
    bigint id PK
    bigint project_id FK
    text title
    text description
    smallint status_id FK
    smallint type_id FK
    bigint author_id FK
    bigint assignee_user_id FK
    date due_date
    timestamptz overdue_notified_at
    integer version
    timestamptz updated_at
  }
  TAGS {
    bigint id PK
    bigint project_id FK
    text name
    text color
  }
  TASK_TAGS {
    bigint task_id PK, FK
    bigint tag_id PK, FK
    bigint project_id FK
  }
  COMMENTS {
    bigint id PK
    bigint task_id FK
    bigint author_id FK
    text body
    timestamptz created_at
    timestamptz edited_at
  }
  ATTACHMENTS {
    bigint id PK
    bigint task_id FK
    bigint author_id FK
    text file_name
    text content_type
    bigint size_bytes
    text storage_key UK
  }
  TASK_HISTORY {
    bigint id PK
    bigint task_id FK
    integer task_version
    bigint author_id FK
    text field
    text old_value
    text new_value
    bigint reason_comment_id FK
  }
  NOTIFICATIONS {
    bigint id PK
    bigint recipient_id FK
    bigint task_id FK
    text event_type
    text channel
    text body
    text delivery_status
    smallint attempts
    timestamptz read_at
  }
  ROLES ||--o{ ROLE_PERMISSIONS : ""
  PERMISSIONS ||--o{ ROLE_PERMISSIONS : ""
  ROLES ||--o{ USERS : "глобальная роль"
  USERS ||--o{ USER_TOKENS : ""
  USERS ||--o{ DEVICE_TOKENS : ""
  USERS ||--o{ WORKSPACES : "владелец"
  WORKSPACES ||--o{ PROJECTS : ""
  PROJECTS ||--|{ PROJECT_MEMBERS : "команда"
  USERS ||--o{ PROJECT_MEMBERS : ""
  ROLES ||--o{ PROJECT_MEMBERS : "роль в проекте"
  PROJECTS ||--o{ INVITATIONS : ""
  PROJECTS ||--o{ TASKS : ""
  TASK_STATUSES ||--o{ TASKS : ""
  TASK_TYPES ||--o{ TASKS : ""
  USERS ||--o{ TASKS : "автор"
  PROJECT_MEMBERS |o--o{ TASKS : "исполнитель"
  PROJECTS ||--o{ TAGS : ""
  TASKS ||--o{ TASK_TAGS : ""
  TAGS ||--o{ TASK_TAGS : ""
  TASKS ||--o{ COMMENTS : ""
  TASKS ||--o{ ATTACHMENTS : ""
  TASKS ||--o{ TASK_HISTORY : ""
  COMMENTS |o--o{ TASK_HISTORY : "причина возврата"
  USERS ||--o{ NOTIFICATIONS : "получатель"
  TASKS |o--o{ NOTIFICATIONS : ""
```

## 2. ORM-отображение

![ORM-отображение](images/orm_pinkmine.png)

- **Модели и таблицы.** Каждая модель серверного кода отображается на одну таблицу схемы `pinkmine`. Связь задач и тегов «многие ко многим» идёт через таблицу `task_tags`.
- **Версия задачи.** При каждом изменении `Task` поле `version` увеличивается. Обновление выполняется с условием на прежнюю версию, и если строка не обновилась, сервер отвечает 409 (см. диаграмму последовательности «Смена статуса в Android-приложении» в [Спецификации](Specifications)).
- **Справочники и уведомления.** Для справочников статусов и типов, а также для уведомлений ORM-модели не обязательны: их можно читать запросами напрямую.

```plantuml
@startuml orm_pinkmine
title Pinkmine. ORM-отображение (модели Flask-приложения → PostgreSQL)
left to right direction
skinparam classAttributeIconSize 0

package "app.models" {
  class User <<Model>> {
    role : → Role
    memberships : list[ProjectMember]
  }
  class Project <<Model>> {
    members : list[ProjectMember]
    tasks : list[Task]
  }
  class ProjectMember <<Model>> {
    role : → Role
  }
  class Task <<Model>> {
    version : int (оптимистическая блокировка)
    status : → TaskStatus
    assignee : → ProjectMember
    tags : list[Tag] (через task_tags)
    comments : list[Comment]
    history : list[TaskHistory]
  }
  class Comment <<Model>>
  class TaskHistory <<Model>>
  class Notification <<Model>>
}

package "PostgreSQL, схема pinkmine" {
  entity users
  entity projects
  entity project_members
  entity tasks
  entity task_tags
  entity comments
  entity task_history
  entity notifications
}

User ..> users : отображается
Project ..> projects : отображается
ProjectMember ..> project_members : отображается
Task ..> tasks : отображается
Task ..> task_tags : связь M:N
Comment ..> comments : отображается
TaskHistory ..> task_history : отображается
Notification ..> notifications : отображается
@enduml
```

```mermaid
flowchart LR
  subgraph M["app.models"]
    U["User"]
    P["Project"]
    PM["ProjectMember"]
    T["Task (version — оптимистическая блокировка)"]
    C["Comment"]
    H["TaskHistory"]
    N["Notification"]
  end
  subgraph D["PostgreSQL, схема pinkmine"]
    u[("users")]
    p[("projects")]
    pm[("project_members")]
    t[("tasks")]
    tt[("task_tags")]
    c[("comments")]
    h[("task_history")]
    n[("notifications")]
  end
  U -. отображается .-> u
  P -. отображается .-> p
  PM -. отображается .-> pm
  T -. отображается .-> t
  T -. "связь M:N" .-> tt
  C -. отображается .-> c
  H -. отображается .-> h
  N -. отображается .-> n
```

## 3. Структура БД (SQL DDL)

```sql
-- Pinkmine: структура БД (PostgreSQL)
CREATE SCHEMA pinkmine;

-- 1. Справочники
CREATE TABLE pinkmine.roles (
    id   smallint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    code text NOT NULL UNIQUE CHECK (code ~ '^[a-z_]+$'),
    name text NOT NULL CHECK (btrim(name) <> '')
);

CREATE TABLE pinkmine.permissions (
    id          smallint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    code        text NOT NULL UNIQUE CHECK (code ~ '^[a-z_.]+$'),
    description text
);

CREATE TABLE pinkmine.role_permissions (
    role_id       smallint NOT NULL REFERENCES pinkmine.roles (id) ON DELETE CASCADE,
    permission_id smallint NOT NULL REFERENCES pinkmine.permissions (id) ON DELETE RESTRICT,
    PRIMARY KEY (role_id, permission_id)
);

CREATE TABLE pinkmine.task_statuses (
    id           smallint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    code         text NOT NULL UNIQUE CHECK (code ~ '^[a-z_]+$'),
    name         text NOT NULL CHECK (btrim(name) <> ''),
    sort_order   smallint NOT NULL UNIQUE,
    is_completed boolean NOT NULL
);

CREATE TABLE pinkmine.task_types (
    id   smallint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    code text NOT NULL UNIQUE CHECK (code ~ '^[a-z_]+$'),
    name text NOT NULL CHECK (btrim(name) <> '')
);

-- 2. Пользователи
CREATE TABLE pinkmine.users (
    id                 bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    login              text NOT NULL CHECK (btrim(login) <> ''),
    email              text NOT NULL CHECK (position('@' IN email) > 1),
    password_hash      text NOT NULL,
    first_name         text NOT NULL CHECK (btrim(first_name) <> ''),
    last_name          text NOT NULL CHECK (btrim(last_name) <> ''),
    role_id            smallint NOT NULL REFERENCES pinkmine.roles (id) ON DELETE RESTRICT,
    email_confirmed_at timestamptz,
    created_at         timestamptz NOT NULL DEFAULT now(),
    updated_at         timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE pinkmine.user_tokens (
    id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id    bigint NOT NULL REFERENCES pinkmine.users (id) ON DELETE CASCADE,
    purpose    text NOT NULL CHECK (purpose IN ('email_confirmation', 'password_reset')),
    token_hash text NOT NULL UNIQUE,
    created_at timestamptz NOT NULL DEFAULT now(),
    expires_at timestamptz NOT NULL,
    used_at    timestamptz,
    CHECK (expires_at > created_at)
);

CREATE TABLE pinkmine.device_tokens (
    id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id      bigint NOT NULL REFERENCES pinkmine.users (id) ON DELETE CASCADE,
    platform     text NOT NULL CHECK (platform IN ('android')),
    token        text NOT NULL UNIQUE,
    created_at   timestamptz NOT NULL DEFAULT now(),
    last_seen_at timestamptz NOT NULL DEFAULT now()
);

-- 3. Проекты и команда
CREATE TABLE pinkmine.workspaces (
    id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name       text NOT NULL CHECK (btrim(name) <> ''),
    owner_id   bigint NOT NULL REFERENCES pinkmine.users (id) ON DELETE RESTRICT,
    created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE pinkmine.projects (
    id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    workspace_id bigint NOT NULL REFERENCES pinkmine.workspaces (id) ON DELETE RESTRICT,
    name         text NOT NULL CHECK (btrim(name) <> ''),
    description  text,
    created_by   bigint NOT NULL REFERENCES pinkmine.users (id) ON DELETE RESTRICT,
    created_at   timestamptz NOT NULL DEFAULT now(),
    archived_at  timestamptz
);

CREATE TABLE pinkmine.project_members (
    project_id bigint NOT NULL REFERENCES pinkmine.projects (id) ON DELETE CASCADE,
    user_id    bigint NOT NULL REFERENCES pinkmine.users (id) ON DELETE RESTRICT,
    role_id    smallint NOT NULL REFERENCES pinkmine.roles (id) ON DELETE RESTRICT,
    joined_at  timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (project_id, user_id)
);

CREATE TABLE pinkmine.invitations (
    id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    project_id  bigint NOT NULL REFERENCES pinkmine.projects (id) ON DELETE CASCADE,
    email       text NOT NULL CHECK (position('@' IN email) > 1),
    role_id     smallint NOT NULL REFERENCES pinkmine.roles (id) ON DELETE RESTRICT,
    token_hash  text NOT NULL UNIQUE,
    invited_by  bigint NOT NULL REFERENCES pinkmine.users (id) ON DELETE RESTRICT,
    created_at  timestamptz NOT NULL DEFAULT now(),
    expires_at  timestamptz NOT NULL,
    accepted_at timestamptz,
    accepted_by bigint REFERENCES pinkmine.users (id) ON DELETE RESTRICT,
    revoked_at  timestamptz,
    CHECK (expires_at > created_at),
    CHECK ((accepted_at IS NULL) = (accepted_by IS NULL)),
    CHECK (accepted_at IS NULL OR revoked_at IS NULL)
);

-- 4. Задачи
CREATE TABLE pinkmine.tasks (
    id                  bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    project_id          bigint NOT NULL REFERENCES pinkmine.projects (id) ON DELETE CASCADE,
    title               text NOT NULL CHECK (btrim(title) <> ''),
    description         text,
    status_id           smallint NOT NULL REFERENCES pinkmine.task_statuses (id) ON DELETE RESTRICT,
    type_id             smallint NOT NULL REFERENCES pinkmine.task_types (id) ON DELETE RESTRICT,
    author_id           bigint NOT NULL REFERENCES pinkmine.users (id) ON DELETE RESTRICT,
    assignee_user_id    bigint,
    due_date            date,
    overdue_notified_at timestamptz,
    version             integer NOT NULL DEFAULT 1 CHECK (version > 0),
    created_at          timestamptz NOT NULL DEFAULT now(),
    updated_at          timestamptz NOT NULL DEFAULT now(),
    UNIQUE (project_id, id),
    -- NO ACTION: проверка в конце оператора, каскадное удаление проекта не блокируется
    FOREIGN KEY (project_id, assignee_user_id)
        REFERENCES pinkmine.project_members (project_id, user_id) ON DELETE NO ACTION
);

CREATE TABLE pinkmine.tags (
    id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    project_id bigint NOT NULL REFERENCES pinkmine.projects (id) ON DELETE CASCADE,
    name       text NOT NULL CHECK (btrim(name) <> ''),
    color      text NOT NULL CHECK (color ~ '^#[0-9A-Fa-f]{6}$'),
    UNIQUE (project_id, id)
);

CREATE TABLE pinkmine.task_tags (
    project_id bigint NOT NULL,
    task_id    bigint NOT NULL,
    tag_id     bigint NOT NULL,
    PRIMARY KEY (task_id, tag_id),
    FOREIGN KEY (project_id, task_id) REFERENCES pinkmine.tasks (project_id, id) ON DELETE CASCADE,
    FOREIGN KEY (project_id, tag_id) REFERENCES pinkmine.tags (project_id, id) ON DELETE CASCADE
);

CREATE TABLE pinkmine.comments (
    id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    task_id    bigint NOT NULL REFERENCES pinkmine.tasks (id) ON DELETE CASCADE,
    author_id  bigint NOT NULL REFERENCES pinkmine.users (id) ON DELETE RESTRICT,
    body       text NOT NULL CHECK (btrim(body) <> ''),
    created_at timestamptz NOT NULL DEFAULT now(),
    edited_at  timestamptz,
    CHECK (edited_at IS NULL OR edited_at >= created_at)
);

CREATE TABLE pinkmine.attachments (
    id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    task_id      bigint NOT NULL REFERENCES pinkmine.tasks (id) ON DELETE CASCADE,
    author_id    bigint NOT NULL REFERENCES pinkmine.users (id) ON DELETE RESTRICT,
    file_name    text NOT NULL CHECK (btrim(file_name) <> ''),
    content_type text NOT NULL,
    size_bytes   bigint NOT NULL CHECK (size_bytes > 0),
    storage_key  text NOT NULL UNIQUE,
    created_at   timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE pinkmine.task_history (
    id                bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    task_id           bigint NOT NULL REFERENCES pinkmine.tasks (id) ON DELETE CASCADE,
    task_version      integer NOT NULL CHECK (task_version > 0),
    author_id         bigint NOT NULL REFERENCES pinkmine.users (id) ON DELETE RESTRICT,
    field             text NOT NULL CHECK (field IN ('title', 'description', 'status', 'type', 'assignee', 'due_date')),
    old_value         text,
    new_value         text,
    reason_comment_id bigint REFERENCES pinkmine.comments (id) ON DELETE SET NULL,
    created_at        timestamptz NOT NULL DEFAULT now(),
    UNIQUE (task_id, task_version, field)
);

-- 5. Уведомления
CREATE TABLE pinkmine.notifications (
    id              bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    recipient_id    bigint NOT NULL REFERENCES pinkmine.users (id) ON DELETE CASCADE,
    task_id         bigint REFERENCES pinkmine.tasks (id) ON DELETE SET NULL,
    event_type      text NOT NULL CHECK (event_type IN (
                        'member_invited', 'member_added', 'task_assigned', 'task_status_changed',
                        'task_deadline_changed', 'task_overdue', 'comment_added', 'overdue_digest')),
    channel         text NOT NULL CHECK (channel IN ('push', 'email', 'in_app')),
    body            text NOT NULL CHECK (btrim(body) <> ''),
    delivery_status text NOT NULL DEFAULT 'pending' CHECK (delivery_status IN ('pending', 'sent', 'failed')),
    attempts        smallint NOT NULL DEFAULT 0 CHECK (attempts >= 0),
    last_error      text,
    created_at      timestamptz NOT NULL DEFAULT now(),
    sent_at         timestamptz,
    read_at         timestamptz
);

-- 6. Индексы
CREATE UNIQUE INDEX users_login_lower_uq ON pinkmine.users (lower(login));
CREATE UNIQUE INDEX users_email_lower_uq ON pinkmine.users (lower(email));
CREATE INDEX users_role_idx ON pinkmine.users (role_id);
CREATE INDEX user_tokens_user_idx ON pinkmine.user_tokens (user_id);
CREATE INDEX device_tokens_user_idx ON pinkmine.device_tokens (user_id);
CREATE INDEX workspaces_owner_idx ON pinkmine.workspaces (owner_id);
CREATE INDEX projects_workspace_idx ON pinkmine.projects (workspace_id);
CREATE INDEX projects_created_by_idx ON pinkmine.projects (created_by);
CREATE INDEX project_members_user_idx ON pinkmine.project_members (user_id);
CREATE INDEX project_members_role_idx ON pinkmine.project_members (role_id);
CREATE INDEX invitations_project_idx ON pinkmine.invitations (project_id);
CREATE UNIQUE INDEX invitations_active_email_uq ON pinkmine.invitations (project_id, lower(email))
    WHERE accepted_at IS NULL AND revoked_at IS NULL;
CREATE INDEX invitations_role_idx ON pinkmine.invitations (role_id);
CREATE INDEX invitations_invited_by_idx ON pinkmine.invitations (invited_by);
CREATE INDEX invitations_accepted_by_idx ON pinkmine.invitations (accepted_by) WHERE accepted_by IS NOT NULL;
CREATE INDEX tasks_project_status_idx ON pinkmine.tasks (project_id, status_id, due_date, id);
CREATE INDEX tasks_assignee_idx ON pinkmine.tasks (assignee_user_id, project_id) WHERE assignee_user_id IS NOT NULL;
CREATE INDEX tasks_author_idx ON pinkmine.tasks (author_id);
CREATE INDEX tasks_overdue_check_idx ON pinkmine.tasks (due_date)
    WHERE due_date IS NOT NULL AND overdue_notified_at IS NULL;
CREATE UNIQUE INDEX tags_project_name_uq ON pinkmine.tags (project_id, lower(name));
CREATE INDEX task_tags_tag_idx ON pinkmine.task_tags (project_id, tag_id);
CREATE INDEX comments_task_idx ON pinkmine.comments (task_id, created_at, id);
CREATE INDEX comments_author_idx ON pinkmine.comments (author_id);
CREATE INDEX attachments_task_idx ON pinkmine.attachments (task_id);
CREATE INDEX attachments_author_idx ON pinkmine.attachments (author_id);
CREATE INDEX task_history_author_idx ON pinkmine.task_history (author_id);
CREATE INDEX task_history_reason_comment_idx ON pinkmine.task_history (reason_comment_id)
    WHERE reason_comment_id IS NOT NULL;
CREATE INDEX notifications_recipient_idx ON pinkmine.notifications (recipient_id, created_at DESC, id DESC);
CREATE INDEX notifications_unread_idx ON pinkmine.notifications (recipient_id) WHERE read_at IS NULL;
CREATE INDEX notifications_task_idx ON pinkmine.notifications (task_id) WHERE task_id IS NOT NULL;
CREATE INDEX notifications_pending_idx ON pinkmine.notifications (created_at) WHERE delivery_status = 'pending';

-- 7. Комментарии к неочевидным объектам
COMMENT ON COLUMN pinkmine.tasks.version IS 'Версия для оптимистической блокировки; увеличивается при каждом изменении задачи';
COMMENT ON COLUMN pinkmine.tasks.overdue_notified_at IS 'Когда отправлено напоминание о просрочке; сбрасывается при переносе срока';
COMMENT ON COLUMN pinkmine.task_history.task_version IS 'Версия задачи после изменения; защищает от дублей при повторной синхронизации';
COMMENT ON COLUMN pinkmine.invitations.token_hash IS 'Хеш токена ссылки; сам токен в БД не хранится';
```

## 4. Справочные данные и файл SQL

Справочники ролей, прав, статусов и типов заполняются скриптом ниже. Полный файл [pinkmine_schema.sql](https://github.com/fpmi-hci-2026/hci-10-project-group-3/blob/main/%20docs/pinkmine_schema.sql) состоит из раздела 3 и этого скрипта.

```sql
INSERT INTO pinkmine.roles (code, name) VALUES
    ('admin', 'Администратор системы'), ('manager', 'Менеджер проекта'), ('member', 'Участник команды');

INSERT INTO pinkmine.permissions (code, description) VALUES
    ('project.create', 'Создавать проекты'), ('project.archive', 'Архивировать проект'),
    ('project.delete', 'Физически удалять проект'), ('member.add', 'Добавлять и приглашать участников'),
    ('member.remove', 'Исключать участников'), ('task.create', 'Создавать задачи'),
    ('task.assign', 'Назначать исполнителя и менять тип'), ('task.set_due_date', 'Устанавливать и переносить срок'),
    ('task.change_status', 'Менять статус задачи'), ('task.review', 'Принимать и возвращать на доработку'),
    ('task.close', 'Закрывать задачу'), ('comment.create', 'Комментировать и прикреплять файлы'),
    ('role.manage', 'Настраивать права ролей');

INSERT INTO pinkmine.role_permissions (role_id, permission_id)
SELECT r.id, p.id FROM pinkmine.roles r JOIN pinkmine.permissions p ON
       (r.code = 'member'  AND p.code IN ('task.create', 'task.change_status', 'comment.create'))
    OR (r.code = 'manager' AND p.code IN ('task.create', 'task.change_status', 'comment.create', 'project.create',
                                          'project.archive', 'member.add', 'member.remove', 'task.assign',
                                          'task.set_due_date', 'task.review', 'task.close'))
    OR (r.code = 'admin');

INSERT INTO pinkmine.task_statuses (code, name, sort_order, is_completed) VALUES
    ('new', 'Новая', 1, false), ('in_progress', 'В работе', 2, false), ('review', 'На проверке', 3, false),
    ('postponed', 'Отложена', 4, false), ('done', 'Готова', 5, true), ('closed', 'Закрыта', 6, true);

INSERT INTO pinkmine.task_types (code, name) VALUES
    ('task', 'Задача'), ('bug', 'Ошибка'), ('improvement', 'Улучшение'), ('idea', 'Идея'), ('meeting', 'Встреча');
```
