# Storage

## Отримання списку завантажених файлів

**Endpoint:** `GET /storage`

Даний маршрут повертає список файлів.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| Accept | header | No | string | application/json |
| limit | query | No | integer | Максимальна кількість елементів у пагінованому списку. Максимум 50. |
| page | query | No | integer | Вкажіть сторінку |
| sort | query | No | string | Сортування списку файлів |

### Responses

**200:** Успішна відповідь. Результат у пагінованому вигляді.

```json
{
  total: integer (example: 100) # Кількість знайдених елементів у запиті
  current_page: integer (example: 1) # 
  per_page: integer (example: 15) # Кількість елементів у масиві для кожного запиту
  data: Array<{
    id: integer # Ідентифікатор файлу в системі
    file_name: string (example: 6XTec5rSOzA5c9yi7LShrJ8sRwsOHvqc.jpeg) # Шифрована назва завантаженого файлу
    url: string (example: https://openapi.keycrm.app/storage/comany-name/6XTec5rSOzA5c9yi7LShrJ8sRwsOHvqc.jpeg) # 
    size: integer (example: 563263) # Розмір завантаженого файлу в байтах
    extension: string (example: png) # Розширення файлу
    original_file_name: string (example: my-image.png) # Оригінальна назва завантаженого файлу
    mime_type: string (example: image/png) # MIME-тип завантаженого файлу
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

## Отримання списку файлів по сутності

**Endpoint:** `GET /storage/attachment/{entityType}/{entityId}`

Даний маршрут повертає список файлів по сутності.

### Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| entityType | path | Yes | string | Тип сутності, по якій потрібно отримати файли. Можливі значення: `order` (замовлення) або `pipelines` (картка у воронках). |
| entityId | path | Yes | string | Ідентифікатор сутності в системі |

### Responses

**200:** Успішна відповідь.

```json
Array<{
  id: integer # Ідентифікатор файлу в системі
  file_name: string (example: 6XTec5rSOzA5c9yi7LShrJ8sRwsOHvqc.jpeg) # Шифрована назва завантаженого файлу
  url: string (example: https://openapi.keycrm.app/storage/comany-name/6XTec5rSOzA5c9yi7LShrJ8sRwsOHvqc.jpeg) # 
  size: integer (example: 563263) # Розмір завантаженого файлу в байтах
  extension: string (example: png) # Розширення файлу
  original_file_name: string (example: my-image.png) # Оригінальна назва завантаженого файлу
  mime_type: string (example: image/png) # MIME-тип завантаженого файлу
  created_at: string (example: 2020-05-16 16:56:44) # Дата створення в UTC форматі
  updated_at: string (example: 2020-05-16 16:56:44) # Дата останньої зміни в UTC форматі
}>
```

**401:** Помилка авторизації.

---

## Завантаження файла

**Endpoint:** `POST /storage/upload`

Даний маршрут завантажує файл на сервер і створює новий запис у файловій системі.

### Request Body

**Content-Type:** `multipart/form-data`

```json
{
  file: string # Обраний файл для завантаження
}
```

### Responses

**200:** Файл, що завантажується, вже існує.

```json
{
  id: integer # Ідентифікатор файлу в системі
  file_name: string (example: 6XTec5rSOzA5c9yi7LShrJ8sRwsOHvqc.jpeg) # Шифрована назва завантаженого файлу
  url: string (example: https://openapi.keycrm.app/storage/comany-name/6XTec5rSOzA5c9yi7LShrJ8sRwsOHvqc.jpeg) # 
  size: integer (example: 563263) # Розмір завантаженого файлу в байтах
  extension: string (example: png) # Розширення файлу
  original_file_name: string (example: my-image.png) # Оригінальна назва завантаженого файлу
  mime_type: string (example: image/png) # MIME-тип завантаженого файлу
  created_at: string (example: 2020-05-16 16:56:44) # Дата створення в UTC форматі
  updated_at: string (example: 2020-05-16 16:56:44) # Дата останньої зміни в UTC форматі
}
```

**201:** Файл успішно завантажений.

```json
{
  id: integer # Ідентифікатор файлу в системі
  file_name: string (example: 6XTec5rSOzA5c9yi7LShrJ8sRwsOHvqc.jpeg) # Шифрована назва завантаженого файлу
  url: string (example: https://openapi.keycrm.app/storage/comany-name/6XTec5rSOzA5c9yi7LShrJ8sRwsOHvqc.jpeg) # 
  size: integer (example: 563263) # Розмір завантаженого файлу в байтах
  extension: string (example: png) # Розширення файлу
  original_file_name: string (example: my-image.png) # Оригінальна назва завантаженого файлу
  mime_type: string (example: image/png) # MIME-тип завантаженого файлу
  created_at: string (example: 2020-05-16 16:56:44) # Дата створення в UTC форматі
  updated_at: string (example: 2020-05-16 16:56:44) # Дата останньої зміни в UTC форматі
}
```

**401:** Помилка авторизації.

**413:** Розмір файлу, що завантажується, перевищує допустимий розмір (10MB)

---

