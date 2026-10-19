# API-проекта

REST API Pinkmine реализован на Flask. Маршруты построены по ресурсам: путь называет объект, метод HTTP задаёт действие. Опорой служат маршруты срезов S1…S17 из [Event Modeling](Event-Modeling). Адреса относительные (`/api/...`). Защищённые методы принимают заголовок `Authorization: Bearer <token>`, тела запросов и ответов передаются в JSON. Ошибка возвращается объектом `{ errorCode, message, details[], traceId }`. Таблицы базы данных описаны на странице [Схема базы данных](Database-Schema).

## 1. Маршруты по сущностям

| Сущность | Таблица БД | Маршрут |
|---|---|---|
| Пользователь | users | /api/auth/register, /api/auth/login, /api/auth/logout, /api/me |
| Токен пользователя | user_tokens | /api/auth/email/confirm, /api/auth/password/forgot, /api/auth/password/reset |
| Токен устройства | device_tokens | /api/devices |
| Роль, право | roles, permissions, role_permissions | /api/roles, /api/permissions, /api/roles/{roleId}/permissions |
| Статус, тип задачи | task_statuses, task_types | /api/dictionaries |
| Проект | projects | /api/projects, /api/projects/{projectId}, /api/projects/{projectId}/archive |
| Участник проекта | project_members | /api/projects/{projectId}/members, /api/users |
| Приглашение | invitations | /api/projects/{projectId}/invites, /api/invites/{token} |
| Задача | tasks | /api/projects/{projectId}/tasks, /api/me/tasks, /api/tasks/{taskId}, /api/tasks/{taskId}/status, /assignee, /deadline |
| История задачи | task_history | /api/tasks/{taskId}/history |
| Комментарий | comments | /api/tasks/{taskId}/comments, /api/comments/{commentId} |
| Вложение | attachments | /api/tasks/{taskId}/attachments, /api/attachments/{attachmentId} |
| Тег | tags, task_tags | /api/projects/{projectId}/tags, /api/tasks/{taskId}/tags |
| Уведомление | notifications | /api/notifications, /api/notifications/{notificationId}/read, /api/notifications/read-all |
| Рабочее пространство | workspaces | нет маршрута: создаётся вместе с проектом |

## 2. Варианты использования и конечные точки

