# Спецификация

Диаграммы UML выполнены на языке PlantUML. Исходный код каждой диаграммы приведён под ней. Диаграммы построены по результатам лабораторной работы №2 (таблицы ролей и задач, объектная модель, сценарии персонажей).

## 1. Диаграмма вариантов использования

![Диаграмма вариантов использования](images/use-case.png)

Диаграмма построена по таблице «Проанализировать задачи и роли пользователей» из отчёта ЛР2. Каждая строка таблицы — вариант использования, каждая линия соответствует знаку «+» для роли. Права ролей вложены друг в друга: менеджер проекта получает все действия участника команды, администратор системы получает все действия менеджера. Это показано наследованием ролей. Участнику недоступны создание проекта, добавление участников, назначение исполнителя и типа, установка сроков и добавление тегов. Настройка глобальных прав доступна только администратору.

Уточнённая диаграмма вариантов использования и сценарии приведены на странице [Функциональные требования](Functional-Requirements).


## 2. Диаграмма деятельности: создание и назначение задачи

![Диаграмма деятельности](images/activity.png)

Диаграмма описывает сценарий создания и назначения задачи менеджером проекта («Сценарий 1» тимлида Джесики из ЛР2 и строка «Создать и назначить задачу» в таблице ключевых сценариев). Менеджер открывает дашборд, выбирает «Проекты» и активный проект, нажимает «+» и «Новая задача…», указывает название, тип, срок и исполнителя и нажимает «Создать». Система проверяет обязательные поля. Если всё заполнено, она создаёт задачу со статусом «Новая», показывает карточку в первой колонке Канбан-доски и создаёт уведомление исполнителю, который получает его как участник команды. Если нет, система показывает ошибку у незаполненных полей, и менеджер дополняет данные.


## 3. Диаграмма классов

![Диаграмма классов](images/class.png)

Диаграмма построена по таблицам «Разработать объектную модель» и «Связи между объектами» из ЛР2. Каждый класс — объект объектной модели, атрибуты взяты из колонки «Атрибуты», операции — из колонки «Действия», кратности — из таблицы связей. Диаграмма служит основой для проектирования базы данных и API, а для заинтересованных лиц показывает, какие объекты хранит система и как они связаны.



## 4. Диаграмма вариантов использования (Mermaid)

```mermaid
flowchart LR
  A["Администратор системы"]
  M["Менеджер проекта"]
  U["Участник команды"]
  A -. наследует права .-> M
  M -. наследует права .-> U
  subgraph P["Pinkmine"]
    UC1(["Зарегистрироваться в системе"])
    UC2(["Авторизоваться в приложении"])
    UC5(["Создать новую задачу"])
    UC8(["Вывести активности проекта в виде списка или доски"])
    UC9(["Найти задачу или отфильтровать список"])
    UC10(["Открыть и просмотреть детали задачи"])
    UC11(["Оставить комментарий с уточнением по задаче"])
    UC12(["Изменить статус задачи"])
    UC13(["Получить уведомление о новой задаче"])
    UC14(["Просмотреть вложения к задаче"])
    UC3(["Создать новый проект"])
    UC4(["Добавить участников в команду"])
    UC6(["Назначить исполнителя и определить тип активности"])
    UC7(["Установить сроки выполнения задачи"])
    UC15(["Добавить тег к задаче"])
    UC16(["Настроить глобальные права доступа"])
  end
  U --- UC1
  U --- UC2
  U --- UC5
  U --- UC8
  U --- UC9
  U --- UC10
  U --- UC11
  U --- UC12
  U --- UC13
  U --- UC14
  M --- UC3
  M --- UC4
  M --- UC6
  M --- UC7
  M --- UC15
  A --- UC16
```

Диаграмма повторяет диаграмму из раздела 1 средствами Mermaid и построена по той же таблице «Проанализировать задачи и роли пользователей» из ЛР2. В Mermaid нет отдельного типа диаграммы вариантов использования, поэтому она оформлена как flowchart: роли показаны прямоугольниками, варианты использования — овалами, наследование прав — пунктирными стрелками.

## 5. Диаграмма последовательности (Mermaid)

```mermaid
sequenceDiagram
  actor R as Участник команды (Райан)
  participant M as Мобильное приложение (Android)
  participant S as Сервер (REST API)
  S-->>R: Push-уведомление о назначении задачи
  R->>M: Тап по уведомлению
  M-->>R: Экран карточки задачи
  R->>M: Ознакомиться с описанием и вложениями
  R->>M: Нажать на текущий статус
  M-->>R: Нижняя панель выбора статуса
  R->>M: Выбрать статус "В работе"
  M->>S: Изменить статус задачи
  S-->>M: Новый статус сохранён
  M-->>R: Новый статус отображается в карточке и на доске
```

Диаграмма описывает «Сценарий 2» исполнителя Райана из ЛР2: он получает push-уведомление о назначении задачи, переходит по нему в карточку, нажимает на текущий статус и выбирает в нижней панели статус «В работе». Мобильное приложение отправляет изменение на сервер, после чего новый статус отображается в карточке и на доске. Диаграмма показывает порядок взаимодействия между пользователем, приложением и сервером для разработчиков клиента и API.

## 6. Диаграмма классов (Mermaid)

```mermaid
classDiagram
  class Workspace["Рабочее пространство"] {
    название
    владелец
    создать()
    настроить()
  }
  class Project["Проект"] {
    название
    описание
    создатель
    дата создания
    создать()
    редактировать()
    удалить()
    просмотреть()
  }
  class Task["Задача (активность)"] {
    название
    описание
    срок выполнения
    исполнитель
    тип
    статус
    создать()
    редактировать()
    удалить()
    просмотреть()
    изменить статус()
    назначить исполнителя()
  }
  class User["Пользователь"] {
    логин
    пароль
    имя
    фамилия
    email
    роль
    создать()
    редактировать()
    удалить()
    просмотреть()
  }
  class Role["Роль пользователя"] {
    название
    права
    создать()
    редактировать()
    удалить()
    просмотреть()
  }
  class Status["Статус задачи"] {
    название
    создать()
    редактировать()
    удалить()
    просмотреть()
  }
  class Type["Тип задачи"] {
    название
    создать()
    редактировать()
    удалить()
    просмотреть()
  }
  class Comment["Комментарий"] {
    текст
    автор
    дата
    добавить()
    редактировать()
    удалить()
    просмотреть()
  }
  class Kanban["Канбан-доска"] {
    колонки (статусы)
    привязка к проекту
    просмотреть()
    переместить задачу()
  }
  class Search["Поиск задач"] {
    текстовое поле
    искать()
    очистить()
  }
  class Filter["Фильтр задач"] {
    статус
    тип
    срок
    выбрать()
    очистить()
  }
  class Attachment["Вложение"] {
    имя файла
    тип
    размер
    автор
    загрузить()
    удалить()
    скачать()
  }
  class Notification["Уведомление"] {
    текст
    дата
    тип события
    прочитать()
    перейти по ссылке()
  }
  class Tag["Тег"] {
    название
    цвет
    создать()
    привязать()
    удалить()
  }
  class History["История изменений"] {
    поле
    старое и новое значение
    автор
    дата
    просмотреть()
  }
  Workspace "1" -- "N" Project : содержит
  Project "1" -- "N" Task : содержит
  Project "1" -- "1" Kanban : отображается на
  Project "N" -- "N" User : включает участников
  User "N" -- "1" Role : имеет
  Task "N" -- "1" Status : имеет
  Task "N" -- "1" Type : имеет
  Task "N" -- "1" User : назначена исполнителю
  Task "N" -- "1" User : создана автором
  Task "N" -- "N" Tag : помечена
  Task "1" -- "N" Comment : содержит
  Task "1" -- "N" Attachment : содержит
  Task "1" -- "N" History : содержит
  Comment "N" -- "1" User : создан автором
  Attachment "N" -- "1" User : создано автором
  Notification "N" -- "1" User : адресовано получателю
  Notification "N" -- "1" Task : ссылается на
  Search "1" -- "N" Task : работает над множеством
  Filter "1" -- "N" Task : работает над множеством
```

Диаграмма повторяет диаграмму классов из раздела 3 средствами Mermaid. Она построена по таблицам «Разработать объектную модель» и «Связи между объектами» из ЛР2: классы, атрибуты, операции и кратности связей соответствуют этим таблицам.

