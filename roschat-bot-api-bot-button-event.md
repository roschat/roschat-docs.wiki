# Bot-Button-Event

## Описание
Уведомление при нажатии кнопки клавиатуры

## Название
_bot-button-event_ - нажатие кнопки клавиатуры, событие от сервера

## Параметры события
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _cidType_  | [cidType](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#cidtype) | Тип беседы. По умолчанию 'user'|
| _cid_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор беседы |
| _senderId_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Идентификатор участника групповой беседы. Для типа беседы 'user' пустое |
| _replyId_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор сообщения, на которое сформирован ответ.  По умолчанию отсутствует (клавиатура чата) |
| _callbackData_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string)      | Данные передаваемые боту при нажатии, по умолчанию отсутствует |

## Пример
```ruby
  socket.on('bot-button-event', function(data){
    var cidType      = data.cidType,     // undefined
    var cid          = data.cid,         // 16
    var replyId      = data.replyId,     // 156
    var callbackData = data.callbackData // 'button_1'
  });
```