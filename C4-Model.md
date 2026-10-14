# Архитектура C4. Pinkmine

Архитектура системы управления проектами Pinkmine описана по модели [C4](https://c4model.com) на языке PlantUML с библиотекой [C4-PlantUML](https://github.com/plantuml-stdlib/C4-PlantUML). Библиотека подключается из стандартной библиотеки PlantUML (`!include <C4/...>`). Исходный код всех диаграмм приведён в приложениях в конце страницы.

Уровни модели:
1. **Контекст:** система, её пользователи и внешние системы.
2. **Контейнеры:** приложения и хранилища внутри системы.
3. **Компоненты REST API:** модули серверного приложения.

Дополнительно приведены динамическая диаграмма ключевого сценария и диаграмма развёртывания. Уровень кода (классы) описан диаграммами классов в [Спецификации](Specifications), §8.

Источники для модели:
- роли и сценарии из [Пользовательских историй](User-Stories);
- ограниченные контексты и внешние системы из [Event Storming](Event-Storming);
- маршруты API из [Event Modeling](Event-Modeling);
- [Схема базы данных](Database-Schema).

## 1. Контекст системы

![C4, уровень 1: контекст системы](images/c4_context.png)

Pinkmine используют четыре роли:
- **новый пользователь** регистрируется или принимает приглашение в проект;
- **участник команды** работает с задачами, в основном из Android-приложения;
- **менеджер проекта** ставит задачи и проверяет результат, в основном из веб-клиента;
- **администратор** настраивает права ролей.

Система зависит от двух внешних сервисов:
- **Firebase Cloud Messaging** доставляет push-уведомления на Android;
- **почтовый сервис (SMTP)** отправляет письма: подтверждение email, приглашения, восстановление пароля и дайджест просроченных задач.

Диаграмма задаёт границы системы: всё, что за пределами Pinkmine, команда не разрабатывает.

Исходный код: [Приложение А](#приложение-а-контекст-системы).

## 2. Контейнеры

![C4, уровень 2: контейнеры](images/c4_container.png)

Внутри Pinkmine шесть контейнеров:
- **Веб-клиент и Android-приложение** работают через единый REST API.
- **Локальная БД на устройстве** хранит кэш задач и очередь офлайн-изменений (US-12). При конфликте побеждает состояние сервера (H3).
- **REST API на Flask** содержит всю бизнес-логику.
- **Фоновый процесс** раз в сутки фиксирует просроченные задачи и рассылает уведомления (US-10, H5). Он работает отдельно от API, поэтому рассылка не замедляет обработку запросов пользователей.
- **PostgreSQL** — единственный источник истины. Модель данных описана на странице [Схема базы данных](Database-Schema).

Исходный код: [Приложение Б](#приложение-б-контейнеры).

## 3. Компоненты REST API

![C4, уровень 3: компоненты REST API](images/c4_component_api.png)

REST API разбит на Flask Blueprint по ограниченным контекстам Event Storming: `auth`, `projects`, `tasks`, `notifications`. Правила их работы:
- **Права** все Blueprint проверяют через общий `PermissionService` по таблице прав ролей (US-7).
- **Уведомления** Blueprint не формируют напрямую. Вместо этого они публикуют доменные события в `EventBus`, а `NotificationService` по этим событиям создаёт уведомления и отправляет их через шлюзы FCM и SMTP. Так контекст уведомлений слабо связан с остальными.
- **Данные** читаются и пишутся только через репозитории.

Фоновый процесс использует те же сервисы и репозитории. Подробная структура классов приведена в [Спецификации](Specifications), §8.3.

Исходный код: [Приложение В](#приложение-в-компоненты-rest-api).

## 4. Динамическая диаграмма: смена статуса задачи

![C4, динамическая диаграмма: смена статуса задачи](images/c4_dynamic_status.png)

Диаграмма показывает, как контейнеры и компоненты взаимодействуют в самом частом сценарии: участник отправляет задачу на проверку из Android-приложения (US-4, UC-T3).
1. `tasks` проверяет права.
2. В одной транзакции блокирует задачу, сверяет версию (H3), меняет статус и пишет историю.
3. После фиксации публикует событие «Статус задачи изменён».
4. `NotificationService` по этому событию создаёт уведомление менеджеру.

Тот же сценарий на уровне классов показан диаграммой последовательности «Смена статуса в Android-приложении» в [Спецификации](Specifications), §9.3.

Исходный код: [Приложение Г](#приложение-г-динамическая-диаграмма-смена-статуса-задачи).

## 5. Диаграмма развёртывания

![C4, диаграмма развёртывания](images/c4_deployment.png)

Диаграмма размещает контейнеры уровня 2 по узлам:
- **Устройства пользователей:** веб-клиент работает в браузере, Android-приложение и его локальная БД — на смартфоне.
- **Сервер приложений:** веб-сервер раздаёт статику веб-клиента и передаёт запросы `/api` во Flask-приложение, рядом работает фоновый процесс.
- **Сервер БД:** PostgreSQL на отдельном узле.
- **Внешние сервисы:** FCM и SMTP.

Та же схема в нотации UML приведена в [Спецификации](Specifications), §12.

Исходный код: [Приложение Д](#приложение-д-диаграмма-развёртывания).

---

## Приложения

### Приложение А. Контекст системы

```plantuml
@startuml c4_context
!include <C4/C4_Context>
LAYOUT_WITH_LEGEND()
title Pinkmine. C4, уровень 1: контекст системы

Person(guest, "Новый пользователь", "Регистрируется или принимает приглашение в проект")
Person(member, "Участник команды", "Выполняет задачи, меняет статусы, комментирует; чаще работает с Android")
Person(manager, "Менеджер проекта", "Создаёт проекты, ставит задачи, проверяет результат; чаще работает в вебе")
Person(admin, "Администратор системы", "Настраивает глобальные права ролей")

System(pinkmine, "Pinkmine", "Система управления проектами: проекты, команды, задачи, Канбан-доска, уведомления")

System_Ext(fcm, "Firebase Cloud Messaging", "Доставка push-уведомлений на Android")
System_Ext(smtp, "Почтовый сервис (SMTP)", "Доставка писем")

Rel(guest, pinkmine, "Регистрируется, принимает приглашение", "HTTPS")
Rel(member, pinkmine, "Работает с задачами", "HTTPS")
Rel(manager, pinkmine, "Управляет проектами и задачами", "HTTPS")
Rel(admin, pinkmine, "Настраивает права", "HTTPS")
Rel(pinkmine, fcm, "Отправляет push-уведомления", "HTTPS")
Rel(pinkmine, smtp, "Отправляет письма", "SMTP")
Rel(fcm, member, "Доставляет push-уведомления")
Rel(smtp, guest, "Доставляет приглашения")
Rel(smtp, manager, "Доставляет дайджест просрочек")
@enduml
```

### Приложение Б. Контейнеры

```plantuml
@startuml c4_container
!include <C4/C4_Container>
LAYOUT_WITH_LEGEND()
title Pinkmine. C4, уровень 2: контейнеры

Person(member, "Участник команды")
Person(manager, "Менеджер проекта")
Person(admin, "Администратор системы")

System_Boundary(pm, "Pinkmine") {
  Container(web, "Веб-клиент", "SPA в браузере", "Канбан-доска и список задач, команда, роли и права")
  Container(mobile, "Android-приложение", "Flutter", "Мои задачи, смена статуса в два действия, push, офлайн-режим")
  ContainerDb(localdb, "Локальная БД", "Хранилище на устройстве", "Кэш задач и очередь офлайн-изменений")
  Container(api, "REST API", "Python, Flask", "Бизнес-логика: auth, projects, tasks, notifications")
  Container(worker, "Фоновый процесс", "Python", "Ежедневная фиксация просрочек и отправка уведомлений")
  ContainerDb(db, "База данных", "PostgreSQL", "Пользователи, проекты, задачи, история изменений, уведомления")
}

System_Ext(fcm, "Firebase Cloud Messaging", "Push-уведомления")
System_Ext(smtp, "Почтовый сервис (SMTP)", "Письма")

Rel(manager, web, "Использует", "HTTPS")
Rel(admin, web, "Настраивает права", "HTTPS")
Rel(member, mobile, "Использует")
Rel(web, api, "Вызывает", "JSON/HTTPS")
Rel(mobile, api, "Вызывает", "JSON/HTTPS")
Rel(mobile, localdb, "Читает и пишет")
Rel(api, db, "Читает и пишет", "SQL")
Rel(worker, db, "Читает и пишет", "SQL")
Rel(api, fcm, "Отправляет push", "HTTPS")
Rel(api, smtp, "Отправляет письма", "SMTP")
Rel(worker, fcm, "Отправляет push", "HTTPS")
Rel(worker, smtp, "Отправляет дайджест", "SMTP")
Rel(fcm, mobile, "Доставляет push")
@enduml
```

### Приложение В. Компоненты REST API

```plantuml
@startuml c4_component_api
!include <C4/C4_Component>
LAYOUT_WITH_LEGEND()
title Pinkmine. C4, уровень 3: компоненты REST API

Container(web, "Веб-клиент", "SPA в браузере")
Container(mobile, "Android-приложение", "Flutter")

Container_Boundary(api, "REST API (Python, Flask)") {
  Component(auth, "auth", "Flask Blueprint", "Регистрация, вход, подтверждение email, сброс пароля")
  Component(projects, "projects", "Flask Blueprint", "Проекты, команда, приглашения, архив")
  Component(tasks, "tasks", "Flask Blueprint", "Задачи, статусы, исполнитель, сроки, комментарии, вложения")
  Component(notifs, "notifications", "Flask Blueprint", "Лента уведомлений, отметка прочтения, токены устройств")
  Component(perm, "PermissionService", "Python", "Проверка прав по ролям")
  Component(bus, "EventBus", "Python", "Доменные события между контекстами")
  Component(nsvc, "NotificationService", "Python", "Формирование уведомлений по событиям")
  Component(gw, "Шлюзы FCM и SMTP", "Python", "PushGateway, MailGateway")
  Component(repo, "Репозитории", "Python", "Доступ к данным")
}

ContainerDb(db, "База данных", "PostgreSQL")
System_Ext(fcm, "Firebase Cloud Messaging")
System_Ext(smtp, "Почтовый сервис (SMTP)")

Rel(web, auth, "Вызывает", "JSON/HTTPS")
Rel(web, projects, "Вызывает", "JSON/HTTPS")
Rel(web, tasks, "Вызывает", "JSON/HTTPS")
Rel(mobile, tasks, "Вызывает", "JSON/HTTPS")
Rel(mobile, notifs, "Вызывает", "JSON/HTTPS")
Rel(projects, perm, "Проверяет права")
Rel(tasks, perm, "Проверяет права")
Rel(auth, bus, "Публикует события")
Rel(projects, bus, "Публикует события")
Rel(tasks, bus, "Публикует события")
Rel(bus, nsvc, "Передаёт события")
Rel(nsvc, gw, "Отправляет уведомления")
Rel(gw, fcm, "Push", "HTTPS")
Rel(gw, smtp, "Письма", "SMTP")
Rel(auth, repo, "Использует")
Rel(projects, repo, "Использует")
Rel(tasks, repo, "Использует")
Rel(notifs, repo, "Использует")
Rel(nsvc, repo, "Использует")
Rel(repo, db, "Читает и пишет", "SQL")
@enduml
```

### Приложение Г. Динамическая диаграмма: смена статуса задачи

```plantuml
@startuml c4_dynamic_status
!include <C4/C4_Dynamic>
LAYOUT_WITH_LEGEND()
title Pinkmine. C4, динамическая диаграмма: смена статуса задачи

Person(member, "Участник команды")
Container(mobile, "Android-приложение", "Flutter")

Container_Boundary(api, "REST API (Python, Flask)") {
  Component(tasks, "tasks", "Flask Blueprint")
  Component(perm, "PermissionService", "Python")
  Component(bus, "EventBus", "Python")
  Component(nsvc, "NotificationService", "Python")
}

ContainerDb(db, "База данных", "PostgreSQL")

Rel(member, mobile, "Выбирает статус «На проверке»")
Rel(mobile, tasks, "PATCH /api/tasks/{taskId}/status {status, version}", "JSON/HTTPS")
Rel(tasks, perm, "Проверяет право task.change_status")
Rel(tasks, db, "Блокирует задачу, сверяет версию, обновляет статус, пишет историю", "SQL")
Rel(tasks, bus, "Публикует «Статус задачи изменён»")
Rel(bus, nsvc, "Передаёт событие")
Rel(nsvc, db, "Создаёт уведомление менеджеру", "SQL")
Rel(tasks, mobile, "200 {status, version}", "JSON/HTTPS")
@enduml
```

### Приложение Д. Диаграмма развёртывания

```plantuml
@startuml c4_deployment
!include <C4/C4_Deployment>
LAYOUT_WITH_LEGEND()
title Pinkmine. C4, диаграмма развёртывания

Deployment_Node(pc, "Компьютер пользователя", "ПК") {
  Deployment_Node(browser, "Браузер", "Веб-браузер") {
    Container(web, "Веб-клиент", "SPA")
  }
}

Deployment_Node(phone, "Смартфон", "Android") {
  Container(mobile, "Android-приложение", "Flutter")
  ContainerDb(localdb, "Локальная БД", "Хранилище на устройстве")
}

Deployment_Node(appsrv, "Сервер приложений", "Сервер") {
  Deployment_Node(websrv, "Веб-сервер", "Reverse proxy") {
    Container(static, "Статика веб-клиента", "HTML, JS, CSS")
  }
  Deployment_Node(flask, "Flask-приложение", "Python") {
    Container(api, "REST API", "Python, Flask")
  }
  Deployment_Node(bg, "Фоновый процесс", "Python") {
    Container(worker, "DeadlineScheduler", "Python")
  }
}

Deployment_Node(dbsrv, "Сервер БД", "Сервер") {
  ContainerDb(db, "База данных", "PostgreSQL")
}

System_Ext(fcm, "Firebase Cloud Messaging")
System_Ext(smtp, "Почтовый сервис (SMTP)")

Rel(web, static, "Загружает", "HTTPS")
Rel(web, api, "Вызывает", "JSON/HTTPS")
Rel(mobile, api, "Вызывает", "JSON/HTTPS")
Rel(mobile, localdb, "Кэш и очередь")
Rel(api, db, "Читает и пишет", "SQL")
Rel(worker, db, "Читает и пишет", "SQL")
Rel(api, fcm, "Push", "HTTPS")
Rel(worker, fcm, "Push", "HTTPS")
Rel(api, smtp, "Письма", "SMTP")
Rel(worker, smtp, "Дайджест", "SMTP")
@enduml
```