## 7. Диаграммы деятельности

### 7.1. Выполнение и проверка задачи

![Выполнение и проверка задачи](images/act_task_review.png)

Диаграмма описывает основной цикл работы над задачей по срезам S9–S12 и S17 Event Modeling и истории US-8. Дорожки показывают, кто выполняет каждое действие. Видно, что перевод в «Готова» и «Закрыта» делает только менеджер (правило H2), а исполнитель отправляет работу на проверку. Цикл «проверка → доработка» повторяется, пока менеджер не примет результат. Каждый возврат сопровождается комментарием. Диаграмма помогает разработчикам реализовать допустимые переходы статусов, а тестировщикам — составить тест-кейсы.

```plantuml
@startuml act_task_review
title Pinkmine. Выполнение и проверка задачи
|Участник команды|
start
:Открыть задачу из «Мои задачи»;
:Выбрать статус «В работе»;
|Система|
:Сохранить статус «В работе»\nи запись в истории;
repeat
  |Участник команды|
  :Выполнить работу;
  :Добавить комментарий\nи вложения (по необходимости);
  :Выбрать статус «На проверке»;
  |Система|
  :Сохранить статус «На проверке»;
  :Уведомить менеджера проекта;
  |Менеджер проекта|
  :Открыть карточку задачи;
  :Проверить результат;
backward:Вернуть на доработку\nс комментарием;
repeat while (Нужна доработка?) is (да) not (нет)
|Менеджер проекта|
:Нажать «Принять»;
|Система|
:Сохранить статус «Готова»;
|Менеджер проекта|
:Нажать «Закрыть»;
|Система|
:Сохранить статус «Закрыта»;
:Уведомить исполнителя\nо закрытии задачи;
stop
@enduml
```

```mermaid
flowchart TD
  S((Старт)) --> A1["Участник: открыть задачу из «Мои задачи»"]
  A1 --> A2["Участник: выбрать статус «В работе»"]
  A2 --> B1["Система: сохранить «В работе» и запись в истории"]
  B1 --> A3["Участник: выполнить работу, добавить комментарий и вложения"]
  A3 --> A4["Участник: выбрать статус «На проверке»"]
  A4 --> B2["Система: сохранить «На проверке», уведомить менеджера"]
  B2 --> C1["Менеджер: проверить результат"]
  C1 --> D{"Нужна доработка?"}
  D -- да --> C2["Менеджер: вернуть на доработку с комментарием"]
  C2 --> B3["Система: статус «В работе», уведомить исполнителя"]
  B3 --> A3
  D -- нет --> C3["Менеджер: «Принять»"]
  C3 --> B4["Система: статус «Готова»"]
  B4 --> C4["Менеджер: «Закрыть»"]
  C4 --> B5["Система: статус «Закрыта», уведомить исполнителя"]
  B5 --> E((Конец))
```

### 7.2. Добавление участника и приглашение по email

![Добавление участника и приглашение по email](images/act_invite.png)

Диаграмма объединяет US-3 (добавление зарегистрированного пользователя) и US-9 (приглашение по email) и соответствует срезам S3–S5 Event Modeling и решению противоречия H1. Сначала система проверяет, не состоит ли человек в проекте. Затем выбирает одну из двух ветвей: прямое добавление или приглашение со ссылкой, которая действует 7 дней. Диаграмма показывает, где нужны проверки на сервере и какие сообщения об ошибках увидит пользователь.

```plantuml
@startuml act_invite
title Pinkmine. Добавление участника и приглашение по email
|Менеджер проекта|
start
:Открыть раздел «Команда»;
:Нажать «Добавить участника…»;
:Ввести email и выбрать роль;
|Система|
if (Пользователь уже в проекте?) then (да)
  :Показать «Пользователь уже\nсостоит в проекте»;
  stop
else (нет)
endif
if (Email зарегистрирован?) then (да)
  :Добавить участника\nв проект с ролью;
  :Уведомить пользователя\nо добавлении;
else (нет)
  :Создать приглашение\n(действует 7 дней);
  :Отправить письмо\nсо ссылкой (SMTP);
  |Приглашённый пользователь|
  :Перейти по ссылке из письма;
  |Система|
  if (Приглашение действует?) then (да)
    |Приглашённый пользователь|
    :Зарегистрироваться\n(email уже заполнен);
    |Система|
    :Привязать приглашение\nк учётной записи;
    :Добавить участника\nв проект с ролью;
  else (нет)
    :Показать «Приглашение\nнедействительно»;
    stop
  endif
endif
|Менеджер проекта|
:Видеть участника в списке команды;
stop
@enduml
```

```mermaid
flowchart TD
  S((Старт)) --> M1["Менеджер: «Команда» → «Добавить участника…»"]
  M1 --> M2["Менеджер: ввести email и роль"]
  M2 --> D1{"Уже в проекте?"}
  D1 -- да --> E1["Система: «Пользователь уже состоит в проекте»"] --> X1((Конец))
  D1 -- нет --> D2{"Email зарегистрирован?"}
  D2 -- да --> S1["Система: добавить участника с ролью, уведомить"]
  D2 -- нет --> S2["Система: создать приглашение на 7 дней, отправить письмо (SMTP)"]
  S2 --> P1["Приглашённый: перейти по ссылке"]
  P1 --> D3{"Приглашение действует?"}
  D3 -- нет --> E2["Система: «Приглашение недействительно»"] --> X2((Конец))
  D3 -- да --> P2["Приглашённый: зарегистрироваться"]
  P2 --> S3["Система: привязать приглашение, добавить участника с ролью"]
  S1 --> M3["Менеджер: видит участника в списке команды"]
  S3 --> M3
  M3 --> X3((Конец))
```

## 8. Диаграммы классов и объектов

### 8.1. Доменная модель (уточнённая)

![Доменная модель (уточнённая)](images/cls_domain.png)

Модель уточняет диаграмму классов из §3 по агрегатам Event Storming. Появились класс «Участник проекта» с ролью внутри проекта, «Приглашение» (H1), признак архива у проекта (H4), вычисляемый признак просрочки (`/просрочена`: срок прошёл, а статус не «Готова» и не «Закрыта») и версия у задачи (версия нужна для разрешения офлайн-конфликтов, H3). Статусы и типы вынесены в перечисления, поэтому переходы проверяются в одном месте. Исполнитель ссылается на участника проекта, а не на пользователя напрямую. Так модель сама обеспечивает правило «исполнитель — только участник проекта». Классы-помощники «Поиск», «Фильтр» и «Канбан-доска» из §3 отнесены к представлению и в доменную модель не входят.

```plantuml
@startuml cls_domain
title Pinkmine. Доменная модель (уточнённая)
skinparam classAttributeIconSize 0
hide empty methods

enum "Статус задачи" as TaskStatus {
  НОВАЯ
  В_РАБОТЕ
  НА_ПРОВЕРКЕ
  ОТЛОЖЕНА
  ГОТОВА
  ЗАКРЫТА
}
enum "Тип задачи" as TaskType {
  ЗАДАЧА
  ОШИБКА
  УЛУЧШЕНИЕ
  ИДЕЯ
  ВСТРЕЧА
}
enum "Роль в проекте" as ProjectRole {
  МЕНЕДЖЕР
  УЧАСТНИК
}

class "Пользователь" as User {
  логин : строка
  email : строка
  имя : строка
  фамилия : строка
  email подтверждён : булево
  глобальная роль : строка
}
class "Рабочее пространство" as Workspace {
  название : строка
}
class "Проект" as Project {
  название : строка
  описание : текст
  дата создания : дата
  в архиве : булево
  архивировать()
  восстановить()
}
class "Участник проекта" as Member {
  роль : ProjectRole
  дата добавления : дата
}
class "Приглашение" as Invitation {
  email : строка
  роль : ProjectRole
  токен : строка
  действует до : дата-время
  принять(пользователь)
  отозвать()
}
class "Задача" as Task {
  название : строка
  описание : текст
  статус : TaskStatus
  тип : TaskType
  срок : дата
  /просрочена : булево
  версия : целое
  изменить статус(новый, автор)
  назначить(участник)
  перенести срок(дата)
}
class "Тег" as Tag {
  название : строка
  цвет : строка
}
class "Комментарий" as Comment {
  текст : текст
  дата : дата-время
  изменён : булево
}
class "Вложение" as Attachment {
  имя файла : строка
  размер : целое
  путь : строка
}
class "Запись истории" as History {
  поле : строка
  старое значение : строка
  новое значение : строка
  дата : дата-время
}
class "Уведомление" as Notification {
  тип события : строка
  текст : строка
  канал : push / email / веб
  прочитано : булево
  отметить прочитанным()
}

Workspace "1" *-- "0..*" Project
Project "1" *-- "1..*" Member
Member "0..*" --> "1" User
Project "1" *-- "0..*" Invitation
Invitation "0..*" --> "1" User : пригласил
Project "1" *-- "0..*" Task
Task "0..*" --> "0..1" Member : исполнитель
Task "0..*" --> "1" User : автор
Task "0..*" -- "0..*" Tag
Task "1" *-- "0..*" Comment
Task "1" *-- "0..*" Attachment
Task "1" *-- "0..*" History
Comment "0..*" --> "1" User : автор
Attachment "0..*" --> "1" User : автор
History "0..*" --> "1" User : автор
Notification "0..*" --> "1" User : получатель
Notification "0..*" --> "0..1" Task : ссылается
Task ..> TaskStatus
Task ..> TaskType
Member ..> ProjectRole
@enduml
```

