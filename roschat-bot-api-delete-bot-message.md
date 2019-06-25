# Delete-Bot-Message

## Описание
Запрос о удалении сообщения ботом

## Название
_delete-bot-message_ - просмотр сообщения, запрос от бота

## Параметры запроса
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _id_       | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор сообщения |

## Пример
```ruby
  socket.on('delete-bot-message', function(data){
    var id  = data.id   // 156
  });
```
