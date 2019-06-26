# Set-Bot-Keyboard

## Описание
Запрос установки клавиатуры чата.

## Название
_set-bot-keyboard_ - клавиатуры чата, запрос от бота

## Параметры запроса
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _cidType_  | [cidType](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#cidtype) | Тип беседы. По умолчанию 'user'|
| _cid_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int) | Идентификатор беседы |
| _keyboard_ | [keyboard](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#keyboard) | Клавиатура сообщения, по умолчанию пустое |
| _action_   | [keyboardAction](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#keyboardAction) | действие с новой клавиатурой, по умолчанию 'none' |

## Параметры ответа
Отсутствуют

## Пример

```ruby
  var dataBody = '{\'type\': \'text\', \'text\': \'Привет, это я!\', \'keyboard\': [ [{\'text\':\'я кнопка сообщения\'}] ]}';
  socket.emit('set-bot-keyboard', {
    cid: 16,
    keyboard: [ [{ text:'я кнопка чата'}] ], 
    action: 'show'
  });

```