```mermaid
classDiagram
  direction LR
  class TaskStatus["Статус задачи"] {
    <<enumeration>>
    НОВАЯ
    В_РАБОТЕ
    НА_ПРОВЕРКЕ
    ОТЛОЖЕНА
    ГОТОВА
    ЗАКРЫТА
  }
  class TaskType["Тип задачи"] {
    <<enumeration>>
    ЗАДАЧА
    ОШИБКА
    УЛУЧШЕНИЕ
    ИДЕЯ
    ВСТРЕЧА
  }
  class User["Пользователь"] {
    логин
    email
    имя
    фамилия
    email подтверждён
    глобальная роль
  }
  class Workspace["Рабочее пространство"] {
    название
  }
  class Project["Проект"] {
    название
    описание
    в архиве
    архивировать()
    восстановить()
  }
  class Member["Участник проекта"] {
    роль
    дата добавления
  }
  class Invitation["Приглашение"] {
    email
    роль
    токен
    действует до
    принять()
    отозвать()
  }
  class Task["Задача"] {
    название
    описание
    статус
    тип
    срок
    /просрочена
    версия
    изменить статус()
    назначить()
    перенести срок()
  }
  class Tag["Тег"]
  class Comment["Комментарий"]
  class Attachment["Вложение"]
  class History["Запись истории"]
  class Notification["Уведомление"] {
    тип события
    текст
    канал
    прочитано
  }
  Workspace "1" *-- "0..*" Project
  Project "1" *-- "1..*" Member
  Member "0..*" --> "1" User
  Project "1" *-- "0..*" Invitation
  Project "1" *-- "0..*" Task
  Task "0..*" --> "0..1" Member : исполнитель
  Task "0..*" --> "1" User : автор
  Task "0..*" -- "0..*" Tag
  Task "1" *-- "0..*" Comment
  Task "1" *-- "0..*" Attachment
  Task "1" *-- "0..*" History
  Notification "0..*" --> "1" User : получатель
  Notification "0..*" --> "0..1" Task
  Task ..> TaskStatus
  Task ..> TaskType
```

### 8.2. Модель ролей и прав доступа

![Модель ролей и прав доступа](images/cls_rbac.png)

Диаграмма раскрывает US-7 и таблицу ролей ЛР2. Роль действует на двух уровнях. Глобальная роль пользователя (как в объектной модели ЛР2: «Пользователь имеет роль») определяет системные права: создание проектов и настройку прав, которая доступна только администратору. Роль в проекте (менеджер, участник) назначается при добавлении в команду через `ProjectMember` (US-3). Набор прав каждой роли задаётся таблицей-связкой `RolePermission`, и только администратор меняет его в разделе «Роли и права». Все Blueprint сервера проверяют права через единый `PermissionService.require()`, поэтому изменение прав администратором применяется при следующем запросе пользователя (критерий US-7.3).

```plantuml
@startuml cls_rbac
title Pinkmine. Роли и права доступа
skinparam classAttributeIconSize 0

class User {
  id : int
  email : str
  role_id : int
}
class Role {
  id : int
  code : str
  name : str
}
class Permission {
  id : int
  code : str
  description : str
}
class RolePermission {
  role_id : int
  permission_id : int
}
class ProjectMember {
  project_id : int
  user_id : int
  role_id : int
}
class PermissionService {
  +has_permission(user : User, project_id : int, code : str) : bool
  +require(user : User, project_id : int, code : str) : void
  +update_role_permissions(admin : User, role_id : int, codes : list[str]) : void
}
note right of Permission
  Примеры кодов:
  project.create, project.archive,
  member.add, member.invite,
  task.create, task.assign,
  task.set_deadline, task.close,
  task.change_status, comment.add,
  admin.roles.manage
end note

Role "1" -- "0..*" RolePermission
Permission "1" -- "0..*" RolePermission
Role "1" -- "0..*" User : глобальная роль
User "1" -- "0..*" ProjectMember
Role "1" -- "0..*" ProjectMember : роль в проекте
PermissionService ..> ProjectMember : читает
PermissionService ..> RolePermission : читает
PermissionService ..> User : читает глобальную роль
@enduml
```

```mermaid
classDiagram
  class User {
    id: int
    email: str
    role_id: int
  }
  class Role {
    id: int
    code: str
    name: str
  }
  class Permission {
    id: int
    code: str
    description: str
  }
  class RolePermission {
    role_id: int
    permission_id: int
  }
  class ProjectMember {
    project_id: int
    user_id: int
    role_id: int
  }
  class PermissionService {
    +has_permission(user, project_id, code) bool
    +require(user, project_id, code)
    +update_role_permissions(admin, role_id, codes)
  }
  Role "1" -- "0..*" RolePermission
  Permission "1" -- "0..*" RolePermission
  Role "1" -- "0..*" User : глобальная роль
  User "1" -- "0..*" ProjectMember
  Role "1" -- "0..*" ProjectMember : роль в проекте
  PermissionService ..> ProjectMember : читает
  PermissionService ..> RolePermission : читает
  PermissionService ..> User : читает глобальную роль
```

### 8.3. Классы сервера (Flask)

![Классы сервера (Flask)](images/cls_backend.png)

Диаграмма показывает слоистую структуру сервера на примере контекста «Управление задачами»: Blueprint принимает HTTP-запрос, сервис выполняет бизнес-правила, репозиторий работает с БД. Сервисы публикуют доменные события из Event Storming («Исполнитель назначен», «Статус задачи изменён», «Срок задачи истёк») во внутреннюю шину. `NotificationService` подписан на них и отправляет уведомления через интерфейсы шлюзов. Поэтому FCM и SMTP подменяются заглушками в тестах. Конфликт версий и нехватка прав превращаются в ответы 409 и 403.

```plantuml
@startuml cls_backend
title Pinkmine. Классы сервера (Flask, слой задач)
skinparam classAttributeIconSize 0

package "api (Blueprints)" {
  class TasksBlueprint <<Blueprint>> {
    +create_task(project_id)
    +get_task(task_id)
    +list_tasks(project_id, filters)
    +patch_status(task_id)
    +patch_assignee(task_id)
    +patch_deadline(task_id)
    +add_comment(task_id)
  }
}
package "services" {
  class TaskService {
    +create(author, project_id, data) : Task
    +change_status(user, task_id, status, version) : Task
    +assign(user, task_id, member_id) : Task
    +reschedule(user, task_id, due_date) : Task
    +mark_overdue(today) : list[Task]
  }
  class NotificationService {
    +notify(event : DomainEvent) : void
    +send_overdue_digest(project_id) : void
  }
  class PermissionService
  class DomainEvent {
    name : str
    payload : dict
    occurred_at : datetime
  }
  class EventBus {
    +publish(event : DomainEvent)
    +subscribe(name : str, handler)
  }
}
package "repositories" {
  class TaskRepository {
    +get(task_id) : Task
    +find(project_id, filters) : list[Task]
    +find_overdue(today) : list[Task]
    +save(task : Task)
  }
  class NotificationRepository {
    +save(n : Notification)
    +unread_for(user_id) : list[Notification]
  }
}
package "integrations" {
  interface PushGateway {
    +send(device_token, title, body, data)
  }
  interface MailGateway {
    +send(to, subject, html)
  }
  class FcmPushGateway
  class SmtpMailGateway
}
class DeadlineScheduler <<фоновая задача>> {
  +run_daily() : void
}
class StatusConflictError <<exception>>
class AccessDeniedError <<exception>>

TasksBlueprint --> TaskService
TasksBlueprint --> PermissionService
TaskService --> TaskRepository
TaskService --> PermissionService
TaskService --> EventBus : публикует события
TaskService ..> StatusConflictError : 409
PermissionService ..> AccessDeniedError : 403
EventBus --> NotificationService : подписчик
NotificationService --> NotificationRepository
NotificationService --> PushGateway
NotificationService --> MailGateway
FcmPushGateway ..|> PushGateway
SmtpMailGateway ..|> MailGateway
DeadlineScheduler --> TaskService
DeadlineScheduler --> NotificationService
@enduml
```

