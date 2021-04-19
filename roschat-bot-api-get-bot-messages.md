# Get-Bot-Messages

## Описание
Запрос истории сообщений (начиная с последних записей в обратном порядке без учета удаленных сообщений).


## Название
_get-bot-messages_ - запрос истории сообщений, запрос от бота

## Параметры запроса
| Название   | Тип      | Описание                                                        |
|------------|----------|-----------------------------------------------------------------|
| _cidType_  | [cidType](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#cidtype) | Тип беседы, по умолчанию 'user'|
| _cid_      | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор беседы                                            |
| _id_       | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор сообщения |
| _dataType_ | [dataType](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#datatype) | Тип данных сообщения, по умолчанию 'text'    |
| _data_     | [dataBody](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#databody)   | Данные сообщения                                                |
| _senderId_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор контакта отправителя. Отсутствует для системных сообщений [dataBodySystem](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-system#databodysystem) |
| _replyId_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Идентификатор сообщения, на которое сформирован ответ, по умолчанию отсутствует |
| _receivedTime_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Число секунд с момента получения сообщения. Если отсутствует, значит сообщение еще не получено. |
| _watchedTime_  | [int](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-type#int)      | Число секунд с момента просмотра сообщения. Если отсутствует, значит сообщение еще не просмотрено. |

