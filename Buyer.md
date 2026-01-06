# Buyer

## Отримання сутності покупця за ідентифікатором

**Endpoint:** `GET /buyer/{buyerId}`

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| buyerId | path | Yes | string | Ідентифікатор покупця |
| Accept | header | No | string | application/json |
| include | query | No | string | Підключення додаткових асоціацій, розділені комами. Приклад: <strong>manager,company</strong> <br/><br/> Допустимі асоціації `manager`, `shipping`, `company`, `loyalty`, `custom_fields` |

### Responses

**200:** Успішна відповідь для запиту з усіма доступними значеннями параметра `include`.

```json
{
  id: integer (example: 22) # Ідентифікатор покупця
  full_name: string (example: John Doe) # 
  birthday: string (example: 2020-05-16) # Дата народження
  email: Array<string> # 
  phone: Array<string> # 
  note: string (example: Примітка) # 
  company: {
    id: integer (example: 1) # ID компанії
    name: string (example: Keycrm) # Назва компанії
    full_name: string (example: ТОВ Кейцрм) # Пона назва компанії
    address: string (example: ТОВ Кейцрм) # Адресса компанії
    banking_detailse: string (example: UA123456789101112) # Банківскі деталі
    note: string (example: Примітка) # 
    created_at: string (example: 2020-05-16 17:00:07) # Дата створення покупця в UTC форматі
    updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни покупця в UTC форматі
  } # Інформація про компанію покупця. Повертається тільки, якщо вказати `include=company`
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
  } # Інформація про менеджера покупця. Повертається тільки, якщо вказати `include=manager`
  loyalty: Array<{
    loyalty_program_name: string (example: Програма лояльності) # Назва програми лояльності
    loyalty_program_id: integer (example: 10) # Ідентифікатор програми лояльності
    loyalty_program_level_name: string (example: Перший рівень) # Назва поточного рівня покупця в програмі лояльності
    loyalty_program_level_id: integer (example: 20) # Ідентифікатор поточного рівня покупця в програмі лояльності
    amount: integer (example: 270.02) # Сума покупок
    discount: integer (example: 5) # Поточна знижка покпуця по програмі лояльності
  }> # Інформація про програми лояльності. Повертається тільки заповнені, якщо вказати `include=loyalty`
  shipping: Array<{
    address: string # Адреса доставки
    additional_address: string # 
    city: string (example: Kyiv) # Місто доставки
    region: string (example: Kyivska) # Область, штат, регіон
    zip_code: string (example: 50000) # Індекс
    country: string (example: Ukraine) # Країна доставки
    recipient_full_name: string (example: Ann Doe) # Ім'я отримувача (якщо відрізняється від покупця)
    recipient_phone: string (example: +1 555-234-7777) # Номер телефону отримувача (якщо відрізняється від покупця)
    warehouse_ref: string (example: 1ec09d2e-e1c2-11e3-8c4a-0050568002cf) # UUID складу Нової Пошти (обов'язково з параметром delivery_service_id - ID служби доставки НП в СРМ)
  }> # Інформація про адреси доставки. Повертається тільки заповнені, якщо вказати `include=shipping`
  custom_fields: Array<{
    uuid: string (example: OR_1037) # Зовнішній ідентифікатор поля
    value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` передавати масив рядків.
  }> # Користувацькі поля для покупця
  created_at: string (example: 2020-05-16 17:00:07) # Дата створення покупця в UTC форматі
  updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни покупця в UTC форматі
}
```

**401:** Помилка авторизації.

**404:** Покупця не знайдено.

---

## Оновлення існуючого покупця

**Endpoint:** `PUT /buyer/{buyerId}`

Даний маршрут оновлює існуючого покупця.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| buyerId | path | Yes | string | Ідентифікатор покупця |
| Accept | header | No | string | application/json |

### Request Body

**Content-Type:** `application/json`

```json
{
  full_name: string (example: John Doe) # Повне ім'я покупця
  birthday: string (example: 2020-05-16) # Дата народження
  email: Array<string> # Перелік e-mail покупця
  phone: Array<string> # Перелік телефонів покупця. Телефони рекомендуємо передавати в міжнародному форматі з плюсом
  note: string (example: Примітка) # Примітка до покупця
  discount: number (example: 10) # Знижка для покупця
  company_id: integer (example: 112) # ID компанії зв'язаної с покупцем
  manager_id: integer (example: 12) # ID менеджера зв'язаного с покупцем
  shipping: Array<{
    address: string # Адреса доставки
    additional_address: string # 
    city: string (example: Kyiv) # Місто доставки
    region: string (example: Kyivska) # Область, штат, регіон
    zip_code: string (example: 50000) # Індекс
    country: string (example: Ukraine) # Країна доставки
    recipient_full_name: string (example: Ann Doe) # Ім'я отримувача (якщо відрізняється від покупця)
    recipient_phone: string (example: +1 555-234-7777) # Номер телефону отримувача (якщо відрізняється від покупця). Рекомендуємо передавати в міжнародному форматі з плюсом
    warehouse_ref: string (example: 1ec09d2e-e1c2-11e3-8c4a-0050568002cf) # UUID складу Нової Пошти (обов'язково з параметром delivery_service_id - ID служби доставки НП в СРМ)
    shipping_service: string (example: Нова Пошта) # Назва служби доставки
  }> # 
  custom_fields: Array<{
    uuid: string (example: LD_1021) # Зовнішній ідентифікатор поля
    value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` передавати масив рядків.
  }> # Користувацькі поля для покупця
}
```

### Responses

**202:** Успішна відповідь від сервера.

```json
{
  id: integer (example: 22) # Ідентифікатор покупця
  full_name: string (example: John Doe) # 
  birthday: string (example: 2020-05-16) # Дата народження
  email: Array<string> # 
  phone: Array<string> # 
  note: string (example: Примітка) # 
  created_at: string (example: 2020-05-16 17:00:07) # Дата створення покупця в UTC форматі
  updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни покупця в UTC форматі
}
```

**401:** Помилка авторизації.

**404:** Покупця не знайдено.

---

## Отримання списку покупців

**Endpoint:** `GET /buyer`

Даний маршрут повертає список покупців.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |
| include | query | No | string | Підключення додаткових асоціацій, розділені комами. Приклад: <strong>manager,company</strong> <br/><br/> Допустимі асоціації `manager`, `shipping`, `company`, `loyalty`, `custom_fields` |
| filter | query | No | object | Фільтрація списку покупців |

### Responses

**200:** Успішна відповідь для запиту з усіма доступними значеннями параметра `include`. Результат у пагінованому вигляді.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer (example: 22) # Ідентифікатор покупця
    full_name: string (example: John Doe) # 
    birthday: string (example: 2020-05-16) # Дата народження
    email: Array<string> # 
    phone: Array<string> # 
    note: string (example: Примітка) # 
    company: {
      id: integer (example: 1) # ID компанії
      name: string (example: Keycrm) # Назва компанії
      full_name: string (example: ТОВ Кейцрм) # Пона назва компанії
      address: string (example: ТОВ Кейцрм) # Адресса компанії
      banking_detailse: string (example: UA123456789101112) # Банківскі деталі
      note: string (example: Примітка) # 
      created_at: string (example: 2020-05-16 17:00:07) # Дата створення покупця в UTC форматі
      updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни покупця в UTC форматі
    } # Інформація про компанію покупця. Повертається тільки, якщо вказати `include=company`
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
    } # Інформація про менеджера покупця. Повертається тільки, якщо вказати `include=manager`
    loyalty: Array<{
      loyalty_program_name: string (example: Програма лояльності) # Назва програми лояльності
      loyalty_program_id: integer (example: 10) # Ідентифікатор програми лояльності
      loyalty_program_level_name: string (example: Перший рівень) # Назва поточного рівня покупця в програмі лояльності
      loyalty_program_level_id: integer (example: 20) # Ідентифікатор поточного рівня покупця в програмі лояльності
      amount: integer (example: 270.02) # Сума покупок
      discount: integer (example: 5) # Поточна знижка покпуця по програмі лояльності
    }> # Інформація про програми лояльності. Повертається тільки заповнені, якщо вказати `include=loyalty`
    shipping: Array<{
      address: string # Адреса доставки
      additional_address: string # 
      city: string (example: Kyiv) # Місто доставки
      region: string (example: Kyivska) # Область, штат, регіон
      zip_code: string (example: 50000) # Індекс
      country: string (example: Ukraine) # Країна доставки
      recipient_full_name: string (example: Ann Doe) # Ім'я отримувача (якщо відрізняється від покупця)
      recipient_phone: string (example: +1 555-234-7777) # Номер телефону отримувача (якщо відрізняється від покупця)
      warehouse_ref: string (example: 1ec09d2e-e1c2-11e3-8c4a-0050568002cf) # UUID складу Нової Пошти (обов'язково з параметром delivery_service_id - ID служби доставки НП в СРМ)
    }> # Інформація про адреси доставки. Повертається тільки заповнені, якщо вказати `include=shipping`
    custom_fields: Array<{
      uuid: string (example: OR_1037) # Зовнішній ідентифікатор поля
      value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` передавати масив рядків.
    }> # Користувацькі поля для покупця
    created_at: string (example: 2020-05-16 17:00:07) # Дата створення покупця в UTC форматі
    updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни покупця в UTC форматі
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**401:** Помилка авторизації.

---

## Створення нового покупця

**Endpoint:** `POST /buyer`

Даний маршрут створює нового покупця.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |

### Request Body

**Content-Type:** `application/json`

```json
{
  full_name: string (example: John Doe) # Повне ім'я покупця
  birthday: string (example: 2020-05-16) # Дата народження
  email: Array<string> # Перелік e-mail покупця
  phone: Array<string> # Перелік телефонів покупця. Телефони рекомендуємо передавати в міжнародному форматі з плюсом
  note: string (example: Примітка) # Примітка до покупця
  discount: number (example: 10) # Знижка для покупця
  company_id: integer (example: 112) # ID компанії зв'язаної с покупцем
  manager_id: integer (example: 12) # ID менеджера зв'язаного с покупцем
  shipping: Array<{
    address: string # Адреса доставки
    additional_address: string # 
    city: string (example: Kyiv) # Місто доставки
    region: string (example: Kyivska) # Область, штат, регіон
    zip_code: string (example: 50000) # Індекс
    country: string (example: Ukraine) # Країна доставки
    recipient_full_name: string (example: Ann Doe) # Ім'я отримувача (якщо відрізняється від покупця)
    recipient_phone: string (example: +1 555-234-7777) # Номер телефону отримувача (якщо відрізняється від покупця). Рекомендуємо передавати в міжнародному форматі з плюсом
    warehouse_ref: string (example: 1ec09d2e-e1c2-11e3-8c4a-0050568002cf) # UUID складу Нової Пошти (обов'язково з параметром delivery_service_id - ID служби доставки НП в СРМ)
    shipping_service: string (example: Нова Пошта) # Назва служби доставки
  }> # 
  custom_fields: Array<{
    uuid: string (example: LD_1021) # Зовнішній ідентифікатор поля
    value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` передавати масив рядків.
  }> # Користувацькі поля для покупця
}
```

### Responses

**201:** Успішна відповідь від сервера.

```json
{
  id: integer (example: 22) # Ідентифікатор покупця
  full_name: string (example: John Doe) # 
  birthday: string (example: 2020-05-16) # Дата народження
  email: Array<string> # 
  phone: Array<string> # 
  note: string (example: Примітка) # 
  created_at: string (example: 2020-05-16 17:00:07) # Дата створення покупця в UTC форматі
  updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни покупця в UTC форматі
}
```

**401:** Помилка авторизації.

---

## Імпорт покупців

**Endpoint:** `POST /buyer/import`

Даний маршрут імпортує покупців.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |

### Request Body

**Content-Type:** `application/json`

```json
{
  buyers: Array<{
    full_name: string (example: John Doe) # Повне ім'я покупця
    birthday: string (example: 2020-05-16) # Дата народження
    email: Array<string> # Перелік e-mail покупця
    phone: Array<string> # Перелік телефонів покупця. Телефони рекомендуємо передавати в міжнародному форматі з плюсом
    note: string (example: Примітка) # Примітка до покупця
    discount: number (example: 10) # Знижка для покупця
    company_id: integer (example: 112) # ID компанії зв'язаної с покупцем
    manager_id: integer (example: 12) # ID менеджера зв'язаного с покупцем
    shipping: Array<{
      address: string # Адреса доставки
      additional_address: string # 
      city: string (example: Kyiv) # Місто доставки
      region: string (example: Kyivska) # Область, штат, регіон
      zip_code: string (example: 50000) # Індекс
      country: string (example: Ukraine) # Країна доставки
      recipient_full_name: string (example: Ann Doe) # Ім'я отримувача (якщо відрізняється від покупця)
      recipient_phone: string (example: +1 555-234-7777) # Номер телефону отримувача (якщо відрізняється від покупця). Рекомендуємо передавати в міжнародному форматі з плюсом
      warehouse_ref: string (example: 1ec09d2e-e1c2-11e3-8c4a-0050568002cf) # UUID складу Нової Пошти (обов'язково з параметром delivery_service_id - ID служби доставки НП в СРМ)
      shipping_service: string (example: Нова Пошта) # Назва служби доставки
    }> # 
    custom_fields: Array<{
      uuid: string (example: LD_1021) # Зовнішній ідентифікатор поля
      value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` передавати масив рядків.
    }> # Користувацькі поля для покупця
  }> # 
}
```

### Responses

**201:** Успішна відповідь

```json
{
  status: boolean (example: true) # 
}
```

**400:** Помилка запиту.

```json
{
  status: boolean (example: false) # 
}
```

**401:** Помилка авторизації.

---