```mermaid
classDiagram
  class TasksBlueprint {
    <<Blueprint>>
    +create_task(project_id)
    +list_tasks(project_id, filters)
    +patch_status(task_id)
    +patch_assignee(task_id)
    +patch_deadline(task_id)
    +add_comment(task_id)
  }
  class TaskService {
    +create(author, project_id, data) Task
    +change_status(user, task_id, status, version) Task
    +assign(user, task_id, member_id) Task
    +reschedule(user, task_id, due_date) Task
    +mark_overdue(today) list
  }
  class NotificationService {
    +notify(event)
    +send_overdue_digest(project_id)
  }
  class PermissionService
  class EventBus {
    +publish(event)
    +subscribe(name, handler)
  }
  class TaskRepository {
    +get(task_id) Task
    +find(project_id, filters) list
    +find_overdue(today) list
    +save(task)
  }
  class NotificationRepository
  class PushGateway {
    <<interface>>
    +send(device_token, title, body, data)
  }
  class MailGateway {
    <<interface>>
    +send(to, subject, html)
  }
  class FcmPushGateway
  class SmtpMailGateway
  class DeadlineScheduler {
    <<фоновая задача>>
    +run_daily()
  }
  TasksBlueprint --> TaskService
  TasksBlueprint --> PermissionService
  TaskService --> TaskRepository
  TaskService --> PermissionService
  TaskService --> EventBus : публикует события
  EventBus --> NotificationService : подписчик
  NotificationService --> NotificationRepository
  NotificationService --> PushGateway
  NotificationService --> MailGateway
  FcmPushGateway ..|> PushGateway
  SmtpMailGateway ..|> MailGateway
  DeadlineScheduler --> TaskService
  DeadlineScheduler --> NotificationService
```

### 8.4. Классы мобильного приложения (Flutter)

![Классы мобильного приложения (Flutter)](images/cls_mobile.png)

Диаграмма показывает модуль задач Android-приложения: экраны, контроллер состояния, модели и слой данных. Офлайн-режим (US-12, H3) реализован через `LocalCache` и `SyncQueue`: изменение статуса без сети записывается как `PendingChange` с исходной версией задачи и отправляется при появлении связи. Конфликт определяет сервер. `PushHandler` регистрирует FCM-токен устройства и по касанию уведомления открывает карточку задачи, а не список (критерий US-6.3). `StatusBottomSheet` реализует смену статуса в два действия (US-4.2).

```plantuml
@startuml cls_mobile
title Pinkmine. Классы мобильного приложения (Flutter, модуль задач)
skinparam classAttributeIconSize 0

package "presentation" {
  class MyTasksScreen <<StatelessWidget>>
  class TaskCardScreen <<StatelessWidget>>
  class StatusBottomSheet <<Widget>>
  class TaskListController <<ChangeNotifier>> {
    tasks : List<TaskModel>
    filters : TaskFilters
    isOffline : bool
    +load()
    +applyFilters(f : TaskFilters)
    +changeStatus(taskId, status)
  }
}
package "domain" {
  class TaskModel {
    id : int
    title : String
    status : TaskStatus
    type : TaskType
    dueDate : DateTime?
    isOverdue : bool
    version : int
    pendingSync : bool
  }
  class TaskFilters {
    statuses : Set<TaskStatus>
    types : Set<TaskType>
    assigneeId : int?
    onlyOverdue : bool
  }
}
package "data" {
  class TaskRepository {
    +getMyTasks() : Future<List<TaskModel>>
    +changeStatus(taskId, status) : Future<void>
  }
  class ApiClient {
    baseUrl : String
    +get(path)
    +patch(path, body)
  }
  class LocalCache <<локальная БД>> {
    +saveTasks(list)
    +readTasks() : List<TaskModel>
  }
  class SyncQueue <<локальная БД>> {
    +enqueue(change : PendingChange)
    +flush() : Future<SyncResult>
  }
  class PendingChange {
    taskId : int
    status : TaskStatus
    baseVersion : int
    createdAt : DateTime
  }
  class ConnectivityMonitor {
    +onStatusChanged : Stream<bool>
  }
}
package "push" {
  class PushHandler {
    +registerToken()
    +onMessageOpened(data)
  }
}

MyTasksScreen --> TaskListController
TaskCardScreen --> TaskListController
TaskCardScreen --> StatusBottomSheet
TaskListController --> TaskRepository
TaskListController o-- "0..*" TaskModel
TaskListController --> TaskFilters
TaskRepository --> ApiClient
TaskRepository --> LocalCache
TaskRepository --> SyncQueue
TaskRepository --> ConnectivityMonitor
SyncQueue o-- "0..*" PendingChange
SyncQueue --> ApiClient
PushHandler --> ApiClient : POST /api/devices
PushHandler ..> TaskCardScreen : открывает
@enduml
```

```mermaid
classDiagram
  class MyTasksScreen {
    <<StatelessWidget>>
  }
  class TaskCardScreen {
    <<StatelessWidget>>
  }
  class StatusBottomSheet {
    <<Widget>>
  }
  class TaskListController {
    <<ChangeNotifier>>
    tasks
    filters
    isOffline
    +load()
    +applyFilters(f)
    +changeStatus(taskId, status)
  }
  class TaskModel {
    id
    title
    status
    type
    dueDate
    isOverdue
    version
    pendingSync
  }
  class TaskFilters
  class TaskRepository {
    +getMyTasks()
    +changeStatus(taskId, status)
  }
  class ApiClient
  class LocalCache {
    <<локальная БД>>
  }
  class SyncQueue {
    <<локальная БД>>
    +enqueue(change)
    +flush()
  }
  class PendingChange {
    taskId
    status
    baseVersion
    createdAt
  }
  class ConnectivityMonitor
  class PushHandler {
    +registerToken()
    +onMessageOpened(data)
  }
  MyTasksScreen --> TaskListController
  TaskCardScreen --> TaskListController
  TaskCardScreen --> StatusBottomSheet
  TaskListController --> TaskRepository
  TaskListController o-- TaskModel
  TaskListController --> TaskFilters
  TaskRepository --> ApiClient
  TaskRepository --> LocalCache
  TaskRepository --> SyncQueue
  TaskRepository --> ConnectivityMonitor
  SyncQueue o-- PendingChange
  SyncQueue --> ApiClient
  PushHandler --> ApiClient : POST /api/devices
  PushHandler ..> TaskCardScreen : открывает
```

### 8.5. Объектная диаграмма: проект в момент проверки задачи

![Объектная диаграмма: проект в момент проверки задачи](images/obj_project_review.png)

Объектная диаграмма — снимок системы в момент, когда исполнитель Райан (персонаж ЛР2) отправил задачу «Экран входа» на проверку тимлиду Джесике. Видно, что исполнитель задачи — участник проекта `m2`, а не просто пользователь. Смена статуса оставила запись истории `h4` и увеличила версию задачи до 4. Менеджеру создано непрочитанное уведомление. Ожидающее приглашение `inv` показывает состояние до принятия (US-9). Диаграмма пригодится как пример тестовых данных для разработки и демонстрации. В Mermaid нет объектных диаграмм, поэтому объекты показаны через `classDiagram` с подписью `имя : Класс`.

