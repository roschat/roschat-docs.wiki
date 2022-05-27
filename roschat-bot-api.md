# Описание протокола ботов сервера РОСЧАТ

## Введение

В приложении РОСЧАТ реализована возможность работы пользователей с чат-ботами. Пользователь подписывается на выбранного бота из предложенного ему списка. Затем общение с ботом осуществляется в чате с расширенным для бота функционалом (клавиатуры чата и сообщения, команды управления и т.д.).

## Транспорт

Протокол взаимодействия бота с сервером РОСЧАТ реализован на библиотеке [Socket.IO](https://github.com/socketio/socket.io), обеспечивающей обмен данными между клиентом и сервером на основе событий в режиме реального времени. Сообщения передаются в формате [JSON](https://www.json.org/) с учетом регистра символов.

## С чего начать?
Для начала проектирования бота, необходимо запросить параметры учетной записи разработчика у администратора РОСЧАТ или запросить демо версию сервера на сайте: [ros.chat](https://ros.chat/#demo). 

После авторизации у разработчика появляется возможность создания учетной записи бота и генерации ключа для подключения к серверу. Подробнее о редактировании и создании бота см. [описание страницы разработчика](https://github.com/roschat/roschat-docs/wiki/roschat-page-developer). 

Для определения параметров подключения к серверу РОСЧАТ по протоколу реализованному на [Socket.IO](https://github.com/socketio/socket.io), клиенту необходимо предварительно выполнить запрос [/ajax/config.json](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-http-ajax-config.json) по протоколу [http](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-http). 

## Открытие сессии

* [start-bot](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-session-start-bot) - Открытие сессии бота.

## Обмен сообщениями

* [send-bot-message](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-send-bot-message) - Отправка сообщения.
* [bot-message-event](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-bot-message-event) - Входящие сообщение.
* [bot-message-received](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-bot-message-received) - Сообщение получено.
* [bot-message-watched](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-bot-message-watched) - Сообщение просмотрено.
* [delete-bot-message](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-delete-bot-message) - Сообщение удалено.
* [delete-bot-conversation-event](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-delete-bot-conversation-event) - Удаления чата пользователем.
* [get-bot-messages](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-get-bot-messages) - Запрос истории сообщений.
* [get-bot-message](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-get-bot-message) - Запрос сообщенийя.
* [get-bot-message-details](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-get-bot-message-details) - Запрос деталей сообщения для группового чата.
* [get-bot-messages-changes](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-get-bot-messages-changes) - Запрос изменений в истории сообщений.
* [get-bot-messages-last-revision](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-get-bot-messages-last-revision) - Запрос последней ревизии истории сообщений.
* [get-bot-unwatched-messages](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-get-bot-unwatched-messages) - Запрос входящих непросмотренных сообщений.

## Чаты

* [get-bot-chats-changes](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-get-bot-chats-changes) - Запрос изменений в списке чатов.
* [get-bot-chats-last-revision](https://github.com/roschat/roschat-docs/wiki/roschat-get-bot-chats-last-revision) - Запрос последней ревизии чатов.

## Клавиатура

* [set-bot-keyboard](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-set-bot-keyboard) - Изменение клавиатуры чата.
* [bot-button-event](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-bot-button-event) - Нажатие кнопки клавиатуры.

## Система контроля и управления доступом (СКУД)

* [bot-get-acs-info](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-bot-get-acs-info) - Запрос информации о пользователе РОСЧАТ из СКУД.

## Команды
Для передачи управляющий команд пользователь использует протокол [Обмен сообщениями](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api#%D0%9E%D0%B1%D0%BC%D0%B5%D0%BD-%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D0%BD%D0%B8%D1%8F%D0%BC%D0%B8). Команда _/start_ приходит автоматически при запуске пользователем чата с ботом. При удалении бота из чата или его удаления из групповой беседы отправляется команда _/stop_. Команды _/start_ и _/stop_ зарезервированы сервером РОСЧАТ и не могут быть использованы разработчиком бота.