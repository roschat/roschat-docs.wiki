# Delete-Bot-Conversation-Event

## Описание
Уведомление о удалении беседы с ботом.

## Название
_delete-bot-conversation-event_ - удаления беседы, событие от сервера

## Параметры события
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _cidType_  | [cidType](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#cidtype) | Тип беседы, по умолчанию 'user'|
| _cid_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор беседы                                            |

## Пример

```ruby
  socket.on('delete-bot-conversation-event', function(data){
    var cidType  = data.cidType,   // undefined
    var cid      = data.cid        // 16
  });
```