```plantuml
@startuml obj_project_review
title Pinkmine. Снимок состояния: задача отправлена на проверку
skinparam objectAttributeIconSize 0

object "ws : Рабочее пространство" as ws {
  название = "Студия Pink"
}
object "prj : Проект" as prj {
  название = "Pinkmine Mobile"
  в архиве = false
}
object "jessica : Пользователь" as jessica {
  имя = "Джесика"
  email = "jessica@pink.dev"
  глобальная роль = "manager"
}
object "ryan : Пользователь" as ryan {
  имя = "Райан"
  email = "ryan@pink.dev"
}
object "m1 : Участник проекта" as m1 {
  роль = МЕНЕДЖЕР
}
object "m2 : Участник проекта" as m2 {
  роль = УЧАСТНИК
}
object "inv : Приглашение" as inv {
  email = "anna@pink.dev"
  роль = УЧАСТНИК
  действует до = 21.10.2026
}
object "t1 : Задача" as t1 {
  название = "Экран входа"
  статус = НА_ПРОВЕРКЕ
  тип = ЗАДАЧА
  срок = 16.10.2026
  просрочена = false
  версия = 4
}
object "c1 : Комментарий" as c1 {
  текст = "Готово, проверь валидацию email"
}
object "h4 : Запись истории" as h4 {
  поле = "статус"
  старое = В_РАБОТЕ
  новое = НА_ПРОВЕРКЕ
}
object "n1 : Уведомление" as n1 {
  тип события = "Задача на проверке"
  канал = веб
  прочитано = false
}

ws *-- prj
prj *-- m1
prj *-- m2
prj *-- inv
m1 --> jessica
m2 --> ryan
inv --> jessica : пригласил
prj *-- t1
t1 --> m2 : исполнитель
t1 --> jessica : автор
t1 *-- c1
c1 --> ryan : автор
t1 *-- h4
h4 --> ryan : автор
n1 --> jessica : получатель
n1 --> t1
@enduml
```

```mermaid
classDiagram
  class ws["ws : Рабочее пространство"] {
    название = Студия Pink
  }
  class prj["prj : Проект"] {
    название = Pinkmine Mobile
    в архиве = false
  }
  class jessica["jessica : Пользователь"] {
    имя = Джесика
    email = jessica@pink.dev
  }
  class ryan["ryan : Пользователь"] {
    имя = Райан
    email = ryan@pink.dev
  }
  class m1["m1 : Участник проекта"] {
    роль = МЕНЕДЖЕР
  }
  class m2["m2 : Участник проекта"] {
    роль = УЧАСТНИК
  }
  class inv["inv : Приглашение"] {
    email = anna@pink.dev
    действует до = 21.10.2026
  }
  class t1["t1 : Задача"] {
    название = Экран входа
    статус = НА_ПРОВЕРКЕ
    срок = 16.10.2026
    версия = 4
  }
  class c1["c1 : Комментарий"] {
    текст = Готово, проверь валидацию email
  }
  class h4["h4 : Запись истории"] {
    поле = статус
    старое = В_РАБОТЕ
    новое = НА_ПРОВЕРКЕ
  }
  class n1["n1 : Уведомление"] {
    тип события = Задача на проверке
    прочитано = false
  }
  ws *-- prj
  prj *-- m1
  prj *-- m2
  prj *-- inv
  m1 --> jessica
  m2 --> ryan
  inv --> jessica : пригласил
  prj *-- t1
  t1 --> m2 : исполнитель
  t1 --> jessica : автор
  t1 *-- c1
  c1 --> ryan : автор
  t1 *-- h4
  n1 --> jessica : получатель
  n1 --> t1
```

## 9. Диаграммы последовательности

### 9.1. Регистрация и вход

![Регистрация и вход](images/seq_auth.png)

Сценарий US-1 и среза S1: регистрация с проверкой уникальности email, хранением только хеша пароля и письмом подтверждения, затем вход с выдачей токена. Ошибки возвращаются с кодом и полем, поэтому клиент показывает сообщение у конкретного поля формы (критерий US-1.1). Диаграмма задаёт контракт для Blueprint `auth` и клиентских форм.

```plantuml
@startuml seq_auth
title Pinkmine. Регистрация и вход
autonumber
actor "Новый пользователь" as U
participant "Клиент\n(веб / Android)" as C
participant "auth\n(Blueprint)" as API
participant "AuthService" as S
database "PostgreSQL" as DB
participant "SMTP" as SMTP

U -> C : Заполнить форму регистрации
C -> API : POST /api/auth/register\n{login, name, surname, email, password}
API -> S : register(data)
S -> DB : SELECT users WHERE email = ?
alt email занят
  DB --> S : найден
  S --> API : EmailTakenError
  API --> C : 409 {field: "email"}
  C --> U : «Email уже используется»
else email свободен
  S -> S : хешировать пароль
  S -> DB : INSERT users
  S -> SMTP : письмо подтверждения email
  S --> API : User
  API --> C : 201 Created
  C --> U : экран входа
end

U -> C : Ввести логин и пароль
C -> API : POST /api/auth/login
API -> S : authenticate(login, password)
S -> DB : SELECT users WHERE login = ?
alt данные верны
  S --> API : токен доступа
  API --> C : 200 {token}
  C -> C : сохранить токен
  C --> U : список проектов
else неверные данные
  API --> C : 401
  C --> U : «Неверный логин или пароль»
end
@enduml
```

```mermaid
sequenceDiagram
  autonumber
  actor U as Новый пользователь
  participant C as Клиент (веб / Android)
  participant API as auth (Blueprint)
  participant S as AuthService
  participant DB as PostgreSQL
  participant SMTP as SMTP
  U->>C: Заполнить форму регистрации
  C->>API: POST /api/auth/register
  API->>S: register(data)
  S->>DB: SELECT users WHERE email = ?
  alt email занят
    S-->>API: EmailTakenError
    API-->>C: 409 {field: "email"}
    C-->>U: «Email уже используется»
  else email свободен
    S->>S: хешировать пароль
    S->>DB: INSERT users
    S->>SMTP: письмо подтверждения email
    API-->>C: 201 Created
    C-->>U: экран входа
  end
  U->>C: Ввести логин и пароль
  C->>API: POST /api/auth/login
  API->>S: authenticate(login, password)
  S->>DB: SELECT users WHERE login = ?
  alt данные верны
    API-->>C: 200 {token}
    C-->>U: список проектов
  else неверные данные
    API-->>C: 401
    C-->>U: «Неверный логин или пароль»
  end
```

### 9.2. Создание задачи, назначение исполнителя и push-уведомление

![Создание задачи и уведомление исполнителя](images/seq_create_assign.png)

Диаграмма связывает US-2 и US-6, срезы S6–S8 и диаграмму деятельности §2. Права проверяются до бизнес-логики. Валидация исполнителя («только участник проекта») выполняется в сервисе. Уведомление отправляется асинхронно через шину событий, поэтому менеджер получает ответ, не дожидаясь FCM. Касание push открывает карточку задачи (критерий US-6.3).

```plantuml
@startuml seq_create_assign
title Pinkmine. Создание задачи и уведомление исполнителя
autonumber
actor "Менеджер проекта" as M
participant "Веб-клиент" as W
participant "tasks\n(Blueprint)" as API
participant "PermissionService" as P
participant "TaskService" as TS
database "PostgreSQL" as DB
participant "EventBus" as BUS
participant "NotificationService" as NS
participant "FCM" as FCM
participant "Android-приложение" as A
actor "Участник команды" as R

M -> W : «+» → «Новая задача…», заполнить форму
W -> API : POST /api/projects/{id}/tasks\n{title, description, type, due_date, assignee_id}
API -> P : require(user, project, "task.create")
API -> TS : create(author, project_id, data)
TS -> TS : проверить название, срок,\nисполнитель ∈ участники
alt данные некорректны
  TS --> API : ValidationError
  API --> W : 422 {errors}
  W --> M : ошибки у полей
else корректны
  TS -> DB : INSERT tasks (status = 'new'), INSERT task_history
  TS -> BUS : publish(«Задача создана»)
  TS -> BUS : publish(«Исполнитель назначен»)
  TS --> API : Task
  API --> W : 201 {task}
  W --> M : карточка в колонке «Новая»
  BUS -> NS : «Исполнитель назначен»
  NS -> DB : INSERT notifications (получатель = исполнитель)
  NS -> DB : SELECT device_tokens исполнителя
  NS -> FCM : send(token, «Новая задача», task_id)
  FCM -> A : push-уведомление
  A --> R : «Вам назначена задача «…» в проекте «…»»
  R -> A : касание уведомления
  A -> API : GET /api/tasks/{id}
  API --> A : 200 {task}
  A --> R : карточка задачи
end
@enduml
```

