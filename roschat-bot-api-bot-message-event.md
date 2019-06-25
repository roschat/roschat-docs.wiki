# Bot-Message-Event

## Описание
Уведомление о входящем сообщении

## Название
_bot-message-event_ - входящие сообщение, событие от сервера

## Параметры события
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _cidType_  | [cidType](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#cidtype) | Тип беседы. По умолчанию 'user'|
| _cid_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор беседы                                            |
| _id_       | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор сообщения |
| _dataType_ | [dataType](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#datatype) | Тип данных сообщения. По умолчанию 'text'    |
| _data_     | [dataBody](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#databody)   | Данные сообщения                                                |
| _senderId_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор контакта отправителя. Отсутствует для системных сообщений [dataBodySystem](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-system#databodysystem) |
| _replyId_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор сообщения, на которое сформирован ответ.  По умолчанию отсутствует |

## Пример

```ruby
  socket.on('bot-message-event', function(data){
    var cidType  = data.cidType,   // undefined
    var cid      = data.cid,       // 16
    var id       = data.id,        // 156
    var dataType = data.dataType,  // 'data'
    var dataBody = data.data,      // '{\'type\': \'text\', \'text\': \'Привет, это я!\', \'keyboard\': [ [{\'text\':\'я кнопка сообщения\'}] ]}'
    var senderId = data.senderId,  // 23
    var replyId  = data.replyId    // undefined
  });
```
