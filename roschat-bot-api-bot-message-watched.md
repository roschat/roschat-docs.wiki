# Bot-Message-Watched

## Описание
Уведомление о просмотре сообщения адресатом

## Название
_bot-message-watched_ - просмотр сообщения, событие от сервера

## Параметры события
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _id_       | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор сообщения |

## Пример
```ruby
  socket.on('bot-message-watched', function(data){
    var id  = data.id   // 156
  });
```
