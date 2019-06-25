
***
# dataBodySystem
### Описание
Системное сообщение
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object), в зависимости от значения поля _type_ внутри объекта, имеет соответствующий формат объекта.

### Диапазон

| Заначение _type_      | Формат объекта            |
|-----------------------|---------------------------|
| _'chat-created'_      | [dataBodySystemChatCreated](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-system#dataBodySystemChatCreated) |
| _'chat-user-added'_   | [dataBodySystemChatUserAdded](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-system#dataBodySystemChatUserAdded)       |
| _'chat-user-changed'_ | [dataBodySystemChatUserChanged](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-system#dataBodySystemChatUserChanged) |
| _'chat-user-deleted'_ | [dataBodySystemChatUserDeleted](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-system#dataBodySystemChatUserDeleted) |
| _'chat-updated'_      | [dataBodySystemChatUpdated](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-system#dataBodySystemChatUpdated) |

***

# dataBodySystemChatCreated
### Описание
Сообщение для оповещения о создании беседы.
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название  | Тип |  Описание      |
|-----------|-----|----------------|
| _type_    | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Тип сообщения - 'chat-created' |
| _cid_     | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Идентификатор контакта создавшего беседу |

### Пример
```ruby
var chatCreated = {
  type: 'chat-created',
  cid: 23
};
```
***

# dataBodySystemChatUserAdded
### Описание
Сообщение для оповещения о добавлении контакта в беседу 
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название  | Тип |  Описание      |
|-----------|-----|----------------|
| _type_    | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Тип сообщения - 'chat-user-added' |
| _cid_     | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Идентификатор добавленного контакта |
| _editorId_ | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Идентификатор добавившего контакт |

### Пример
```ruby
var userAdded = {
  type: 'chat-user-added',
  cid: 15,
  editorId: 23
};
```
***

# dataBodySystemChatUserChanged 
### Описание
Сообщение для оповещения о изменении привелегий контакта в беседе 
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название  | Тип |  Описание      |
|-----------|-----|----------------|
| _type_    | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Тип сообщения - 'chat-user-changed' |
| _cid_     | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Идентификатор измененного контакта |
| _editorId_ | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Идентификатор изменившего привилегии контакту |

### Пример
```ruby
var userChanged = {
  type: 'chat-user-changed',
  cid: 15,
  editorId: 23
};
```
***

# dataBodySystemChatUserDeleted
### Описание
Сообщение для оповещения о удалении контакта из беседы 
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название  | Тип |  Описание      |
|-----------|-----|----------------|
| _type_    | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Тип сообщения - 'chat-user-deleted' |
| _cid_     | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Идентификатор удаленного контакта |
| _editorId_ | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Идентификатор удалившего контакт, по умолчанию пустое - учатсник беседы вышел сам |

### Пример
```ruby
var userDeleted = {
  type: 'chat-user-deleted',
  cid: 15,
  editorId: 23
};
```
***

# dataBodySystemChatUpdated 
### Описание
Сообщение для оповещения о редактировании беседы 
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название  | Тип |  Описание      |
|-----------|-----|----------------|
| _type_    | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Тип сообщения - 'chat-updated' |
| _cid_     | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Идентификатор контакта изменившего беседу |
| _title_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Название беседы, по умолчанию пустое |
| _icon_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Имя файла, логотип чата, по умолчанию пустое |
| _pinMessage_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Идентификатор прикреплённого сообщения, по умолчанию пустое |

### Пример
```ruby
var сhatUpdated = {
  type: 'chat-updated',
  cid: 15,
  title: 'Новое название беседы.'
};
```