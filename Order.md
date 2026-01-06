# Order

## Отримання списку замовлень

**Endpoint:** `GET /order`

Даний маршрут повертає список замовлень.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |
| include | query | No | string | Підключення додаткових асоціацій, розділені комами. Приклад: <strong>buyer,status,tags</strong> <br/><br/> Допустимі асоціації `buyer`, `products.offer`, `manager`, `tags`, `status`, `marketing`,  `payments`, `shipping.lastHistory`, `shipping.deliveryService`, `expenses`, `custom_fields`, `assigned` |
| sort | query | No | string | Сортування списку замовлень |
| filter | query | No | object | Фільтрація списку замовлень |

### Responses

**200:** Успішна відповідь. Результат у пагінованому вигляді. Значення ключа `id` з масиву можна використовувати для операцій `/order/{orderId}` як `orderId` параметр.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer (example: 22) # Ідентифікатор замовлення
    parent_id: integer (example: 1) # Ідентифікатор батьківського замовлення
    source_uuid: string (example: 4815162342) # Унікальний ідентифікатор замовлення із завантаженого джерела
    source_id: integer (example: 11) # Ідентифікатор джерела
    status_id: integer (example: 1) # Ідентифікатор статусу замовлення
    status_group_id: integer (example: 1) # Ідентифікатор групи статусу замовлення
    grand_total: number (example: 122.5) # Фінальна вартість
    promocode: string (example: MERRYCHRISTMAS) # Промо код
    total_discount: number (example: 30.5) # Сума знижки
    expenses_sum: number (example: 20.5) # Сума витрат
    shipping_price: number (example: 2.5) # Вартість доставки
    wrap_price: number (example: 3.5) # Вартість подарункової упаковки
    taxes: number (example: 2.5) # Сума податків
    manager_comment: string # Коментар менеджера
    buyer_comment: string (example: Hello from buyer) # Коментар клієнта менеджера
    gift_message: string (example: Happy Birthday Charlie) # Вітальне повідомлення
    is_gift: boolean (example: true) # Позначено як подарунок
    payment_status: string (example: paid) # Статус оплати
    last_synced_at: string (example: 2020-05-16 17:00:07) # Дата останньої синхронізації із джерелом в UTC форматі
    created_at: string (example: 2020-05-16 17:00:07) # Дата створення замовлення в системі в UTC форматі
    ordered_at: string (example: 2020-05-16 17:00:07) # Дата створення замовлення на джерелі в UTC форматі. Може не співпадати з `created_at`. При використанні фільтра по даті створення, вибірка робиться по цьому параметру
    updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни замовлення в UTC форматі
    closed_at: string (example: 2020-05-16 17:00:07) # Дата закриття замовлення в UTC форматі
    buyer: {
      id: integer (example: 1) # ID покупця в KeyCRM
      full_name: string (example: John Doe) # Повне ім'я покупця
      email: string (example: john.doe@mail.app) # E-mail покупця
      phone: string (example: +1 555-234-1234) # Телефон покупця
      company_id: integer (example: 112) # ID компанії зв'язаної с покупцем
      manager_id: integer (example: 12) # ID менеджера зв'язаного с покупцем
    } # Інформація про покупця. Повертається тільки, якщо вказати `include=buyer`
    products: Array<{
      name: string (example: Iphone XS max 256gb) # Назва товару
      sku: string (example: 001-242) # Артикул товару
      price: number (example: 124.5) # Ціна товару за одиницю
      price_sold: number (example: 124.5) # Ціна товару продажу за одиницю
      purchased_price: number (example: 124.5) # Ціна закупівлі товару за одиницю
      discount_percent: number (example: 11.5) # Знижка на товар у %
      discount_amount: number (example: 9.99) # Знижка на товар фіксована
      total_discount: number (example: 9.99) # Сумарна знижка на товар
      quantity: number (example: 1) # Кількість замовлених одиниць товару
      unit_type: string (example: кг) # Одиниці виміру товару. Якщо використовуються системні `шт`, то значення буде `null`
      upsale: boolean (example: true) # Допродаж (так/ні)
      comment: string (example: Наклеїти плівку) # Коментар до товару
      product_status_id: integer (example: 2) # ID статусу товару в замовленні
      picture: string (example: https://i.etsystatic.com/22591342/r/il/52142a/2285383547/il_570xN.2285383547_h8a2.jpg) # Посилання на зображеня товару
      properties: Array<{
        name: string (example: Color) # 
        value: string (example: Gold) # 
      }> # Атрибути товару. <br/> Важливо: Кожен атрибут мае включати в себе поля `name` і `value`. <br/> Атрибут без цих ключів буде ігноруватися 
      shipment_type: string (example: warehouse) # Тип відвантаження товару. Можливі значення: `warehouse` (склад) або `manufacturing` (виробництво)
      warehouse: {
        id: integer (example: 3) # Ідентифікатор складу
        name: string (example: Київ №1) # Назва складу
        description: string (example: Головний склад) # Опис складу
        is_active: boolean (example: true) # Ознака того, чи активний склад
      } # Інформація про склад відвантаження товару. Повертається тільки якщо `shipment_type === warehouse`
      offer: {
        id: integer (example: 22) # Ідентифікатор варіанту товару
        product_id: integer (example: 22) # Ідентифікатор товару до якого відноситься варіант
        sku: string (example: sku001) # SKU варіанту товару
        barcode: string (example: 11222111211) # Штрих-код товару
        price: number (example: 123.5) # Вартість варіанту товару
        purchased_price: number (example: 50.5) # Закупівельна вартість варіанту товару
        quantity: number (example: 98) # Загальна кількість залишків
        weight: number (example: 12.5) # Вага варіанту товару в системних одиницях
        length: number (example: 25.0) # Довжина варіанту товару в системних одиницях
        width: number (example: 10.0) # Ширина варіанту товару в системних одиницях
        height: number (example: 7.5) # Висота варіанту товару в системних одиницях
        properties: Array<{
          name: string (example: Color) # 
          value: string (example: Gol) # 
        }> # Властивості варіанту товару
      } # Інформація про товар в каталозі KeyCRM
    }> # Товари в замовленні. Повертаються тільки, якщо вказати `include=products.offer`
    manager: {
      id: integer (example: 1) # ID менеджера
      first_name: string (example: John) # Ім'я менеджера
      last_name: string (example: Doe) # Прізвище менеджера
      full_name: string (example: John Doe) # Повне ім'я менеджера
      username: string (example: johndoe) # Логін менеджера
      email: string (example: john.doe@mail.app) # E-mail менеджера
      phone: string (example: +1 555-234-1234) # Телефон менеджера
      role_id: integer (example: 2) # ID ролі менеджера
      status: string (example: active) # Статус менеджера. Можливі варіанти: active або blocked
      created_at: string (example: 2020-05-16 17:00:07) # Дата створення в UTC форматі
      updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни в UTC форматі
      last_logged_at: string (example: 2020-05-16 17:00:07) # Дата останньої логіну в UTC форматі
    } # Інформація про менеджера замовлення. Повертається тільки, якщо вказати `include=manager`
    tags: Array<{
      id: integer # Ідентифікатор тегу
      name: string (example: Hot) # Назва
      alias: string (example: hot) # Системна назва
      color: string (example: #FF0000) # Колір тегу в форматі HEX
      created_at: string (example: 2020-05-16 17:00:07) # Дата створення в UTC форматі
      updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни в UTC форматі
    }> # Теги в замовленні. Повертаються тільки, якщо вказати `include=tags`
    status: {
      id: integer # Ідентифікатор статусу
      name: string (example: Hot) # Назва
      alias: string (example: hot) # Системна назва
      is_active: boolean (example: true) # Стан активності
      group_id: integer (example: 1) # Ідентифікатор групи статусу
      is_closing_order: boolean (example: true) # Визначає, чи може замовлення бути відмічене як закрите після присвоения статуса
      is_reserved: boolean (example: true) # Визначає, чи статус зарезервований і чи може він бути видалений
      created_at: string (example: 2020-05-16 16:56:44) # Дата створення в UTC форматі
      updated_at: string (example: 2020-05-16 16:56:44) # Дата останньої зміни в UTC форматі
    } # Інформація про поточний статус замовлення. Повертається тільки, якщо вказати `include=status`
    marketing: {
      utm_source: string (example: facebook) # Джерело кампанії
      utm_medium: string (example: banner) # Тип трафіку
      utm_campaign: string (example: sale) # Назва кампанії
      utm_term: string (example: landing page) # Ключове слово
      utm_content: string (example: -30%) # Ідентифікатор оголошення
      created_at: string (example: 2020-05-16 16:56:44) # Дата створення в UTC форматі
      updated_at: string (example: 2020-05-16 16:56:44) # Дата останньої зміни в UTC форматі
    } # Інформація про UTM-мітки в замовленні. Повертається тільки, якщо вказати `include=marketing`
    payments: Array<{
      id: integer (example: 2233) # ID платежу в KeyCRM
      destination_id: integer (example: 2) # ID замовлення в KeyCRM
      payment_method_id: integer (example: 2) # ID методу платежу в KeyCRM
      amount: number (example: 123.5) # Сума платежу
      actual_currency: string (example: UAH) # Валюта платежу
      transaction_uuid: string (example: UD12345) # ID зовнішньої транзакції зв'язаної з платежем
      description: string (example: Авансовий платіж) # Коментар до платежу
      status: string (example: paid) # Статус оплати
      fiscal_result: {} # Інформація про результат фіскалізації платежу
      payment_date: string (example: 2021-02-21 14:44:00) # Дата і час платежу
      created_at: string (example: 2020-05-16 17:00:07) # Дата створення платежу в UTC форматі
      updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни платежу в UTC форматі
    }> # Платежі в замовленні. Повертаються тільки, якщо вказати `include=payments`
    shipping: {
      delivery_service_id: integer (example: 1) # ID служби доставки в KeyCRM
      tracking_code: string (example: 20450644192161) # Трекінг-код замовлення
      shipping_status: string (example: invoice) # Статус доставки замовлення
      shipping_address_city: string (example: Kyiv) # Місто доставки
      shipping_address_country: string (example: Ukraine) # Країна доставки
      shipping_address_country_code: string (example: UA) # Код країни доставки
      shipping_address_region: string (example: Kyivska) # Область, штат, регіон
      shipping_address_zip: string (example: 50000) # Індекс
      shipping_secondary_line: string # Додаткова адреса
      shipping_receive_point: string (example: Склад #12) # Точка видачі замовлення
      recipient_full_name: string (example: Ann Doe) # Ім'я отримувача (якщо відрізняється від покупця)
      recipient_phone: string (example: +1 555-234-7777) # Номер телефону отримувача (якщо відрізняється від покупця)
      shipping_date_actual: string (example: 2023-04-21T00:00:00.000000Z) # Дата доставки / відправки
    } # Інформація про доставку. Повертається тільки заповнені, якщо вказати `include=shipping`
    expenses: Array<{
      id: integer (example: 2233) # ID витрати в KeyCRM
      destination_id: integer (example: 2) # ID замовлення в KeyCRM
      expense_type_id: integer (example: 2) # ID типу витрати в KeyCRM
      amount: number (example: 123.5) # Сума витрати
      actual_currency: string (example: UAH) # Валюта витрати
      transaction_uuid: string (example: UD12345) # ID зовнішньої транзакції зв'язаної з витратою
      description: string (example: Доставка) # Коментар до витрати
      status: string (example: paid) # Статус оплати
      payment_date: string (example: 2021-02-21 14:44:00) # Дата і час витрати
      created_at: string (example: 2020-05-16 17:00:07) # Дата створення витрати в UTC форматі
      updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни витрати в UTC форматі
    }> # Витрати в замовленні. Повертаються тільки, якщо вказати `include=expenses`
    custom_fields: Array<{
      id: integer (example: 123) # ID поля в системі
      uuid: string (example: OR_1037) # Зовнішній ідентифікатор поля
      name: string (example: Кличка) # Назва поля
      type: string (example: text) # Тип поля. Можливі значення: `link (посилання)`, `select (список/мультисписок)`, `switcher (так/ні)`, `float (число)`, `number (ціле число)`, `textarea (текст)`, `text (рядок)`, `date (дата)`, `datetime (дата і час)`
      value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` повертається масив рядків.
    }> # Користувацькі поля в замовленні. Повертаються тільки заповнені, якщо вказати `include=custom_fields`
    assigned: Array<{
      id: integer (example: 1) # ID користувача
      first_name: string (example: John) # Ім'я користувача
      last_name: string (example: Doe) # Прізвище користувача
      full_name: string (example: John Doe) # Повне ім'я користувача
      username: string (example: johndoe) # Логін користувача
      email: string (example: john.doe@mail.app) # E-mail користувача
      phone: string (example: +1 555-234-1234) # Телефон користувача
      role: {
        id: integer (example: 1) # ID ролі користувача
        name: string (example: Адміністратор) # Назва ролі користувача
        alias: string (example: administrator) # Аліас ролі користувача
      } # Інформація про роль користувача
      status: string (example: active) # Статус користувача. Можливі варіанти: active або blocked
      created_at: string (example: 2020-05-16 17:00:07) # Дата створення в UTC форматі
      updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни в UTC форматі
      last_logged_at: string (example: 2020-05-16 17:00:07) # Дата останньої логіну в UTC форматі
    }> # Відповідальні користувачі в замовленні. Повертаються тільки, якщо вказати `include=assigned`
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**401:** Помилка авторизації.

---

## Створення нового замовлення

**Endpoint:** `POST /order`

Даний маршрут створює нове замовлення.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |

### Request Body

**Content-Type:** `application/json`

```json
{
  source_id: integer (example: 1) # Ідентифікатор джерела. Обов'язкове поле
  source_uuid: string (example: 115) # Номер замовлення у джерелі
  buyer_comment: string (example: I want this sentence to be my `buyer` comment on KeyCRM) # Коментар покупця
  manager_id: integer (example: 1) # Ідентифікатор відповідального менеджера
  manager_comment: string (example: Handle till weekend) # Коментар менеджера
  promocode: string (example: MERRYCHRISTMAS) # Промо код
  discount_percent: number (example: 11.5) # Знижка на замовлення у %
  discount_amount: number (example: 9.99) # Знижка на замовлення фіксована
  shipping_price: number (example: 2.5) # Вартість доставки
  wrap_price: number (example: 3.5) # Вартість подарункової упаковки
  gift_message: string (example: Вітаємо з ДР!) # Привітальне повідомлення
  is_gift: boolean (example: true) # Ознака, що замовлення для подарунку
  gift_wrap: boolean (example: true) # Ознака, що потрібна подарункова упаковка
  taxes: number (example: 2.5) # Сума податків
  ordered_at: string (example: 2021-12-21 14:44:00) # Дата і час замовлення. Якщо не передається, буде використаний поточний час
  buyer: {
    full_name: string (example: John Doe) # 
    email: string (example: john.doe@mail.app) # 
    phone: string (example: +1 555-234-1234) # Телефон рекомендуємо передавати в міжнародному форматі з плюсом
  } # 
  shipping: {
    delivery_service_id: integer (example: 1) # ID служби доставки у KeyCRM
    tracking_code: string (example: 530005665555556) # Трек-номер відправлення служби доставки
    shipping_service: string (example: Нова Пошта) # Назва служби доставки
    shipping_address_city: string (example: Kyiv) # 
    shipping_address_country: string (example: Ukraine) # 
    shipping_address_region: string (example: Kyivska) # Область, штат, регіон
    shipping_address_zip: string (example: 50000) # 
    shipping_secondary_line: string # 
    shipping_receive_point: string (example: Склад #12) # Точка видачі замовлення
    recipient_full_name: string (example: Ann Doe) # Ім'я отримувача (якщо відрізняється від покупця)
    recipient_phone: string (example: +1 555-234-7777) # Номер телефону отримувача (якщо відрізняється від покупця). Рекомендуємо передавати в міжнародному форматі з плюсом
    warehouse_ref: string (example: 1ec09d2e-e1c2-11e3-8c4a-0050568002cf) # UUID складу Нової Пошти (обов'язково з параметром delivery_service_id - ID служби доставки НП в СРМ)
    shipping_date: string (example: 2023-12-21) # Дата доставки / відправки
  } # 
  marketing: {
    utm_source: string (example: facebook) # Джерело кампанії
    utm_medium: string (example: banner) # Тип трафіку
    utm_campaign: string (example: sale) # Назва кампанії
    utm_term: string (example: landing page) # Ключове слово
    utm_content: string (example: -30%) # Ідентифікатор оголошення
  } # 
  products: Array<{
    sku: string (example: 001-242) # Артикул товару
    price: number (example: 124.5) # Ціна товару за одиницю
    purchased_price: number (example: 100) # Ціна закупки товару за одиницю
    discount_percent: number (example: 11.5) # Знижка на товар у %
    discount_amount: number (example: 9.99) # Знижка на товар фіксована
    quantity: number (example: 1) # Кількість замовлених одиниць товару
    unit_type: string (example: кг) # Одиниці виміру товару
    name: string (example: Iphone XS max 256gb) # Назва товару
    comment: string (example: Наклеїти плівку) # Коментар до товару
    picture: string (example: https://i.etsystatic.com/22591342/r/il/52142a/2285383547/il_570xN.2285383547_h8a2.jpg) # Посилання на зображеня товару
    properties: Array<{
      name: string (example: Color) # 
      value: string (example: Gold) # 
    }> # Атрибути товару. <br/> Важливо: Кожен атрибут мае включати в себе поля `name` і `value`. <br/> Атрибут без цих ключів буде ігноруватися 
  }> # 
  payments: Array<{
    payment_method_id: integer (example: 2) # ID методу платежу в KeyCRM, обов'язковий параметр, якщо `payment_method` не заданий
    payment_method: string (example: Apple Pay) # Назва методу платежу, обов'язковий параметр, якщо `payment_method_id` не заданий
    amount: number (example: 123.5) # Сума платежу
    description: string (example: Авансовий платіж) # Коментар до платежу
    payment_date: string (example: 2021-02-21 14:44:00) # Дата і час платежу. Якщо не передається, буде використаний поточний час
    status: string (example: not_paid) #  Допустимі значення:
 - paid
 - not_paid
 - canceled
 
 
  }> # 
  custom_fields: Array<{
    uuid: string (example: OR_1037) # Зовнішній ідентифікатор поля
    value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` передавати масив рядків.
  }> # Користувацькі поля в замовленні
}
```

### Responses

**201:** Успішна відповідь від сервера.

```json
{
  id: integer (example: 22) # Ідентифікатор замовлення
  parent_id: integer (example: 1) # Ідентифікатор батьківського замовлення
  source_uuid: string (example: 4815162342) # Унікальний ідентифікатор замовлення із завантаженого джерела
  source_id: integer (example: 11) # Ідентифікатор джерела
  status_id: integer (example: 1) # Ідентифікатор статусу замовлення
  status_group_id: integer (example: 1) # Ідентифікатор групи статусу замовлення
  grand_total: number (example: 122.5) # Фінальна вартість
  promocode: string (example: MERRYCHRISTMAS) # Промо код
  total_discount: number (example: 30.5) # Сума знижки
  expenses_sum: number (example: 20.5) # Сума витрат
  shipping_price: number (example: 2.5) # Вартість доставки
  wrap_price: number (example: 3.5) # Вартість подарункової упаковки
  taxes: number (example: 2.5) # Сума податків
  manager_comment: string # Коментар менеджера
  buyer_comment: string (example: Hello from buyer) # Коментар клієнта менеджера
  gift_message: string (example: Happy Birthday Charlie) # Вітальне повідомлення
  is_gift: boolean (example: true) # Позначено як подарунок
  payment_status: string (example: paid) # Статус оплати
  last_synced_at: string (example: 2020-05-16 17:00:07) # Дата останньої синхронізації із джерелом в UTC форматі
  created_at: string (example: 2020-05-16 17:00:07) # Дата створення замовлення в UTC форматі
  updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни замовлення в UTC форматі
  closed_at: string (example: 2020-05-16 17:00:07) # Дата закриття замовлення в UTC форматі
}
```

**401:** Помилка авторизації.

---

## Створення нових замовлень списком

**Endpoint:** `POST /order/import`

Даний маршрут дозволяє створювати нові замовлення списком, до 50 шт. за один запит.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |

### Request Body

**Content-Type:** `application/json`

```json
{
  orders: Array<{
    source_id: integer (example: 1) # Ідентифікатор джерела. Обов'язкове поле
    source_uuid: string (example: 115) # Номер замовлення у джерелі
    buyer_comment: string (example: I want this sentence to be my `buyer` comment on KeyCRM) # Коментар покупця
    manager_comment: string (example: Handle till weekend) # Коментар менеджера
    promocode: string (example: MERRYCHRISTMAS) # Промо код
    discount_percent: number (example: 11.5) # Знижка на замовлення у %
    discount_amount: number (example: 9.99) # Знижка на замовлення фіксована
    shipping_price: number (example: 2.5) # Вартість доставки
    wrap_price: number (example: 3.5) # Вартість подарункової упаковки
    taxes: number (example: 2.5) # Сума податків
    ordered_at: string (example: 2021-12-21 14:44:00) # Дата і час замовлення. Якщо не передається, буде використаний поточний час
    buyer: {
      full_name: string (example: John Doe) # 
      email: string (example: john.doe@mail.app) # 
      phone: string (example: +1 555-234-1234) # Телефон рекомендуємо передавати в міжнародному форматі з плюсом
    } # 
    shipping: {
      delivery_service_id: integer (example: 1) # ID служби доставки у KeyCRM
      tracking_code: string (example: 530005665555556) # Трек-номер відправлення служби доставки
      shipping_address_city: string (example: Kyiv) # 
      shipping_address_country: string (example: Ukraine) # 
      shipping_address_region: string (example: Kyivska) # Область, штат, регіон
      shipping_address_zip: string (example: 50000) # 
      shipping_secondary_line: string # 
      shipping_receive_point: string (example: Склад #12) # Точка видачі замовлення
      recipient_full_name: string (example: Ann Doe) # Ім'я отримувача (якщо відрізняється від покупця)
      recipient_phone: string (example: +1 555-234-7777) # Номер телефону отримувача (якщо відрізняється від покупця). Рекомендуємо передавати в міжнародному форматі з плюсом.
      warehouse_ref: string (example: 1ec09d2e-e1c2-11e3-8c4a-0050568002cf) # UUID складу Нової Пошти (обов'язково з параметром delivery_service_id - ID служби доставки НП в СРМ)
      shipping_date: string (example: 2023-12-21) # Дата доставки / відправки
    } # 
    marketing: {
      utm_source: string (example: facebook) # Джерело кампанії
      utm_medium: string (example: banner) # Тип трафіку
      utm_campaign: string (example: sale) # Назва кампанії
      utm_term: string (example: landing page) # Ключове слово
      utm_content: string (example: -30%) # Ідентифікатор оголошення
    } # 
    products: Array<{
      sku: string (example: 001-242) # Артикул товару
      price: number (example: 124.5) # Ціна товару за одиницю
      purchased_price: number (example: 100) # Ціна закупки товару за одиницю
      discount_percent: number (example: 11.5) # Знижка на товар у %
      discount_amount: number (example: 9.99) # Знижка на товар фіксована
      quantity: number (example: 1) # Кількість замовлених одиниць товару
      unit_type: string (example: кг) # Одиниці виміру товару
      name: string (example: Iphone XS max 256gb) # Назва товару
      comment: string (example: Наклеїти плівку) # Коментар до товару
      picture: string (example: https://i.etsystatic.com/22591342/r/il/52142a/2285383547/il_570xN.2285383547_h8a2.jpg) # Посилання на зображеня товару
      properties: Array<{
        name: string (example: Color) # 
        value: string (example: Gold) # 
      }> # Атрибути товару. <br/> Важливо: Кожен атрибут мае включати в себе поля `name` і `value`. <br/> Атрибут без цих ключів буде ігноруватися 
    }> # Масив з товарами
    payments: Array<{
      payment_method_id: integer (example: 2) # ID методу платежу в KeyCRM, обов'язковий параметр, якщо `payment_method` не заданий
      payment_method: string (example: Apple Pay) # Назва методу платежу, обов'язковий параметр, якщо `payment_method_id` не заданий
      amount: number (example: 123.5) # Сума платежу
      description: string (example: Авансовий платіж) # Коментар до платежу
      payment_date: string (example: 2021-02-21 14:44:00) # Дата і час платежу. Якщо не передається, буде використаний поточний час
      status: string (example: not_paid) #  Допустимі значення:
 - paid
 - not_paid
 - canceled

 
    }> # Масив з платежами
    custom_fields: Array<{
      uuid: string (example: OR_1037) # Зовнішній ідентифікатор поля
      value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` передавати масив рядків.
    }> # Користувацькі поля в замовленні
  }> # 
}
```

### Responses

**201:** Успішна відповідь від сервера.

**401:** Помилка авторизації.

---

## Отримання сутності замовлення за ідентифікатором

**Endpoint:** `GET /order/{orderId}`

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| orderId | path | Yes | string | Ідентифікатор замовлення |
| Accept | header | No | string | application/json |
| include | query | No | string | Підключення додаткових асоціацій, розділені комами. Приклад: <strong>buyer,status,tags</strong> <br/><br/> Допустимі асоціації `buyer`, `products.offer`, `manager`, `tags`, `status`, `marketing`,  `payments`, `shipping.lastHistory`, `shipping.deliveryService`, `expenses`, `custom_fields`, `assigned` |

### Responses

**200:** Успішна відповідь від сервера.

```json
{
  id: integer (example: 22) # Ідентифікатор замовлення
  parent_id: integer (example: 1) # Ідентифікатор батьківського замовлення
  source_uuid: string (example: 4815162342) # Унікальний ідентифікатор замовлення із завантаженого джерела
  source_id: integer (example: 11) # Ідентифікатор джерела
  status_id: integer (example: 1) # Ідентифікатор статусу замовлення
  status_group_id: integer (example: 1) # Ідентифікатор групи статусу замовлення
  grand_total: number (example: 122.5) # Фінальна вартість
  promocode: string (example: MERRYCHRISTMAS) # Промо код
  total_discount: number (example: 30.5) # Сума знижки
  expenses_sum: number (example: 20.5) # Сума витрат
  shipping_price: number (example: 2.5) # Вартість доставки
  wrap_price: number (example: 3.5) # Вартість подарункової упаковки
  taxes: number (example: 2.5) # Сума податків
  manager_comment: string # Коментар менеджера
  buyer_comment: string (example: Hello from buyer) # Коментар клієнта менеджера
  gift_message: string (example: Happy Birthday Charlie) # Вітальне повідомлення
  is_gift: boolean (example: true) # Позначено як подарунок
  payment_status: string (example: paid) # Статус оплати
  last_synced_at: string (example: 2020-05-16 17:00:07) # Дата останньої синхронізації із джерелом в UTC форматі
  created_at: string (example: 2020-05-16 17:00:07) # Дата створення замовлення в системі в UTC форматі
  ordered_at: string (example: 2020-05-16 17:00:07) # Дата створення замовлення на джерелі в UTC форматі. Може не співпадати з `created_at`. При використанні фільтра по даті створення, вибірка робиться по цьому параметру
  updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни замовлення в UTC форматі
  closed_at: string (example: 2020-05-16 17:00:07) # Дата закриття замовлення в UTC форматі
  buyer: {
    id: integer (example: 1) # ID покупця в KeyCRM
    full_name: string (example: John Doe) # Повне ім'я покупця
    email: string (example: john.doe@mail.app) # E-mail покупця
    phone: string (example: +1 555-234-1234) # Телефон покупця
    company_id: integer (example: 112) # ID компанії зв'язаної с покупцем
    manager_id: integer (example: 12) # ID менеджера зв'язаного с покупцем
  } # Інформація про покупця. Повертається тільки, якщо вказати `include=buyer`
  products: Array<{
    name: string (example: Iphone XS max 256gb) # Назва товару
    sku: string (example: 001-242) # Артикул товару
    price: number (example: 124.5) # Ціна товару за одиницю
    price_sold: number (example: 124.5) # Ціна товару продажу за одиницю
    purchased_price: number (example: 124.5) # Ціна закупівлі товару за одиницю
    discount_percent: number (example: 11.5) # Знижка на товар у %
    discount_amount: number (example: 9.99) # Знижка на товар фіксована
    total_discount: number (example: 9.99) # Сумарна знижка на товар
    quantity: number (example: 1) # Кількість замовлених одиниць товару
    unit_type: string (example: кг) # Одиниці виміру товару. Якщо використовуються системні `шт`, то значення буде `null`
    upsale: boolean (example: true) # Допродаж (так/ні)
    comment: string (example: Наклеїти плівку) # Коментар до товару
    product_status_id: integer (example: 2) # ID статусу товару в замовленні
    picture: string (example: https://i.etsystatic.com/22591342/r/il/52142a/2285383547/il_570xN.2285383547_h8a2.jpg) # Посилання на зображеня товару
    properties: Array<{
      name: string (example: Color) # 
      value: string (example: Gold) # 
    }> # Атрибути товару. <br/> Важливо: Кожен атрибут мае включати в себе поля `name` і `value`. <br/> Атрибут без цих ключів буде ігноруватися 
    shipment_type: string (example: warehouse) # Тип відвантаження товару. Можливі значення: `warehouse` (склад) або `manufacturing` (виробництво)
    warehouse: {
      id: integer (example: 3) # Ідентифікатор складу
      name: string (example: Київ №1) # Назва складу
      description: string (example: Головний склад) # Опис складу
      is_active: boolean (example: true) # Ознака того, чи активний склад
    } # Інформація про склад відвантаження товару. Повертається тільки якщо `shipment_type === warehouse`
    offer: {
      id: integer (example: 22) # Ідентифікатор варіанту товару
      product_id: integer (example: 22) # Ідентифікатор товару до якого відноситься варіант
      sku: string (example: sku001) # SKU варіанту товару
      barcode: string (example: 11222111211) # Штрих-код товару
      price: number (example: 123.5) # Вартість варіанту товару
      purchased_price: number (example: 50.5) # Закупівельна вартість варіанту товару
      quantity: number (example: 98) # Загальна кількість залишків
      weight: number (example: 12.5) # Вага варіанту товару в системних одиницях
      length: number (example: 25.0) # Довжина варіанту товару в системних одиницях
      width: number (example: 10.0) # Ширина варіанту товару в системних одиницях
      height: number (example: 7.5) # Висота варіанту товару в системних одиницях
      properties: Array<{
        name: string (example: Color) # 
        value: string (example: Gol) # 
      }> # Властивості варіанту товару
    } # Інформація про товар в каталозі KeyCRM
  }> # Товари в замовленні. Повертаються тільки, якщо вказати `include=products.offer`
  manager: {
    id: integer (example: 1) # ID менеджера
    first_name: string (example: John) # Ім'я менеджера
    last_name: string (example: Doe) # Прізвище менеджера
    full_name: string (example: John Doe) # Повне ім'я менеджера
    username: string (example: johndoe) # Логін менеджера
    email: string (example: john.doe@mail.app) # E-mail менеджера
    phone: string (example: +1 555-234-1234) # Телефон менеджера
    role_id: integer (example: 2) # ID ролі менеджера
    status: string (example: active) # Статус менеджера. Можливі варіанти: active або blocked
    created_at: string (example: 2020-05-16 17:00:07) # Дата створення в UTC форматі
    updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни в UTC форматі
    last_logged_at: string (example: 2020-05-16 17:00:07) # Дата останньої логіну в UTC форматі
  } # Інформація про менеджера замовлення. Повертається тільки, якщо вказати `include=manager`
  tags: Array<{
    id: integer # Ідентифікатор тегу
    name: string (example: Hot) # Назва
    alias: string (example: hot) # Системна назва
    color: string (example: #FF0000) # Колір тегу в форматі HEX
    created_at: string (example: 2020-05-16 17:00:07) # Дата створення в UTC форматі
    updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни в UTC форматі
  }> # Теги в замовленні. Повертаються тільки, якщо вказати `include=tags`
  status: {
    id: integer # Ідентифікатор статусу
    name: string (example: Hot) # Назва
    alias: string (example: hot) # Системна назва
    is_active: boolean (example: true) # Стан активності
    group_id: integer (example: 1) # Ідентифікатор групи статусу
    is_closing_order: boolean (example: true) # Визначає, чи може замовлення бути відмічене як закрите після присвоения статуса
    is_reserved: boolean (example: true) # Визначає, чи статус зарезервований і чи може він бути видалений
    created_at: string (example: 2020-05-16 16:56:44) # Дата створення в UTC форматі
    updated_at: string (example: 2020-05-16 16:56:44) # Дата останньої зміни в UTC форматі
  } # Інформація про поточний статус замовлення. Повертається тільки, якщо вказати `include=status`
  marketing: {
    utm_source: string (example: facebook) # Джерело кампанії
    utm_medium: string (example: banner) # Тип трафіку
    utm_campaign: string (example: sale) # Назва кампанії
    utm_term: string (example: landing page) # Ключове слово
    utm_content: string (example: -30%) # Ідентифікатор оголошення
    created_at: string (example: 2020-05-16 16:56:44) # Дата створення в UTC форматі
    updated_at: string (example: 2020-05-16 16:56:44) # Дата останньої зміни в UTC форматі
  } # Інформація про UTM-мітки в замовленні. Повертається тільки, якщо вказати `include=marketing`
  payments: Array<{
    id: integer (example: 2233) # ID платежу в KeyCRM
    destination_id: integer (example: 2) # ID замовлення в KeyCRM
    payment_method_id: integer (example: 2) # ID методу платежу в KeyCRM
    amount: number (example: 123.5) # Сума платежу
    actual_currency: string (example: UAH) # Валюта платежу
    transaction_uuid: string (example: UD12345) # ID зовнішньої транзакції зв'язаної з платежем
    description: string (example: Авансовий платіж) # Коментар до платежу
    status: string (example: paid) # Статус оплати
    fiscal_result: {} # Інформація про результат фіскалізації платежу
    payment_date: string (example: 2021-02-21 14:44:00) # Дата і час платежу
    created_at: string (example: 2020-05-16 17:00:07) # Дата створення платежу в UTC форматі
    updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни платежу в UTC форматі
  }> # Платежі в замовленні. Повертаються тільки, якщо вказати `include=payments`
  shipping: {
    delivery_service_id: integer (example: 1) # ID служби доставки в KeyCRM
    tracking_code: string (example: 20450644192161) # Трекінг-код замовлення
    shipping_status: string (example: invoice) # Статус доставки замовлення
    shipping_address_city: string (example: Kyiv) # Місто доставки
    shipping_address_country: string (example: Ukraine) # Країна доставки
    shipping_address_country_code: string (example: UA) # Код країни доставки
    shipping_address_region: string (example: Kyivska) # Область, штат, регіон
    shipping_address_zip: string (example: 50000) # Індекс
    shipping_secondary_line: string # Додаткова адреса
    shipping_receive_point: string (example: Склад #12) # Точка видачі замовлення
    recipient_full_name: string (example: Ann Doe) # Ім'я отримувача (якщо відрізняється від покупця)
    recipient_phone: string (example: +1 555-234-7777) # Номер телефону отримувача (якщо відрізняється від покупця)
    shipping_date_actual: string (example: 2023-04-21T00:00:00.000000Z) # Дата доставки / відправки
  } # Інформація про доставку. Повертається тільки заповнені, якщо вказати `include=shipping`
  expenses: Array<{
    id: integer (example: 2233) # ID витрати в KeyCRM
    destination_id: integer (example: 2) # ID замовлення в KeyCRM
    expense_type_id: integer (example: 2) # ID типу витрати в KeyCRM
    amount: number (example: 123.5) # Сума витрати
    actual_currency: string (example: UAH) # Валюта витрати
    transaction_uuid: string (example: UD12345) # ID зовнішньої транзакції зв'язаної з витратою
    description: string (example: Доставка) # Коментар до витрати
    status: string (example: paid) # Статус оплати
    payment_date: string (example: 2021-02-21 14:44:00) # Дата і час витрати
    created_at: string (example: 2020-05-16 17:00:07) # Дата створення витрати в UTC форматі
    updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни витрати в UTC форматі
  }> # Витрати в замовленні. Повертаються тільки, якщо вказати `include=expenses`
  custom_fields: Array<{
    id: integer (example: 123) # ID поля в системі
    uuid: string (example: OR_1037) # Зовнішній ідентифікатор поля
    name: string (example: Кличка) # Назва поля
    type: string (example: text) # Тип поля. Можливі значення: `link (посилання)`, `select (список/мультисписок)`, `switcher (так/ні)`, `float (число)`, `number (ціле число)`, `textarea (текст)`, `text (рядок)`, `date (дата)`, `datetime (дата і час)`
    value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` повертається масив рядків.
  }> # Користувацькі поля в замовленні. Повертаються тільки заповнені, якщо вказати `include=custom_fields`
  assigned: Array<{
    id: integer (example: 1) # ID користувача
    first_name: string (example: John) # Ім'я користувача
    last_name: string (example: Doe) # Прізвище користувача
    full_name: string (example: John Doe) # Повне ім'я користувача
    username: string (example: johndoe) # Логін користувача
    email: string (example: john.doe@mail.app) # E-mail користувача
    phone: string (example: +1 555-234-1234) # Телефон користувача
    role: {
      id: integer (example: 1) # ID ролі користувача
      name: string (example: Адміністратор) # Назва ролі користувача
      alias: string (example: administrator) # Аліас ролі користувача
    } # Інформація про роль користувача
    status: string (example: active) # Статус користувача. Можливі варіанти: active або blocked
    created_at: string (example: 2020-05-16 17:00:07) # Дата створення в UTC форматі
    updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни в UTC форматі
    last_logged_at: string (example: 2020-05-16 17:00:07) # Дата останньої логіну в UTC форматі
  }> # Відповідальні користувачі в замовленні. Повертаються тільки, якщо вказати `include=assigned`
}
```

**401:** Помилка авторизації.

**404:** Замовлення не знайдено.

---

## Оновлення існуючого замовлення

**Endpoint:** `PUT /order/{orderId}`

Даний маршрут оновлює існуюче замовлення. Зверніть увагу, що можна тільки оновити уже доданий в замовлення товар, а не додати новий. Також, якщо в замовленні вже є трекінг-код, то при повторному додаванні буде помилка.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| orderId | path | Yes | string | Ідентифікатор замовлення |
| Accept | header | No | string | application/json |

### Request Body

**Content-Type:** `application/json`

```json
{
  buyer_comment: string (example: I want this sentence to be my `buyer` comment on KeyCRM) # Коментар покупця
  manager_comment: string (example: Handle till weekend) # Коментар менеджера
  status_id: integer (example: 1) # Ідентифікатор статусу замовлення
  discount_percent: number (example: 11.5) # Знижка на замовлення у %
  discount_amount: number (example: 9.99) # Знижка на замовлення фіксована
  products: Array<{
    sku: string (example: 001-242) # Артикул товару. Не оновлюється, використовується лише для ідентифікації товару
    id: integer (example: 124) # Ідентифікатор товару в замовленні. Не оновлюється, використовується лише для ідентифікації товару
    name: string (example: Iphone XS max 256gb) # Назва товару. Оновлюється лише для «разових» товарів (ті, що існують в рамках конкретного замовлення, але в каталозі їх немає)
    comment: string (example: Наклеїти плівку) # Коментар до товару. Оновлюється завжди, замінюючи попередній
    price: number (example: 11.99) # Вартість товару
    purchased_price: number (example: 9.99) # Закупівельна вартість товару
    discount_amount: number (example: 9.99) # Знижка на товар фіксована
    discount_percent: number (example: 11.5) # Знижка на товар у %
    quantity: number (example: 1) # Кількість одиниць товару
    product_status_id: integer (example: 2) # ID статусу товару в замовленні
  }> # Масив товарів. Нові товари в замовлення не додаються, тільки оновлюються існуючі
  shipping: {
    delivery_service_id: integer (example: 1) # ID служби доставки у KeyCRM
    tracking_code: string (example: 530005665555556) # Трек-номер відправлення служби доставки
    shipping_address_city: string (example: Kyiv) # 
    shipping_address_country: string (example: Ukraine) # 
    shipping_address_region: string (example: Kyivska) # Область, штат, регіон
    shipping_address_zip: string (example: 50000) # 
    shipping_receive_point: string (example: Склад #12) # Точка видачі замовлення
    shipping_secondary_line: string # 
    recipient_full_name: string (example: Ann Doe) # Ім'я отримувача (якщо відрізняється від покупця)
    recipient_phone: string (example: +1 555-234-7777) # Номер телефону отримувача (якщо відрізняється від покупця)
    warehouse_ref: string (example: 1ec09d2e-e1c2-11e3-8c4a-0050568002cf) # UUID складу Нової Пошти (обов'язково з параметром delivery_service_id - ID служби доставки НП в СРМ)
    shipping_date: string (example: 2023-12-21) # Дата доставки / відправки
  } # 
  custom_fields: Array<{
    uuid: string (example: OR_1037) # Зовнішній ідентифікатор поля
    value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` передавати масив рядків.
  }> # Користувацькі поля в замовленні
}
```

### Responses

**202:** Успішна відповідь від сервера.

```json
{
  id: integer (example: 22) # Ідентифікатор замовлення
  parent_id: integer (example: 1) # Ідентифікатор батьківського замовлення
  source_uuid: string (example: 4815162342) # Унікальний ідентифікатор замовлення із завантаженого джерела
  source_id: integer (example: 11) # Ідентифікатор джерела
  status_id: integer (example: 1) # Ідентифікатор статусу замовлення
  status_group_id: integer (example: 1) # Ідентифікатор групи статусу замовлення
  grand_total: number (example: 122.5) # Фінальна вартість
  promocode: string (example: MERRYCHRISTMAS) # Промо код
  total_discount: number (example: 30.5) # Сума знижки
  expenses_sum: number (example: 20.5) # Сума витрат
  shipping_price: number (example: 2.5) # Вартість доставки
  wrap_price: number (example: 3.5) # Вартість подарункової упаковки
  taxes: number (example: 2.5) # Сума податків
  manager_comment: string # Коментар менеджера
  buyer_comment: string (example: Hello from buyer) # Коментар клієнта менеджера
  gift_message: string (example: Happy Birthday Charlie) # Вітальне повідомлення
  is_gift: boolean (example: true) # Позначено як подарунок
  payment_status: string (example: paid) # Статус оплати
  last_synced_at: string (example: 2020-05-16 17:00:07) # Дата останньої синхронізації із джерелом в UTC форматі
  created_at: string (example: 2020-05-16 17:00:07) # Дата створення замовлення в UTC форматі
  updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни замовлення в UTC форматі
  closed_at: string (example: 2020-05-16 17:00:07) # Дата закриття замовлення в UTC форматі
}
```

**401:** Помилка авторизації.

---

## Додавання нової оплати для існуючого замовлення

**Endpoint:** `POST /order/{orderId}/payment`

Даний маршрут створює нову оплату для замовлення.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| orderId | path | Yes | string | Ідентифікатор замовлення |
| Accept | header | No | string | application/json |

### Request Body

**Content-Type:** `application/json`

```json
{
  payment_method_id: integer (example: 2) # ID методу платежу в KeyCRM, обов'язковий параметр, якщо `payment_method` не заданий
  payment_method: string (example: Apple Pay) # Назва методу платежу, обов'язковий параметр, якщо `payment_method_id` не заданий
  amount: number (example: 123.5) # Сума платежу
  status: string (example: paid) # Статус оплати
  description: string (example: Авансовий платіж) # Коментар до платежу
  payment_date: string (example: 2021-02-21 14:44:00) # Дата і час платежу. Якщо не передається, буде використаний поточний час
}
```

### Responses

**201:** Успішна відповідь від сервера.

```json
{
  payment_method_id: integer (example: 2) # ID методу платежу у KeyCRM
  payment_method: {
    id: integer (example: 2) # ID методу платежу у KeyCRM
    name: string (example: Apple Pay) # Назва методу платежу
    alias: string (example: apple_pay) # 
    is_active: boolean (example: true) # Статус методу платежу
  } # 
  amount: number (example: 123.5) # Сума платежу
  description: string (example: Авансовий платіж) # Коментар до платежу
  payment_date: string (example: 2021-02-21 14:44:00) # Дата і час платежу
  status: string (example: paid) # Статус оплати
  created_at: string (example: 2020-05-16 17:00:07) # Дата створення платежу в UTC форматі
  updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни платежу в UTC форматі
}
```

**401:** Помилка авторизації.

---

## Додавання нової витрати для існуючого замовлення

**Endpoint:** `POST /order/{orderId}/expense`

Даний маршрут створює нову витрату для замовлення.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| orderId | path | Yes | string | Ідентифікатор замовлення |
| Accept | header | No | string | application/json |

### Request Body

**Content-Type:** `application/json`

```json
{
  expense_type_id: integer (example: 2) # ID типу витрати в KeyCRM, обов'язковий параметр, якщо `expense_type` не заданий
  expense_type: string (example: Пакування) # Назва типу витрати, обов'язковий параметр, якщо `expense_type_id` не заданий
  amount: number (example: 123.5) # Сума витрати
  description: string (example: Комісія за пакування) # Коментар до витрати
  payment_date: string (example: 2021-02-21 14:44:00) # Дата і час витрати. Якщо не передається, буде використаний поточний час
}
```

### Responses

**201:** Успішна відповідь від сервера.

```json
{
  expense_type_id: integer (example: 1) # ID типу витрати у KeyCRM
  expense_type: {
    id: integer (example: 2) # ID типу витрати у KeyCRM
    name: string (example: Даставка) # Назва типу витрати
    alias: string (example: delivery) # 
    is_active: boolean (example: true) # Статус типу витрати
    is_reserved: boolean (example: true) # Зарезервовано системою
    by_order: boolean (example: true) # Чи використовувати цей тип витрати для замовлень?
  } # 
  amount: number (example: 123.5) # Сума витрати
  description: string (example: Кур'єрська доставка) # Коментар до витрати
  payment_date: string (example: 2021-02-21 14:44:00) # Дата і час витрати
  status: string (example: paid) # Статус оплати
  created_at: string (example: 2020-05-16 17:00:07) # Дата створення витрати в UTC форматі
  updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни витрати в UTC форматі
}
```

**401:** Помилка авторизації.

---

## Оновлення оплати для існуючого замовлення

**Endpoint:** `PUT /order/{orderId}/payment/{paymentId}`

Даний маршрут оновлює оплату існуючого замовлення.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| orderId | path | Yes | string | Ідентифікатор замовлення |
| paymentId | path | Yes | string | Ідентифікатор оплати |
| Accept | header | No | string | application/json |

### Request Body

**Content-Type:** `application/json`

```json
{
  status: string (example: paid) # Статус оплати
  description: string (example: Авансовий платіж) # Коментар до платежу
}
```

### Responses

**202:** Успішна відповідь від сервера.

```json
{
  payment_method_id: integer (example: 2) # ID методу платежу у KeyCRM
  payment_method: {
    id: integer (example: 2) # ID методу платежу у KeyCRM
    name: string (example: Apple Pay) # Назва методу платежу
    alias: string (example: apple_pay) # 
    is_active: boolean (example: true) # Статус методу платежу
  } # 
  amount: number (example: 123.5) # Сума платежу
  description: string (example: Авансовий платіж) # Коментар до платежу
  payment_date: string (example: 2021-02-21 14:44:00) # Дата і час платежу
  status: string (example: paid) # Статус оплати
  created_at: string (example: 2020-05-16 17:00:07) # Дата створення платежу в UTC форматі
  updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни платежу в UTC форматі
}
```

**401:** Помилка авторизації.

---

## Оновлення витрати для існуючого замовлення

**Endpoint:** `PUT /order/{orderId}/expense/{expenseId}`

Даний маршрут оновлює витрату існуючого замовлення.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| orderId | path | Yes | string | Ідентифікатор замовлення |
| expenseId | path | Yes | string | Ідентифікатор витрати |
| Accept | header | No | string | application/json |

### Request Body

**Content-Type:** `application/json`

```json
{
  status: string (example: canceled) # Статус витрати
  description: string (example: Повернення завдатку) # Коментар до витрати
}
```

### Responses

**202:** Успішна відповідь від сервера.

```json
{
  expense_type_id: integer (example: 1) # ID типу витрати у KeyCRM
  expense_type: {
    id: integer (example: 2) # ID типу витрати у KeyCRM
    name: string (example: Даставка) # Назва типу витрати
    alias: string (example: delivery) # 
    is_active: boolean (example: true) # Статус типу витрати
    is_reserved: boolean (example: true) # Зарезервовано системою
    by_order: boolean (example: true) # Чи використовувати цей тип витрати для замовлень?
  } # 
  amount: number (example: 123.5) # Сума витрати
  description: string (example: Кур'єрська доставка) # Коментар до витрати
  payment_date: string (example: 2021-02-21 14:44:00) # Дата і час витрати
  status: string (example: paid) # Статус оплати
  created_at: string (example: 2020-05-16 17:00:07) # Дата створення витрати в UTC форматі
  updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни витрати в UTC форматі
}
```

**401:** Помилка авторизації.

---

## Додавання тегу для існуючого замовлення

**Endpoint:** `POST /order/{orderId}/tag/{tagId}`

Даний маршрут додає тег до існуючого замовлення.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| orderId | path | Yes | string | Ідентифікатор замовлення |
| tagId | path | Yes | string | Ідентифікатор тегу |
| Accept | header | No | string | application/json |

### Responses

**202:** Успішна відповідь

```json
{
  status: boolean (example: true) # 
}
```

**401:** Помилка авторизації.

---

## Видалення тегу з існуючого замовлення

**Endpoint:** `DELETE /order/{orderId}/tag/{tagId}`

Даний маршрут видаляє тег із існуючого замовлення.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| orderId | path | Yes | string | Ідентифікатор замовлення |
| tagId | path | Yes | string | Ідентифікатор тегу |
| Accept | header | No | string | application/json |

### Responses

**204:** Успішна відповідь

**400:** Помилка запиту.

**401:** Помилка авторизації.

---

## Додавання файлу для існуючого замовлення

**Endpoint:** `POST /order/{orderId}/attachment/{fileId}`

Даний маршрут додає файл до існуючого замовлення.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| orderId | path | Yes | string | Ідентифікатор замовлення |
| fileId | path | Yes | string | Ідентифікатор файлу |
| Accept | header | No | string | application/json |

### Responses

**202:** Успішна відповідь

```json
{
  status: boolean (example: true) # 
}
```

**401:** Помилка авторизації.

---

## Видалення файлу із існуючого замовлення

**Endpoint:** `DELETE /order/{orderId}/attachment/{fileId}`

Даний маршрут видаляє файл із існуючого замовлення.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| orderId | path | Yes | string | Ідентифікатор замовлення |
| fileId | path | Yes | string | Ідентифікатор файлу |
| Accept | header | No | string | application/json |

### Responses

**201:** Успішна відповідь

```json
{
  status: boolean (example: true) # 
}
```

**400:** Помилка запиту.

**401:** Помилка авторизації.

---

## Отримання списку тегів

**Endpoint:** `GET /order/tag`

Даний маршрут повертає список створених тегів.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |
| sort | query | No | string | Сортування списку замовлень |

### Responses

**200:** Успішна відповідь. Результат в пагінованому вигляді.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer # Ідентифікатор тегу
    name: string (example: Hot) # Назва
    alias: string (example: hot) # Системна назва
    color: string (example: #FF0000) # Колір тегу в форматі HEX
    created_at: string (example: 2020-05-16 17:00:07) # Дата створення в UTC форматі
    updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни в UTC форматі
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**401:** Помилка авторизації.

---

## Отримання списку джерел

**Endpoint:** `GET /order/source`

Даний маршрут повертає список створених джерел замовлень.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |
| sort | query | No | string | Сортування списку замовлень |

### Responses

**200:** Успішна відповідь. Результат у пагінованому вигляді.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer # Ідентифікатор джерела
    name: string (example: My shop source) # Назва
    alias: string (example: my_shop_source) # Системна назва
    driver: string (example: etsy) # Тип джерела
    source_uuid: string (example: 18960006) # Унікальний ідентифікатор магазину із джерела
    source_name: string (example: Coll shop) # Назва магазину із джерела
    currency_code: string (example: USD) # Валюта за замовчуванням
    created_at: string (example: 2020-05-16 16:56:44) # Дата створення в UTC форматі
    updated_at: string (example: 2020-05-16 16:56:44) # Дата останньої зміни в UTC форматі
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**401:** Помилка авторизації.

---

## Отримання списку статусів

**Endpoint:** `GET /order/status`

Даний маршрут повертає список активних статусів замовлень.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |
| sort | query | No | string | Сортування списку статусів |

### Responses

**200:** Успішна відповідь. Результат у пагінованому вигляді.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer # Ідентифікатор статусу
    name: string (example: Hot) # Назва
    alias: string (example: hot) # Системна назва
    is_active: boolean (example: true) # Стан активності
    group_id: integer (example: 1) # Ідентифікатор групи статусу
    is_closing_order: boolean (example: true) # Визначає, чи може замовлення бути відмічене як закрите після присвоения статуса
    is_reserved: boolean (example: true) # Визначає, чи статус зарезервований і чи може він бути видалений
    expiration_period: integer (example: 172800) # Максимальний термін перебування замовлення в статусі, після якого воно вважається протермінованим, в секундах
    created_at: string (example: 2020-05-16 16:56:44) # Дата створення в UTC форматі
    updated_at: string (example: 2020-05-16 16:56:44) # Дата останньої зміни в UTC форматі
    deleted_at: string (example: 2020-05-16 16:56:44) # Дата видалення в UTC форматі
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**401:** Помилка авторизації.

---

## Отримання списку платіжних методів

**Endpoint:** `GET /order/payment-method`

Даний маршрут повертає список платіжних методів.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |
| sort | query | No | string | Сортування списку методів |

### Responses

**200:** Успішна відповідь. Результат у пагінованому вигляді.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer (example: 2) # ID методу платежу у KeyCRM
    name: string (example: Apple Pay) # Назва методу платежу
    alias: string (example: apple_pay) # 
    is_active: boolean (example: true) # Статус методу платежу
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**401:** Помилка авторизації.

---

## Отримання списку типів витрат

**Endpoint:** `GET /order/expense-type`

Даний маршрут повертає список типів витрат.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |
| sort | query | No | string | Сортування списку типів витрат |

### Responses

**200:** Успішна відповідь. Результат у пагінованому вигляді.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer (example: 2) # ID типу витрати у KeyCRM
    name: string (example: Даставка) # Назва типу витрати
    alias: string (example: delivery) # 
    is_active: boolean (example: true) # Статус типу витрати
    is_reserved: boolean (example: true) # Зарезервовано системою
    by_order: boolean (example: true) # Чи використовувати цей тип витрати для замовлень?
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**401:** Помилка авторизації.

---

## Отримання списку доступних методів доставки

**Endpoint:** `GET /order/delivery-service`

Даний маршрут повертає список доступних методів доставки.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |
| sort | query | No | string | Сортування списку методів |

### Responses

**200:** Успішна відповідь. Результат у пагінованому вигляді.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer # Ідентифікатор служби доставки
    name: string (example: UPS) # Назва служби доставки
    source_name: string (example: novaposhta) # Служба доставки, з якою пов'язаний метод
    alias: string (example: np_vlad) # Системна назва
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**401:** Помилка авторизації.

---

## Отримання списку статусів товарів

**Endpoint:** `GET /order/product-status`

Даний маршрут повертає список активних статусів товарів.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |
| sort | query | No | string | Сортування списку статусів товарів |

### Responses

**200:** Успішна відповідь. Результат у пагінованому вигляді.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer # Ідентифікатор статусу
    name: string (example: Hot) # Назва
    alias: string (example: hot) # Системна назва
    is_active: boolean (example: true) # Стан активності
    group_id: integer (example: 1) # Ідентифікатор групи статусу
    is_closing_order: boolean (example: true) # Визначає, чи може замовлення бути відмічене як закрите після присвоения статуса
    is_reserved: boolean (example: true) # Визначає, чи статус зарезервований і чи може він бути видалений
    expiration_period: integer (example: 172800) # Максимальний термін перебування замовлення в статусі, після якого воно вважається протермінованим, в секундах
    created_at: string (example: 2020-05-16 16:56:44) # Дата створення в UTC форматі
    updated_at: string (example: 2020-05-16 16:56:44) # Дата останньої зміни в UTC форматі
    deleted_at: string (example: 2020-05-16 16:56:44) # Дата видалення в UTC форматі
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**401:** Помилка авторизації.

---

