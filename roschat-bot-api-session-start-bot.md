# Start-Bot

## Описание
Открытие сессии бота по имени и сгенерированному ключу (токену).

## Название
_start-bot_ - начало сессии, запрос от бота

## Параметры запроса
| Название      | Тип    | Описание                  |
|---------------|--------|---------------------------|
| _name_        | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Уникальное имя бота       |
| _token_       | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Ключ для авторизации бота |


## Параметры ответа
| Название      | Тип    | Описание                         |
|---------------|--------|----------------------------------|
| _error_       | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Ошибка. По умолчанию ошибок нет. |

### Типы ошибок
| Тип           | Описание                         |
|---------------|----------------------------------|
| _'not-found'_   | Бот с заданным именем не найден  |
| _'bad-token'_   | Неверный ключ авторизации        |
| _'unknown'_     | Неизвестная ошибка               |

## Пример

```ruby
  var callback = function (data) {
    if(data.error){
      var err = data.error; // "bad-token"
    }
  };

  socket.emit('start-bot', {
    name:  "testBot",
    token: "7312FA1BE2EA65D616703B901F"
  }, callback);
```
