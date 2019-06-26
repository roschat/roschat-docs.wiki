# /ajax/config.json

## Описание
Запрос конфигурации для клиента

## Метод
### GET

## Запрос URL
[http://example.ros.chat/ajax/config.json](http://example.ros.chat/ajax/config.json)

## Параметры ответа
Ответ в формате объекта - [JSON](https://www.json.org/)

| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _webSocketsPort_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Порт протокола web-socket, используется для обработки событий реализованных на библиотеке [Socket.IO](https://github.com/socketio/socket.io) |

## Пример
```ruby
  {webSocketsPort: 8080}
```



