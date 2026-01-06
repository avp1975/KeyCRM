# Company

## Створення новой компанії

**Endpoint:** `POST /companies`

Даний маршрут створює нову компанію.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |

### Request Body

**Content-Type:** `application/json`

```json
{
  name: string (example: Назва компанії) # Назва компанії
  title: string (example: Повна назва компанії) # Повна назва компанії
  bank_account: string (example: UA393287040000026006654312944) # Банківські реквізити
  notes: string (example: Примітка) # Примітка до компанії
  manager_id: integer (example: 12) # ID менеджера зв'язаного с компанією
  buyer_id: Array<string> # Перелік покупців, які потрібно зв'язати з компанією
  custom_fields: Array<{
    uuid: string (example: CY_1108) # Зовнішній ідентифікатор поля
    value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` передавати масив рядків.
  }> # Користувацькі поля для покупця
}
```

### Responses

**201:** Успішна відповідь від сервера.

```json
{
  id: integer (example: 22) # Ідентифікатор компанії
  name: string (example: Назва компанії) # 
  title: string (example: Повна назва компанії) # 
  notes: string (example: Примітка) # 
  bank_account: string (example: UA393287040000026006654312944) # 
  manager_id: integer (example: 12) # Ідентифікатор відповідального менеджера
  custom_fields: Array<{
    uuid: string (example: CY_1108) # Зовнішній ідентифікатор поля
    value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` передавати масив рядків.
  }> # Користувацькі поля для компанії
  created_at: string (example: 2020-05-16 17:00:07) # Дата створення компанії в UTC форматі
  updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни компанії в UTC форматі
}
```

**401:** Помилка авторизації.

---

## Отримання списку компаній

**Endpoint:** `GET /companies`

Даний маршрут повертає список компаній.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |
| include | query | No | string | Підключення додаткових асоціацій, розділені комами. Приклад: <strong>manager,company</strong> <br/><br/> Допустимі асоціації `manager`, `buyer`, `custom_fields` |
| filter | query | No | object | Фільтрація списку компаній |

### Responses

**200:** Успішна відповідь для запиту з усіма доступними значеннями параметра `include`. Результат у пагінованому вигляді.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer (example: 22) # Ідентифікатор компанії
    name: string (example: Назва компанії) # 
    title: string (example: Повна назва компанії) # 
    notes: string (example: Примітка) # 
    bank_account: string (example: UA393287040000026006654312944) # 
    manager_id: integer (example: 12) # Ідентифікатор відповідального менеджера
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
    } # Інформація про менеджера компанії. Повертається тільки, якщо вказати `include=manager`
    buyer: {
      id: integer (example: 1) # ID покупця в KeyCRM
      full_name: string (example: John Doe) # Повне ім'я покупця
      email: string (example: john.doe@mail.app) # E-mail покупця
      phone: string (example: +1 555-234-1234) # Телефон покупця
      company_id: integer (example: 112) # ID компанії зв'язаної с покупцем
      manager_id: integer (example: 12) # ID менеджера зв'язаного с покупцем
    } # Інформація про покупця. Повертається тільки, якщо вказати `include=buyer`
    custom_fields: Array<{
      id: integer (example: 123) # ID поля в системі
      uuid: string (example: OR_1037) # Зовнішній ідентифікатор поля
      name: string (example: Кличка) # Назва поля
      type: string (example: text) # Тип поля. Можливі значення: `link (посилання)`, `select (список/мультисписок)`, `switcher (так/ні)`, `float (число)`, `number (ціле число)`, `textarea (текст)`, `text (рядок)`, `date (дата)`, `datetime (дата і час)`
      value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` повертається масив рядків.
    }> # Користувацькі поля в компангії. Повертаються тільки заповнені, якщо вказати `include=custom_fields`
    created_at: string (example: 2020-05-16 17:00:07) # Дата створення компанії в UTC форматі
    updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни компанії в UTC форматі
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**401:** Помилка авторизації.

---

## Отримання сутності компанії за ідентифікатором

**Endpoint:** `GET /companies/{companyId}`

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| companyId | path | Yes | string | Ідентифікатор компанії |
| Accept | header | No | string | application/json |
| include | query | No | string | Підключення додаткових асоціацій, розділені комами. Приклад: <strong>manager,company</strong> <br/><br/> Допустимі асоціації `manager`, `buyer`, `custom_fields` |

### Responses

**200:** Успішна відповідь для запиту з усіма доступними значеннями параметра `include`.

```json
{
  id: integer (example: 22) # Ідентифікатор компанії
  name: string (example: Назва компанії) # 
  title: string (example: Повна назва компанії) # 
  notes: string (example: Примітка) # 
  bank_account: string (example: UA393287040000026006654312944) # 
  manager_id: integer (example: 12) # Ідентифікатор відповідального менеджера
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
  } # Інформація про менеджера компанії. Повертається тільки, якщо вказати `include=manager`
  buyer: {
    id: integer (example: 1) # ID покупця в KeyCRM
    full_name: string (example: John Doe) # Повне ім'я покупця
    email: string (example: john.doe@mail.app) # E-mail покупця
    phone: string (example: +1 555-234-1234) # Телефон покупця
    company_id: integer (example: 112) # ID компанії зв'язаної с покупцем
    manager_id: integer (example: 12) # ID менеджера зв'язаного с покупцем
  } # Інформація про покупця. Повертається тільки, якщо вказати `include=buyer`
  custom_fields: Array<{
    id: integer (example: 123) # ID поля в системі
    uuid: string (example: OR_1037) # Зовнішній ідентифікатор поля
    name: string (example: Кличка) # Назва поля
    type: string (example: text) # Тип поля. Можливі значення: `link (посилання)`, `select (список/мультисписок)`, `switcher (так/ні)`, `float (число)`, `number (ціле число)`, `textarea (текст)`, `text (рядок)`, `date (дата)`, `datetime (дата і час)`
    value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` повертається масив рядків.
  }> # Користувацькі поля в компангії. Повертаються тільки заповнені, якщо вказати `include=custom_fields`
  created_at: string (example: 2020-05-16 17:00:07) # Дата створення компанії в UTC форматі
  updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни компанії в UTC форматі
}
```

**401:** Помилка авторизації.

**404:** Компанію не знайдено.

---

## Оновлення існуючої компанії

**Endpoint:** `PUT /companies/{companyId}`

Даний маршрут оновлює існуючу компанію.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| companyId | path | Yes | string | Ідентифікатор компанії |
| Accept | header | No | string | application/json |

### Request Body

**Content-Type:** `application/json`

```json
{
  name: string (example: Назва компанії) # Назва компанії
  title: string (example: Повна назва компанії) # Повна назва компанії
  bank_account: string (example: UA393287040000026006654312944) # Банківські реквізити
  notes: string (example: Примітка) # Примітка до компанії
  manager_id: integer (example: 12) # ID менеджера зв'язаного с компанією
  buyer_id: Array<string> # Перелік покупців, які потрібно зв'язати з компанією
  custom_fields: Array<{
    uuid: string (example: CY_1108) # Зовнішній ідентифікатор поля
    value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` передавати масив рядків.
  }> # Користувацькі поля для покупця
}
```

### Responses

**200:** Успішна відповідь від сервера.

```json
{
  id: integer (example: 22) # Ідентифікатор компанії
  name: string (example: Назва компанії) # 
  title: string (example: Повна назва компанії) # 
  notes: string (example: Примітка) # 
  bank_account: string (example: UA393287040000026006654312944) # 
  manager_id: integer (example: 12) # Ідентифікатор відповідального менеджера
  custom_fields: Array<{
    uuid: string (example: CY_1108) # Зовнішній ідентифікатор поля
    value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` передавати масив рядків.
  }> # Користувацькі поля для компанії
  created_at: string (example: 2020-05-16 17:00:07) # Дата створення компанії в UTC форматі
  updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни компанії в UTC форматі
}
```

**401:** Помилка авторизації.

**404:** Компанію не знайдено.

---

