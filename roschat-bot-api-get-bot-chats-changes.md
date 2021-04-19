# Get-Bot-Chats-Changes

## Описание
Запрос изменений списка чатов.


## Название
_get-bot-chats-changes_ - запрос изменений списка чатов, запрос от бота

## Параметры запроса
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
|  _minRev_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Минимальная ревизия, с которой начинать выборку. Если указан 0, выборка всех бесед. |

## Параметры ответа
| Название  | Тип    | Описание                                                        |
|-----------|--------|-----------------------------------------------------------------|
| _list_    | [chatList](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#chatList) | Список чатов |

## Пример

```ruby
  var callback = function (data) {
    if(data && data.length){
      var cidType  = data[0].cidType;   // undefined
      var cid      = data[0].cid;       // 16
      var id       = data[0].id;        // 156
      var dataType = data[0].dataType;  // 'data'
      var dataBody = data[0].data;      // '{\'type\': \'text\', \'text\': \'Привет, это я!\'}'
      var senderId = data[0].senderId;  // 23
      var replyId  = data[0].replyId;   // undefined
      var time     = data[0].time;      // 200
      var receivedTime = data[0].receivedTime;  // 15
      var watchedTime  = data[0].watchedTime;   // undefined
      var deletedTime  = data[0].deletedTime;   // undefined
    }
  };
  
  socket.emit('get-bot-chats-changes', { 
    minRev: 56
  }, callback);
```