# Event Modeling. Pinkmine

Модель событий системы Pinkmine построена библиотекой [Event Modeling library for PlantUML](https://github.com/chilit-nl/plantuml-event-modeling). Дорожки триггеров: менеджер проекта (веб), участник команды (мобильное приложение). Дорожки событий соответствуют ограниченным контекстам из Event Storming: «Идентификация и доступ», «Управление проектами», «Управление задачами», «Уведомления».

## Срезы

| № | Срез | Шаблон | Маршрут API |
|---|---|---|---|
| S1 | Регистрация | команда, представление | POST /api/auth/register |
| S2 | Создание проекта | команда, представление | POST /api/projects |
| S3 | Приглашение участника | команда, представление | POST /api/projects/{id}/invites |
| S4 | Рассылка приглашений | автоматизация | обработчик, SMTP |
| S5 | Принятие приглашения | команда, представление | POST /api/invites/{token}/accept |
| S6 | Создание задачи | команда, представление | POST /api/projects/{id}/tasks |
| S7 | Назначение исполнителя | команда, представление | PATCH /api/tasks/{id}/assignee |
| S8 | Уведомление исполнителя | передача данных | обработчик, FCM |
| S9 | Начало работы | команда, представление | PATCH /api/tasks/{id}/status |
| S10 | Комментарий | команда, представление | POST /api/tasks/{id}/comments |
| S11 | Отправка на проверку | команда, представление | PATCH /api/tasks/{id}/status |
| S12 | Приёмка и закрытие | команда, представление | PATCH /api/tasks/{id}/status |
| S13 | Установка срока | команда, представление | PATCH /api/tasks/{id}/deadline |
| S14 | Фиксация просрочки | автоматизация | фоновая задача |
| S15 | Уведомление о просрочке | передача данных | обработчик, FCM, SMTP |
| S16 | Перенос срока | команда, представление | PATCH /api/tasks/{id}/deadline |
| S17 | Возврат на доработку | команда, представление | PATCH /api/tasks/{id}/status |

## Триггер: веб-форма «Новая задача…»

![Триггер: веб-форма «Новая задача…»](images/wf1_new_task_web.png)

<details><summary>Исходный код PlantUML</summary>

```plantuml
@startsalt wf1_new_task_web
title Триггер «Создать задачу»: веб-форма «Новая задача…»
{+
  {/ <b>Проекты | <b>Задачи | Команда | Поиск }
  Проекты › Pinkmine API › Новая задача…
  ==
  {
    Название*        | "Реализовать фильтр по сроку     "
    Тип              | ^Задача^
    Описание         | {+ "Добавить фильтр «срок истёк»    " }
    Исполнитель      | ^Райан Гослинов^
    Срок выполнения  | "15.10.2026"
    Статус           | ^Новая^
    Теги             | "backend, фильтры"
  }
  ==
  { [Отмена] | [Создать задачу] }
}
@endsalt
```

</details>

## Триггер: мобильный экран «Мои задачи»

![Триггер: мобильный экран «Мои задачи»](images/wf2_my_tasks_mobile.png)

<details><summary>Исходный код PlantUML</summary>

```plantuml
@startsalt wf2_my_tasks_mobile
title Триггер «Взять задачу в работу»: мобильный экран «Мои задачи»
{+
  { <b>Мои задачи | . | 🔔 }
  { (X) Все | () Сегодня | () Просрочено }
  ==
  {+
    <b>Реализовать фильтр по сроку
    Pinkmine API · срок 15.10
    { Новая | [Взять в работу] }
  }
  {+
    <b>Исправить ошибку входа
    Pinkmine Mobile · срок 13.10
    { В работе | [На проверку] }
  }
  {+
    <b>Обновить README
    Pinkmine Web · срок 20.10
    { На проверке | . }
  }
  ==
  { Проекты | <b>Задачи | Команда | Профиль }
}
@endsalt
```

</details>

## Часть 1: регистрация, проект и команда

![Часть 1: регистрация, проект и команда](images/em1_projects_team.png)

<details><summary>Исходный код PlantUML</summary>

```plantuml
@startuml em1_projects_team
!include_once https://raw.githubusercontent.com/chilit-nl/plantuml-event-modeling/main/event-modeling-lib.iuml
title Pinkmine. Event Modeling, часть 1: регистрация, проект и команда
$enableAutoAlias()
$enableAutoSpacing()

$configureWireframeLane(Менеджер проекта (веб), $laneAlias = "MGR")
$configureWireframeLane(Участник команды (моб.), $laneAlias = "DEV")
$configureEventLane(Пользователь, $laneAlias = "USR", $context = "Идентификация и доступ")
$configureEventLane(Проект, $laneAlias = "PRJ", $context = "Управление проектами")

$wireframe(Экран регистрации, DEV, $alias = "w_reg")
$command(Зарегистрировать пользователя, $alias = "c_reg")
$event(Пользователь зарегистрирован, USR, $alias = "e_reg")
$view(Профиль пользователя, $alias = "v_prof")

$wireframe(Форма «Новый проект…», MGR, $arrow = 0, $alias = "w_proj")
$command(Создать проект, $alias = "c_proj")
$event(Проект создан, PRJ, $alias = "e_proj")
$view(Список проектов, $alias = "v_projects")

$wireframe(Раздел «Команда», MGR, $arrow = 0, $alias = "w_team")
$command(Пригласить участника, $alias = "c_inv")
$event(Участник приглашён, PRJ, $alias = "e_inv")
$view(Ожидающие приглашения, $alias = "v_pending")

$extra(Автоматизация: рассылка приглашений, $alias = "x_mail")
$eventarrow(v_pending, x_mail)
$command(Отправить приглашение, $alias = "c_send")
$event(Приглашение отправлено, PRJ, $alias = "e_sent")

$wireframe(Экран приглашения, DEV, $arrow = 0, $alias = "w_acc")
$command(Принять приглашение, $alias = "c_acc")
$event(Участник добавлен в проект, PRJ, $alias = "e_mem")
$view(Участники проекта, $alias = "v_team")
$wireframe(Раздел «Команда», MGR, $alias = "w_team2")

$renderEventModelingDiagram()
@enduml
```

</details>

## Часть 2: жизненный цикл задачи

![Часть 2: жизненный цикл задачи](images/em2_task_lifecycle.png)

<details><summary>Исходный код PlantUML</summary>

```plantuml
@startuml em2_task_lifecycle
!include_once https://raw.githubusercontent.com/chilit-nl/plantuml-event-modeling/main/event-modeling-lib.iuml
title Pinkmine. Event Modeling, часть 2: жизненный цикл задачи
$enableAutoAlias()
$enableAutoSpacing()

$configureWireframeLane(Менеджер проекта (веб), $laneAlias = "MGR")
$configureWireframeLane(Участник команды (моб.), $laneAlias = "DEV")
$configureEventLane(Задача, $laneAlias = "TSK", $context = "Управление задачами")
$configureEventLane(Уведомление, $laneAlias = "NTF", $context = "Уведомления")

$wireframe(Форма «Новая задача…», MGR, $alias = "w_new")
$command(Создать задачу, $alias = "c_new")
$event(Задача создана, TSK, $alias = "e_new")
$view(Канбан-доска, $alias = "v_board")

$wireframe(Карточка задачи, MGR, $alias = "w_card")
$command(Назначить исполнителя, $alias = "c_asg")
$event(Исполнитель назначен, TSK, $alias = "e_asg")
$view(Уведомления к отправке, $alias = "v_queue")

$extra(Автоматизация уведомлений, $alias = "x_ntf")
$eventarrow(v_queue, x_ntf)
$command(Отправить push-уведомление, $alias = "c_push")
$event(Уведомление отправлено, NTF, $alias = "e_push")
$view(Мои задачи, $alias = "v_my")
$eventarrow(e_asg, v_my)
$wireframe(Экран «Мои задачи», DEV, $alias = "w_my")

$command(Взять задачу в работу, $alias = "c_wip")
$event(Задача взята в работу, TSK, $alias = "e_wip")
$view(Канбан-доска, $alias = "v_board2")

$wireframe(Карточка задачи, DEV, $arrow = 0, $alias = "w_card2")
$command(Добавить комментарий, $alias = "c_com")
$event(Комментарий добавлен, TSK, $alias = "e_com")
$view(Обсуждение задачи, $alias = "v_disc")

$wireframe(Карточка задачи, DEV, $arrow = 0, $alias = "w_card3")
$command(Отправить на проверку, $alias = "c_rev")
$event(Задача отправлена на проверку, TSK, $alias = "e_rev")
$view(Задачи на проверке, $alias = "v_rev")
$wireframe(Канбан-доска, MGR, $alias = "w_board")

$command(Принять задачу, $alias = "c_ok")
$event(Задача принята, TSK, $alias = "e_ok")
$command(Закрыть задачу, $alias = "c_cls")
$arrow(w_board, c_cls)
$event(Задача закрыта, TSK, $alias = "e_cls")
$view(Сводка по проекту, $alias = "v_rep")
$eventarrow(e_ok, v_rep)

$renderEventModelingDiagram()
@enduml
```

</details>

## Часть 3: контроль сроков и возврат на доработку

![Часть 3: контроль сроков и возврат на доработку](images/em3_deadlines.png)

<details><summary>Исходный код PlantUML</summary>

```plantuml
@startuml em3_deadlines
!include_once https://raw.githubusercontent.com/chilit-nl/plantuml-event-modeling/main/event-modeling-lib.iuml
title Pinkmine. Event Modeling, часть 3: контроль сроков и возврат на доработку
$enableAutoAlias()
$enableAutoSpacing()

$configureWireframeLane(Менеджер проекта (веб), $laneAlias = "MGR")
$configureWireframeLane(Участник команды (моб.), $laneAlias = "DEV")
$configureEventLane(Задача, $laneAlias = "TSK", $context = "Управление задачами")
$configureEventLane(Уведомление, $laneAlias = "NTF", $context = "Уведомления")

$wireframe(Карточка задачи, MGR, $alias = "w_card")
$command(Установить срок, $alias = "c_ddl")
$event(Срок выполнения установлен, TSK, $alias = "e_ddl")
$view(Открытые задачи со сроком, $alias = "v_ddl")

$extra(Планировщик: ежедневно 09:00, $alias = "x_sched")
$eventarrow(v_ddl, x_sched)
$command(Отметить просрочку, $alias = "c_exp")
$event(Срок задачи истёк, TSK, $alias = "e_exp")
$view(Уведомления к отправке, $alias = "v_queue")

$extra(Автоматизация уведомлений, $alias = "x_ntf")
$eventarrow(v_queue, x_ntf)
$command(Отправить уведомление о просрочке, $alias = "c_ntf")
$event(Уведомление о просрочке отправлено, NTF, $alias = "e_ntf")
$view(Мои уведомления, $alias = "v_ntf")
$wireframe(Push на телефоне, DEV, $alias = "w_push")

$view(Просроченные задачи, $alias = "v_over")
$eventarrow(e_exp, v_over)
$wireframe(Фильтр «Срок истёк», MGR, $alias = "w_over")
$command(Изменить срок, $alias = "c_resched")
$event(Срок выполнения изменён, TSK, $alias = "e_resched")
$view(Канбан-доска, $alias = "v_board")

$wireframe(Канбан-доска, MGR, $arrow = 0, $alias = "w_board")
$command(Вернуть на доработку, $alias = "c_ret")
$event(Задача возвращена на доработку, TSK, $alias = "e_ret")
$view(Мои задачи, $alias = "v_my")
$wireframe(Экран «Мои задачи», DEV, $alias = "w_my")

$renderEventModelingDiagram()
@enduml
```

</details>
