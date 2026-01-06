# Products

## Отримання списку товарів

**Endpoint:** `GET /products`

Даний маршрут повертає пагінований список товарів.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |
| include | query | No | string | Підключення додаткових асоціацій, розділені комами. Приклад: <strong>custom_fields</strong> <br/><br/> Допустимі асоціації `custom_fields` |
| filter | query | No | object | Фільтрація списку товарів |

### Responses

**200:** Успішна відповідь для запиту з усіма доступними значеннями параметра `include`. Результат у пагінованому вигляді.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer # Ідентифікатор товару
    name: string (example: Iphone XS max 256gb) # Назва товару
    sku: string (example: 001-242) # Артикул товару. Повертається тільки якщо у товару немає варіантів (`has_offers == false`).
    barcode: string (example: 001-242) # Штрихкод товару. Повертається тільки якщо у товару немає варіантів (`has_offers == false`).
    price: number (example: 124.5) # Вартість товару. Повертається тільки якщо у товару немає варіантів (`has_offers == false`).
    purchased_price: number (example: 124.5) # Закупівельна вартість товару. Повертається тільки якщо у товару немає варіантів (`has_offers == false`).
    description: string (example: Ущільнена тканина, дві ручки, основне відділення та золотиста фурнітура.) # Опис товару
    thumbnail_url: string (example: https://i.etsystatic.com/22591342/r/il/52142a/2285383547/il_570xN.2285383547_h8a2.jpg) # Основне зображення товару
    attachments_data: Array<{}> # Зображення товару
    quantity: number (example: 124) # Загальні залишки по товару, або по всіх варіантах товару, якщо вони є.
    unit_type: string (example: кг) # Одиниці виміру товару. Якщо використовуються системні `шт`, то значення буде `null`
    currency_code: string (example: UAH) # Валюта товару
    min_price: number (example: 124.5) # Мінімальна вартість варіантів товару. Якщо товар без варіантів (`has_offers == false`), то буде дорівнювати вартості товару.
    max_price: number (example: 124.5) # Максимальна вартість варіантів товару. Якщо товар без варіантів (`has_offers == false`), то буде дорівнювати вартості товару.
    weight: number (example: 12.5) # Вага товару за замовчуванням
    length: number (example: 25.0) # Довжина товару за замовчуванням
    width: number (example: 10.0) # Ширина товару за замовчуванням
    height: number (example: 7.5) # Висота товару за замовчуванням в системних одиницях
    has_offers: boolean (example: false) # Ознака наявності варіантів у товару. Якщо `true`, то інформацію по варіантам можна отримати окремим запитом `GET /offers` вказавши в `filter[product_id]` ID товару.
    is_archived: boolean (example: false) # Чи товар архівний
    category_id: number (example: 1) # ID категорії товару
    created_at: string (example: 2020-05-16 17:00:07) # Дата створення в UTC форматі
    updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни в UTC форматі
    custom_fields: Array<{
      id: integer (example: 123) # ID поля в системі
      uuid: string (example: OR_1037) # Зовнішній ідентифікатор поля
      name: string (example: Кличка) # Назва поля
      type: string (example: text) # Тип поля. Можливі значення: `link (посилання)`, `select (список/мультисписок)`, `switcher (так/ні)`, `float (число)`, `number (ціле число)`, `textarea (текст)`, `text (рядок)`, `date (дата)`, `datetime (дата і час)`
      value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` повертається масив рядків.
    }> # Користувацькі поля в товарі. Повертаються тільки заповнені, якщо вказати `include=custom_fields`
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**401:** Помилка авторизації.

---

## Створення нового товару

**Endpoint:** `POST /products`

Даний маршрут створює новий товар без варіантів (наборів властивостей). При створенні можна задавати значення для існуючих користувацьких полів у товарах.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |

### Request Body

**Content-Type:** `application/json`

```json
{
  name: string (example: Iphone XS max 256gb) # Назва товару
  description: string (example: Ущільнена тканина, дві ручки, основне відділення та золотиста фурнітура.) # Опис товару
  pictures: Array<string> # Зображення товару, максимум 6 штук, перше - головне
  currency_code: string (example: UAH) # Валюта товару
  sku: string (example: 001-242) # Артикул товару
  barcode: string (example: 11222111211) # Штрих-код товару
  price: number (example: 124.5) # Ціна товару за одиницю
  purchased_price: number (example: 124.5) # Ціна закупівлі товару за одиницю
  unit_type: string (example: кг) # Одиниці виміру товару
  weight: number (example: 12.5) # Вага товару за замовчуванням
  length: number (example: 25.0) # Довжина товару за замовчуванням
  width: number (example: 10.0) # Ширина товару за замовчуванням
  height: number (example: 7.5) # Висота товару за замовчуванням в системних одиницях
  category_id: number (example: 1) # ID категорії товару
  custom_fields: Array<{
    uuid: string (example: CT_1108) # Зовнішній ідентифікатор поля
    value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` передавати масив рядків.
  }> # Користувацькі поля в товарі
}
```

### Responses

**201:** Успішна відповідь від сервера.

```json
{
  id: integer # Ідентифікатор товару
  name: string (example: Iphone XS max 256gb) # Назва товару
  description: string (example: Ущільнена тканина, дві ручки, основне відділення та золотиста фурнітура.) # Опис товару
  thumbnail_url: string (example: https://i.etsystatic.com/22591342/r/il/52142a/2285383547/il_570xN.2285383547_h8a2.jpg) # Зображення товару
  attachments_data: Array<{}> # Зображення товару
  quantity: number (example: 124) # Загальні залишки по всіх варіантах товару
  unit_type: string (example: кг) # Одиниці виміру товару. Якщо використовуються системні `шт`, то значення буде `null`
  currency_code: string (example: UAH) # Валюта товару
  sku: string (example: 001-242) # Артикул товару
  min_price: number (example: 124.5) # Мінімальна вартість варіантів товару
  max_price: number (example: 124.5) # Максимальна вартість варіантів товару
  weight: number (example: 12.5) # Вага товару за замовчуванням
  length: number (example: 25.0) # Довжина товару за замовчуванням
  width: number (example: 10.0) # Ширина товару за замовчуванням
  height: number (example: 7.5) # Висота товару за замовчуванням в системних одиницях
  has_offers: boolean (example: true) # Чи є у товару варіанти
  is_archived: boolean (example: false) # Чи товар архівний
  category_id: number (example: 1) # ID категорії товару
  created_at: string (example: 2020-05-16 17:00:07) # Дата створення в UTC форматі
  updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни в UTC форматі
}
```

**401:** Помилка авторизації.

---

## Створення нових товарів списком

**Endpoint:** `POST /products/import`

Даний маршрут дозволяє створювати нові товари списком, до 100 шт. за один запит.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |

### Request Body

**Content-Type:** `application/json`

```json
{
  products: Array<{
    name: string (example: Iphone XS max 256gb) # Назва товару
    description: string (example: Ущільнена тканина, дві ручки, основне відділення та золотиста фурнітура.) # Опис товару
    pictures: Array<string> # Зображення товару, максимум 6 штук, перше - головне
    currency_code: string (example: UAH) # Валюта товару
    sku: string (example: 001-242) # Артикул товару
    barcode: string (example: 11222111211) # Штрих-код товару
    price: number (example: 124.5) # Ціна товару за одиницю
    purchased_price: number (example: 124.5) # Ціна закупівлі товару за одиницю
    unit_type: string (example: кг) # Одиниці виміру товару
    weight: number (example: 12.5) # Вага товару за замовчуванням
    length: number (example: 25.0) # Довжина товару за замовчуванням
    width: number (example: 10.0) # Ширина товару за замовчуванням
    height: number (example: 7.5) # Висота товару за замовчуванням в системних одиницях
    category_id: number (example: 1) # ID категорії товару
    custom_fields: Array<{
      uuid: string (example: CT_1108) # Зовнішній ідентифікатор поля
      value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` передавати масив рядків.
    }> # Користувацькі поля в товарі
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

**401:** Помилка авторизації.

---

## Отримання сутності товару за ідентифікатором

**Endpoint:** `GET /products/{productId}`

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| productId | path | Yes | string | Ідентифікатор продукту |
| Accept | header | No | string | application/json |
| include | query | No | string | Підключення додаткових асоціацій, розділені комами. Приклад: <strong>custom_fields</strong> <br/><br/> Допустимі асоціації `custom_fields` |

### Responses

**200:** Успішна відповідь для запиту з усіма доступними значеннями параметра `include`.

```json
{
  id: integer # Ідентифікатор товару
  name: string (example: Iphone XS max 256gb) # Назва товару
  sku: string (example: 001-242) # Артикул товару. Повертається тільки якщо у товару немає варіантів (`has_offers == false`).
  barcode: string (example: 001-242) # Штрихкод товару. Повертається тільки якщо у товару немає варіантів (`has_offers == false`).
  price: number (example: 124.5) # Вартість товару. Повертається тільки якщо у товару немає варіантів (`has_offers == false`).
  purchased_price: number (example: 124.5) # Закупівельна вартість товару. Повертається тільки якщо у товару немає варіантів (`has_offers == false`).
  description: string (example: Ущільнена тканина, дві ручки, основне відділення та золотиста фурнітура.) # Опис товару
  thumbnail_url: string (example: https://i.etsystatic.com/22591342/r/il/52142a/2285383547/il_570xN.2285383547_h8a2.jpg) # Основне зображення товару
  attachments_data: Array<{}> # Зображення товару
  quantity: number (example: 124) # Загальні залишки по товару, або по всіх варіантах товару, якщо вони є.
  unit_type: string (example: кг) # Одиниці виміру товару. Якщо використовуються системні `шт`, то значення буде `null`
  currency_code: string (example: UAH) # Валюта товару
  min_price: number (example: 124.5) # Мінімальна вартість варіантів товару. Якщо товар без варіантів (`has_offers == false`), то буде дорівнювати вартості товару.
  max_price: number (example: 124.5) # Максимальна вартість варіантів товару. Якщо товар без варіантів (`has_offers == false`), то буде дорівнювати вартості товару.
  weight: number (example: 12.5) # Вага товару за замовчуванням
  length: number (example: 25.0) # Довжина товару за замовчуванням
  width: number (example: 10.0) # Ширина товару за замовчуванням
  height: number (example: 7.5) # Висота товару за замовчуванням в системних одиницях
  has_offers: boolean (example: false) # Ознака наявності варіантів у товару. Якщо `true`, то інформацію по варіантам можна отримати окремим запитом `GET /offers` вказавши в `filter[product_id]` ID товару.
  is_archived: boolean (example: false) # Чи товар архівний
  category_id: number (example: 1) # ID категорії товару
  created_at: string (example: 2020-05-16 17:00:07) # Дата створення в UTC форматі
  updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни в UTC форматі
  custom_fields: Array<{
    id: integer (example: 123) # ID поля в системі
    uuid: string (example: OR_1037) # Зовнішній ідентифікатор поля
    name: string (example: Кличка) # Назва поля
    type: string (example: text) # Тип поля. Можливі значення: `link (посилання)`, `select (список/мультисписок)`, `switcher (так/ні)`, `float (число)`, `number (ціле число)`, `textarea (текст)`, `text (рядок)`, `date (дата)`, `datetime (дата і час)`
    value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` повертається масив рядків.
  }> # Користувацькі поля в товарі. Повертаються тільки заповнені, якщо вказати `include=custom_fields`
}
```

**401:** Помилка авторизації.

**404:** Товар не знайдено.

---

## Оновлення існуючого товару

**Endpoint:** `PUT /products/{productId}`

Даний маршрут оновлює існуючий товар.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| productId | path | Yes | string | Ідентифікатор товару |
| Accept | header | No | string | application/json |

### Request Body

**Content-Type:** `application/json`

```json
{
  name: string (example: Iphone XS max 256gb) # Назва товару
  description: string (example: Ущільнена тканина, дві ручки, основне відділення та золотиста фурнітура.) # Опис товару
  pictures: Array<string> # Зображення товару, максимум 6 штук, перше - головне
  currency_code: string (example: UAH) # Валюта товару
  sku: string (example: 001-242) # Артикул товару
  barcode: string (example: 11222111211) # Штрих-код товару
  price: number (example: 124.5) # Ціна товару за одиницю
  purchased_price: number (example: 124.5) # Ціна закупівлі товару за одиницю
  unit_type: string (example: кг) # Одиниці виміру товару
  weight: number (example: 12.5) # Вага товару за замовчуванням
  length: number (example: 25.0) # Довжина товару за замовчуванням
  width: number (example: 10.0) # Ширина товару за замовчуванням
  height: number (example: 7.5) # Висота товару за замовчуванням в системних одиницях
  category_id: number (example: 1) # ID категорії товару
  custom_fields: Array<{
    uuid: string (example: CT_1108) # Зовнішній ідентифікатор поля
    value: string (example: Лорд) # Значення поля. Для полів з типом `select (список/мультисписок)` передавати масив рядків.
  }> # Користувацькі поля в товарі
}
```

### Responses

**202:** Успішна відповідь від сервера.

```json
{
  id: integer # Ідентифікатор товару
  name: string (example: Iphone XS max 256gb) # Назва товару
  description: string (example: Ущільнена тканина, дві ручки, основне відділення та золотиста фурнітура.) # Опис товару
  thumbnail_url: string (example: https://i.etsystatic.com/22591342/r/il/52142a/2285383547/il_570xN.2285383547_h8a2.jpg) # Зображення товару
  attachments_data: Array<{}> # Зображення товару
  quantity: number (example: 124) # Загальні залишки по всіх варіантах товару
  unit_type: string (example: кг) # Одиниці виміру товару. Якщо використовуються системні `шт`, то значення буде `null`
  currency_code: string (example: UAH) # Валюта товару
  sku: string (example: 001-242) # Артикул товару
  min_price: number (example: 124.5) # Мінімальна вартість варіантів товару
  max_price: number (example: 124.5) # Максимальна вартість варіантів товару
  weight: number (example: 12.5) # Вага товару за замовчуванням
  length: number (example: 25.0) # Довжина товару за замовчуванням
  width: number (example: 10.0) # Ширина товару за замовчуванням
  height: number (example: 7.5) # Висота товару за замовчуванням в системних одиницях
  has_offers: boolean (example: true) # Чи є у товару варіанти
  is_archived: boolean (example: false) # Чи товар архівний
  category_id: number (example: 1) # ID категорії товару
  created_at: string (example: 2020-05-16 17:00:07) # Дата створення в UTC форматі
  updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни в UTC форматі
}
```

**401:** Помилка авторизації.

**404:** Товар не знайдено.

---

## Створення нових варіантів товару

**Endpoint:** `POST /products/{productId}/offers`

Даний маршрут створює нові варіанти товару. Максимум 100 шт. за один запит.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| productId | path | Yes | string | Ідентифікатор товару |
| Accept | header | No | string | application/json |

### Request Body

**Content-Type:** `application/json`

```json
{
  offers: Array<{
    sku: string (example: 001-242) # Артикул варіанту товару
    barcode: string (example: 11222111211) # Штрих-код товару
    price: number (example: 11.99) # Вартість варіанту товару
    purchased_price: number (example: 9.99) # Закупівельна вартість варіанту товару
    weight: number (example: 0.2) # Вага варіанту товару в одиницях налаштувань у KeyCRM
    height: number (example: 10.0) # Висота варіанту товару в одиницях налаштувань у KeyCRM
    image_url: string (example: https://example.com/image.jpg) # Посилання на зображення варіанту товару
    length: number (example: 15.0) # Довжина варіанту товару в одиницях налаштувань у KeyCRM
    width: number (example: 5.0) # Ширина варіанту товару в одиницях налаштувань у KeyCRM
    properties: Array<{
      name: string (example: Color) # 
      value: string (example: Gold) # 
    }> # Властивості варіанту. Кожна властивість має включати в себе параметри `name` і `value`, без них буде ігноруватися.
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

**401:** Помилка авторизації.

---

## Отримання списку категорій товарів

**Endpoint:** `GET /products/categories`

Даний маршрут повертає пагінований список категорій товарів.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |
| filter | query | No | object | Фільтрація списку категорій товарів |

### Responses

**200:** Успішна відповідь для запиту. Результат у пагінованому вигляді.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer (example: 1) # Ідентифікатор категорії
    name: string (example: Взуття) # Назва категорії
    parent_id: number (example: 1) # Ідентифікатор батькіскької категорії. Для кореневих категорій буде `null`.
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**401:** Помилка авторизації.

---

## Створення нової категорії товарів

**Endpoint:** `POST /products/categories`

Даний маршрут створює нову категорію товарів.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |

### Request Body

**Content-Type:** `application/json`

```json
{
  name: string (example: Взуття) # Назва категорії
  parent_id: integer (example: 1) # Ідентифікатор батьківської категорії, якщо створюєте підкатегорію.
}
```

### Responses

**201:** Успішна відповідь від сервера.

```json
{
  id: integer (example: 1) # Ідентифікатор категорії
  name: string (example: Взуття) # Назва категорії
  parent_id: number (example: 1) # Ідентифікатор батькіскької категорії. Для кореневих категорій буде `null`.
}
```

**401:** Помилка авторизації.

---

