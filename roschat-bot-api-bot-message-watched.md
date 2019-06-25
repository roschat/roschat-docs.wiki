# Bot-Message-Watched

## Описание
Информирование сервера о просмотре сообщения

## Название
_bot-message-watched_ - просмотр сообщения, запрос от бота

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
| _not-found_   | Сообщение не найдено  |
| _unknown_     | Неизвестная ошибка               |

## Пример

```ruby
  var callback = function (data) {
    if(data.error){
      var err = data.error; // 'not-found'
    }
  };

  socket.emit('bot-message-watched', {id: 157}, callback);
```