# Pipelines

## Отримання списку воронок

**Endpoint:** `GET /pipelines`

Даний маршрут повертає список воронок.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |

### Responses

**200:** Успішна відповідь. Результат у пагінованому вигляді.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer (example: 1) # Ідентифікатор воронки
    name: string (example: Лендінги) # Назва воронки
    target_type: string (example: lead_pipeline) # 
    target_id: string (example: 2) # 
    use_payments: boolean (example: true) # 
    lead_type: string (example: request) # 
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**400:** Розділ воронок вимкнено в налаштуваннях CRM.

```json
{
  message: string (example: Leads are not enabled) # 
}
```

**401:** Помилка авторизації.

---

## Отримання статусів воронки

**Endpoint:** `GET /pipelines/{pipelineId}/statuses`

Даний маршрут повертає список статусів воронки.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| pipelineId | path | Yes | string | Ідентифікатор воронки |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |

### Responses

**200:** Успішна відповідь. Результат у пагінованому вигляді.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer (example: 1) # Ідентифікатор статусу
    pipeline_id: integer (example: 1) # Ідентифікатор воронки
    title: string (example: Новий) # Назва статусу
    alias: string (example: new) # Аліас статусу
    color: string (example: #69DB7C) # Колір статусу у HEX-кодуванні
    is_final: boolean (example: false) # 
    leads_count: integer (example: 16) # Кількість воронок
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**400:** Розділ воронок вимкнено в налаштуваннях CRM.

```json
{
  message: string (example: Leads are not enabled) # 
}
```

**401:** Помилка авторизації.

---

## Отримання списку карток воронок

**Endpoint:** `GET /pipelines/cards`

Даний маршрут повертає список карток воронок.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |
| include | query | No | string | Підключення додаткових асоціацій, розділені комами. Приклад: <strong>contact,products.offer,manager</strong> <br/><br/> Допустимі асоціації `contact.client`, `products`, `manager`, `status`, `payments`,  `custom_fields` |
| filter | query | No | object | Фільтрація списку карток воронок |

### Responses

**200:** Успішна відповідь. Результат у пагінованому вигляді. Значення ключа `id` з масиву можна використовувати для операцій `/pipelines/cards/{cardId}` як `cardId` параметр.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer (example: 22) # Ідентифікатор картки воронки
    contact_id: integer (example: 1) # Ідентифікатор контактної особи картки воронки
    source_id: integer (example: 11) # Ідентифікатор джерела
    manager_id: integer (example: 11) # Ідентифікатор відповідального менеджера
    target_id: integer (example: 1112) # Ідентифікатор створеної на основі картки сутності
    target_type: string (example: order) # Тип створеної на основі картки сутності. Можливі варіанти: `order` (замовлення), `lead` (картка)
    status_id: integer (example: 1) # Ідентифікатор статусу картки воронки
    title: string (example: №11011) # Назва картки воронки
    manager_comment: string (example: From facebook) # Коментар менеджера
    utm_source: string (example: facebook) # Джерело кампанії
    utm_medium: string (example: banner) # Тип трафіку
    utm_campaign: string (example: sale) # Назва кампанії
    utm_term: string (example: landing page) # Ключове слово
    utm_content: string (example: -30%) # Ідентифікатор оголошення
    is_finished: string (example: From facebook) # Ідентифікатор закриття картки воронки
    status_changed_at: string (example: 2020-05-16 17:00:07) # Дата зміни статусу картки воронки в UTC форматі
    communicate_at: string (example: 2020-05-16 17:00:07) # Дата і час планованого контакту по картці воронки у UTC форматі
    created_at: string (example: 2020-05-16 17:00:07) # Дата створення картки воронки в UTC форматі
    updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни картки воронки в UTC форматі
    contact: {
      id: integer (example: 1) # ID контакту
      full_name: string (example: John Doe) # 
      email: string # 
      phone: string # 
      picture: string # Посилання на зображеня контакту
      additional_details: Array<string> # Додаткові деталі контакту
      client_id: integer (example: 1) # ID кліента
      social_name: string (example: telegram) # 
      social_id: string (example: @john_doe) # 
      created_at: string (example: 2020-05-16 17:00:07) # Дата створення в UTC форматі
      updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни в UTC форматі
      client: {
        id: integer (example: 1) # ID кліента
        company_id: integer (example: 1) # ID компанії
        full_name: string (example: John Doe) # Ім'я кліента
        phone: string (example: +1 555-234-1234) # Телефон менеджера
        formatted_phone: string # 
        additional_phone: string # 
        email: string (example: john.doe@mail.app) # E-mail кліента
        note: string # 
        picture: string # 
        image: string # 
        currency: string (example: UAH) # Валюта
        orders_sum: string (example: 90247.69) # Сума всіх замовлень
        orders_count: integer (example: 28) # Кількість замовлень
        has_duplicates: integer (example: 0) # 
        manager_id: integer # Ідентифікатор відповідального менеджера
        created_at: string (example: 2020-05-16 17:00:07) # Дата створення в UTC форматі
        updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни в UTC форматі
      } # Клієнт з яким асоційований контакт
    } # 
    products: Array<{
      id: integer (example: 22) # Ідентифікатор товару
      product_id: integer (example: 22) # Ідентифікатор варіанту товару
      name: string (example: Iphone XS max 256gb) # Назва товару
      sku: string (example: 001-242) # Артикул товару
      price: number (example: 124.5) # Ціна товару за одиницю
      quantity: number (example: 1) # Кількість одиниць товару
      unit_type: string (example: кг) # Одиниці виміру товару. Якщо використовуються системні `шт`, то значення буде `null`
      picture: string (example: https://i.etsystatic.com/22591342/r/il/52142a/2285383547/il_570xN.2285383547_h8a2.jpg) # Посилання на зображеня товару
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
    }> # Товари в картці воронки. Повертаються тільки, якщо вказати `include=products`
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
    } # Інформація про менеджера картки воронки. Повертається тільки, якщо вказати `include=manager`
    status: {
      id: integer # Ідентифікатор статусу
      name: string (example: Hot) # Назва
      alias: string (example: hot) # Системна назва
      is_active: boolean (example: true) # Стан активності
      pipeline_id: integer (example: 1) # Ідентифікатор воронки
      created_at: string (example: 2020-05-16 16:56:44) # Дата створення в UTC форматі
      updated_at: string (example: 2020-05-16 16:56:44) # Дата останньої зміни в UTC форматі
    } # Інформація про поточний статус картки воронки. Повертається тільки, якщо вказати `include=status`
    payments: Array<{
      id: integer (example: 2233) # ID платежу в KeyCRM
      payment_method_id: integer (example: 2) # ID методу платежу в KeyCRM
      amount: number (example: 123.5) # Сума платежу
      actual_currency: string (example: UAH) # Валюта платежу
      transaction_uuid: string (example: UD12345) # ID зовнішньої транзакції зв'язаної з платежем
      description: string (example: Авансовий платіж) # Коментар до платежу
      status: string (example: paid) # Статус оплати
      payment_date: string (example: 2021-02-21 14:44:00) # Дата і час платежу
      created_at: string (example: 2020-05-16 17:00:07) # Дата створення платежу в UTC форматі
      updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни платежу в UTC форматі
    }> # Платежі в замовленні. Повертаються тільки, якщо вказати `include=payments`
    custom_fields: Array<{
      id: integer (example: 123) # ID поля в системі
      uuid: string (example: OR_1037) # Зовнішній ідентифікатор поля
      name: string (example: Кличка) # Назва поля
      type: string (example: text) # Тип поля. Можливі значення: `link (посилання)`, `select (список/мультисписок)`, `switcher (так/ні)`, `float (число)`, `number (ціле число)`, `textarea (текст)`, `text (рядок)`, `date (дата)`, `datetime (дата і час)`
      value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` повертається масив рядків.
    }> # Користувацькі поля в картці воронки. Повертаються тільки заповнені, якщо вказати `include=custom_fields`
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**400:** Розділ воронок вимкнено в налаштуваннях CRM.

```json
{
  message: string (example: Leads are not enabled) # 
}
```

**401:** Помилка авторизації.

---

## Створення нової картки у воронці

**Endpoint:** `POST /pipelines/cards`

Даний маршрут створює нову картку у воронці.

### Request Body

**Content-Type:** `application/json`

```json
{
  title: string (example: №11011) # Назва картки. При відсутності параметра буде використано ID створеної картки
  source_id: integer (example: 1) # Ідентифікатор джерела.
  manager_comment: string (example: Handle till weekend) # Коментар менеджера
  manager_id: integer (example: 1) # Ідентифікатор відповідального менеджера
  pipeline_id: integer (example: 1) # Ідентифікатор воронки (при відсутності параметра буде використана перша воронка у списку)
  communicate_at: string (example: 2021-02-21 14:44:00) # Дата і час наступного контакту
  contact: {
    full_name: string (example: John Doe) # 
    email: string (example: john.doe@mail.app) # 
    phone: string (example: +1 555-234-1234) # Телефон рекомендуємо передавати в міжнародному форматі з плюсом
    client_id: integer (example: 1) # Ідентифікатор існуючого покупця. Якщо він є в системі, то картка буде створена на нього. Решта параметрів буде проігнорована.
  } # 
  utm_source: string (example: facebook) # Джерело кампанії
  utm_medium: string (example: banner) # Тип трафіку
  utm_campaign: string (example: sale) # Назва кампанії
  utm_term: string (example: landing page) # Ключове слово
  utm_content: string (example: -30%) # Ідентифікатор оголошення
  products: Array<{
    sku: string (example: 001-242) # Артикул товару
    price: number (example: 124.5) # Ціна товару за одиницю
    quantity: number (example: 1) # Кількість замовлених одиниць товару
    unit_type: string (example: кг) # Одиниці виміру товару
    name: string (example: Iphone XS max 256gb) # Назва товару
    picture: string (example: https://site.com/22591342/r/il/52142a/2285383547/il_570xN.2285383547_h8a2.jpg) # Посилання на зображеня товару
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
 
 
  }> # Масив з платежами
  custom_fields: Array<{
    uuid: string (example: LD_1021) # Зовнішній ідентифікатор поля
    value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` передавати масив рядків.
  }> # Користувацькі поля у картці воронки
}
```

### Responses

**201:** Успішна відповідь від сервера.

```json
{
  id: integer (example: 22) # Ідентифікатор картки воронки
  contact_id: integer (example: 1) # Ідентифікатор контактної особи картки воронки
  source_id: integer (example: 11) # Ідентифікатор джерела
  manager_id: integer (example: 11) # Ідентифікатор відповідального менеджера
  status_id: integer (example: 1) # Ідентифікатор статусу картки воронки
  title: string (example: №11011) # Назва картки воронки
  manager_comment: string (example: From facebook) # Коментар менеджера
  is_finished: string (example: From facebook) # Ідентифікатор закриття картки воронки
  status_changed_at: string (example: 2020-05-16 17:00:07) # Дата зміни статусу картки воронки в UTC форматі
  communicate_at: string (example: 2020-05-16 17:00:07) # Дата і час планованого контакту по картці воронки у UTC форматі
  created_at: string (example: 2020-05-16 17:00:07) # Дата створення картки воронки в UTC форматі
  updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни картки воронки в UTC форматі
}
```

**400:** Розділ воронок вимкнено в налаштуваннях CRM.

```json
{
  message: string (example: Leads are not enabled) # 
}
```

**401:** Помилка авторизації.

**403:** Помилкові аргументи або воронки не активовані.

---

## Отримання картки воронки

**Endpoint:** `GET /pipelines/cards/{cardId}`

Даний маршрут повертає картку воронки.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| cardId | path | Yes | string | Ідентифікатор картки у воронці |
| Accept | header | No | string | application/json |
| include | query | No | string | Підключення додаткових асоціацій, розділені комами. Приклад: <strong>contact,products.offer,manager</strong> <br/><br/> Допустимі асоціації `contact.client`, `products`, `manager`, `status`, `payments`,  `custom_fields` |

### Responses

**200:** Успішна відповідь.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer (example: 22) # Ідентифікатор картки воронки
    contact_id: integer (example: 1) # Ідентифікатор контактної особи картки воронки
    source_id: integer (example: 11) # Ідентифікатор джерела
    manager_id: integer (example: 11) # Ідентифікатор відповідального менеджера
    target_id: integer (example: 1112) # Ідентифікатор створеної на основі картки сутності
    target_type: string (example: order) # Тип створеної на основі картки сутності. Можливі варіанти: `order` (замовлення), `lead` (картка)
    status_id: integer (example: 1) # Ідентифікатор статусу картки воронки
    title: string (example: №11011) # Назва картки воронки
    manager_comment: string (example: From facebook) # Коментар менеджера
    utm_source: string (example: facebook) # Джерело кампанії
    utm_medium: string (example: banner) # Тип трафіку
    utm_campaign: string (example: sale) # Назва кампанії
    utm_term: string (example: landing page) # Ключове слово
    utm_content: string (example: -30%) # Ідентифікатор оголошення
    is_finished: string (example: From facebook) # Ідентифікатор закриття картки воронки
    status_changed_at: string (example: 2020-05-16 17:00:07) # Дата зміни статусу картки воронки в UTC форматі
    communicate_at: string (example: 2020-05-16 17:00:07) # Дата і час планованого контакту по картці воронки у UTC форматі
    created_at: string (example: 2020-05-16 17:00:07) # Дата створення картки воронки в UTC форматі
    updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни картки воронки в UTC форматі
    contact: {
      id: integer (example: 1) # ID контакту
      full_name: string (example: John Doe) # 
      email: string # 
      phone: string # 
      picture: string # Посилання на зображеня контакту
      additional_details: Array<string> # Додаткові деталі контакту
      client_id: integer (example: 1) # ID кліента
      social_name: string (example: telegram) # 
      social_id: string (example: @john_doe) # 
      created_at: string (example: 2020-05-16 17:00:07) # Дата створення в UTC форматі
      updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни в UTC форматі
      client: {
        id: integer (example: 1) # ID кліента
        company_id: integer (example: 1) # ID компанії
        full_name: string (example: John Doe) # Ім'я кліента
        phone: string (example: +1 555-234-1234) # Телефон менеджера
        formatted_phone: string # 
        additional_phone: string # 
        email: string (example: john.doe@mail.app) # E-mail кліента
        note: string # 
        picture: string # 
        image: string # 
        currency: string (example: UAH) # Валюта
        orders_sum: string (example: 90247.69) # Сума всіх замовлень
        orders_count: integer (example: 28) # Кількість замовлень
        has_duplicates: integer (example: 0) # 
        manager_id: integer # Ідентифікатор відповідального менеджера
        created_at: string (example: 2020-05-16 17:00:07) # Дата створення в UTC форматі
        updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни в UTC форматі
      } # Клієнт з яким асоційований контакт
    } # 
    products: Array<{
      id: integer (example: 22) # Ідентифікатор товару
      product_id: integer (example: 22) # Ідентифікатор варіанту товару
      name: string (example: Iphone XS max 256gb) # Назва товару
      sku: string (example: 001-242) # Артикул товару
      price: number (example: 124.5) # Ціна товару за одиницю
      quantity: number (example: 1) # Кількість одиниць товару
      unit_type: string (example: кг) # Одиниці виміру товару. Якщо використовуються системні `шт`, то значення буде `null`
      picture: string (example: https://i.etsystatic.com/22591342/r/il/52142a/2285383547/il_570xN.2285383547_h8a2.jpg) # Посилання на зображеня товару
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
    }> # Товари в картці воронки. Повертаються тільки, якщо вказати `include=products`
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
    } # Інформація про менеджера картки воронки. Повертається тільки, якщо вказати `include=manager`
    status: {
      id: integer # Ідентифікатор статусу
      name: string (example: Hot) # Назва
      alias: string (example: hot) # Системна назва
      is_active: boolean (example: true) # Стан активності
      pipeline_id: integer (example: 1) # Ідентифікатор воронки
      created_at: string (example: 2020-05-16 16:56:44) # Дата створення в UTC форматі
      updated_at: string (example: 2020-05-16 16:56:44) # Дата останньої зміни в UTC форматі
    } # Інформація про поточний статус картки воронки. Повертається тільки, якщо вказати `include=status`
    payments: Array<{
      id: integer (example: 2233) # ID платежу в KeyCRM
      payment_method_id: integer (example: 2) # ID методу платежу в KeyCRM
      amount: number (example: 123.5) # Сума платежу
      actual_currency: string (example: UAH) # Валюта платежу
      transaction_uuid: string (example: UD12345) # ID зовнішньої транзакції зв'язаної з платежем
      description: string (example: Авансовий платіж) # Коментар до платежу
      status: string (example: paid) # Статус оплати
      payment_date: string (example: 2021-02-21 14:44:00) # Дата і час платежу
      created_at: string (example: 2020-05-16 17:00:07) # Дата створення платежу в UTC форматі
      updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни платежу в UTC форматі
    }> # Платежі в замовленні. Повертаються тільки, якщо вказати `include=payments`
    custom_fields: Array<{
      id: integer (example: 123) # ID поля в системі
      uuid: string (example: OR_1037) # Зовнішній ідентифікатор поля
      name: string (example: Кличка) # Назва поля
      type: string (example: text) # Тип поля. Можливі значення: `link (посилання)`, `select (список/мультисписок)`, `switcher (так/ні)`, `float (число)`, `number (ціле число)`, `textarea (текст)`, `text (рядок)`, `date (дата)`, `datetime (дата і час)`
      value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` повертається масив рядків.
    }> # Користувацькі поля в картці воронки. Повертаються тільки заповнені, якщо вказати `include=custom_fields`
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**400:** Розділ воронок вимкнено в налаштуваннях CRM.

```json
{
  message: string (example: Leads are not enabled) # 
}
```

**401:** Помилка авторизації.

---

## Оновлення картки воронки

**Endpoint:** `PUT /pipelines/cards/{cardId}`

Даний маршрут оновлює картку воронки.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| cardId | path | Yes | string | Ідентифікатор картки у воронці |
| Accept | header | No | string | application/json |

### Request Body

**Content-Type:** `application/json`

```json
{
  title: string (example: №11011) # Назва картки
  note: string (example: Примітка) # Примітка до картки
  status_id: integer (example: 1) # Ідентифікатор статусу картки. Щоб змінити воронку картки, достатньо просто передати статус з потрібної воронки
  source_id: integer (example: 11) # Ідентифікатор джерела
  client_id: integer (example: 1) # Ідентифікатор існуючого в системі покупця. Якщо передати, то картка буде зв'язана з цим покупцем
  manager_id: integer (example: 1) # ID менеджера зв'язаного с карткою
  communicate_at: string (example: 2021-02-21 14:44:00) # Дата і час наступного контакту
  products: Array<{
    name: string (example: Iphone XS max 256gb) # Назва товару
    sku: string (example: 001-242) # Артикул товару
    price: number (example: 124.5) # Ціна товару за одиницю
    quantity: number (example: 1) # Кількість замовлених одиниць товару
    picture: string (example: https://i.etsystatic.com/22591342/r/il/52142a/2285383547/il_570xN.2285383547_h8a2.jpg) # Посилання на зображеня товару
  }> # Масив товарів для додавання в картку. Існуючі товари в картці не оновлюються, завжди додаються нові
  custom_fields: Array<{
    uuid: string (example: LD_1021) # Зовнішній ідентифікатор поля
    value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` передавати масив рядків.
  }> # Користувацькі поля у картці воронки
}
```

### Responses

**202:** Успішна відповідь

```json
{
  status: boolean (example: true) # 
}
```

**400:** Розділ воронок вимкнено в налаштуваннях CRM.

```json
{
  message: string (example: Leads are not enabled) # 
}
```

**401:** Помилка авторизації.

---

## Додавання нової оплати для існуючої картки у воронці

**Endpoint:** `POST /pipelines/cards/{cardId}/payment`

Даний маршрут створює нову оплату для картки у воронці.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| cardId | path | Yes | string | Ідентифікатор картки у воронці |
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

**400:** Розділ воронок вимкнено в налаштуваннях CRM.

```json
{
  message: string (example: Leads are not enabled) # 
}
```

**401:** Помилка авторизації.

---

## Оновлення оплати для існуючої картки у воронці

**Endpoint:** `PUT /pipelines/cards/{cardId}/payment/{paymentId}`

Даний маршрут оновлює оплату існуючої картки у воронці.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| cardId | path | Yes | string | Ідентифікатор картки у воронці |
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

**400:** Розділ воронок вимкнено в налаштуваннях CRM.

```json
{
  message: string (example: Leads are not enabled) # 
}
```

**401:** Помилка авторизації.

---

## Додавання файлу до картки у воронці

**Endpoint:** `POST /pipelines/cards/{cardId}/attachment/{fileId}`

Даний маршрут додає файл до картки у воронці.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| cardId | path | Yes | string | Ідентифікатор картки у воронці |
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

## Видалення файлу з картки воронки

**Endpoint:** `DELETE /pipelines/cards/{cardId}/attachment/{fileId}`

Даний маршрут видаляє файл з картки воронки.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| cardId | path | Yes | string | Ідентифікатор картки воронки |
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

