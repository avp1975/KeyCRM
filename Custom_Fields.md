# Custom Fields

## Отримання списку користувацьких полів

**Endpoint:** `GET /custom-fields`

Даний маршрут дозволяє отримати список всіх користувацьких полів. Якщо потрібно отримати опції списочних полів, то вкажіть параметр `include=options`.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| include | query | No | string | Підключення додаткових асоціацій<br/><br/> Допустимі асоціації: `options`(опції списочних полів) |
| sort | query | No | string | Сортування списку користувацьких полів |
| filter | query | No | object | Фільтрація списку користувацьких полів |

### Responses

**200:** Успішна відповідь для запиту з параметром `include=options`

```json
Array<{
  id: integer (example: 123) # ID поля в системі
  name: string (example: Варіанти дизайну) # Назва поля
  uuid: string (example: OR_1037) # Зовнішній ідентифікатор поля
  model: string (example: order) # Сутність до якої відноситься поле. Можливі значення: `order (замовлення)`, `lead (заявка)`, `client (покупець)`, `crm_product (товар)`
  type: string (example: select) # Тип поля. Можливі значення: `link (посилання)`, `select (список/мультисписок)`, `switcher (так/ні)`, `float (число)`, `number (ціле число)`, `textarea (текст)`, `text (рядок)`, `date (дата)`, `datetime (дата і час)`
  required: boolean (example: true) # Обов'язкове поле (так/ні)
  position: integer (example: 3) # Позиція поля
  is_multiple: boolean (example: true) # Мультисписок (так/ні)
  options: Array<{
    id: integer (example: 12) # ID опції
    field_id: integer (example: 2) # ID поля в системі до якого відноситься опція
    value: string (example: Варіант А) # Назва опції
  }> # Опції для полів з типом `select (список/мультисписок)`. Для решти типів масив буде пустим.
}>
```

**401:** Помилка авторизації.

---

