# Get-Public-Key

## Описание
Запрос публичного ключа сервера.

## Название
_get-public-key_ - запрос публичного ключа, запрос от клиента

## Параметры запроса
Отсутствуют

## Параметры ответа
| Название      | Тип    | Описание                         |
|---------------|--------|----------------------------------|
| _error_       | [errorEncryption](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-error#errorEncryption) | Ошибка, по умолчанию ошибок нет. |
| _publicKey_   | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Публичный ключ сервера. |


## Пример

```ruby
  var callback = function (data) {
    if(data.error){
      var err = data.error; // "bad-token"
    }
    const publicKey = data.publicKey; // "-----BEGIN PUBLIC KEY-----\nMIICIjANBgkqhkiG9w0BAQEFAAOCAg8AMIICCgKCAgEAv5nDL0f0....YIUINMtKohdMLPJxLt1rosCAwEAAQ==\n-----END PUBLIC KEY-----\n"
  };

  socket.emit('get-public-key', { }, callback);
```
