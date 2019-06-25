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
| _'data'_             | Cериализованным JSON-объект [dataBodyData](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#databodydata) |
| _'unstored'_         | Cериализованным JSON-объект [dataBodyData](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#databodydata) |
| _'system'_           | Cериализованным JSON-объект [dataBodySystem](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#databodysystem) |


***
# dataBodyData
### Описание
Расширенный формат сообщения.
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object), в зависимости от значения поля _type_ внутри объекта, имеет соответствующий формат объекта.

### Диапазон

| Заначение _type_   | Формат объекта          |
|--------------------|-------------------------|
| _'text'_           | [dataBodyDataText](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#dataBodyDataText) |
| _'contact'_        | [dataBodyDataContact](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#dataBodyDataContact) |
| _'channel'_        | [dataBodyDataChannel](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#dataBodyDataChannel) |
| _'publication'_    | [dataBodyDataPublication](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#dataBodyDataPublication)|
| _'location'_       | [dataBodyDataLocation](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#dataBodyDataLocation)|
| _'image'_          | [dataBodyDataImage](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#dataBodyDataImage)|
| _'video'_          | [dataBodyDataVideo](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#dataBodyDataVideo)|
| _'audio'_          | [dataBodyDataAudio](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#dataBodyDataAudio)|
| _'file'_           | [dataBodyDataFile](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#dataBodyDataFile)|
| _'poll'_           | [dataBodyDataPoll](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#dataBodyDataPoll)|
***

# dataBodyDataText
### Описание
Расширенный формат текстового сообщения
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название  | Тип |  Описание      |
|-----------|-----|----------------|
| _type_    | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Тип сообщения - 'text' |
| _text_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Текст сообщения |
| _keyboard_ | [keyboard](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#keyboard) | Клавиатура сообщения, по умолчанию пустое |
### Пример
```ruby
var dataText = {
  type: 'text',
  text: 'Привет, это я!',
  keyboard:[ [{text:'я кнопка сообщения'}] ] 
};
```

***

# dataBodyDataContact
### Описание
Сообщение для пересылки контакта.
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название  | Тип |  Описание      |
|-----------|-----|----------------|
| _type_    | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Тип сообщения - 'contact' |
| _cid_    | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Идентификатор контакта |
| _text_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Текст сообщения, по умолчанию пустое |
| _keyboard_ | [keyboard](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#keyboard) | Клавиатура сообщения, по умолчанию пустое |
### Пример
```ruby
var dataContact = {
  type: 'contact',
  cid: 23,
  text: 'Это контакт.',
  keyboard:[ [{text:'я кнопка контакта'}] ] 
};
```

***

# dataBodyDataChannel
### Описание
Сообщение для пересылки канала.
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название  | Тип |  Описание      |
|-----------|-----|----------------|
| _type_    | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Тип сообщения - 'channel' |
| _chId_    | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Идентификатор канала |
| _text_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Текст сообщения, по умолчанию пустое |
| _keyboard_ | [keyboard](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#keyboard) | Клавиатура сообщения, по умолчанию пустое |
### Пример
```ruby
var dataChannel = {
  type: 'channel',
  chId: 18,
  text: 'Это канал.'
};
```

***

# dataBodyDataPublication
### Описание
Сообщение для пересылки публикации.
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название | Тип |  Описание      |
|----------|-----|----------------|
| _type_   | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Тип сообщения - 'publication' |
| _chId_   | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Идентификатор канала |
| _pubId_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Идентификатор публикации |
| _text_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Текст сообщения, по умолчанию пустое |
| _keyboard_ | [keyboard](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#keyboard) | Клавиатура сообщения, по умолчанию пустое |
### Пример
```ruby
var dataPub = {
  type: 'publication',
  chId: 18,
  pubId: 192,
  text: 'Информация о публикации.'
};
```

***

# dataBodyDataLocation
### Описание
Сообщение для пересылки геопозиции.
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название  | Тип |  Описание      |
|-----------|-----|----------------|
| _type_    | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Тип сообщения - 'location' |
| _latitude_  | [float](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#float) | Широта заданой точки |
| _longitude_ | [float](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#float) | Долгота заданой точки |
| _text_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Текст сообщения, по умолчанию пустое |
| _keyboard_ | [keyboard](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#keyboard) | Клавиатура сообщения, по умолчанию пустое |
### Пример
```ruby
var dataLoc = {
  type: 'location',
  latitude: 55.752905,
  longitude: 37.617228,
  text: 'Мы здесь.'
};
```
***

# dataBodyDataImage
### Описание
Сообщение для пересылки изображения.
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название  | Тип |  Описание      |
|-----------|-----|----------------|
| _type_    | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Тип сообщения - 'image' |
| _size_    | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Размер файла в байтах |
| _extension_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Расширение файла, по умолчанию пустое |
| _file_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Имя файла присвоенное сервером |
| _preview_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Уменьшенная копия изображения 250×250 в формате base64 (не используется если указан _previewFile_) |
| _previewFile_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Имя файла присвоенное сервером для уменьшенного изображения), по умолчанию пустое |
| _previewSize_ | [size](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#size) | Размеры уменьшенного изображения. Используется если указан параметр _previewFile_ |
| _text_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Текст сообщения, по умолчанию пустое |
| _keyboard_ | [keyboard](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#keyboard) | Клавиатура сообщения, по умолчанию пустое |
### Пример
```ruby
var dataImage = {
  type: 'Image',
  size: 2048,
  extension: 'jpeg',
  file:'7b3d31d1-b279-47bd-9a17-f9108d46a24b.enc',
  preview: 'vdCBvbmx5IGJ5IGhpcyByZWFzb24sIGJ1dCBieSB0'
};
```

***

# dataBodyDataVideo
### Описание
Сообщение для пересылки видео.
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название  | Тип |  Описание      |
|-----------|-----|----------------|
| _type_    | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Тип сообщения - 'video' |
| _size_    | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Размер файла в байтах |
| _extension_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Расширение файла, по умолчанию пустое |
| _file_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Имя файла присвоенное сервером |
| _preview_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Уменьшенная копия изображения 250×250 в формате base64 (не используется если указан _previewFile_) |
| _previewFile_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Имя файла присвоенное сервером для уменьшенного изображения для видео), по умолчанию пустое |
| _previewSize_ | [size](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#size) | Размеры уменьшенного изображения для видео. Используется если указан параметр _previewFile_ |
| _duration_ | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Продолжительность видео в секундах |
| _text_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Текст сообщения, по умолчанию пустое |
| _keyboard_ | [keyboard](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#keyboard) | Клавиатура сообщения, по умолчанию пустое |
### Пример
```ruby
var dataVideo = {
  type: 'video',
  size: 32422,
  extension: 'mpeg',
  file:'7b3d31d1-b279-47bd-9a17-f9108d43224b.enc',
  preview: 'vdCBvbmx5IGJ5IGhpcyByZWFzb24sIGJ1dCBi4321',
  duration: 12
};
```

***

# dataBodyDataAudio
### Описание
Сообщение для пересылки аудиофайла.
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название  | Тип |  Описание      |
|-----------|-----|----------------|
| _type_    | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Тип сообщения - 'audio' |
| _size_    | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Размер файла в байтах |
| _extension_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Расширение файла, по умолчанию пустое |
| _file_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Имя файла присвоенное сервером |
| _duration_ | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Продолжительность аудиофайла в секундах |
| _text_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Текст сообщения, по умолчанию пустое |
| _keyboard_ | [keyboard](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#keyboard) | Клавиатура сообщения, по умолчанию пустое |
### Пример
```ruby
var dataAudio = {
  type: 'audio',
  size: 14875,
  extension: 'mp3',
  file:'7b3d31d1-b279-47bd-9a17-f9108d43234452.enc'
  duration: 58
};
```
***

# dataBodyDataFile
### Описание
Сообщение для пересылки файла.
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры
| Название  | Тип |  Описание      |
|-----------|-----|----------------|
| _type_    | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Тип сообщения - 'file' |
| _size_    | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Размер файла в байтах |
| _name_    | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Имя файла без расширения |
| _extension_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Расширение файла, по умолчанию пустое |
| _file_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Имя файла присвоенное сервером |
| _text_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Текст сообщения, по умолчанию пустое |
| _keyboard_ | [keyboard](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#keyboard) | Клавиатура сообщения, по умолчанию пустое |
### Пример
```ruby
var dataFile = {
  type: 'file',
  size: 13399,
  name: 'Финансовый отчет',
  extension: 'doc',
  file:'7b3d31d1-b279-47bd-9a17-f9108d43233242.enc'
};
```
***

# dataBodyDataPoll
### Описание
Сообщение для пересылки опроса.
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object)
### Параметры

| Название  | Тип |  Описание      |
|-----------|-----|----------------|
| _type_    | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Тип сообщения - 'poll' |
| _pollId_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Идентификатор опроса |
| _topic_   | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Заголовок опроса |
| _answers_ | [arrayString](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#arrayString) | Массив вариантов ответа, максимум 6 ответов. |
| _keyboard_ | [keyboard](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#keyboard) | Клавиатура сообщения, по умолчанию пустое |
### Пример
```ruby
var dataPoll = {
  type: 'poll',
  pollId: 124,
  topic: 'Что это такое?',
  answers:['Это опрос','Это дерево','Затрудняюсь ответить']
};
```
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
| _'chat-user-added'_   | [dataBodySystemChatAdded](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#dataBodySystemChatAdded)       |
| _'chat-user-changed'_ | [dataBodySystemChatChanged](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#dataBodySystemChatChanged) |
| _'chat-user-deleted'_ | [dataBodySystemChatDeleted](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#dataBodySystemChatDeleted) |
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
| _editorId_ | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Идентификатор далившего контакт, по умолчанию пустое - учатсник беседы вышел сам |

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
cid, title, icon, pinMessage 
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