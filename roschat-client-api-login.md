# Login

## Описание
Запрос авторизации пользователя.

## Название
_login_ - Авторизация. Запрос от клиента.

## Параметры запроса
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _login_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Имя пользователя. Параметр используется только при первом подключении, затем следует использовать oauth2. |
| _password_ | [string](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#string) | Пароль пользователя |
| _client_ |  [sessionClientType](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#sessionClientType) | Тип клиента. По умолчанию 'pc' |
| _APILevel_ | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)  | Номер версии API клиента. По умолчанию 0 |
| _silentMode_ | [bool](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#bool)  |	Повторный логин устройства. По умолчанию false |
| _oauth2_ | [oauth2LoginParams](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#oauth2LoginParams) | Параметры сервера авторизации. Используется после успешной первой авторизации по login/password |

## Параметры ответа
| Название  | Тип    | Описание                                                        |
|-----------|--------|-----------------------------------------------------------------|
| _error_       | [errorSession2](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-error#errorSession2) | Ошибка, по умолчанию ошибок нет. |
| _uid_ | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)	| Идентификатор пользователя. |
| _APILevel_ | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Номер версии API сервера. По умолчанию 0. |
| _status_ | [sessionStatus](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#sessionStatus) | Статус авторизации. |
| _tokens_ | [oauth2LoginParams](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#oauth2LoginParams) | Токены для повторной авторизации. Возвращаются для oath2Type 'roschat' при первом входе по логину/паролю и после обновления токенов. |


## Пример

```ruby
  var callback = function (data) {
    if(data.error){
      var err = data.error; // "bad-login-psw"
    }
    const uid = data.uid; // 123
    const status = data.status; // "ok"
    const oauth2 = data.tokens; // {"type": "avanpost", "access_token": "eyJhbG...", "refresh_token": "c71OcA..."}
    const ServerAPILevel = data.APILevel; // 16
  };
  
  socket.emit('login', { 
    "login":"Петров",
    "password":"123456", 
    "client": "ios"
  }, callback);
```