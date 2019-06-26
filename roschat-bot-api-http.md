# Описание протокола HTTP сервера РОСЧАТ

## Введение

HTTP протокол используется для определения клиентом конфигурации сервера РОСЧАТ, а так же для обемна между пользователями различными типами файлов или документами.

## Методы

### GET

* [/ajax/config.json](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-http-ajax-config.json) - Запрос конфигурации для клиента
* [/messages/data/](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-http-get-messages-data) - Запрос 
файла, загруженного при отправке сообщения типа [dataBodyData](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-data-body-data#databodydata).

### POST

* [start-bot](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-session-start-bot) - Открытие сессии бота.