| Актор | Use Case | Маршрут | HTTP-запрос | Аутентификация |
|---|---|---|---|---|
| Новый пользователь | UC-A1 Зарегистрироваться | /api/auth/register | POST | нет |
| Новый пользователь | UC-A2 Подтвердить email | /api/auth/email/confirm | POST | нет |
| Участник команды | UC-A3 Войти в систему | /api/auth/login | POST | нет |
| Участник команды | UC-A4 Выйти из системы | /api/auth/logout | POST | да |
| Пользователь | UC-A5 Запросить сброс пароля | /api/auth/password/forgot | POST | нет |
| Пользователь | UC-A6 Задать новый пароль | /api/auth/password/reset | POST | нет |
| Участник команды | UC-A9 Получить профиль и справочники | /api/me | GET | да |
| Участник команды | UC-A9 Получить профиль и справочники | /api/dictionaries | GET | да |
| Администратор системы | UC-A7 Просмотреть роли и права | /api/roles | GET | да |
| Администратор системы | UC-A7 Просмотреть роли и права | /api/permissions | GET | да |
| Администратор системы | UC-A8 Изменить права роли | /api/roles/{roleId}/permissions | PUT | да |
| Участник команды | UC-P2 Просмотреть список проектов | /api/projects | GET | да |
| Менеджер проекта | UC-P1 Создать проект | /api/projects | POST | да |
| Участник команды | UC-P2 Просмотреть список проектов | /api/projects/{projectId} | GET | да |
| Менеджер проекта | UC-P9 Архивировать проект или вернуть из архива | /api/projects/{projectId}/archive | PATCH | да |
| Администратор системы | UC-P10 Удалить проект | /api/projects/{projectId} | DELETE | да |
| Участник команды | UC-P4 Просмотреть команду проекта | /api/projects/{projectId}/members | GET | да |
| Менеджер проекта | UC-P3 Добавить участника в команду | /api/projects/{projectId}/members | POST | да |
| Менеджер проекта | UC-P11 Исключить участника из проекта | /api/projects/{projectId}/members/{userId} | DELETE | да |
| Менеджер проекта | UC-P3 Добавить участника в команду | /api/users?query= | GET | да |
| Менеджер проекта | UC-P6 Просмотреть и отозвать приглашения | /api/projects/{projectId}/invites | GET | да |
| Менеджер проекта | UC-P5 Пригласить участника по email | /api/projects/{projectId}/invites | POST | да |
| Менеджер проекта | UC-P6 Просмотреть и отозвать приглашения | /api/projects/{projectId}/invites/{inviteId} | DELETE | да |
| Новый пользователь | UC-P7 Просмотреть приглашение по ссылке | /api/invites/{token} | GET | нет |
| Новый пользователь | UC-P8 Принять приглашение | /api/invites/{token}/accept | POST | да |
| Менеджер проекта | UC-T7 Просмотреть задачи проекта, найти и отфильтровать | /api/projects/{projectId}/tasks | GET | да |
| Менеджер проекта | UC-T1 Создать задачу | /api/projects/{projectId}/tasks | POST | да |
| Участник команды | UC-T8 Просмотреть «Мои задачи» | /api/me/tasks | GET | да |
| Участник команды | UC-T9 Открыть карточку задачи и историю | /api/tasks/{taskId} | GET | да |
| Менеджер проекта | UC-T6 Редактировать задачу | /api/tasks/{taskId} | PATCH | да |
| Менеджер проекта | UC-T2 Назначить исполнителя | /api/tasks/{taskId}/assignee | PATCH | да |
| Участник команды | UC-T3 Изменить статус задачи | /api/tasks/{taskId}/status | PATCH | да |
| Менеджер проекта | UC-T4 Проверить выполненную задачу | /api/tasks/{taskId}/status | PATCH | да |
| Участник команды | UC-T14 Синхронизировать офлайн-изменения (Android) | /api/tasks/{taskId}/status | PATCH | да |
| Менеджер проекта | UC-T5 Перенести срок выполнения | /api/tasks/{taskId}/deadline | PATCH | да |
| Участник команды | UC-T9 Открыть карточку задачи и историю | /api/tasks/{taskId}/history | GET | да |
| Участник команды | UC-T10 Добавить комментарий | /api/tasks/{taskId}/comments | GET | да |
| Участник команды | UC-T10 Добавить комментарий | /api/tasks/{taskId}/comments | POST | да |
| Менеджер проекта | UC-T4 Проверить выполненную задачу | /api/tasks/{taskId}/comments | POST | да |
| Участник команды | UC-T11 Изменить или удалить свой комментарий | /api/comments/{commentId} | PATCH | да |
| Участник команды | UC-T11 Изменить или удалить свой комментарий | /api/comments/{commentId} | DELETE | да |
| Участник команды | UC-T12 Прикрепить файл и скачать вложение | /api/tasks/{taskId}/attachments | GET | да |
| Участник команды | UC-T12 Прикрепить файл и скачать вложение | /api/tasks/{taskId}/attachments | POST | да |
| Участник команды | UC-T12 Прикрепить файл и скачать вложение | /api/attachments/{attachmentId} | GET | да |
| Менеджер проекта | UC-T13 Управлять тегами задач | /api/projects/{projectId}/tags | GET | да |
| Менеджер проекта | UC-T13 Управлять тегами задач | /api/projects/{projectId}/tags | POST | да |
| Менеджер проекта | UC-T13 Управлять тегами задач | /api/tasks/{taskId}/tags | PUT | да |
| Участник команды | UC-N1 Просмотреть уведомления | /api/notifications | GET | да |
| Участник команды | UC-N2 Отметить уведомления прочитанными | /api/notifications/{notificationId}/read | PATCH | да |
| Участник команды | UC-N2 Отметить уведомления прочитанными | /api/notifications/read-all | POST | да |
| Участник команды | UC-N3 Зарегистрировать токен устройства | /api/devices | POST | да |
| Участник команды | UC-N3 Зарегистрировать токен устройства | /api/devices/{deviceId} | DELETE | да |

Метод `PATCH /api/tasks/{taskId}/status` подробно описан в отчёте по ЛР3 (раздел 3.2).