```mermaid
sequenceDiagram
  autonumber
  actor M as Менеджер проекта
  participant W as Веб-клиент
  participant API as tasks (Blueprint)
  participant TS as TaskService
  participant DB as PostgreSQL
  participant NS as NotificationService
  participant FCM as FCM
  participant A as Android-приложение
  actor R as Участник команды
  M->>W: «Новая задача…», заполнить форму
  W->>API: POST /api/projects/{id}/tasks
  API->>TS: create(author, project_id, data)
  alt данные некорректны
    TS-->>API: ValidationError
    API-->>W: 422 {errors}
    W-->>M: ошибки у полей
  else корректны
    TS->>DB: INSERT tasks, INSERT task_history
    API-->>W: 201 {task}
    W-->>M: карточка в колонке «Новая»
    TS-)NS: событие «Исполнитель назначен»
    NS->>DB: INSERT notifications
    NS->>FCM: send(token, «Новая задача», task_id)
    FCM-)A: push-уведомление
    A-->>R: «Вам назначена задача»
    R->>A: касание уведомления
    A->>API: GET /api/tasks/{id}
    API-->>A: 200 {task}
    A-->>R: карточка задачи
  end
```

### 9.3. Смена статуса в мобильном приложении (онлайн и офлайн)

![Смена статуса в Android-приложении](images/seq_status_mobile.png)

Диаграмма раскрывает US-4 и US-12 и решение противоречия H3. Смена статуса выполняется в два действия. Сервер использует оптимистическую блокировку по полю `version`: если задачу изменили после загрузки, возвращается 409 `TASK_VERSION_CONFLICT`, клиент запрашивает актуальную задачу и применяет её («побеждает сервер»). В офлайне изменение ставится в локальную очередь и отправляется тем же запросом при появлении связи.

```plantuml
@startuml seq_status_mobile
title Pinkmine. Смена статуса в Android-приложении
autonumber
actor "Участник команды" as R
participant "TaskCardScreen" as UI
participant "TaskRepository" as REPO
participant "SyncQueue\n(локальная БД)" as Q
participant "tasks\n(Blueprint)" as API
participant "TaskService" as TS
database "PostgreSQL" as DB

R -> UI : касание текущего статуса
UI --> R : нижняя панель статусов\n(без «Закрыта»)
R -> UI : выбрать «На проверке»
UI -> REPO : changeStatus(task_id, review)
alt есть сеть
  REPO -> API : PATCH /api/tasks/{id}/status\n{status: "review", version: 3}
  API -> TS : change_status(user, id, review, 3)
  TS -> DB : SELECT version FROM tasks
  alt версия совпала
    TS -> DB : UPDATE tasks SET status, version = 4;\nINSERT task_history
    API --> REPO : 200 {status: "review", version: 4}
    REPO --> UI : обновлено
    UI --> R : статус «На проверке»
  else версия устарела
    API --> REPO : 409 TASK_VERSION_CONFLICT
    REPO -> API : GET /api/tasks/{id}
    API --> REPO : 200 {status: "postponed", version: 4}
    REPO --> UI : конфликт
    UI --> R : серверный статус + «Статус изменён\nдругим пользователем»
  end
else нет сети
  REPO -> Q : enqueue(task_id, review, baseVersion = 3)
  REPO --> UI : отложено
  UI --> R : статус «На проверке»\n+ «ожидает синхронизации»
  ... связь восстановлена ...
  Q -> API : PATCH /api/tasks/{id}/status {status, version: 3}
  API --> Q : 200 или 409
  Q --> UI : результат синхронизации
end
@enduml
```

```mermaid
sequenceDiagram
  autonumber
  actor R as Участник команды
  participant UI as TaskCardScreen
  participant REPO as TaskRepository
  participant Q as SyncQueue (локальная БД)
  participant API as tasks (Blueprint)
  participant DB as PostgreSQL
  R->>UI: касание текущего статуса
  UI-->>R: нижняя панель статусов
  R->>UI: выбрать «На проверке»
  UI->>REPO: changeStatus(task_id, review)
  alt есть сеть
    REPO->>API: PATCH /api/tasks/{id}/status {status, version: 3}
    API->>DB: проверить версию
    alt версия совпала
      API->>DB: UPDATE tasks, INSERT task_history
      API-->>REPO: 200 {version: 4}
      UI-->>R: статус «На проверке»
    else версия устарела
      API-->>REPO: 409 TASK_VERSION_CONFLICT
      REPO->>API: GET /api/tasks/{id}
      API-->>REPO: 200 {status: postponed, version: 4}
      UI-->>R: серверный статус и сообщение о конфликте
    end
  else нет сети
    REPO->>Q: enqueue(task_id, review, baseVersion 3)
    UI-->>R: «ожидает синхронизации»
    Note over Q,API: связь восстановлена
    Q->>API: PATCH /api/tasks/{id}/status
    API-->>Q: 200 или 409
    Q-->>UI: результат синхронизации
  end
```

### 9.4. Приглашение участника по email

![Приглашение участника по email](images/seq_invite.png)

Диаграмма соответствует срезам S3–S5 Event Modeling, US-3 и US-9 и диаграмме деятельности §7.2. Сервер различает три случая: уже участник, зарегистрированный пользователь, новый email. Для недействительного приглашения используется код 410 Gone, чтобы клиент показал понятное сообщение, а не общую ошибку.

```plantuml
@startuml seq_invite
title Pinkmine. Приглашение участника по email
autonumber
actor "Менеджер проекта" as M
participant "Веб-клиент" as W
participant "projects\n(Blueprint)" as API
participant "ProjectService" as PS
database "PostgreSQL" as DB
participant "SMTP" as SMTP
actor "Приглашённый" as G
participant "auth\n(Blueprint)" as AUTH

M -> W : «Добавить участника…», email, роль
W -> API : POST /api/projects/{id}/invites {email, role}
API -> PS : invite(manager, project_id, email, role)
PS -> DB : проверить членство и наличие пользователя
alt уже участник
  API --> W : 409
  W --> M : «Пользователь уже состоит в проекте»
else пользователь зарегистрирован
  PS -> DB : INSERT project_members
  API --> W : 201 {member}
else новый email
  PS -> DB : INSERT invitations (token, expires_at = now + 7 дней)
  PS -> SMTP : письмо со ссылкой /invite/{token}
  API --> W : 201 {invitation}
  W --> M : приглашение в списке «Ожидают»
  SMTP -> G : письмо
  G -> W : переход по ссылке
  W -> AUTH : POST /api/auth/register {email из приглашения, ...}
  AUTH --> W : 201
  W -> API : POST /api/invites/{token}/accept
  API -> PS : accept(token, user)
  alt токен действует
    PS -> DB : INSERT project_members;\nUPDATE invitations SET accepted_at
    API --> W : 200 {project}
    W --> G : открыт проект
  else истёк или отозван
    API --> W : 410 Gone
    W --> G : «Приглашение недействительно»
  end
end
@enduml
```

```mermaid
sequenceDiagram
  autonumber
  actor M as Менеджер проекта
  participant W as Веб-клиент
  participant API as projects (Blueprint)
  participant DB as PostgreSQL
  participant SMTP as SMTP
  actor G as Приглашённый
  participant AUTH as auth (Blueprint)
  M->>W: «Добавить участника…», email, роль
  W->>API: POST /api/projects/{id}/invites
  API->>DB: проверить членство и пользователя
  alt уже участник
    API-->>W: 409
  else пользователь зарегистрирован
    API->>DB: INSERT project_members
    API-->>W: 201 {member}
  else новый email
    API->>DB: INSERT invitations (7 дней)
    API->>SMTP: письмо со ссылкой
    API-->>W: 201 {invitation}
    SMTP-)G: письмо
    G->>W: переход по ссылке
    W->>AUTH: POST /api/auth/register
    W->>API: POST /api/invites/{token}/accept
    alt токен действует
      API->>DB: INSERT project_members
      API-->>W: 200 {project}
    else истёк или отозван
      API-->>W: 410 Gone
    end
  end
```

### 9.5. Проверка задачи и возврат на доработку

![Проверка задачи и возврат на доработку](images/seq_task_review.png)

