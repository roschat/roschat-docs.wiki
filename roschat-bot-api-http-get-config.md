# getConfig

## Описание
Запрос конфигурации для клиента.

## Запрос
_ajax/config_ - URL запроса

## Параметры ответа
Ответ в формате объекта - JSON.

| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _webSocketsPort_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Порт протокола web-socket, для пересылки событий реализован на библиотеке [Socket.IO](https://github.com/socketio/socket.io)  |

## Пример

[http://example.ros.chat/ajax/config.json](http://example.ros.chat/ajax/config.json)


