# Calls

## Отримання списку дзвінків

**Endpoint:** `GET /calls`

Даний маршрут повертає пагінований список дзвінків.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |
| include | query | No | string | Підключення додаткових асоціацій, розділені комами. Приклад: <strong>manager</strong> <br/><br/> Допустимі асоціації `manager`, `service`, `lead`, `client` |
| filter | query | No | object | Фільтрація списку дзвінків |

### Responses

**200:** Успішна відповідь для запиту з усіма доступними значеннями параметра `include`. Результат у пагінованому вигляді.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer (example: 22) # Ідентифікатор дзвінка
    internal_number: string (example: +1 555-234-7777) # Внутрішній номер
    external_number: string (example: +1 555-234-7777) # Зовнішній номер
    source_number: string (example: +1 555-234-7777) # Номер телефонії
    reference_id: string (example: 1ec09d2e-e1c2-11e3-8c4a-0050568002cf) # Зовнішній ідентифікатор дзвінка
    type: string (example: incoming) # Тип дзвінка (incoming, outgoing)
    state: string (example: completed) # Стан дзвінка (started, pending, answered, canceled, busy, completed, transferred)
    user_id: integer (example: 1) # Ідентифікатор менеджера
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
    call_route_service_id: integer (example: 1) # Ідентифікатор сервісу, який обробляє дзвінок
    service: {
      id: integer (example: 1) # Ідентифікатор сервісу
      name: string (example: Ringostat) # Назва сервісу
      alias: string (example: ringostat) # Системна назва сервісу
      service: string (example: ringostat) # Інтерфейс сервісу
      uuid: string # Унікальний ідентифікатор сервісу
      is_active: boolean (example: true) # Ознака того, чи активний сервіс
      configuraion: {} # Конфігурація сервісу
      created_at: string # Дата створення сервісу в UTC форматі
      updated_at: string # Дата останньої зміни сервісу в UTC форматі
      deleted_at: string # Дата видалення сервісу в UTC форматі
    } # Інформація про сервіс, який обробляє дзвінок
    duration: integer (example: 30) # Тривалість дзвінка в секундах
    call_url: string # Посилання на дзвінок
    comment: string # Коментар до дзвінка
    client_id: integer (example: 1) # Ідентифікатор клієнта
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
    } # Клієнт з яким асоційований дзвінок
    lead_id: integer (example: 1) # Ідентифікатор картки воронки
    lead: {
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
    } # Карта воронки з якою асоційований дзвінок
    utm_source: string (example: facebook) # Джерело кампанії
    utm_medium: string (example: banner) # Тип трафіку
    utm_campaign: string (example: sale) # Назва кампанії
    utm_term: string (example: landing page) # Ключове слово
    utm_content: string (example: -30%) # Ідентифікатор оголошення
    created_at: string (example: 2020-05-16 17:00:07) # Дата створення дзвінка в UTC форматі
    updated_at: string (example: 2020-05-16 17:00:07) # Дата останньої зміни дзвінка в UTC форматі
  }> # 
  first_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=1) # 
  last_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=5) # 
  next_page_url: string (example: https://openapi.keycrm.app/{current_path}?page=2) # 
}
```

**401:** Помилка авторизації.

---

