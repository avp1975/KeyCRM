# KeyCRM OpenAPI documentation

### Version: 1.2.0

## Описание
Опис REST маршрутів для роботи з KeyCRM OpenAPI.<br><br> <b>Зверніть увагу:</b> <br> 1. Для авторизації потрібно передавати заголовок у форматі Bearer + <a href="https://help.keycrm.app/uk/process-automation-api-and-more/where-to-get-an-api-key" target="_blank">APIkey</a> (authorization:[Bearer `ваш-API-ключ`]); <br> 2. Є обмеження до 60 запитів на хвилину з однієї IP-адреси по API-ключу; <br> 3. Час у всіх сутностях використовується UTC (GMT+0) - при зчитуванні (GET-запити), при виборі (фільтрації) по часу створення сутності, а також при створенні сутностей (POST).

## Серверы
- **URL:** `https://openapi.keycrm.app/v1`
  - _Описание:_ Основний сервер API KeyCRM

## Авторизация
Тип: `http`
Схема: `bearer`
Формат: `JWT`

Для работы с API необходимо передавать заголовок:
`Authorization: Bearer YOUR_API_KEY`

## Разделы документации
Ниже приведен список файлов с подробным описанием методов по категориям:
- [Buyer](./Buyer.md)
- [Calls](./Calls.md)
- [Company](./Company.md)
- [Custom Fields](./Custom_Fields.md)
- [Offer](./Offer.md)
- [Order](./Order.md)
- [Payments](./Payments.md)
- [Pipelines](./Pipelines.md)
- [Products](./Products.md)
- [Storage](./Storage.md)
- [Users](./Users.md)
