# Delete-Bot-Message

## Описание
Запрос удаления сообщения ботом

## Название
_delete-bot-message_ - удаление сообщения, запрос от бота

## Параметры запроса
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _id_       | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор сообщения |

## Параметры ответа
| Название      | Тип    | Описание                         |
|---------------|--------|----------------------------------|
| _error_       | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Ошибка. По умолчанию ошибок нет  |

### Типы ошибок
| Тип           | Описание                         |
|---------------|----------------------------------|
| _'not-found'_   | Сообщение не найдено  |
| _'unknown'_     | Неизвестная ошибка               |

## Пример

```ruby
  var callback = function (data) {
    if(data.error){
      var err = data.error; // 'not-found'
    }
  };

  socket.emit('delete-bot-message', {id: 157}, callback);
```