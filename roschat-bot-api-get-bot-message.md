# Get-Bot-Message

## Описание
Запрос сообщения.


## Название
_get-bot-message_ - запрос сообщения, запрос от бота

## Параметры запроса
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _cidType_  | [cidType](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#cidtype) | Тип беседы, по умолчанию 'user'|
| _cid_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор беседы |
| _id_       | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор сообщения |

## Параметры ответа
| Название  | Тип    | Описание                                                        |
|-----------|--------|-----------------------------------------------------------------|
| _message_ | [message](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#message) | Сообщение чата |

```ruby
  var callback = function (data) {
    if(!data){ // error
      ...
    }
    var cidType  = data.cidType;   // undefined
    var cid      = data.cid;       // 16
    var id       = data.id;        // 156
    var dataType = data.dataType;  // 'data'
    var dataBody = data.data;      // '{\'type\': \'text\', \'text\': \'Привет, это я!\'}'
    var senderId = data.senderId;  // 23
    var replyId  = data.replyId;   // undefined
    var time     = data.time;      // 200
    var receivedTime = data.receivedTime;  // 15
    var watchedTime  = data.watchedTime;   // undefined
    var deletedTime  = data.deletedTime;   // undefined
  };
  
  socket.emit('get-bot-message', { 
    cid: 16,
    cidType: 'user',
    id: 156
  }, callback);
```
