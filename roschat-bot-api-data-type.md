На данной странице приведено описание типов данных, необходимых для разработки и проектирования сервисов и приложений сервера РОСЧАТ.
***
# int
### Описание
32-битное знаковое целое число.

***
# bool
### Описание
Логический тип данных.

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
# arrayInt
### Описание
Массив целых чисел [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int).
### Тип данных
[array](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#array)
### Пример
```ruby
var arrayInt = [
  [1,34,75]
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
# keyboardAction
### Описание
Действие с клавиатурой
### Тип данных
[string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string)
### Диапазон
| Значение   | Описание             |
|------------|----------------------|
| _'none'_   | Без действий         |
| _'show'_   | Показать клавиатуру  |
| _'hide'_   | Скрыть клавиатуру    |
| _'remove'_ | Удалить клавиатуру   |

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
| Значение _dataType_  | Формат сообщения     |
|----------------------|----------------------|
| _'text'_             | Текстовое сообщение [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string)  |
| _'data'_             | Cериализованным в строку JSON-объект [dataBodyData](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-data#databodydata) |
| _'unstored'_         | Cериализованным в строку JSON-объект [dataBodyData](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-data#databodydata) |
| _'system'_           | Cериализованным в строку JSON-объект [dataBodySystem](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-system#databodysystem) |

> **Примечание**
> Сообщение должно быть в строковом виде с форматированием аналогичным результату работы функции [JSON.stringify()](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify)

***
# chatList
### Описание
Список чатов.
Список представляет из себя массив чатов [chat](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#chat). 
### Тип данных
[array](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#array)
### Пример
```ruby
var list = [ {
  cidType: 'group',
  cid: 16,
  rev: 48,
  name: 'Group A', 
  icon: '', 
  contacts:[{cid:1, privilege:'admin'}], 
  settings: {},
  pinMessage: 0,
  chatKeyboard: undefined,
  lastMessage: {
    id: 156,
    dataType: 'data',
    text: '{\'type\': \'text\', \'text\': \'Привет, это я!\'}',
    senderId: 23,
    replyId: undefined,
    time: 200,
    receivedTime: 62,
    deletedTime: undefined
  }
}];
```
***
# chat
### Описание
Чат группы/пользовтеля. 
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _cidType_  | [cidType](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#cidtype) | Тип чата, по умолчанию 'user'.|
| _cid_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор чата. |
| _rev_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Номер ревизии чата. |
| _deleted_  | [bool](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#bool)    | Флаг удаления беседы. По умолчанию - false. |
| _readOnly_ | [bool](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#bool)    | Режим беседы "только для чтения". Изменение свойства доступно только для администратора. По умолчанию - false. |
|_pinMessage_| [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор прикреплённого сообщения. Для открепления сообщения, устанавливается равным 0. По умолчанию отсутствует. |
| _name_     | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string)| Название беседы. По умолчанию пустое. |
| _icon_     | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string)| Логотип беседы. По умолчанию пустое. |
| _lastMessage_ | [message](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#message)| Последнее сообщение в чате кроме полей cidType, cid. По умолчанию пустое. |
| _contacts_ | [chatContactList](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#chatContactList)| Участники группы. По умолчанию пустое, для типа 'user'. |
| _settings_ | [chatSettings](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#chatSettings)| Настройки чата. По умолчанию пустое. |
| _chatKeyboard_ | [keyboard](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#keyboard) | Клавиатура чата, по умолчанию пустое |

### Пример
```ruby
var chat = {
  cidType: 'group',
  cid: 16,
  rev: 48,
  name: 'Group A', 
  icon: '', 
  contacts:[{cid:1, privilege:'admin'}], 
  settings: {},
  pinMessage: 0,
  chatKeyboard: undefined,
  lastMessage: {
    id: 156,
    dataType: 'data',
    text: '{\'type\': \'text\', \'text\': \'Привет, это я!\'}',
    senderId: 23,
    replyId: undefined,
    time: 200,
    receivedTime: 62,
    deletedTime: undefined
  }
};
```

***
# chatSettings
### Описание
Настройки беседы бота. 
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _marked_   | [bool](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#bool) | Флаг отметки того, что чат не прочитан |
| _mute_     | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Дата/время выставленного режима 'Без звука' в формате Unix-time. По умолчанию пусто. |

### Пример
```ruby
var settings = {
  marked: false,
  mute: 1537445765
};
```

***
# chatContactList
### Описание
Список участников группового чата.
Список представляет из себя массив контактов чата [chatContact](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#chatContact).
### Тип данных
[array](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#array)
### Пример
```ruby
var contacts = [{
  cid: 16,
  privilege: 'admin'
}];
```

***
# chatContact
### Описание
Контакт чата. 
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _cid_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор участника чата. |
| _privilege_  | [chatPrivilege](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#chatPrivilege) | Привелегия участника. По умолчанию 'user'. |

### Пример
```ruby
var contact = {
  cid: 16,
  privilege: 'admin'
};
```
***
# chatPrivilege
### Описание
Привелегия участника в групповом чате.
### Тип данных
[string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string)
### Диапазон
| Значение   | Описание             |
|------------|----------------------|
| _'user'_   | Участник группы      |
| _'admin'_  | Администратор группы |

***
# messageList
### Описание
Список сообщений.
Список представляет из себя массив сообщений [message](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#message). 
### Тип данных
[array](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#array)
### Пример
```ruby
var list = [{
  cidType: 'user',
  cid: 16,
  id: 156,
  dataType: 'data',
  text: '{\'type\': \'text\', \'text\': \'Привет, это я!\'}',
  senderId: 23,
  replyId: undefined,
  time: 200,
  receivedTime: 62,
  deletedTime: undefined
}];
```
***
# message
### Описание
Сообщение чата. 
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _cidType_  | [cidType](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#cidtype) | Тип чата, по умолчанию 'user'|
| _cid_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор чата                                            |
| _id_       | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор сообщения |
| _dataType_ | [dataType](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#datatype) | Тип данных сообщения, по умолчанию 'text'    |
| _data_     | [dataBody](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#databody)   | Данные сообщения                                                |
| _senderId_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор контакта отправителя. Отсутствует для системных сообщений [dataBodySystem](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-system#databodysystem) |
| _replyId_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор сообщения, на которое сформирован ответ, по умолчанию отсутствует |
| _time_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Число секунд с момента отправки сообщения |
| _receivedTime_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Число секунд с момента получения сообщения. Если отсутствует, значит сообщение еще не получено. |
| _watchedTime_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Число секунд с момента просмотра сообщения. Если отсутствует, значит сообщение еще не просмотрено. |
| _deletedTime_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Число секунд с момента удаления сообщения. Если отсутствует, значит сообщение еще не удалено. |

### Пример
```ruby
var msg = {
  cidType: 'user',
  cid: 16,
  id: 156,
  dataType: 'data',
  text: '{\'type\': \'text\', \'text\': \'Привет, это я!\'}',
  senderId: 23,
  replyId: undefined,
  time: 200,
  receivedTime: 62,
  watchedTime: undefined,
  deletedTime: undefined
};
```
***
# messageDetailList
### Описание
Список деталей сообщения по участникам чата.
Список представляет из себя массив деталей сообщения [messageDetail](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#messageDetail). 
### Тип данных
[array](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#array)
### Пример
```ruby
var list = [{cid: 1, receivedTime: 62}, {cid: 32, receivedTime: 435}, {cid: 45, receivedTime: 102}];
```
***
# messageDetail
### Описание
Детали сообщения группового чата. 
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _cid_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)         | Идентификатор участника чата |
| _receivedTime_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Число секунд с момента получения сообщения. Если отсутствует, значит сообщение еще не получено. |
| _watchedTime_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Число секунд с момента просмотра сообщения. Если отсутствует, значит сообщение еще не просмотрено. |
| _deletedTime_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Число секунд с момента удаления сообщения. Если отсутствует, значит сообщение еще не удалено. |

### Пример
```ruby
var detail = {
  cid: 32,
  receivedTime: 62,
  watchedTime: undefined,
  deletedTime: undefined
};
```
***
# messageChangesList
### Описание
Список изменений истории сообщений.
Список представляет из себя массив изменений сообщения [messageChanges](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#messageChanges). 
### Тип данных
[array](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#array)
### Пример
```ruby
var list = [{id: 102, rev: 51, receivedTime: 62}];
```
***
# messageChanges
### Описание
Изменения сообщения. 
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _id_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)       | Идентификатор сообщения. |
| _rev_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Номер ревизии сообщения. |
| _receivedTime_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)     | Число секунд с момента получения сообщения. Если отсутствует, значит сообщение еще не получено. |
| _watchedTime_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Число секунд с момента просмотра сообщения. Если отсутствует, значит сообщение еще не просмотрено. |
| _deletedTime_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Число секунд с момента удаления сообщения. Если отсутствует, значит сообщение еще не удалено. |

### Пример
```ruby
var сhanges = {
  id: 102,
  rev: 51,
  receivedTime: 62,
  watchedTime: undefined,
  deletedTime: undefined
};
```
***
# acsLocationsEntry
### Описание
Запись прохода через терминал СКУД. 
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название  | Тип |  Описание      |
|-----------|-----|----------------|
| in        | [bool](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#bool) |  Вход/выход (true/false) |
| time      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) |  Время входа/выхода |
| name      | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) |  Название терминала СКУД |

### Пример
```ruby
var entry = {
  in: true,
  time: 1406045520,
  name: 'Terminal A'
};
```
***
# acsLocations
### Описание
Статистика прохода пользователя через терминал СКУД.
Представляет из себя массив записей [acsLocationsEntry](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#acsLocationsEntry). 
### Тип данных
[array](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#array)
### Пример
```ruby
var locations = [
  { in: true, time: 1406045520, name: 'Terminal A' },
  { in: false, time: 1406045780, name: 'Terminal A' }
];
```
***
# ascStatus
### Описание
Статус пользователя в журнале СКУД.
### Тип данных
[string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string)
### Диапазон
| Значение         | Описание             |
|------------------|----------------------|
| _'meeting'_      | Деловая встреча      |
| _'business'_     | Командировка         |
| _'work-home'_    | Работа дома          |
| _'education'_    | Обучение             |
| _'vacation'_     | Отпуск               |
| _'compensatory'_ | Отгул                |
| _'sick'_         | Болезнь              |
| _'other'_        | Другое               |

***
# acsJournalEntry
### Описание
Запись в журнале СКУД. 
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название  | Тип |  Описание      |
|-----------|-----|----------------|
| from      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) |  Дата начала |
| to        | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) |  Дата завершения |
| status    | [ascStatus](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#ascStatus) |  Статус |
| text      | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) |  Краткое описание |
| comment   | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) |  Подробное описание  |

### Пример
```ruby
var entry = {
  from: 1406045520,
  to: 1406545520,
  status: 'sick',
  text: 'Болезнь'
};
```
***
# acsJournal
### Описание
Журнал пользователя СКУД.
Представляет из себя массив записей [acsJournalEntry](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#acsJournalEntry). 
### Тип данных
[array](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#array)
### Пример
```ruby
var journal = [
  { from: 1406045520, to: 1406545520, status: 'sick', text: 'Болезнь' },
  { from: 1406012520, to: 1406534520, status: 'vacation', text: 'Отпуск' }
];
```
***
# sessionStatus
### Описание
Статус сессии клиента.
### Тип данных
[string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string)
### Диапазон
| Значение       | Описание             |
|----------------|----------------------|
| _'ok'_ | Успешная авторизация |
| _'pin-required'_ | Требуется ввод кода авторизации |
| _'relogin-required'_ | Требуется повторная авторизация |
| _'error'_ | Ошибка |
***
# sessionClientType
### Описание
Тип сессии клиента.
### Тип данных
[string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string)
### Диапазон
| Значение       | Описание             |
|----------------|----------------------|
| _'pc'_         | Компьютерный клиент  |
| _'ios'_        | Клиент iOS           |
| _'android'_    | Клиент Android       |
| _'browser'_    | Браузер клиент       |
***
# oath2Type
### Описание
Тип сервера авторизации.
### Тип данных
[string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string)
### Диапазон
| Значение       | Описание              |
|----------------|-----------------------|
| _'roschat'_    | Встроенный сервер     |
| _'avanpost'_   | Интеграция "Avanpost" |
| _'ad'_         | Интеграция "ActiveDirectory" |
***
# oauth2LoginParams
### Описание
Параметры сервера авторизации
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название  | Тип |  Описание      |
|-----------|-----|----------------|
| _type_ | [oath2Type](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#oath2Type) | Тип сервера авторизации. |
| _uid_ | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Идентификатор пользователя. |
| _access_token_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Токен доступа. |
| _refresh_token_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Токен обновления. |


### Пример
```ruby
var oauth2LoginParams = {
  "type": "avanpost",
  "uid": 1728,
  "access_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6IjEifQ...",  
  "refresh_token": "c71OcADSoFw5iZyFC2GjEmTywP5Urh7BsZROJ5LcYQONMHHL9AaD4pRAdTvp8SLBFL5H7SD742BSqd5a8w"
};
```