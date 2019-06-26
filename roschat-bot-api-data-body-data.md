***
# dataBodyData
### Описание
Расширенный формат сообщения.
### Тип данных
[object](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#object), в зависимости от значения поля _type_ внутри объекта, имеет соответствующий формат объекта.

### Диапазон

| Заначение _type_   | Формат объекта          |
|--------------------|-------------------------|
| _'text'_           | [dataBodyDataText](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-data#dataBodyDataText) |
| _'contact'_        | [dataBodyDataContact](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-data#dataBodyDataContact) |
| _'channel'_        | [dataBodyDataChannel](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-data#dataBodyDataChannel) |
| _'publication'_    | [dataBodyDataPublication](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-data#dataBodyDataPublication)|
| _'location'_       | [dataBodyDataLocation](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-data#dataBodyDataLocation)|
| _'image'_          | [dataBodyDataImage](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-data#dataBodyDataImage)|
| _'video'_          | [dataBodyDataVideo](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-data#dataBodyDataVideo)|
| _'audio'_          | [dataBodyDataAudio](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-data#dataBodyDataAudio)|
| _'file'_           | [dataBodyDataFile](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-data#dataBodyDataFile)|
| _'poll'_           | [dataBodyDataPoll](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-data#dataBodyDataPoll)|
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
| _file_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Имя файла [присвоенное сервером](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-http-post-messages-data)|
| _preview_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Уменьшенная копия изображения 250×250 в формате base64 (не используется если указан _previewFile_) |
| _previewFile_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Имя файла [присвоенное сервером](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-http-post-messages-data) для уменьшенного изображения), по умолчанию пустое |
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
| _file_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Имя файла [присвоенное сервером](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-http-post-messages-data) |
| _preview_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Уменьшенная копия изображения 250×250 в формате base64 (не используется если указан _previewFile_) |
| _previewFile_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Имя файла [присвоенное сервером](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-http-post-messages-data) для уменьшенного изображения для видео), по умолчанию пустое |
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
| _file_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Имя файла [присвоенное сервером](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-http-post-messages-data) |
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
| _file_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Имя файла [присвоенное сервером](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-http-post-messages-data) |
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