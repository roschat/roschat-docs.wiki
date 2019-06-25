# Bot-Message-Received

## Описание
Уведомление о получении сообщения адресатом

## Название
_bot-message-received_ - получение сообщения, событие от сервера

## Параметры события
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _id_       | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор сообщения |

## Пример
```ruby
  socket.on('bot-message-received', function(data){
    var id  = data.id   // 156
  });
```
