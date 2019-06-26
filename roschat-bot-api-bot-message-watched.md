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
| _error_       | [errorMessage](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-error#errorMessage) | Ошибка, по умолчанию ошибок нет  |

## Пример

```ruby
  var callback = function (data) {
    if(data.error){
      var err = data.error; // 'not-found'
    }
  };

  socket.emit('bot-message-received', {id: 157}, callback);
```

## Пример

```ruby
  var callback = function (data) {
    if(data.error){
      var err = data.error; // 'not-found'
    }
  };

  socket.emit('bot-message-watched', {id: 157}, callback);
```