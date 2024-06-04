# Описание протокола клиента РОСЧАТ (API)

## Введение

РОСЧАТ это корпоративный мессенджер, который позволяет осуществлять гибкую коммуникацию сотрудников внутри компании. Помимо базового функционала мессенджера, в состав продукта так же входит интеграция с различными видами телекоммуникационного оборудования (VoIP, FXS, FXO и т. д.), а так же с системами радиосвязи TETRA. Ниже приведен АPI для реализации базового функционала обмена сообщениями.

## Транспорт

Протокол взаимодействия клиента с сервером РОСЧАТ реализован на библиотеке [Socket.IO](https://github.com/socketio/socket.io), обеспечивающей обмен данными между клиентом и сервером на основе событий в режиме реального времени. Сообщения передаются в формате [JSON](https://www.json.org/) с учетом регистра символов.

## С чего начать?
Для начала проектирования клиента, необходимо запросить параметры учетной записи у администратора РОСЧАТ или запросить демо версию сервера на сайте: [ros.chat](https://ros.chat/#demo). 

Для определения параметров подключения к серверу РОСЧАТ по протоколу реализованному на [Socket.IO](https://github.com/socketio/socket.io), клиенту необходимо предварительно выполнить запрос [/ajax/config.json](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-http-ajax-config.json) по протоколу [http](https://github.com/roschat/roschat-docs/wiki/roschat-bot-api-http). 

После успешного получения параметров соединения с сервером, осуществляется установка соединения по протоколу Socket.IO. Затем после установки соединия по протоклу Socket.IO, есть возможность дополнительно установить сессионный ключ для шифрования трафика. После [обмена ключем](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-transport-description) шифрования можно переходить к стадии авторизации клиента на сервере. В случае если шифрование трафика не требуется и достаточно SSL шифрования, допускается исключить из алгоритма авторизации обмен сессионным ключам.

## Шифрование данных

* [get-public-key](./roschat-client-api-get-public-key.md) - Запрос публичного ключа сервера.
* [get-public-key](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-get-public-key) - Запрос публичного ключа сервера.
* [set-session-key](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-set-session-key) - Отправка сессионного ключа для шифрования данных.

## Открытие сессии

* [login](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-login) - Запрос авторизации пользователя.
* [logout](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-logout) - Запрос закрытия сессии пользователя.

## Обмен сообщениями

* [send-message](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-send-message) - Отправка сообщения.
* [edit-message](https://github.com/roschat/roschat-docs/wiki/roschat-client-edit-send-message) - Редактирование сообщения.
* [message-event](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-message-event) - Уведомление об отправке/получении сообщения.
* [set-message-received](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-set-message-received) - Отправить статус сообщение получено.
* [set-message-watched](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-set-message-watched) - Отправить статус сообщение просмотрено.
* [set-message-deleted](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-set-message-deleted) - Отправить статус сообщение удалено.
* [set-message-reaction](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-set-message-reaction) - Отправить реакцию на сообщение.
* [message-change-event](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-message-change-event) - Уведомление об изменении сообщения.
* [message-update-event](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-message-update-event) - Уведомление об изменении содержимого сообщения.
* [message-reaction-event](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-message-reaction-event) - Уведомление о реакции на сообщение.
* [get-messages](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-get-messages) - Запрос истории сообщений.
* [get-message](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-get-message) - Запрос сообщенийя.
* [get-message-details](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-get-message-details) - Запрос деталей сообщения для группового чата.
* [get-messages-changes](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-get-messages-changes) - Запрос изменений сообщений.
* [get-messages-media](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-get-messages-medias) - Запрос медиа данных из истории сообщений.
* [get-messages-last-revision](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-get-messages-last-revision) - Запрос последней ревизии изменений сообщений.
* [get-unwatched-messages](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-get-unwatched-messages) - Запрос входящих не просмотренных сообщений.

## Чаты

* [add-chat](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-add-chat) - Создание чата (группового).
* [change-chat](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-change-chat) - Изменение параметров чата.
* [delete-chat](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-delete-chat) - Удаление чата и всех сообщений.
* [exit-chat](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-exit-chat) - Выход из чата.
* [get-chats-changes](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-get-chats-changes) - Запрос изменений в списке чатов.
* [get-chats-last-revision](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-get-chats-last-revision) - Запрос последней ревизии чатов.
* [chat-change-event](https://github.com/roschat/roschat-docs/wiki/roschat-client-api-chat-change-event) - Уведомление об изменении чата.