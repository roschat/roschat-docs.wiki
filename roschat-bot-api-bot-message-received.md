# Bot-Message-Received

## Описание
Информирование сервера о получение сообщения

## Название
_bot-message-received_ - получение сообщения, запрос от бота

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

  socket.emit('bot-message-received', {id: 157}, callback);
```