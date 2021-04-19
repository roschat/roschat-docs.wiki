# Get-Bot-Messages

## Описание
Запрос истории сообщений (начиная с последних записей в обратном порядке без учета удаленных сообщений).


## Название
_get-bot-messages_ - запрос истории сообщений, запрос от бота

## Параметры запроса
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _cidType_  | [cidType](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#cidtype) | Тип беседы, по умолчанию 'user'|
| _cid_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор беседы |
| _beginId_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор, с которого начинается выборка сообщений. Если 0 – то с последней записи. По умолчанию 0. |
| _endId_    | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор, которым будет завершена выборка сообщений. Если 0 – то ограничения нет. По умолчанию 0. |
| _count_    | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Число запрашиваемых записей. Если 0 – то все записи. По умолчанию 0. |

## Параметры ответа
| Название  | Тип    | Описание                                                        |
|-----------|--------|-----------------------------------------------------------------|
| _list_    | [messageList](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#messageList)    | Список сообщений |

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
  
  socket.emit('get-bot-messages', { 
    cid: 16,
    cidType: 'user',
    beginId: 0, 
    count: 100
  }, callback);
```
