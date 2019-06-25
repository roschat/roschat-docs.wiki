# Send-Bot-Message

## Описание
Отправка ботом сообщения пользователю.

## Название
_send-bot-message_ - запрос отправки сообщения от бота

## Параметры запроса
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _cidType_  | [cidType](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#cidtype) | Тип беседы. По умолчанию 'user'|
| _cid_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор беседы                                            |
| _dataType_ | [dataType](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#datatype) | Тип данных сообщения. По умолчанию 'text'    |
| _data_     | [dataBody](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#databody)   | Данные сообщения                                                |
| _replyId_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор сообщения, на которое сформирован ответ.  По умолчанию отсутствует.   |


## Параметры ответа
| Название  | Тип    | Описание                                                        |
|-----------|--------|-----------------------------------------------------------------|
| _id_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)    | ид. сообщения. Если id отсутствует, значит не удалось отправить |


## Пример

```ruby
  // в разработке...
  var callback = function (data) {
    if(data.error){ // error: "bad-token"
      ...
    }
  };

  socket.emit('start-bot', {
    name:  "testBot",
    token: "7312FA1BE2EA65D616703B901F",
    callback
  });
```
