# Get-Bot-Message-Details

## Описание
Запрос деталей сообщения для группового чата.


## Название
_get-bot-message-details_ - запрос деталей сообщения, запрос от бота

## Параметры запроса
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _cidType_  | [cidType](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#cidtype) | Тип беседы |
| _cid_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор беседы |
| _id_       | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор сообщения |

## Параметры ответа
| Название  | Тип    | Описание                                                        |
|-----------|--------|-----------------------------------------------------------------|
| _list_ | [messageDetailList](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#messageDetailList) | Список деталей сообщения по участникам чата |

```ruby
  var callback = function (data) {
    if(data && data.length){
      var cid          = data[0].cid;           // 16
      var receivedTime = data[0].receivedTime;  // 64
      var watchedTime  = data[0].watchedTime;   // undefined
      var deletedTime  = data[0].deletedTime;   // undefined
    }
  };
  
  socket.emit('get-bot-message-details', { 
    cid: 1,
    cidType: 'group',
    id: 234
  }, callback);
```
