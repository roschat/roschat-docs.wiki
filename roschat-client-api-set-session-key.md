# Set-Session-Key

## Описание
Устанавливается сессионный ключ для шифрования данных. Передается в зашифрованном виде, для шифрования используется публичный ключ сервера ([get-public-key](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-get-public-key#get-public-key)) .

## Название
_set-session-key_ - установка сессионного ключа, запрос от клиента

## Параметры запроса
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _encSessionKey_  | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Зашифрованный сессионный ключ. |

## Параметры ответа
| Название  | Тип    | Описание                                                        |
|-----------|--------|-----------------------------------------------------------------|
| _error_       | [errorEncryption](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-error#errorEncryption) | Ошибка, по умолчанию ошибок нет. |

```ruby
  var callback = function (data) {
    if(data.error){
      var err = data.error; // "unknown"
    }
  };
  
  socket.emit('set-session-key', { 
    encSessionKey: 'k4o08OgVoVGqEJ/6oBzGmWvxnPLkWIwYAnnEAx39kjaNEAdAMItjvRQ51pRa2H8BaBYMd+ubB1UcvpOQa11PV7904MnaLx0GuYwisjGpZfaU5uxEuoMUXWC4PaaDNMS3RF24tfH6llSaGj'
  }, callback);
```
