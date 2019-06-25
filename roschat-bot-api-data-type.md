На данной странице приведено описание типов данных, необходимых для разработки и проектирования сервисов и приложений сервера РОСЧАТ.
***
# int
### Описание
32-битное знаковое целое число.

***

# float
### Описание
32-битное число с плавающей запятой.

***

# string
### Описание
Текстовая строка в кодировке UTF-8.

***
# array
### Описание
Массив объектов.

***

# object
### Описание
Объект в формате [JSON](https://www.json.org/).

***
# arrayString
### Описание
Массив строк [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string).
### Тип данных
[array](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#array)
### Пример
```ruby
var arrayString = [
  ['Строка 1','Строка 2','Строка 3']
];
```

***
# keyboard
### Описание
Клавиатура чата или сообщения.
Клавиатура представляет из себя массив строк [keyboardLine](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#keyboardLine), каждая строка представляет из себя массив кнопок [keyboardButton](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#keyboardButton). 
### Тип данных
[array](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#array)
### Пример
```ruby
var keyboard = [
  [{text: 'я кнопка 1 1', callbackData: 'pressedButton1'},{text: 'я кнопка 1 2'}],
  [{text: 'я кнопка 2 1', callbackData: 'pressedButton2'}],
  [{text: 'я кнопка 2 1', link:'yandex.ru'}]
];
```
***
# keyboardLine
### Описание
Строка клавиатуры чата или сообщения.
Представляет из себя массив кнопок [keyboardButton](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#keyboardButton). 
### Тип данных
[array](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#array)

***
# keyboardButton
### Описание
Кнопка клавиатуры чата или сообщения. 
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название  | Тип |  Описание      |
|-----------|-----|----------------|
| text      | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) |  Текст, отображаемый на кнопке |
| callbackData      | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) |  Данные передаваемые боту при нажатии, по умолчанию пустое |
| link      | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) |  Ссылка на внешние ресурсы, по умолчанию пустое |
### Пример
```ruby
var button = {
  text: 'я кнопка 1 1',
  callbackData: 'pressedButton1'
};
```

***

# size
### Описание
Линейный размер данных. 
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название  | Тип |  Описание      |
|-----------|-----|----------------|
| w         | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | w - ширина |
| h         | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | h - высота |

### Пример
```ruby
var size = {
  w: 250,
  h: 250
};
```

***

# cidType
### Описание
Тип идентификатора пользователя.
### Тип данных
[string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string)
### Диапазон
| Значение  | Описание             |
|-----------|----------------------|
| _'user'_  | Пользователь         |
| _'group'_ | Группа пользователей |
***

# dataType
### Описание
Тип данных сообщения.
### Тип данных
[string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string)
### Диапазон
| Значение     | Описание             |
|--------------|----------------------|
| _'text'_     | Текстовое сообщение  |
| _'data'_     | Расширенный формат сообщения |
| _'unstored'_ | Текстовое сообщение без записи в БД |
| _'system'_   | Системное сообщение |

***
# dataBody
### Описание
Данные сообщения.
### Тип данных
[string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string), в зависимости от значения [dataType](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#datatype), имеет соответствующий формат сообщения.

### Диапазон
| Заначение _dataType_ | Формат сообщения     |
|----------------------|----------------------|
| _'text'_             | Текстовое сообщение [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string)  |
| _'data'_             | Cериализованным JSON-объект [dataBodyData](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type-data-body-data#databodydata) |
| _'unstored'_         | Cериализованным JSON-объект [dataBodyData](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type-data-body-data#databodydata) |
| _'system'_           | Cериализованным JSON-объект [dataBodySystem](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#databodysystem) |

***
# dataBodySystem
### Описание
Системное сообщение
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object), в зависимости от значения поля _type_ внутри объекта, имеет соответствующий формат объекта.

### Диапазон

| Заначение _type_      | Формат объекта            |
|-----------------------|---------------------------|
| _'chat-created'_      | [dataBodySystemChatCreated](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#dataBodySystemChatCreated) |
| _'chat-user-added'_   | [dataBodySystemChatUserAdded](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#dataBodySystemChatUserAdded)       |
| _'chat-user-changed'_ | [dataBodySystemChatUserChanged](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#dataBodySystemChatUserChanged) |
| _'chat-user-deleted'_ | [dataBodySystemChatUserDeleted](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#dataBodySystemChatUserDeleted) |
| _'chat-updated'_      | [dataBodySystemChatUpdated](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#dataBodySystemChatUpdated) |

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