Диаграмма раскрывает сценарий UC-T4 и US-8 (срезы S11, S12, S17). Закрытие задачи требует права `task.close`, которое есть только у менеджера (H2). Возврат на доработку выполняется двумя запросами: сначала комментарий с причиной, затем смена статуса со ссылкой на этот комментарий. Поэтому вернуть задачу без объяснения нельзя (критерий US-8.4).

```plantuml
@startuml seq_task_review
title Pinkmine. Проверка задачи и возврат на доработку
autonumber
actor "Менеджер проекта" as M
participant "Веб-клиент" as W
participant "tasks\n(Blueprint)" as API
participant "TaskService" as TS
database "PostgreSQL" as DB
participant "NotificationService" as NS
actor "Участник команды" as R

M -> W : фильтр «На проверке», открыть карточку
W -> API : GET /api/tasks/{id}?include=comments,attachments
API --> W : 200 {task, comments, attachments}
alt результат принят
  M -> W : «Принять»
  W -> API : PATCH /api/tasks/{id}/status {status: "done"}
  API -> TS : change_status(manager, id, done)
  TS -> DB : UPDATE tasks; INSERT task_history
  API --> W : 200
  M -> W : «Закрыть»
  W -> API : PATCH /api/tasks/{id}/status {status: "closed"}
  API -> TS : change_status(manager, id, closed)
  TS -> TS : проверить право task.close
  TS -> DB : UPDATE tasks; INSERT task_history
  TS -> NS : «Задача закрыта»
  NS -> R : уведомление о закрытии
else нужна доработка
  M -> W : «Вернуть на доработку» + комментарий
  W -> API : POST /api/tasks/{id}/comments {text}
  API --> W : 201
  W -> API : PATCH /api/tasks/{id}/status\n{status: "in_progress", reason_comment_id}
  API -> TS : return_for_rework(manager, id, comment_id)
  TS -> DB : UPDATE tasks; INSERT task_history (возврат)
  TS -> NS : «Задача возвращена на доработку»
  NS -> R : уведомление с текстом комментария
  API --> W : 200
end
@enduml
```

```mermaid
sequenceDiagram
  autonumber
  actor M as Менеджер проекта
  participant W as Веб-клиент
  participant API as tasks (Blueprint)
  participant TS as TaskService
  participant DB as PostgreSQL
  participant NS as NotificationService
  actor R as Участник команды
  M->>W: фильтр «На проверке», открыть карточку
  W->>API: GET /api/tasks/{id}?include=comments,attachments
  API-->>W: 200
  alt результат принят
    M->>W: «Принять»
    W->>API: PATCH status = done
    API->>TS: change_status(done)
    TS->>DB: UPDATE tasks, INSERT task_history
    M->>W: «Закрыть»
    W->>API: PATCH status = closed
    TS->>TS: проверить право task.close
    TS->>DB: UPDATE tasks, INSERT task_history
    TS-)NS: «Задача закрыта»
    NS-)R: уведомление о закрытии
  else нужна доработка
    M->>W: «Вернуть на доработку» и комментарий
    W->>API: POST /api/tasks/{id}/comments
    W->>API: PATCH status = in_progress, reason_comment_id
    API->>TS: return_for_rework()
    TS->>DB: UPDATE tasks, INSERT task_history
    TS-)NS: «Задача возвращена на доработку»
    NS-)R: уведомление с комментарием
  end
```

### 9.6. Фиксация просрочки и уведомления

![Ежедневная фиксация просроченных задач](images/seq_overdue.png)

Диаграмма описывает автоматизацию из срезов S14–S15 Event Modeling и US-10. Получателей определяет решение противоречия H5: исполнитель получает push по каждой задаче, менеджер — один email-дайджест по проекту. Сама просрочка не хранится, а вычисляется по сроку и статусу. В БД хранится только факт отправки уведомления `overdue_notified_at`: условие `overdue_notified_at IS NULL` не даёт повторно уведомлять о той же задаче каждый день, а единый `UPDATE … RETURNING` исключает дубли при параллельном запуске. Перенос срока (UC-T5) сбрасывает это поле.

```plantuml
@startuml seq_overdue
title Pinkmine. Ежедневная фиксация просроченных задач
autonumber
participant "DeadlineScheduler\n(09:00)" as SCH
participant "TaskService" as TS
database "PostgreSQL" as DB
participant "NotificationService" as NS
participant "FCM" as FCM
participant "SMTP" as SMTP
actor "Участник команды" as R
actor "Менеджер проекта" as M

SCH -> TS : mark_overdue(today)
TS -> DB : UPDATE tasks SET overdue_notified_at = now()\nWHERE due_date < today AND статус не завершён\nAND overdue_notified_at IS NULL\nRETURNING задачи
DB --> TS : список задач
loop для каждой задачи
  TS -> NS : «Срок задачи истёк»
  NS -> DB : INSERT notifications (исполнитель)
  NS -> FCM : push исполнителю
  FCM -> R : «Срок задачи «…» истёк»
end
SCH -> NS : send_overdue_digest() по проектам
loop для каждого проекта с просрочками
  NS -> DB : SELECT просроченные задачи проекта
  NS -> SMTP : email-дайджест менеджеру
  SMTP -> M : «Просроченные задачи проекта «…»: N»
end
@enduml
```

```mermaid
sequenceDiagram
  autonumber
  participant SCH as DeadlineScheduler (09:00)
  participant TS as TaskService
  participant DB as PostgreSQL
  participant NS as NotificationService
  participant FCM as FCM
  participant SMTP as SMTP
  actor R as Участник команды
  actor M as Менеджер проекта
  SCH->>TS: mark_overdue(today)
  TS->>DB: UPDATE tasks SET overdue_notified_at = now() WHERE срок прошёл и не уведомляли, RETURNING
  DB-->>TS: список задач
  loop для каждой задачи
    TS-)NS: «Срок задачи истёк»
    NS->>FCM: push исполнителю
    FCM-)R: «Срок задачи истёк»
  end
  SCH->>NS: send_overdue_digest()
  loop для каждого проекта с просрочками
    NS->>DB: SELECT просроченные задачи проекта
    NS->>SMTP: email-дайджест
    SMTP-)M: список просроченных задач
  end
```

## 10. Диаграмма компонентов

![Диаграмма компонентов](images/cmp_system.png)

Сервер разбит на компоненты по ограниченным контекстам Event Storming (Blueprint `auth`, `projects`, `tasks`, `notifications`). Все клиенты работают через единый REST API. Компоненты не вызывают `notifications` напрямую, а публикуют доменные события в `EventBus`, так что контекст уведомлений слабо связан с остальными. Внешние сервисы подключены через интерфейсы шлюзов. В мобильном приложении отдельно показаны офлайн-кэш и обработчик push, потому что у веб-клиента их нет.

```plantuml
@startuml cmp_system
title Pinkmine. Диаграмма компонентов
skinparam componentStyle uml2

package "Клиенты" {
  component "Веб-клиент (SPA)" as Web
  component "Android-приложение (Flutter)" as Mobile {
    component "UI и контроллеры" as MUI
    component "Локальный кэш и\nочередь синхронизации" as MSync
    component "Обработчик push" as MPush
  }
}

interface "REST API /api/*" as IREST

package "Сервер Pinkmine (Flask)" {
  component "auth" as Auth
  component "projects" as Projects
  component "tasks" as Tasks
  component "notifications" as Notifs
  component "PermissionService" as Perm
  component "EventBus" as Bus
  component "DeadlineScheduler" as Sched
  component "FcmPushGateway" as Fcm
  component "SmtpMailGateway" as Smtp
}

database "PostgreSQL" as DB
cloud "Firebase Cloud Messaging" as FCM
cloud "SMTP-сервис" as MAIL

Web --> IREST : HTTPS, JSON
MUI --> IREST
MSync --> IREST
IREST --> Auth
IREST --> Projects
IREST --> Tasks
IREST --> Notifs
Projects --> Perm
Tasks --> Perm
Projects --> Bus : события
Tasks --> Bus : события
Auth --> Bus : события
Bus --> Notifs
Sched --> Tasks
Notifs --> Fcm : PushGateway
Notifs --> Smtp : MailGateway
Fcm --> FCM
Smtp --> MAIL
FCM --> MPush : push
Auth --> DB : SQL
Projects --> DB : SQL
Tasks --> DB : SQL
Notifs --> DB : SQL
@enduml
```

