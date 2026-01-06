# Users

## Отримання списку користувачів

**Endpoint:** `GET /users`

Даний маршрут повертає пагінований список користувачів.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |
| filter | query | No | object | Фільтрація списку користувачів |

### Responses

**200:** Успішна відповідь для запиту з усіма доступними значеннями. Результат у пагінованому вигляді.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer (example: 1) # ID менеджера
    first_name: string (example: John) # Ім'я менеджера
    last_name: string (example: Doe) # Прізвище менеджера
    full_name: string (example: John Doe) # Повне ім'я менеджера
    username: string (example: johndoe) # Логін менеджера
    email: string (example: john.doe@mail.app) # E-mail менеджера
    phone: string (example: +1 555-234-1234) # Телефон менеджера
    role_id: integer (example: 2) # ID ролі менеджера
    status: string (example: active) # Статус менеджера. Можливі варіанти: active, pending або blocked
    created_at: string (example: 2020-05-16 17:00:07) # Дата створення в UTC форматі
    updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни в UTC форматі
    last_logged_at: string (example: 2020-05-16 17:00:07) # Дата останньої логіну в UTC форматі
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**401:** Помилка авторизації.

---

