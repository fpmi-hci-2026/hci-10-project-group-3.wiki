# Event Storming. Pinkmine

Спецификация системы управления проектами Pinkmine методом EventStorming на трёх уровнях: Big Picture, Process Modeling, Software Design. Нотация реализована библиотекой [plantuml-libs](https://github.com/tmorin/plantuml-libs) (пакет eventstorming), противоречия (Hotspot) и поворотные события (PivotalEvent) добавлены собственными стереотипами в `es-common.iuml`.

## Противоречия и решения

| № | Противоречие | Решение |
|---|---|---|
| H1 | Приглашение на незарегистрированный email | ссылка ведёт на регистрацию, приглашение действует 7 дней |
| H2 | Может ли исполнитель закрыть задачу без проверки | нет, закрывает менеджер проекта |
| H3 | Конфликт статусов при офлайн-изменении в мобильном приложении | очередь изменений, при конфликте побеждает состояние сервера |
| H4 | Удаление проекта | архивирование, физическое удаление только администратором |
| H5 | Кому слать уведомление о просрочке | исполнителю push, менеджеру email-дайджест |

## Общий файл подключения библиотеки

```plantuml
!global $LIB_BASE_LOCATION="https://raw.githubusercontent.com/tmorin/plantuml-libs/master/distribution"
!include $LIB_BASE_LOCATION/bootstrap.puml
include('eventstorming/bootstrap')
include('eventstorming/Element/DomainEvent')
include('eventstorming/Element/IntegrationEvent')
include('eventstorming/Element/Command')
include('eventstorming/Element/Aggregate')
include('eventstorming/Element/Policy')
include('eventstorming/Element/ReadModel')
include('eventstorming/Element/UserInterface')
include('eventstorming/Element/Person')
include('eventstorming/Element/System')
include('eventstorming/Element/Timer')
include('eventstorming/Element/Comment')

skinparam file<<Hotspot>> {
    StereotypeFontSize $FONT_SIZE_SM
    shadowing false
    FontColor #ffffff
    BorderColor #8b0a3e
    BackgroundColor #dc1e64
}

skinparam file<<PivotalEvent>> {
    StereotypeFontSize $FONT_SIZE_SM
    shadowing false
    FontColor $FONT_COLOR
    BorderColor #b34700
    BorderThickness 3
    BackgroundColor #ff9f40
}

skinparam rectangle {
    BorderColor #9e9e9e
    FontColor $FONT_COLOR
    FontStyle bold
}

skinparam package {
    BorderColor #616161
    FontColor $FONT_COLOR
}

!procedure Hotspot($id, $label="")
  EsEntity('file', 'Hotspot', $id, $label)
!endprocedure

!procedure PivotalEvent($id, $label="")
  EsEntity('file', 'PivotalEvent', $id, $label)
!endprocedure
```

## Big Picture: временная линия событий

![Big Picture: временная линия событий](images/es1_big_picture.png)

<details><summary>Исходный код PlantUML</summary>

```plantuml
@startuml es1_big_picture
!include es-common.iuml
title Pinkmine. EventStorming, уровень Big Picture

rectangle "Поток 1. Регистрация и доступ" as L1 {
  DomainEvent('e_reg', 'Пользователь зарегистрирован')
  DomainEvent('e_conf', 'Email подтверждён')
  DomainEvent('e_login', 'Пользователь вошёл в систему')
  DomainEvent('e_pwd', 'Пароль сброшен')
  DomainEvent('e_logout', 'Пользователь вышел из системы')
}

rectangle "Поток 2. Проекты и команда" as L2 {
  DomainEvent('e_ws', 'Рабочее пространство создано')
  PivotalEvent('e_proj', 'Проект создан')
  DomainEvent('e_inv', 'Участник приглашён')
  DomainEvent('e_acc', 'Приглашение принято')
  DomainEvent('e_mem', 'Участник добавлен в проект')
  DomainEvent('e_role', 'Роль участника изменена')
  DomainEvent('e_arch', 'Проект архивирован')
}

rectangle "Поток 3а. Планирование задачи" as L3 {
  PivotalEvent('e_task', 'Задача создана')
  DomainEvent('e_asg', 'Исполнитель назначен')
  DomainEvent('e_ddl', 'Срок выполнения установлен')
  DomainEvent('e_post', 'Задача отложена')
}

rectangle "Поток 3б. Выполнение и проверка задачи" as L3b {
  DomainEvent('e_wip', 'Задача взята в работу')
  DomainEvent('e_att', 'Вложение прикреплено')
  DomainEvent('e_rev', 'Задача отправлена на проверку')
  DomainEvent('e_ret', 'Задача возвращена на доработку')
  DomainEvent('e_ok', 'Задача принята')
  PivotalEvent('e_cls', 'Задача закрыта')
}

rectangle "Поток 4. Коммуникация по задаче" as L4 {
  DomainEvent('e_com', 'Комментарий добавлен')
  DomainEvent('e_comed', 'Комментарий отредактирован')
  DomainEvent('e_tag', 'Тег привязан к задаче')
}

rectangle "Поток 5. Контроль и уведомления" as L5 {
  DomainEvent('e_exp', 'Срок задачи истёк')
  DomainEvent('e_ntf', 'Уведомление сформировано')
  DomainEvent('e_push', 'Push-уведомление доставлено')
  DomainEvent('e_mail', 'Email-уведомление отправлено')
  DomainEvent('e_read', 'Уведомление прочитано')
  DomainEvent('e_rep', 'Сводка по проекту сформирована')
}

System('sys_smtp', 'Почтовый сервис (SMTP)')
System('sys_fcm', 'Firebase Cloud Messaging')

e_reg -right-> e_conf
e_conf -right-> e_login
e_login -right-> e_pwd
e_pwd -right-> e_logout

e_ws -right-> e_proj
e_proj -right-> e_inv
e_inv -right-> e_acc
e_acc -right-> e_mem
e_mem -right-> e_role
e_role -right-> e_arch

e_task -right-> e_asg
e_asg -right-> e_ddl
e_ddl .right.> e_post : альтернатива
e_wip -right-> e_att
e_att -right-> e_rev
e_rev -right-> e_ret
e_ret -right-> e_ok
e_ok -right-> e_cls

e_com -right-> e_comed
e_comed -right-> e_tag

e_exp -right-> e_ntf
e_ntf -right-> e_push
e_push -right-> e_mail
e_mail -right-> e_read
e_read -right-> e_rep

L1 -[hidden]down- L2
L2 -[hidden]down- L3
L3 -[hidden]down- L3b
L3b -[hidden]down- L4
L4 -[hidden]down- L5

e_mail .down.> sys_smtp
e_push .down.> sys_fcm

Hotspot('h1', 'Приглашение на email,\nкоторый ещё не зарегистрирован?')
Hotspot('h2', 'Может ли исполнитель\nзакрыть задачу без проверки?')
Hotspot('h3', 'Конфликт статусов при офлайн-\nизменении в мобильном приложении')
Hotspot('h4', 'Удаление проекта: архив\nили физическое удаление задач?')
Hotspot('h5', 'Кому слать уведомление о просрочке:\nисполнителю, менеджеру или обоим?')

e_inv .down. h1
e_cls .down. h2
e_wip .down. h3
e_arch .down. h4
e_exp .down. h5
@enduml
```

</details>

## Process Modeling: создание задачи и назначение исполнителя

![Process Modeling: создание задачи и назначение исполнителя](images/es2a_process_task_assign.png)

<details><summary>Исходный код PlantUML</summary>

```plantuml
@startuml es2a_process_task_assign
!include es-common.iuml
title Pinkmine. EventStorming, Process Modeling: создание задачи и назначение исполнителя

ReadModel('rm_board', 'Канбан-доска проекта\n(колонки по статусам, фильтры)')
UserInterface('ui_new', 'Веб: форма «Новая задача…»')
Person('p_mgr', 'Менеджер проекта')
Command('c_create', 'Создать задачу')
System('s_api', 'Pinkmine API (Flask)')
DomainEvent('e_created', 'Задача создана')
Policy('pol_hist', 'Когда задача изменена,\nзаписать изменение в историю')
Command('c_hist', 'Записать изменение')
DomainEvent('e_hist', 'Изменение зафиксировано в истории')

Command('c_assign', 'Назначить исполнителя')
DomainEvent('e_assigned', 'Исполнитель назначен')
Policy('pol_notify', 'Когда исполнитель назначен,\nуведомить исполнителя')
Command('c_notify', 'Отправить уведомление')
System('s_fcm', 'Firebase Cloud Messaging')
System('s_smtp', 'Почтовый сервис (SMTP)')
DomainEvent('e_push', 'Push-уведомление доставлено')
DomainEvent('e_mail', 'Email-уведомление отправлено')
ReadModel('rm_my', 'Мои задачи\n(для исполнителя)')
Hotspot('h1', 'Можно ли назначить исполнителя,\nне состоящего в проекте?\nРешение: нет, только участники')

rm_board -right-> ui_new : отображается в
ui_new -right-> p_mgr : используется
p_mgr -right-> c_create : выполняет
c_create -right-> s_api : обрабатывается
s_api -right-> e_created : порождает
e_created -down-> pol_hist : запускает
pol_hist -left-> c_hist : вызывает
c_hist -left-> e_hist : порождает

p_mgr -down-> c_assign : выполняет
c_assign -down-> e_assigned : порождает
e_assigned -right-> pol_notify : запускает
pol_notify -right-> c_notify : вызывает
c_notify -down-> s_fcm : мобильное устройство
c_notify -down-> s_smtp : нет устройства
s_fcm -down-> e_push : порождает
s_smtp -down-> e_mail : порождает
e_assigned -down-> rm_my : обновляет
e_assigned -left- h1
@enduml
```

</details>

## Process Modeling: выполнение и проверка задачи

![Process Modeling: выполнение и проверка задачи](images/es2b_process_task_review.png)

<details><summary>Исходный код PlantUML</summary>

```plantuml
@startuml es2b_process_task_review
!include es-common.iuml
title Pinkmine. EventStorming, Process Modeling: выполнение и проверка задачи

ReadModel('rm_my', 'Мои задачи')
UserInterface('ui_mob', 'Моб. приложение:\nкарточка задачи')
Person('p_dev', 'Участник команды')
Command('c_start', 'Взять задачу в работу')
DomainEvent('e_wip', 'Задача взята в работу')
Command('c_attach', 'Прикрепить вложение')
DomainEvent('e_att', 'Вложение прикреплено')
Command('c_review', 'Отправить на проверку')
DomainEvent('e_rev', 'Задача отправлена на проверку')
Policy('pol_rev', 'Когда задача на проверке,\nуведомить менеджера')
Command('c_ntf1', 'Отправить уведомление')
System('s_fcm', 'Firebase Cloud Messaging')
DomainEvent('e_ntf1', 'Уведомление менеджеру доставлено')

ReadModel('rm_rev', 'Задачи на проверке')
Person('p_mgr', 'Менеджер проекта')
Command('c_accept', 'Принять задачу')
DomainEvent('e_ok', 'Задача принята')
Command('c_close', 'Закрыть задачу')
DomainEvent('e_cls', 'Задача закрыта')
Command('c_return', 'Вернуть на доработку')
DomainEvent('e_ret', 'Задача возвращена на доработку')
Policy('pol_ret', 'Когда задача возвращена,\nуведомить исполнителя')
Command('c_ntf2', 'Отправить уведомление')
DomainEvent('e_ntf2', 'Уведомление исполнителю доставлено')

Hotspot('h1', 'Может ли исполнитель закрыть\nзадачу без проверки?\nРешение: нет, закрывает менеджер')
Hotspot('h2', 'Офлайн-смена статуса в мобильном:\nпобеждает последнее изменение\nс сервера, пользователь уведомляется')

rm_my -right-> ui_mob : отображается в
ui_mob -right-> p_dev : используется
p_dev -right-> c_start : выполняет
c_start -right-> e_wip : порождает
p_dev -down-> c_attach : выполняет
c_attach -right-> e_att : порождает
p_dev -down-> c_review : выполняет
c_attach -[hidden]down- c_review
c_review -right-> e_rev : порождает
e_rev -right-> pol_rev : запускает
pol_rev -right-> c_ntf1 : вызывает
c_ntf1 -down-> s_fcm
s_fcm -down-> e_ntf1 : порождает
e_rev -down-> rm_rev : обновляет
rm_rev -down-> p_mgr : используется
p_mgr -right-> c_accept : выполняет
c_accept -right-> e_ok : порождает
e_ok -right-> c_close : далее
c_close -right-> e_cls : порождает
p_mgr -down-> c_return : выполняет
c_return -right-> e_ret : порождает
e_ret -right-> pol_ret : запускает
pol_ret -right-> c_ntf2 : вызывает
c_ntf2 -right-> e_ntf2 : порождает
e_cls -up- h1
e_wip -right- h2
@enduml
```

</details>

## Process Modeling: контроль сроков

![Process Modeling: контроль сроков](images/es2c_process_deadlines.png)

<details><summary>Исходный код PlantUML</summary>

```plantuml
@startuml es2c_process_deadlines
!include es-common.iuml
title Pinkmine. EventStorming, Process Modeling: контроль сроков задач

Timer('t_daily', 'Ежедневно в 09:00')
Policy('pol_check', 'Каждое утро проверять\nсроки открытых задач')
Command('c_check', 'Проверить сроки задач')
System('s_sched', 'Планировщик задач сервера')
DomainEvent('e_exp', 'Срок задачи истёк')
Policy('pol_exp', 'Когда срок истёк, уведомить\nисполнителя и менеджера')
Command('c_ntf', 'Отправить уведомление о просрочке')
System('s_fcm', 'Firebase Cloud Messaging')
System('s_smtp', 'Почтовый сервис (SMTP)')
DomainEvent('e_ntf', 'Уведомление о просрочке отправлено')
ReadModel('rm_over', 'Просроченные задачи\n(фильтр «срок истёк»)')
Person('p_mgr', 'Менеджер проекта')
Command('c_resched', 'Изменить срок выполнения')
DomainEvent('e_resched', 'Срок выполнения изменён')
Command('c_reassign', 'Переназначить исполнителя')
DomainEvent('e_reassign', 'Исполнитель назначен')
Hotspot('h1', 'Кому слать уведомление?\nРешение: исполнителю push,\nменеджеру email-дайджест')

t_daily -right-> pol_check : запускает
pol_check -right-> c_check : вызывает
c_check -right-> s_sched : выполняется
s_sched -right-> e_exp : порождает
e_exp -down-> pol_exp : запускает
pol_exp -left-> c_ntf : вызывает
c_ntf -down-> s_fcm
c_ntf -down-> s_smtp
s_fcm -down-> e_ntf : порождает
s_smtp -down-> e_ntf : порождает
e_exp -down-> rm_over : обновляет
rm_over -down-> p_mgr : используется
p_mgr -right-> c_resched : выполняет
c_resched -right-> e_resched : порождает
p_mgr -down-> c_reassign : выполняет
c_reassign -right-> e_reassign : порождает
e_exp -right- h1
@enduml
```

</details>

## Process Modeling: добавление участника в проект

![Process Modeling: добавление участника в проект](images/es2d_process_invite.png)

<details><summary>Исходный код PlantUML</summary>

```plantuml
@startuml es2d_process_invite
!include es-common.iuml
title Pinkmine. EventStorming, Process Modeling: добавление участника в проект

ReadModel('rm_team', 'Участники проекта и роли')
UserInterface('ui_team', 'Веб: раздел «Команда»')
Person('p_mgr', 'Менеджер проекта')
Command('c_inv', 'Пригласить участника')
DomainEvent('e_inv', 'Участник приглашён')
Policy('pol_inv', 'Когда участник приглашён,\nотправить письмо-приглашение')
Command('c_send', 'Отправить приглашение')
System('s_smtp', 'Почтовый сервис (SMTP)')
DomainEvent('e_sent', 'Приглашение отправлено')
Person('p_new', 'Приглашённый пользователь')
Command('c_reg', 'Зарегистрироваться по ссылке')
DomainEvent('e_reg', 'Пользователь зарегистрирован')
Command('c_acc', 'Принять приглашение')
DomainEvent('e_acc', 'Приглашение принято')
Policy('pol_acc', 'Когда приглашение принято,\nдобавить в проект с ролью\n«Участник команды»')
Command('c_add', 'Добавить участника в проект')
DomainEvent('e_mem', 'Участник добавлен в проект')
ReadModel('rm_team2', 'Участники проекта и роли\n(обновлённая модель)')
Hotspot('h1', 'Email не зарегистрирован?\nРешение: ссылка ведёт на регистрацию,\nприглашение действует 7 дней')

rm_team -right-> ui_team : отображается в
ui_team -right-> p_mgr : используется
p_mgr -right-> c_inv : выполняет
c_inv -right-> e_inv : порождает
e_inv -right- h1
e_inv -down-> pol_inv : запускает
pol_inv -left-> c_send : вызывает
c_send -left-> s_smtp : выполняется
s_smtp -left-> e_sent : порождает
e_sent -down-> p_new : получает письмо
p_new -right-> c_acc : выполняет
c_acc -right-> e_acc : порождает
e_acc -right-> pol_acc : запускает
pol_acc -right-> c_add : вызывает
c_add -right-> e_mem : порождает
e_mem -right-> rm_team2 : обновляет
p_new -down-> c_reg : при отсутствии аккаунта
c_reg -right-> e_reg : порождает
e_reg -up-> c_acc : далее
@enduml
```

</details>

## Software Design: агрегаты

![Software Design: агрегаты](images/es3a_aggregates.png)

<details><summary>Исходный код PlantUML</summary>

```plantuml
@startuml es3a_aggregates
!include es-common.iuml
left to right direction
title Pinkmine. EventStorming, Software Design: агрегаты (команды слева, события справа)

rectangle "Агрегат «Уведомление»" as G5 {
  Command('a5c1', 'Сформировать уведомление')
  Command('a5c2', 'Отправить уведомление')
  Command('a5c3', 'Отметить прочитанным')
  Aggregate('A5', 'Уведомление\n--\nполучатель, тип события,\nтекст, канал, статус')
  DomainEvent('a5e3', 'Уведомление прочитано')
  DomainEvent('a5e2', 'Уведомление отправлено')
  DomainEvent('a5e1', 'Уведомление сформировано')
}

rectangle "Агрегат «Комментарий»" as G4 {
  Command('a4c1', 'Добавить комментарий')
  Command('a4c2', 'Редактировать комментарий')
  Command('a4c3', 'Удалить комментарий')
  Aggregate('A4', 'Комментарий\n--\nзадача, автор,\nтекст, дата')
  DomainEvent('a4e3', 'Комментарий удалён')
  DomainEvent('a4e2', 'Комментарий отредактирован')
  DomainEvent('a4e1', 'Комментарий добавлен')
}

rectangle "Агрегат «Задача»" as G3 {
  Command('a3c1', 'Создать задачу')
  Command('a3c2', 'Назначить исполнителя')
  Command('a3c3', 'Установить срок')
  Command('a3c4', 'Изменить статус')
  Command('a3c5', 'Привязать тег')
  Command('a3c6', 'Прикрепить вложение')
  Command('a3c7', 'Отметить просрочку')
  Aggregate('A3', 'Задача\n--\nназвание, описание, тип,\nстатус, исполнитель, срок,\nтеги, вложения, история')
  DomainEvent('a3e7', 'Срок задачи истёк')
  DomainEvent('a3e6', 'Вложение прикреплено')
  DomainEvent('a3e5', 'Тег привязан к задаче')
  DomainEvent('a3e4', 'Статус задачи изменён')
  DomainEvent('a3e3', 'Срок выполнения установлен')
  DomainEvent('a3e2', 'Исполнитель назначен')
  DomainEvent('a3e1', 'Задача создана')
}

rectangle "Агрегат «Проект»" as G2 {
  Command('a2c1', 'Создать проект')
  Command('a2c2', 'Пригласить участника')
  Command('a2c3', 'Добавить участника')
  Command('a2c4', 'Изменить роль участника')
  Command('a2c5', 'Архивировать проект')
  Aggregate('A2', 'Проект\n--\nназвание, описание,\nвладелец, участники и роли,\nприглашения')
  DomainEvent('a2e5', 'Проект архивирован')
  DomainEvent('a2e4', 'Роль участника изменена')
  DomainEvent('a2e3', 'Участник добавлен в проект')
  DomainEvent('a2e2', 'Участник приглашён')
  DomainEvent('a2e1', 'Проект создан')
}

rectangle "Агрегат «Учётная запись»" as G1 {
  Command('a1c1', 'Зарегистрировать пользователя')
  Command('a1c2', 'Подтвердить email')
  Command('a1c3', 'Войти в систему')
  Command('a1c4', 'Сбросить пароль')
  Aggregate('A1', 'Учётная запись\n--\nemail, пароль (хеш),\nимя, статус')
  DomainEvent('a1e4', 'Пароль сброшен')
  DomainEvent('a1e3', 'Пользователь вошёл в систему')
  DomainEvent('a1e2', 'Email подтверждён')
  DomainEvent('a1e1', 'Пользователь зарегистрирован')
}


a1c1 --> A1
a1c2 --> A1
a1c3 --> A1
a1c4 --> A1
A1 --> a1e1
A1 --> a1e2
A1 --> a1e3
A1 --> a1e4

a2c1 --> A2
a2c2 --> A2
a2c3 --> A2
a2c4 --> A2
a2c5 --> A2
A2 --> a2e1
A2 --> a2e2
A2 --> a2e3
A2 --> a2e4
A2 --> a2e5

a3c1 --> A3
a3c2 --> A3
a3c3 --> A3
a3c4 --> A3
a3c5 --> A3
a3c6 --> A3
a3c7 --> A3
A3 --> a3e1
A3 --> a3e2
A3 --> a3e3
A3 --> a3e4
A3 --> a3e5
A3 --> a3e6
A3 --> a3e7

a4c1 --> A4
a4c2 --> A4
a4c3 --> A4
A4 --> a4e1
A4 --> a4e2
A4 --> a4e3

a5c1 --> A5
a5c2 --> A5
a5c3 --> A5
A5 --> a5e1
A5 --> a5e2
A5 --> a5e3
@enduml
```

</details>

## Software Design: ограниченные контексты

![Software Design: ограниченные контексты](images/es3b_bounded_contexts.png)

<details><summary>Исходный код PlantUML</summary>

```plantuml
@startuml es3b_bounded_contexts
!include es-common.iuml
title Pinkmine. EventStorming, Software Design: ограниченные контексты и интеграционные события

package "Контекст «Идентификация и доступ»\n(Flask Blueprint auth)" as BC1 {
  Aggregate('agg_acc', 'Учётная запись')
}
package "Контекст «Управление проектами»\n(Flask Blueprint projects)" as BC2 {
  Aggregate('agg_proj', 'Проект')
}
package "Контекст «Управление задачами»\n(Flask Blueprint tasks)" as BC3 {
  Aggregate('agg_task', 'Задача')
  Aggregate('agg_com', 'Комментарий')
}
package "Контекст «Уведомления»\n(Flask Blueprint notifications)" as BC4 {
  Aggregate('agg_ntf', 'Уведомление')
}

IntegrationEvent('ie_reg', 'Пользователь зарегистрирован')
IntegrationEvent('ie_inv', 'Участник приглашён')
IntegrationEvent('ie_mem', 'Участник добавлен в проект')
IntegrationEvent('ie_asg', 'Исполнитель назначен')
IntegrationEvent('ie_st', 'Статус задачи изменён')
IntegrationEvent('ie_exp', 'Срок задачи истёк')
IntegrationEvent('ie_com', 'Комментарий добавлен')

Policy('pol_acc', 'Привязать ожидающие\nприглашения к аккаунту')
Policy('pol_members', 'Обновить список допустимых\nисполнителей проекта')
Policy('pol_notify', 'Сформировать и отправить\nуведомление получателям')

System('sys_fcm', 'Firebase Cloud Messaging')
System('sys_smtp', 'Почтовый сервис (SMTP)')

agg_acc -down-> ie_reg : публикует
ie_reg -down-> pol_acc
pol_acc -down-> agg_proj : команда «Добавить участника»
agg_proj -right-> ie_inv : публикует
agg_proj -down-> ie_mem : публикует
ie_mem -down-> pol_members
pol_members -down-> agg_task
agg_task -right-> ie_asg : публикует
agg_task -down-> ie_st : публикует
agg_task -down-> ie_exp : публикует
agg_com -down-> ie_com : публикует
agg_task -right- agg_com
ie_inv -down-> pol_notify
ie_asg -down-> pol_notify
ie_st -down-> pol_notify
ie_exp -down-> pol_notify
ie_com -down-> pol_notify
pol_notify -down-> agg_ntf : команда «Отправить уведомление»
agg_ntf -down-> sys_fcm : push (мобильное приложение)
agg_ntf -down-> sys_smtp : email (веб)
@enduml
```

</details>
