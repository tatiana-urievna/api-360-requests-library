# Yandex 360 API — Коллекция запросов

Коллекция HTTP-запросов для [Insomnia](https://insomnia.rest/), [Postman](https://www.postman.com/) и [Bruno](https://www.usebruno.com/) на основе официальной документации:  
**https://yandex.ru/dev/api360/doc/ru/**

## Содержимое

60 запросов в 16 папках, покрывающих все основные разделы API Яндекс 360 для бизнеса.

| Папка | Запросов | Описание |
|---|---|---|
| Организации | 1 | Список организаций пользователя |
| Сотрудники | 6 | CRUD, удаление контактов, сброс 2FA |
| Подразделения | 5 | CRUD подразделений |
| Группы | 8 | CRUD групп + управление участниками |
| Домены | 6 | CRUD доменов, статус, DKIM |
| DNS-записи | 4 | Просмотр, добавление, изменение, удаление |
| Внешние контакты | 5 | CRUD внешних контактов |
| Настройки почты сотрудника | 3 | Правила обработки почты (автоответ, пересылка) |
| Настройки антиспама | 4 | Управление списком разрешённых IP-адресов |
| Правила доменной политики | 2 | Разрешённые и запрещённые отправители |
| Общие ящики | 4 | Создание ящиков и управление правами доступа |
| Безопасность — 2FA | 3 | Включение/отключение обязательной 2FA |
| Безопасность — сессии | 3 | Настройки и завершение сессий |
| Безопасность — пароли | 2 | Параметры паролей пользователей |
| Сервисные приложения | 3 | Управление сервисными приложениями |
| Аудит-лог | 1 | Получение событий аудит-лога организации |

## Импорт в Insomnia

1. Открой Insomnia
2. **File → Import → From File**
3. Выбери `api-360-requests-library.yaml`
4. Создай окружение: **Environments → Manage Environments** и добавь переменные:

```json
{
  "token": "<твой OAuth-токен>",
  "orgId": "<ID организации>"
}
```

---

## Импорт в Postman

Для Postman используй отдельный файл в нативном формате:  
**`api-360-requests-library.postman_collection.json`**

1. Открой Postman
2. **Import → Upload Files** → выбери `api-360-requests-library.postman_collection.json`
3. Postman создаст коллекцию с 16 папками и 60 запросами
4. Настрой переменные: **Environments → Add**

```json
{
  "base_url": "https://api360.yandex.net",
  "token": "<твой OAuth-токен>",
  "orgId": "<ID организации>"
}
```

---

## Импорт в Bruno

Bruno поддерживает импорт из Insomnia-формата:

1. Открой Bruno
2. **Import Collection → Insomnia v4**
3. Выбери `api-360-requests-library.yaml`

---

## Переменные окружения

| Переменная | Описание | Пример |
|---|---|---|
| `token` | OAuth-токен | `y0__xAbc*****` |
| `orgId` | Числовой ID организации | `1234567890` |

Заголовок авторизации во всех запросах:
```
Authorization: OAuth {{token}}
```

URL-плейсхолдеры (подставь реальные значения):
- `{orgId}` — числовой идентификатор организации
- `{userId}` — идентификатор сотрудника (строка)
- `{departmentId}` — числовой идентификатор подразделения
- `{groupId}` — числовой идентификатор группы
- `{memberId}` — идентификатор участника группы
- `{domain}` — имя домена, например `example.com`
- `{recordId}` — идентификатор DNS-записи
- `{contactId}` — идентификатор внешнего контакта
- `{login}` — логин почтового ящика

---

## Хосты API

| Хост | Использование |
|---|---|
| `https://api360.yandex.net` | Directory API, Admin API, Security API (основной хост для большинства методов) |
| `https://cloud-api.yandex.net` | Аудит-лог — только на этом хосте |

> **Примечание:** `api360.yandex.net` — актуальный хост для Directory/Admin/Security. `cloud-api.yandex.net` — новый хост, куда постепенно переезжают новые методы. Запрос аудит-лога в коллекции уже использует `cloud-api.yandex.net`.

---

## Авторизация: OAuth 2.0

1. Перейди на [https://oauth.yandex.ru](https://oauth.yandex.ru/)
2. Создай приложение → **Для доступа к API или отладки**
3. Добавь нужные разрешения (примеры):
   - `directory:read_users` / `directory:write_users` — сотрудники
   - `directory:read_groups` / `directory:write_groups` — группы
   - `directory:read_departments` / `directory:write_departments` — подразделения
   - `directory:read_domains` / `directory:write_domains` — домены
   - `directory:manage_dns` — DNS-записи
   - `ya360_admin:mail_read_antispam_settings` / `ya360_admin:mail_write_antispam_settings` — антиспам
   - `ya360_security:domain_2fa_write` — 2FA
   - `ya360_security:read_auditlog` — аудит-лог
4. Получи токен по ссылке:
   ```
   https://oauth.yandex.ru/authorize?response_type=token&client_id=<ClientID>
   ```

Подробнее: [Доступ к API Яндекс 360](https://yandex.ru/dev/api360/doc/ru/access)

---

## Генерация коллекций

```bash
python3 generate_360_insomnia.py    # → api-360-requests-library.yaml
python3 generate_360_postman.py     # → api-360-requests-library.postman_collection.json
```

Скрипты используют вендорный PyYAML из папки `.pip/` (не требует `pip install`).

---

## Документация

- Введение: https://yandex.ru/dev/api360/doc/ru/
- Доступ к API: https://yandex.ru/dev/api360/doc/ru/access
- Справочник API: https://yandex.ru/dev/api360/doc/ru/ref/UserService/
