# Offer

## Отримання варіантів товарів

**Endpoint:** `GET /offers`

Даний маршрут дозволяє отримати список варіантів товарів. Якщо потрібно отримати інформацію про товар, якому належить варіант, то вкажіть параметр `include=product`.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |
| include | query | No | string |  Підключення додаткових асоціацій<br/><br/> Допустимі асоціації `product`  |
| sort | query | No | string | Сортування списку вариантів товарів |
| filter | query | No | object | Фільтрація списку вариантів товарів |

### Responses

**200:** Успішна відповідь для запиту з параметром `include=product`. Результат у пагінованому вигляді.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer (example: 22) # Ідентифікатор варіанту товару
    product_id: integer (example: 22) # Ідентифікатор товару до якого відноситься варіант
    sku: string (example: sku001) # SKU варіанту товару
    barcode: string (example: 11222111211) # Штрих-код товару
    thumbnail_url: string (example: https://i.etsystatic.com/22591342/r/il/52142a/2285383547/il_570xN.2285383547_h8a2.jpg) # Зображення варіанту товару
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
    product: {
      id: integer # Ідентифікатор товару
      name: string (example: Iphone XS max 256gb) # Назва товару
      description: string (example: Ущільнена тканина, дві ручки, основне відділення та золотиста фурнітура.) # Опис товару
      thumbnail_url: string (example: https://i.etsystatic.com/22591342/r/il/52142a/2285383547/il_570xN.2285383547_h8a2.jpg) # Основне зображення товару
      attachments_data: Array<{}> # Масив зображення товару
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
      properties_agg: {
        Назва властивості: Array<string> # Масив зі значеннями властивості
      } # Об'єкт з усіма властивостями товару
      category_id: number (example: 1) # ID категорії товару
      created_at: string (example: 2020-05-16 17:00:07) # Дата створення в UTC форматі
      updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни в UTC форматі
    } # Інформація про товар якому належить варіант. Приходить тільки якщо вказати `include=product`
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**401:** Помилка авторизації.

---

## Редагування варіантів товару

**Endpoint:** `PUT /offers`

Даний маршрут дозволяє змінити параметри вартості, закупівельної вартості, ваги і габаритів варіанту товару.

### Request Body

**Content-Type:** `application/json`

```json
{
  offers: Array<{
    id: integer (example: 1) # ID варіанту товару у KeyCRM
    sku: string (example: 001-242) # Артикул варіанту товару
    price: number (example: 11.99) # Вартість варіанту товару
    purchased_price: number (example: 9.99) # Закупівельна вартість варіанту товару
    weight: number (example: 0.2) # Вага варіанту товару в одиницях налаштувань у KeyCRM
    height: number (example: 10.0) # Висота варіанту товару в одиницях налаштувань у KeyCRM
    image_url: string (example: https://example.com/image.jpg) # Посилання на зображення варіанту товару
    length: number (example: 15.0) # Довжина варіанту товару в одиницях налаштувань у KeyCRM
    width: number (example: 5.0) # Ширина варіанту товару в одиницях налаштувань у KeyCRM
  }> # 
}
```

### Responses

**202:** Успішна відповідь

```json
{
  status: boolean (example: true) # 
}
```

**401:** Помилка авторизації.

**422:** Помилка валідації.

---

## Отримання списку залишків

**Endpoint:** `GET /offers/stocks`

Даний маршрут повертає список залишків.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |
| filter | query | No | object | Фільтрація списку залишків |

### Responses

**200:** Успішна відповідь для запиту з параметром `filter[details]=true`. Результат у пагінованому вигляді.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer (example: 22) # Ідентифікатор варіанту товару
    sku: string (example: sku001) # SKU варіанту товару
    price: number (example: 123.5) # Вартість варіанту товару
    purchased_price: number (example: 50.5) # Закупівельна вартість варіанту товару
    quantity: number (example: 98) # Загальна кількість залишків
    reserve: number (example: 8) # Загальна кількість зарезервованих залишків
    warehouse: Array<{
      id: integer (example: 22) # Ідентифікатор складу
      name: string (example: Основний) # Назва складу
      quantity: number (example: 98) # Кількість залишків на складі
      reserve: number (example: 8) # Кількість зарезервованих залишків на складі
    }> # Інформація по складам з залишками. Приходить тільки якщо вказати `filter[details]=true`
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**401:** Помилка авторизації.

---

## Оновлення залишків товару на складі

**Endpoint:** `PUT /offers/stocks`

Створює запис руху товарів для приведення залишків на складі до потрібної кількості.

### Request Body

**Content-Type:** `application/json`

```json
{
  warehouse_id: integer (example: 1) # Ідентифікатор складу. Обов'язкове поле
  stocks: Array<{
    id: integer (example: 1) # ID варіанту товару у KeyCRM
    sku: string (example: 001-242) # Артикул товару
    quantity: number (example: 1) # Кількість одиниць на складі
  }> # 
}
```

### Responses

**202:** Успішна відповідь

```json
{
  status: boolean (example: true) # 
}
```

**401:** Помилка авторизації.

**422:** Помилка валідації.

---

