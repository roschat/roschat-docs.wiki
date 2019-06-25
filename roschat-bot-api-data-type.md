На данной странице приведено описание типов данных, необходимых для разработки и проектирования сервисов и приложений сервера РОСЧАТ.
***
# int
### Описание
32-битное знаковое целое число.

***

# string
### Описание
Текстовая строка в кодировке UTF-8.

***

# object
### Описание
Объект в формате [JSON](https://www.json.org/).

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
Тип данных сообщения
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
Данные сообщения
### Тип данных
[string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string), в зависимости от занчения [dataType](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#datatype), имеет соответствующий формат сообщения.

### Диапазон
| Заначение _dataType_ | Формат сообщения     |
|----------------------|----------------------|
| _'text'_             | Текстовое сообщение [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string)  |
| _'data'_             | Cериализованным JSON-объект [dataBodyData](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#databodydata) |
| _'unstored'_         | Cериализованным JSON-объект [dataBodyData](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#databodydata) |
| _'system'_           | Cериализованным JSON-объект [dataBodySystem](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#databodysystem) |


***
# dataBodyData
### Описание
Расширенный формат сообщения
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object), в зависимости от значения поля 'type' внутри объекта, имеет соответствующий формат объекта.

### Диапазон

| Заначение _type_   | Формат объекта          |
|--------------------|-------------------------|
| _'text'_           | dataBodyDataText        |
| _'contact'_        | dataBodyDataContact     |
| _'channel'_        | dataBodyDataChannel     |
| _'publication'_    | dataBodyDataPublication |
| _'location'_       | dataBodyDataLocation    |
| _'image'_          | dataBodyDataImage       |
| _'video'_          | dataBodyDataVideo       |
| _'audio'_          | dataBodyDataAudio       |
| _'file'_           | dataBodyDataFile        |
| _'poll'_           | dataBodyDataPoll        |

***

# dataBodyDataText
### Описание
Расширенный формат текстового сообщения
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название  | Тип |  Описание             |
|-----------|-----|----------------|
| _type_    | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Тип сообщения - 'text' |
| _text_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Текст сообщения |
| _keyboard_ | [keyboard](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#keyboard) | Клавиатура сообщения |
### Пример



***
# dataBodySystem
### Описание
Системное сообщение
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object), в зависимости от значения поля 'type' внутри объекта, имеет соответствующий формат объекта.

### Диапазон

| Заначение _type_      | Формат объекта            |
|-----------------------|---------------------------|
| _'chat-created'_      | dataBodySystemChatCreated |
| _'chat-user-added'_   | dataBodySystemChatAdded   |
| _'chat-user-changed'_ | dataBodySystemChatChanged |
| _'chat-user-deleted'_ | dataBodySystemChatDeleted |
| _'chat-updated'_      | dataBodySystemChatUpdated |