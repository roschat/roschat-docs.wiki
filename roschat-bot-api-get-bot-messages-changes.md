# Get-Bot-Messages-Changes

## Описание
Запрос изменений истории сообщений.


## Название
_get-bot-messages-changes_ - запрос изменений истории сообщений, запрос от бота

## Параметры запроса
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _cidType_  | [cidType](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#cidtype) | Тип беседы |
| _cid_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор беседы |
| _minRev_   | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Номер ревизии, начиная с которой произвести выборку изменений. По умолчанию 0. |
| _endId_    | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор сообшения, которым будет завершена выборка изменений. Если 0 – то ограничения нет. По умолчанию 0. |



## Параметры ответа
| Название  | Тип    | Описание                                                        |
|-----------|--------|-----------------------------------------------------------------|
| _list_ | [messageChangesList](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#messageChangesList) | Список изменений истории сообщений |

```ruby
  var callback = function (data) {
    if(data && data.length){
      var id           = data[0].id;            // 102
      var rev          = data[0].rev;           // 51
      var receivedTime = data[0].receivedTime;  // 64
      var watchedTime  = data[0].watchedTime;   // undefined
      var deletedTime  = data[0].deletedTime;   // undefined
    }
  };
  
  socket.emit('get-bot-messages-changes', { 
    cid: 1,
    cidType: 'group',
    minRev: 50
  }, callback);
```