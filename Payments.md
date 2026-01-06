# Payments

## Отримання списку зовнішніх транзакцій

**Endpoint:** `GET /payments/external-transactions`

Даний маршрут повертає пагінований список зовнішніх транзакцій.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |
| filter | query | No | object | Фільтрація списку транзакцій |

### Responses

**200:** Успішна відповідь відсервера. Результат у пагінованому вигляді.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer (example: 22) # Ідентифікатор транзакції
    uuid: integer (example: 11) # ID зовнішньої транзакції
    source_uuid: string (example: 4815162342) # Унікальний ідентифікатор транзакції із завантаженого джерела
    gateway_id: integer (example: 1) # Ідентифікатор платіжного сервісу
    payments_data: Array<{}> # Данні платіжу
    amount: number (example: 122.5) # Сума транзакції
    description: string # Опис транзакції
    currency: string (example: UAH) # Валюта транзакції
    transaction_date: string (example: 2020-05-16 17:00:07) # Дата і час транзакції в UTC форматі
    created_at: string (example: 2020-05-16 17:00:07) # Дата створення платежу в UTC форматі
    updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни платежу в UTC форматі
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**401:** Помилка авторизації.

---

## Додавання зовнішньої транзакції до оплати

**Endpoint:** `POST /payments/{paymentId}/external-transactions`

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| paymentId | path | Yes | string | Ідентифікатор оплати. |

### Request Body

**Content-Type:** `application/json`

```json
{
  transaction_id: number (example: 1) # ID зовнішньої транзакції
  transaction_uuid: string (example: NlpssJSQedtUoB9i) # Зовнішній ідентифікатор зовнішньої транзакції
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

**404:** Сутності не знайдено.

**422:** Помилка валідації.

---

