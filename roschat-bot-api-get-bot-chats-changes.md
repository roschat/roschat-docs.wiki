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
      var cidType  = data[0].cidType;   // 'group'
      var cid      = data[0].cid;       // 16
      var rev      = data[0].rev;       // 48
      var name     = data[0].name;      // 'Group A'
      var icon     = data[0].icon;      // ''
      var contacts = data[0].contacts;  // [{cid:1, privilege:'admin'}]
      var settings = data[0].settings;  // '{}'
      var pinMessage   = data[0].pinMessage;   // 0
      var chatKeyboard = data[0].chatKeyboard; // undefined
      var lastMessage  = data[0].lastMessage;  // {id:156, dataType:'text', text:'Привет, это я!', senderId:23, time:200, receivedTime:62}
    }
  };
  
  socket.emit('get-bot-chats-changes', { 
    minRev: 56
  }, callback);
```