# Get-Bot-Chats-Last-Revision

## Описание
Запрос последней ревизии чатов.

## Название
_get-bot-chats-last-revision_ - запрос последней ревизии чатов, запрос от бота

## Параметры запроса
Отсутствуют

## Параметры ответа
| Название      | Тип    | Описание                         |
|---------------|--------|----------------------------------|
|   _rev_       | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Последняя ревизия изменений. |

## Пример

```ruby
  var callback = function (data) {
    if(data && data.rev){
      var rev = data.rev; // 51
    }
  };

  socket.emit('get-bot-messages-last-revision', {} , callback);
```