```mermaid
flowchart LR
  subgraph CL["Клиенты"]
    Web["Веб-клиент (SPA)"]
    subgraph MOB["Android-приложение (Flutter)"]
      MUI["UI и контроллеры"]
      MSync["Локальный кэш и очередь синхронизации"]
      MPush["Обработчик push"]
    end
  end
  subgraph SRV["Сервер Pinkmine (Flask)"]
    REST(("REST API /api/*"))
    Auth["auth"]
    Projects["projects"]
    Tasks["tasks"]
    Notifs["notifications"]
    Perm["PermissionService"]
    Bus["EventBus"]
    Sched["DeadlineScheduler"]
    Fcm["FcmPushGateway"]
    Smtp["SmtpMailGateway"]
  end
  DB[("PostgreSQL")]
  FCM{{"Firebase Cloud Messaging"}}
  MAIL{{"SMTP-сервис"}}
  Web --> REST
  MUI --> REST
  MSync --> REST
  REST --- Auth
  REST --- Projects
  REST --- Tasks
  REST --- Notifs
  Projects --> Perm
  Tasks --> Perm
  Auth -- события --> Bus
  Projects -- события --> Bus
  Tasks -- события --> Bus
  Bus --> Notifs
  Sched --> Tasks
  Notifs --> Fcm --> FCM
  Notifs --> Smtp --> MAIL
  FCM -- push --> MPush
  Auth --> DB
  Projects --> DB
  Tasks --> DB
  Notifs --> DB
```

## 11. Диаграмма пакетов

![Диаграмма пакетов](images/pkg_structure.png)

Код сервера разделён на слои (api → services → repositories → models), а пакет `app.api` — на подпакеты по ограниченным контекстам. Зависимости направлены только вниз, циклов нет. Модели и репозитории не знают о HTTP, поэтому сервисы можно тестировать без Flask. Мобильное приложение следует той же схеме: presentation → data → domain. Клиенты зависят от сервера только через HTTP-контракт REST API.

```plantuml
@startuml pkg_structure
title Pinkmine. Диаграмма пакетов
skinparam packageStyle folder

package "pinkmine-server (Python)" {
  package "app.api" as api {
    package "auth" as api_auth {
    }
    package "projects" as api_projects {
    }
    package "tasks" as api_tasks {
    }
    package "notifications" as api_notifs {
    }
  }
  package "app.services" as services {
  }
  package "app.repositories" as repos {
  }
  package "app.models" as models {
  }
  package "app.events" as events {
  }
  package "app.integrations" as integr {
  }
  package "app.scheduler" as sched {
  }
  package "app.core" as core {
  }
}

package "pinkmine_mobile (Flutter)" {
  package "lib/presentation" as m_pres {
  }
  package "lib/domain" as m_dom {
  }
  package "lib/data" as m_data {
  }
  package "lib/push" as m_push {
  }
  package "lib/core" as m_core {
  }
}

package "pinkmine-web (SPA)" {
  package "src/pages" as w_pages {
  }
  package "src/components" as w_comp {
  }
  package "src/api" as w_api {
  }
}

api ..> services : <<use>>
api ..> core : <<import>>
services ..> repos : <<use>>
services ..> events : <<use>>
services ..> integr : <<use>>
services ..> models : <<import>>
repos ..> models : <<import>>
sched ..> services : <<use>>
integr ..> core : <<import>>

m_pres ..> m_dom : <<import>>
m_pres ..> m_data : <<use>>
m_data ..> m_dom : <<import>>
m_push ..> m_data : <<use>>
m_data ..> m_core : <<import>>

w_pages ..> w_comp : <<import>>
w_pages ..> w_api : <<use>>

m_data ..> api : <<HTTP>>
w_api ..> api : <<HTTP>>
@enduml
```

```mermaid
flowchart TB
  subgraph SRV["pinkmine-server (Python)"]
    subgraph API["app.api"]
      A1["auth"]
      A2["projects"]
      A3["tasks"]
      A4["notifications"]
    end
    SVC["app.services"]
    REP["app.repositories"]
    MOD["app.models"]
    EVT["app.events"]
    INT["app.integrations"]
    SCH["app.scheduler"]
    CORE["app.core"]
  end
  subgraph MOB["pinkmine_mobile (Flutter)"]
    MP["lib/presentation"]
    MD["lib/domain"]
    MDA["lib/data"]
    MPU["lib/push"]
    MC["lib/core"]
  end
  subgraph WEB["pinkmine-web (SPA)"]
    WP["src/pages"]
    WC["src/components"]
    WA["src/api"]
  end
  API -. use .-> SVC
  API -. import .-> CORE
  SVC -. use .-> REP
  SVC -. use .-> EVT
  SVC -. use .-> INT
  SVC -. import .-> MOD
  REP -. import .-> MOD
  SCH -. use .-> SVC
  INT -. import .-> CORE
  MP -. import .-> MD
  MP -. use .-> MDA
  MDA -. import .-> MD
  MPU -. use .-> MDA
  MDA -. import .-> MC
  WP -. import .-> WC
  WP -. use .-> WA
  MDA -. HTTP .-> API
  WA -. HTTP .-> API
```

## 12. Диаграмма развёртывания

![Диаграмма развёртывания](images/dep_system.png)

Диаграмма показывает, где работают части системы. Веб-сервер принимает HTTPS-запросы от браузера и Android, отдаёт статику веб-клиента и передаёт запросы `/api` во Flask-приложение. Планировщик просрочек работает отдельным фоновым процессом, поэтому ежедневная проверка не зависит от обработки пользовательских запросов. На смартфоне есть локальная БД для офлайн-режима (US-12). Push доставляется через облако FCM, письма — через внешний SMTP-сервис (оба сервиса из Event Storming).

```plantuml
@startuml dep_system
title Pinkmine. Диаграмма развёртывания

node "Компьютер пользователя" as pc <<device>> {
  node "Браузер" as browser <<execution environment>> {
    artifact "pinkmine-web" as spa
  }
}

node "Смартфон Android" as phone <<device>> {
  artifact "pinkmine.apk\n(Flutter)" as apk
  database "Локальная БД\n(кэш задач, очередь)" as localdb
}

node "Сервер приложений" as appsrv <<device>> {
  node "Веб-сервер" as web <<execution environment>> {
    artifact "статика pinkmine-web" as static
  }
  node "Flask-приложение" as flask <<execution environment>> {
    artifact "pinkmine-server" as srv
  }
  node "Фоновый процесс" as worker <<execution environment>> {
    artifact "DeadlineScheduler" as job
  }
}

node "Сервер БД" as dbsrv <<device>> {
  database "PostgreSQL" as pg
}

cloud "Firebase Cloud Messaging" as fcm
cloud "SMTP-сервис" as smtp

browser --> web : HTTPS
apk --> web : HTTPS / REST
apk -- localdb
web --> flask : /api
flask --> pg : SQL
worker --> pg : SQL
flask --> fcm : HTTPS
worker --> fcm : HTTPS
flask --> smtp : SMTP
worker --> smtp : SMTP
fcm ..> phone : push
@enduml
```

```mermaid
flowchart LR
  subgraph PC["Компьютер пользователя"]
    subgraph BR["Браузер"]
      SPA["pinkmine-web"]
    end
  end
  subgraph PH["Смартфон Android"]
    APK["pinkmine.apk (Flutter)"]
    LDB[("Локальная БД: кэш задач, очередь")]
  end
  subgraph APP["Сервер приложений"]
    WEB["Веб-сервер + статика pinkmine-web"]
    FL["Flask-приложение: pinkmine-server"]
    WK["Фоновый процесс: DeadlineScheduler"]
  end
  subgraph DBS["Сервер БД"]
    PG[("PostgreSQL")]
  end
  FCM{{"Firebase Cloud Messaging"}}
  SMTP{{"SMTP-сервис"}}
  BR -- HTTPS --> WEB
  APK -- HTTPS / REST --> WEB
  APK --- LDB
  WEB -- /api --> FL
  FL -- SQL --> PG
  WK -- SQL --> PG
  FL -- HTTPS --> FCM
  WK -- HTTPS --> FCM
  FL -- SMTP --> SMTP
  WK -- SMTP --> SMTP
  FCM -. push .-> PH
```

Схема базы данных (ERD, ORM и SQL) приведена на странице [Схема базы данных](Database-Schema).
