# Bot-Get-Acs-Info

## Описание
Запрос ботом информации о пользователе РОСЧАТ из системы контроля и управления доступом (СКУД).

## Название
_bot-get-acs-info_ - информации о пользователе из СКУД, запрос от бота

## Параметры запроса
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _cid_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор пользователя                                            |


## Параметры ответа
| Название  | Тип    | Описание                                                        |
|-----------|--------|-----------------------------------------------------------------|
| _locations_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#acs-locations)    | Информация о фиксации прохода пользоваьеля через терминал СКУД  |
| _journal_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#acs-journal)    | Журнал пользователя  |

## Пример

```ruby
  var callback = function (data) {
    if(!data.id){ // error
      ...
    }
  };
  
  var dataBody = '{\'type\': \'text\', \'text\': \'Привет, это я!\', \'keyboard\': [ [{\'text\':\'я кнопка сообщения\'}] ]}';
  socket.emit('send-bot-message', { 
    cid: 16,
    dataType: 'data', 
    data: dataBody
  }, callback);
```