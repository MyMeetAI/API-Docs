# mymeet.ai API

[English](README.md) | **Русский**

Официальная документация и примеры кода публичного API [mymeet.ai](https://mymeet.ai):
отправляйте бота записывать онлайн-встречи, загружайте аудио и видео, импортируйте
записи по ссылкам и получайте AI-отчёты, транскрипты и фоллоу-апы.

- 📘 Полный интерактивный справочник API: https://backend.mymeet.ai/docs/
- 🐍 Python-примеры для каждого эндпоинта: [`test_api.py`](test_api.py)
- 🔔 Пример приёмника вебхуков: [`examples/webhook_receiver.py`](examples/webhook_receiver.py)

## С чего начать

1. Зарегистрируйте аккаунт на https://app.mymeet.ai/
2. Получите (или перевыпустите) API-ключ в [настройках аккаунта](https://app.mymeet.ai/ru/settings/api-key)
   («Настройки API → API Ключ») — ключ работает с воркспейсом, который вы там выберете.
3. API работает на платных тарифах: на Free запросы отклоняются с
   `403 API key is not available on the free plan`. Админ воркспейса также
   может запретить API-доступ для конкретного сита.
4. Изучайте и пробуйте запросы в интерактивном справочнике: https://backend.mymeet.ai/docs/

## Аутентификация

Передавайте API-ключ в HTTP-заголовке `X-API-KEY` в **каждом** запросе:

```python
import requests

API_KEY = "YOUR_API_KEY"
headers = {"X-API-KEY": API_KEY}

response = requests.get(
    "https://backend.mymeet.ai/api/meeting/status",
    params={"meeting_id": "MEETING_ID"},
    headers=headers,
)
print(response.text)
```

> ⚠️ Заголовок `X-API-KEY` — единственный поддерживаемый способ передачи ключа.
> Передача через query-параметр или поле body `api_key` — легаси-механизм,
> который **не работает** с ключами актуального формата и возвращает
> `401 Unauthorized`.

## MCP-сервер

- https://github.com/MyMeetAI/mymeet-mcp-server
- https://mcp.mymeet.ai

## Эндпоинты

| Метод | Эндпоинт | Назначение |
|---|---|---|
| POST | [`/api/record-meeting`](#запись-онлайн-встречи) | Отправить бота записать онлайн-встречу |
| POST | [`/api/video`](#загрузка-файла) | Загрузить аудио/видео файл |
| POST | [`/api/video/import-link`](#импорт-записи-по-ссылке) | Импортировать запись с YouTube, Яндекс Диска или Google Drive |
| GET | [`/api/workspaces/active/all-meetings`](#список-встреч) | Список встреч воркспейса |
| GET | [`/api/meeting/status`](#статус-встречи) | Статус встречи (одной или пачкой) |
| GET | [`/api/video/report`](#отчёт-по-встрече-json) | Полный отчёт по встрече в JSON |
| DELETE | [`/api/video/report`](#удаление-встречи) | Удалить встречу |
| GET | [`/api/storage/download`](#скачать-фоллоу-ап) | Скачать фоллоу-ап (pdf / md / json / docx) |
| POST | [`/api/generate-new-template`](#применить-другой-шаблон) | Применить другой шаблон отчёта к встрече |
| POST | [`/api/clear-transcript`](#очистить-транскрипт) | Очистить транскрипт встречи |
| POST | [`/api/undo-clear-transcript`](#восстановить-транскрипт) | Восстановить очищенный транскрипт |
| PUT | [`/api/meeting`](#переименовать-встречу) | Переименовать встречу |
| PUT | [`/api/meeting/{meetingId}/summary`](#изменить-блок-отчёта) | Изменить блок summary в отчёте |
| GET / POST | [`/api/workspaces/active/tags`](#теги-встреч) | Каталог тегов воркспейса |
| PUT / DELETE | [`/api/workspaces/active/meetings/{meetingId}/tags/{tagId}`](#теги-встреч) | Повесить / снять тег со встречи |
| GET | [`/api/workspaces/active/meetings/search`](#теги-встреч) | Фильтр встреч по тегу, названию, источнику, автору, дате |

## Запись онлайн-встречи

`POST /api/record-meeting`

Поддерживаемые платформы (`source`): `gmeet`, `zoom`, `yandextelemost`, `sberjazz`,
`trueconf`, `konturtalk`, `msteams`, `jitsi`, `mtslink`, `lark`, `bitrix24`, `dion`.

Поле `source` необязательное: платформа определяется по ссылке.

- Если ссылка ведёт на известный домен платформы (`meet.google.com`, `zoom.us`,
  `telemost.yandex.ru` и т. п.), используется платформа из ссылки, даже если
  `source` указывает другую.
- Для корпоративного домена (свой Jitsi, TrueConf на IP-адресе и т. п.)
  укажите `source` явно — тогда он важнее, чем определение по адресу.
- Старые значения `telemost` и `teams` принимаются как `yandextelemost` и `msteams`.

```python
payload = {
    'link': 'https://meet.google.com/zyj-qrmk-gvo',
    'meeting_password': '',                          # опционально
    'local_date_time': '2026-04-25T15:30:00+03:00',  # локальное время встречи
    'title': 'Daily sync',
    # 'source': 'gmeet',                             # опционально, см. выше
    'template_name': 'default-meeting',              # см. раздел «Шаблоны»
    # Запись по расписанию — UTC cron, только числовые one-shot значения
    # ('минута час день месяц *', без '*'/списков в первых четырёх полях,
    # не дальше 3 месяцев вперёд). Уберите поле, чтобы записать прямо сейчас:
    # 'cron': '30 12 25 4 *',
    # 'participants': 'a@example.com, b@example.com', # опционально: получатели фоллоу-апа
    'webhook_url': 'https://example.com/mymeet-webhook',  # опционально, см. «Вебхуки»
    'webhook_secret': 'YOUR_WEBHOOK_SECRET_16_128',       # опционально, см. «Вебхуки»
}
response = requests.post("https://backend.mymeet.ai/api/record-meeting",
                         json=payload, headers=headers)
print(response.text)
```

Ответы: `200` OK, `400` ссылка не указана, не является HTTP(S)-ссылкой или
платформу не удалось определить, `401` не авторизован, `402` закончились минуты,
`409` встреча уже запланирована, `423` все боты заняты.

## Загрузка файла

`POST /api/video`

Поддерживаются распространённые видео- и аудиоформаты. Файл загружается
чанками (нумерация с нуля), после которых отправляется **один пустой
финализирующий маркер** — `chunk_total` включает этот маркер. Ответ на
финализацию возвращает `meeting_id`.

```python
import math, os, uuid

file_path = "PATH_TO_FILE"
file_id = str(uuid.uuid4())
file_name = os.path.basename(file_path)
file_size = os.path.getsize(file_path)
chunk_size = 20 * 1024 * 1024  # 20 МБ на чанк
data_chunks = max(1, math.ceil(file_size / chunk_size))

common = {
    'id': file_id,
    'chunk_total': data_chunks + 1,   # + один пустой финализирующий маркер
    'filename': file_name,
    'template_name': 'default-meeting',              # см. раздел «Шаблоны»
    'localTime': '2026-04-25T15:30:00+03:00',        # опционально
    'title': 'Meeting Upload',                       # опционально
    'speakers_number': 0,                            # опционально, 0 = авто
    # Опциональные поля для ретраев и проверки целостности:
    # 'upload_session_id': str(uuid.uuid4()),  # новое значение на каждую попытку загрузки
    # 'expected_file_size': file_size,
    # 'expected_sha256': '<sha256-файла>',
    'webhook_url': 'https://example.com/mymeet-webhook',  # опционально, см. «Вебхуки»
    'webhook_secret': 'YOUR_WEBHOOK_SECRET_16_128',       # опционально, см. «Вебхуки»
}

with open(file_path, 'rb') as f:
    for chunk_number in range(data_chunks):  # чанки с данными, нумерация с нуля
        chunk = f.read(chunk_size)
        data = dict(common, chunk_number=chunk_number)
        files = {'file': (file_name, chunk, 'application/octet-stream')}
        response = requests.post("https://backend.mymeet.ai/api/video",
                                 data=data, files=files, headers=headers)
        response.raise_for_status()
        print(f"Чанк {chunk_number + 1}/{data_chunks} загружен")

# Пустой финализирующий маркер: сервер проверяет загрузку и возвращает meeting_id
data = dict(common, chunk_number=data_chunks)
files = {'file': (file_name, b'', 'application/octet-stream')}
response = requests.post("https://backend.mymeet.ai/api/video",
                         data=data, files=files, headers=headers)
print(response.json())  # {"meeting_id": ..., "user_id": ...}
```

Примечания:

- Загрузка одним запросом — `chunk_number=0` с `chunk_total=1`.
  Загрузки, где данные идут в последнем запросе (`chunk_total` = число чанков
  с данными, без пустого маркера), тоже поддерживаются.
- Для надёжных ретраев сохраняйте `id` неизменным для записи и генерируйте
  новый `upload_session_id` на каждую полную попытку загрузки.
- Поля `expected_file_size` / `expected_sha256` включают сквозную проверку
  целостности до создания встречи.

## Импорт записи по ссылке

`POST /api/video/import-link`

Передайте HTTPS-ссылку на один ролик YouTube или один аудио- или видеофайл на
Яндекс Диске или Google Drive. Запись должна быть доступна без входа в аккаунт,
а для файла должно быть разрешено скачивание. Папки, плейлисты и прямые эфиры
не поддерживаются.

Передайте `X-API-KEY` и UUID в `Idempotency-Key`. При повторе того же запроса
в том же воркспейсе, в том числе после таймаута, используйте исходный UUID.
Ответ вернёт тот же `meeting_id`. Если с тем же UUID отправить другую ссылку
или другие настройки обработки, API вернёт `409 idempotency_conflict`.

```python
import uuid

import_key = str(uuid.uuid4())  # Сохраните ключ до отправки запроса.
response = requests.post(
    "https://backend.mymeet.ai/api/video/import-link",
    headers={**headers, "Idempotency-Key": import_key},
    json={"url": "YOUR_PUBLIC_RECORDING_URL", "speakers_number": 0},
    timeout=30,
)
response.raise_for_status()
meeting_id = response.json()["meeting_id"]
```

Необязательный `speakers_number` задаёт число спикеров. Укажите `0` для
автоопределения или число от `1` до `50`. Шаблон отчёта можно выбрать через
`template_name`.

Вместо опроса статуса можно передать `webhook_url` и `webhook_secret`, как и для
других встреч (см. [Вебхуки](#вебхуки)). Без `webhook_url` используется
дефолтный Webhook URL из настроек API-интеграции, если он задан. Оба поля входят
в запрос для `Idempotency-Key`: повтор с другим URL или секретом вернёт
`409 idempotency_conflict`. Некорректный URL вернёт `400 invalid_webhook` ещё до
создания импорта.

Эфир YouTube можно импортировать только после его окончания, когда YouTube
опубликует запись. Иначе запрос вернёт `422`, и встреча не будет создана.
Повторите запрос позже:

| `code` | Что означает |
|---|---|
| `youtube_live` | Эфир идёт прямо сейчас. Импортируйте его после окончания. |
| `youtube_upcoming` | Эфир или премьера ещё не начались. |
| `youtube_archive_pending` | Эфир закончился, но YouTube ещё готовит запись. |

Если YouTube не даёт однозначного ответа, импорт будет принят. Тогда запись,
которую YouTube ещё готовит, завершит импорт ошибкой `youtube_archive_pending`
в `media_import.error.code`. Запустите новый импорт позже с новым
`Idempotency-Key`.

Ответ `202 Accepted` содержит `meeting_id`, `source` (`youtube`, `yandex_disk`
или `google_drive`) и текущий `status` встречи. Импорт продолжается в фоне.
Проверяйте [статус в JSON](#статус-встречи) через `meeting_ids`, даже если
импорт один.

```python
response = requests.get(
    "https://backend.mymeet.ai/api/meeting/status",
    headers=headers,
    params={"meeting_ids": meeting_id},
    timeout=30,
)
response.raise_for_status()
entry = response.json()["statuses"][meeting_id]
if "error" in entry:
    raise RuntimeError(entry["error"])  # not_found или forbidden
print(entry["media_import"])
```

За состоянием всей записи следите по `media_import.phase` исходной встречи.
Продолжайте проверять статус в фазах `pending`, `downloading`, `validating`,
`retry_wait`, `ready` и `processing`. В ответе могут быть `downloaded_bytes`,
`total_bytes` и `processing_percentage`. В фазах `failed` и `cancelled`
прекратите опрос. При ошибке проверьте `media_import.error.code` и
`media_import.error.retryable`. Например,
`insufficient_minutes` может появиться после принятия запроса, когда mymeet
определит длительность записи.
Упавший импорт через API не перезапускается. Если `retryable` равен `true`,
начните новый импорт с новым `Idempotency-Key`: старый ключ вернёт тот же
упавший импорт.

В фазе `completed` [получите результат](#отчёт-по-встрече-json). Если запись
разбита на части, `new` или `processed` в поле `status` может означать готовность
только первой части. Список ID частей находится в `followup_v2.part.meetings`
в отчёте. Получите каждую часть по её ID. На тарифе API Транскрипт читайте
транскрипт в `followup_v2.chapters`.

## Вебхуки

Вместо поллинга `GET /api/meeting/status` передайте опциональный `webhook_url`
(плюс опциональный `webhook_secret`, 16–128 символов) при создании встречи
через `POST /api/record-meeting`, `POST /api/video` или
`POST /api/video/import-link`. Когда обработка
завершится, mymeet отправит POST-уведомление на ваш URL, и вы заберёте отчёт
через `GET /api/video/report` как обычно.

Минимальный пример приёмника (FastAPI):
[`examples/webhook_receiver.py`](examples/webhook_receiver.py).

### Шаг 0 — подготовьте эндпоинт

Поднимите HTTPS-эндпоинт на публичном адресе, который принимает `POST` с
JSON-телом и быстро (до 10 с) отвечает `2xx`. Приватные/внутренние адреса
(`localhost`, `10.x`, `192.168.x`, cloud metadata, docker-хосты) отклоняются
с `400`. Минимальный приёмник на FastAPI
(`pip install fastapi uvicorn`, запуск: `uvicorn webhook_receiver:app`):

```python
import hashlib, hmac, time
from fastapi import FastAPI, Request, Response

app = FastAPI()
SECRET = "YOUR_WEBHOOK_SECRET"  # то же значение, что вы передали в webhook_secret

@app.post("/mymeet-webhook")
async def hook(request: Request):
    raw_body = await request.body()
    ts = request.headers.get("x-mymeet-timestamp", "")
    signature = request.headers.get("x-mymeet-signature", "")
    expected = "sha256=" + hmac.new(
        SECRET.encode(), f"{ts}.".encode() + raw_body, hashlib.sha256
    ).hexdigest()
    if not hmac.compare_digest(signature, expected):
        return Response("bad signature", status_code=401)
    if abs(time.time() - int(ts)) > 300:  # анти-replay: отклоняем метки старше 5 минут
        return Response("stale timestamp", status_code=401)
    event = await request.json()
    print(event["event"], event["meeting_id"], event["data"])
    return Response(status_code=200)
```

### Шаг 1 — передайте URL при создании встречи

См. поля `webhook_url` / `webhook_secret` в примерах
[записи встречи](#запись-онлайн-встречи) и [загрузки файла](#загрузка-файла) выше,
а также в разделе [Импорт записи по ссылке](#импорт-записи-по-ссылке).

Также можно задать дефолтный Webhook URL в настройках API-интеграции — он
используется, когда `webhook_url` в запросе не передан; явное значение в
запросе имеет приоритет.

### Шаг 2 — принимайте уведомления

Отправляются два события:

`meeting.completed` — отчёт готов:

```
POST {webhook_url}
Content-Type: application/json
User-Agent: mymeet-webhook/1.0
X-Mymeet-Event: meeting.completed
X-Mymeet-Delivery: 0b0e9a3e-8b0e-4a52-9c8e-2f6f3f1c2d4e
X-Mymeet-Timestamp: 1783425600
X-Mymeet-Signature: sha256=<hex>   (только при заданном webhook_secret)

{"event": "meeting.completed", "meeting_id": "...",
 "timestamp": "2026-07-07T12:00:00Z", "part": null,
 "data": {"title": "Daily sync", "is_transcript_empty": false,
          "report_url": "https://backend.mymeet.ai/api/video/report?meeting_id=..."}}
```

`meeting.failed` — бот не смог записать встречу или обработка упала.
Отправляется с теми же заголовками, что и `meeting.completed`. В `data` —
короткая строка `reason`: причина неудачной записи от бота, если она есть
(то же значение показывает `GET /api/meeting/status` для таких встреч), либо
общая `Recording failed` / `Processing failed` / `Limit is reached`
(в воркспейсе закончились минуты в процессе обработки).
Импорт по ссылке, упавший до начала обработки (файл не скачался, слишком
большой и т. п.), присылает в `reason` свой `media_import.error.code`,
например `file_too_large`:

```
{"event": "meeting.failed", "meeting_id": "...",
 "timestamp": "2026-07-07T12:00:00Z", "part": null,
 "data": {"reason": "Recording failed"}}
```

В Microsoft Teams, Яндекс Телемосте, Zoom, Google Meet, Jitsi, Битрикс24,
DION и вебинарах МТС Линк бот передаёт `waiting_room_timeout`, если истекло
время ожидания входа. Для Zoom, Битрикс24 и вебинаров МТС Линк это
также может означать, что организатор так и не начал встречу. При явном
отказе приходит `rejected`. На других платформах и в старых записях
`rejected` также может означать таймаут.

`part` равен `null` у обычной встречи — когда он заполнен, см.
[Записи длиннее 3 часов](#записи-длиннее-3-часов).

### Шаг 3 — проверяйте подпись (если задан `webhook_secret`)

`X-Mymeet-Signature = "sha256=" + hex(HMAC_SHA256(webhook_secret,
"{X-Mymeet-Timestamp}.{raw_request_body}"))` — см. приёмник выше; всегда
сравнивайте через `hmac.compare_digest` и отклоняйте устаревшие метки времени.

### Шаг 4 — заберите отчёт

На `meeting.completed` вызовите `report_url` из payload (это
`GET /api/video/report?meeting_id=...`) со своим API-ключом.

### Доставка, ретраи и идемпотентность

Таймаут 10 с; любой `2xx` считается доставкой. При ошибках соединения,
таймаутах, `5xx`, `408` и `429` mymeet повторяет до 5 раз (~1м, 5м, 15м, 1ч,
3ч, с джиттером); остальные `4xx` не ретраятся. Доставка —
**at-least-once**: после ручного перезапуска упавшей встречи вы можете
получить `meeting.failed`, а затем `meeting.completed` — дедуплицируйте по
`X-Mymeet-Delivery` (уникален для каждого уведомления). Для `cron`-расписаний
каждое срабатывание записывает встречу и шлёт своё уведомление; вся серия
делит `meeting_id` расписания (тот, что вернул запрос на планирование),
отчёт каждого срабатывания замещает предыдущий.

## Записи длиннее 3 часов

Запись длиннее 3 часов обрабатывается как **несколько встреч**. При обработке
она режется на части до 3 часов каждая (хвост короче 30 минут приклеивается
к предыдущей части): 7-часовая запись превращается в три части по 3 ч, 3 ч и
1 ч. Часть 1 остаётся под тем `meeting_id`, который вернул создавший запрос;
каждая следующая — отдельная встреча со своим id, и создаётся она только
после того, как закончилась предыдущая. В название добавляется номер части:
`Daily sync 1`, `Daily sync 2`, …

Каждая часть связана с исходной встречей. В payload вебхука и в ответе
`GET /api/video/report` эта связь — объект `part` (`null` у обычной встречи):

| Поле | Значение |
|---|---|
| `group_meeting_id` | `meeting_id`, который вернул запрос на создание встречи. Один у всех частей. |
| `index` | Номер этой части, с 1. |
| `total` | На сколько частей разрезана запись. |
| `meetings` | Только в отчёте: все уже созданные части в этом воркспейсе — `meeting_id`, `index`, `status`, `title` — по порядку `index`. |

В примерах ниже `MEETING_ID` — id, который вернул создавший запрос, а
`PART_2_ID` / `PART_3_ID` — id следующих частей.

### С вебхуками

Каждая часть шлёт своё `meeting.completed` (или `meeting.failed`) на тот же
`webhook_url`, по порядку, так что `total` известен уже из первого
уведомления. Часть 1 приходит под исходным id:

```
{"event": "meeting.completed", "meeting_id": "MEETING_ID",
 "timestamp": "2026-10-27T12:40:00Z",
 "part": {"group_meeting_id": "MEETING_ID", "index": 1, "total": 3},
 "data": {"title": "Daily sync 1", "is_transcript_empty": false,
          "report_url": "https://backend.mymeet.ai/api/video/report?meeting_id=MEETING_ID"}}
```

Часть 2 — под своим id, с тем же `group_meeting_id`:

```
{"event": "meeting.completed", "meeting_id": "PART_2_ID",
 "timestamp": "2026-10-27T13:05:00Z",
 "part": {"group_meeting_id": "MEETING_ID", "index": 2, "total": 3},
 "data": {"title": "Daily sync 2", "is_transcript_empty": false,
          "report_url": "https://backend.mymeet.ai/api/video/report?meeting_id=PART_2_ID"}}
```

Собирайте части по `group_meeting_id` и действуйте, когда пришло `total`
штук — приёмник из раздела [Вебхуки](#вебхуки), дополненный:

```python
groups = {}  # group_meeting_id -> {index: meeting_id}

@app.post("/mymeet-webhook")
async def hook(request: Request):
    # ... проверка подписи как в разделе «Вебхуки» ...
    event = await request.json()
    part = event.get("part")
    if part is None:                      # обычная встреча
        fetch_report(event["meeting_id"])
        return Response(status_code=200)
    group = groups.setdefault(part["group_meeting_id"], {})
    group[part["index"]] = event["meeting_id"]
    if len(group) == part["total"]:       # все части готовы
        for index in sorted(group):
            fetch_report(group[index])
    return Response(status_code=200)
```

### Без вебхуков

Для импорта по ссылке следите за `media_import.phase` по инструкции из раздела
[«Импорт записи по ссылке»](#импорт-записи-по-ссылке).

Для записи ботом и загрузки файла опрашивайте `GET /api/meeting/status` по
исходному id. Если ответ начинается с `failed`, прекратите опрос. После
успешной обработки прочитайте `part` в ответе `GET /api/video/report`.
`part.meetings` перечисляет уже созданные части и растёт, пока не дойдёт до
`part.total`; часть, которая ещё обрабатывается, стоит в списке со
`"status": "processing"`:

```
GET /api/video/report?meeting_id=MEETING_ID

{"name": "Daily sync 1", "status": "new", "duration": 180,
 "chapters": [...], "templates": [...], "speakers": [...],
 "part": {"group_meeting_id": "MEETING_ID", "index": 1, "total": 3,
          "meetings": [
            {"meeting_id": "MEETING_ID", "index": 1, "status": "new", "title": "Daily sync 1"},
            {"meeting_id": "PART_2_ID", "index": 2, "status": "processing", "title": "Daily sync 2"}]},
 ...}
```

Отчёт любой части несёт тот же список `meetings`, а пакетная форма статуса
проверяет все части одним запросом
(`GET /api/meeting/status?meeting_ids=MEETING_ID,PART_2_ID,PART_3_ID`).
`wait_for_all_parts()` в [`test_api.py`](test_api.py) поллит отчёт, пока все
части не обработаются, и возвращает их id по порядку.

Во всём остальном каждая часть — самостоятельная встреча: у неё свой отчёт,
статус, выгрузка и теги, она отдельно показывается в списках встреч и
отдельно удаляется через `DELETE /api/video/report`.

## Список встреч

`GET /api/workspaces/active/all-meetings`

Возвращает постраничный список встреч воркспейса. Доступен владельцу и
менеджерам воркспейса. С ключом участника метод отвечает `403` — тогда
используйте `GET /api/workspaces/active/user-meetings`: он возвращает
встречи владельца ключа, параметры и ответ те же.

```python
params = {
    'page': 0,      # индекс страницы, с 0
    'perPage': 10,  # встреч на страницу
}
response = requests.get("https://backend.mymeet.ai/api/workspaces/active/all-meetings",
                        params=params, headers=headers)
print(response.text)
```

### Найти встречу по ссылке на конференцию

Встреча, которую бот записал по календарю, создаётся не через API, поэтому её
`meeting_id` можно узнать только из списка встреч. Отфильтруйте список по
`link` и, при необходимости, по `date`:

- `link` — ссылка на конференцию. Сравнивается вся строка целиком, вместе с
  параметрами запроса. Это ссылка из события календаря или `link`, который вы
  передали в `POST /api/record-meeting`.
- `date` — точное время начала встречи в ISO 8601 со смещением, например
  `2026-11-20T10:00:00+03:00`. Значение без смещения читается как UTC. На
  значение, которое не удаётся разобрать, метод отвечает `400`.

С любым из фильтров в списке только встречи, обработка которых уже началась.
Встреча, которую бот ещё записывает, появится после окончания записи. У
`user-meetings` оба фильтра работают так же.

```python
params = {
    'page': 0,
    'perPage': 10,
    'link': 'https://meet.google.com/zyj-qrmk-gvo',
    # 'date': '2026-11-20T10:00:00+03:00',  # необязательно: точное время начала
}
response = requests.get("https://backend.mymeet.ai/api/workspaces/active/all-meetings",
                        params=params, headers=headers)
for meeting in response.json()['followups']:
    print(meeting['id'], meeting['status'], meeting['date'])
```

### Источники встреч

У каждой встречи в массиве `followups` в ответах `all-meetings`,
`user-meetings` и `meetings/search` есть поле `source`. В нём может быть
одна из [платформ для записи ботом](#запись-онлайн-встречи) или значение из таблицы.

| `source` | Источник |
|---|---|
| `desktop` | Запись из десктопного приложения mymeet.ai |
| `extension` | Запись из расширения mymeet.ai для браузера |
| `upload` | Загруженный аудио- или видеофайл |
| `youtube` | Запись, импортированная из YouTube |
| `yandex_disk` | Запись, импортированная с Яндекс Диска |
| `google_drive` | Запись, импортированная из Google Drive |
| `undefined` | Сохранённое значение для неизвестного источника |

Если источник встречи не сохранён, API возвращает `null`.

Для фильтрации передайте значения через запятую в параметре `sources` запроса
`GET /api/workspaces/active/meetings/search`. Запрос с `?sources=desktop,extension`
вернёт записи из десктопного приложения и расширения. Фильтр `undefined`
находит встречи, у которых сохранено это значение.

## Статус встречи

`GET /api/meeting/status`

Передайте либо `meeting_id` (одна встреча, ответ — plain text), либо
`meeting_ids` (до 100 id через запятую, ответ — JSON) — если переданы оба,
приоритет у `meeting_ids`.

Для одной встречи завершайте опрос при `failed` или `failed: <reason>`
с любой причиной, в том числе при `failed: waiting_room_timeout`.
В пакетном ответе у такой встречи `status: "failed"`, а причина указана
в отдельном поле `reason`, которое может содержать `null`.

```python
# Одна встреча (ответ — plain text)
params = {'meeting_id': "MEETING_ID"}
response = requests.get("https://backend.mymeet.ai/api/meeting/status",
                        params=params, headers=headers)
print(response.text)

# Пачкой (ответ — JSON)
params = {'meeting_ids': "MEETING_ID_1,MEETING_ID_2"}
response = requests.get("https://backend.mymeet.ai/api/meeting/status",
                        params=params, headers=headers)
print(response.json())
```

## Отчёт по встрече (JSON)

`GET /api/video/report`

Возвращает полный отчёт по встрече (транскрипт, спикеры, главы, шаблоны)
в формате JSON. Поле `followup_v2.source` содержит одно из тех же
[значений источника](#источники-встреч).

```python
params = {'meeting_id': "MEETING_ID"}
response = requests.get("https://backend.mymeet.ai/api/video/report",
                        params=params, headers=headers)
print(response.json())
```

## Удаление встречи

`DELETE /api/video/report`

```python
params = {'meeting_id': "MEETING_ID"}
response = requests.delete("https://backend.mymeet.ai/api/video/report",
                           params=params, headers=headers)
print(response.status_code)
```

## Скачать фоллоу-ап

`GET /api/storage/download`

```python
file_format = 'pdf'  # доступные значения: pdf, md, json, docx
params = {
    'meeting_id': "MEETING_ID",
    'format': file_format,
    'timezone': 'UTC',                    # опционально
    # 'template_name': 'default-meeting', # опционально
    # 'include_report': 'false',          # опционально: без AI-отчёта
    # 'include_tasks': 'false',           # опционально: без блока AI-задач
}
response = requests.get("https://backend.mymeet.ai/api/storage/download",
                        params=params, headers=headers)
if response.status_code == 200:
    with open(f'downloaded_file.{file_format}', 'wb') as file:
        file.write(response.content)
    print("Файл скачан")
else:
    print("Не удалось скачать файл:", response.text)
```

`include_report` и `include_tasks` (по умолчанию `true`) — те же два
переключателя, что в диалоге экспорта в личном кабинете: «Добавить AI отчёт» и
«Добавить AI задачи». Передайте `false`, чтобы не включать в файл AI-отчёт или
блок AI-задач; для `format=json` задачи при этом убираются и из
`followup_v2.templates`. Любое значение, кроме `false`, считается `true`.

## Применить другой шаблон

`POST /api/generate-new-template`

Применяет другой шаблон отчёта к уже обработанной встрече. В ответе есть
`created_template_id` — используйте его как `templateId` в
[изменении блока отчёта](#изменить-блок-отчёта).

```python
payload = {
    'meeting_id': 'MEETING_ID',
    'template_name': 'sales-meeting',  # см. раздел «Шаблоны»
}
response = requests.post("https://backend.mymeet.ai/api/generate-new-template",
                         json=payload, headers=headers)
print(response.json())  # {"followup": {...}, "created_template_id": "..."}
```

## Очистить транскрипт

`POST /api/clear-transcript`

```python
payload = {'meeting_id': 'MEETING_ID'}
response = requests.post("https://backend.mymeet.ai/api/clear-transcript",
                         json=payload, headers=headers)
print(response.status_code)
```

## Восстановить транскрипт

`POST /api/undo-clear-transcript`

```python
payload = {'meeting_id': 'MEETING_ID'}
response = requests.post("https://backend.mymeet.ai/api/undo-clear-transcript",
                         json=payload, headers=headers)
print(response.status_code)
```

## Переименовать встречу

`PUT /api/meeting`

```python
payload = {
    'meetingId': 'MEETING_ID',
    'newName': 'New Meeting Title',
}
response = requests.put("https://backend.mymeet.ai/api/meeting",
                        json=payload, headers=headers)
print(response.status_code)
```

## Изменить блок отчёта

`PUT /api/meeting/{meetingId}/summary`

`templateId` — уникальный id применённого экземпляра шаблона: возьмите его из
`created_template_id` в ответе [применения шаблона](#применить-другой-шаблон)
или из поля `followup_v2.templates[].id` в [отчёте по встрече](#отчёт-по-встрече-json).

```python
meeting_id = 'MEETING_ID'
payload = {
    'templateId': 'TEMPLATE_ID',
    'entityName': 'summary',  # см. раздел «Сущности»
    'newSummaryText': 'Обновлённый текст summary',
}
response = requests.put(f"https://backend.mymeet.ai/api/meeting/{meeting_id}/summary",
                        json=payload, headers=headers)
print(response.status_code)
```

## Теги встреч

Теги — короткие метки (до 24 символов, один из 8 цветов) в каталоге
воркспейса, которые вешаются на любое число встреч. Они общие для всего
воркспейса: веб-приложение и API видят одни и те же теги. Типичный сценарий
для интеграции — помечать обработанные встречи (`processed`, `routed-to-crm`,
`project-x`) и потом фильтровать по тегу, не заводя у себя отдельный реестр
обработанных встреч.

| Метод | Эндпоинт | Назначение |
|---|---|---|
| GET | `/api/workspaces/active/tags` | Каталог тегов (курсорная пагинация: `perPage` ≤ 100, `cursor` = предыдущий `nextCursor`) |
| POST | `/api/workspaces/active/tags` | Создать тег: `{"name": ..., "color": ...}` (`color` необязателен) |
| GET / PATCH / DELETE | `/api/workspaces/active/tags/{tagId}` | Прочитать, переименовать / перекрасить, удалить тег |
| POST | `/api/workspaces/active/tags/{tagId}/restore` | Отменить удаление в течение 10 с (`{"deletionId": ...}` из ответа DELETE) |
| GET | `/api/workspaces/active/meetings/{meetingId}/tags` | Теги встречи |
| POST | `/api/workspaces/active/meetings/{meetingId}/tags` | Создать тег и сразу повесить на встречу |
| PUT / DELETE | `/api/workspaces/active/meetings/{meetingId}/tags/{tagId}` | Повесить / снять существующий тег (идемпотентно) |
| GET | `/api/workspaces/active/meetings/search?tagIds=ID1,ID2` | Встречи с **любым** из тегов; также `q`, `scope=all\|my\|shared`, [`sources`](#источники-встреч), `authors`, `dateFrom`, `dateTo`, `page`, `perPage` ≤ 50 |

Правила:

- Имя уникально в воркспейсе без учёта регистра; на дубль приходит
  `409 TAG_NAME_EXISTS` — найдите тег в каталоге. Цвета: `blue`, `purple`,
  `orange`, `yellow`, `teal`, `green`, `red`, `grey`.
- Вешать и снимать тег может автор встречи или владелец/менеджер воркспейса
  (иначе `403 TAG_ACCESS_DENIED`). Создавать, переименовывать и удалять теги
  каталога может любой участник воркспейса.
- Удаление тега из каталога снимает его со всех встреч.
- Ошибки приходят JSON-ом `{"code": ..., "message": ..., "field": ...}`. Любая
  мутация принимает необязательный ключ идемпотентности `mutationId`: повтор с
  тем же ключом в течение 24 ч вернёт сохранённый результат, а не применит
  изменение второй раз.
- Списки встреч (`all-meetings`, `user-meetings`, `search`) и
  `GET /api/video/report` несут у каждой встречи `tags` (первые два) и
  `tagsCount`.

```python
BASE = "https://backend.mymeet.ai/api/workspaces/active"
meeting_id = "MEETING_ID"

# 1. Найти тег в каталоге, если нет — создать
response = requests.get(f"{BASE}/tags", params={'perPage': 100}, headers=headers)
by_name = {t['name'].casefold(): t['id'] for t in response.json()['tags']}
tag_id = by_name.get('processed')
if not tag_id:
    response = requests.post(f"{BASE}/tags",
                             json={'name': 'processed', 'color': 'green'}, headers=headers)
    tag_id = response.json()['tag']['id']

# 2. Повесить на встречу (идемпотентно — повтор безопасен)
response = requests.put(f"{BASE}/meetings/{meeting_id}/tags/{tag_id}", headers=headers)
print(response.json())  # {"meetingId": ..., "tagId": ..., "assigned": true}

# 3. Потом: встречи с этим тегом
response = requests.get(f"{BASE}/meetings/search",
                        params={'tagIds': tag_id, 'page': 0, 'perPage': 30}, headers=headers)
print(response.json()['total'])

# Снять тег
requests.delete(f"{BASE}/meetings/{meeting_id}/tags/{tag_id}", headers=headers)
```

## Шаблоны

Значения `template_name` — шаблон определяет структуру и стиль отчёта:

`default-meeting`, `sales-meeting`, `sales-coaching`, `hr-interview`,
`research-interview`, `team-sync`, `article`, `lecture-notes`, `one-to-one`,
`protocol`, `medicine`

## Сущности

Значения `entityName`, доступные в шаблонах:

`summary`, `summary_agenda`, `sales_general`, `sales_coach`, `hr_summary`,
`questions_and_answers`, `research_insights`, `team_sync_agenda`,
`summary_by_speaker`, `workshop-double`, `seo-article-double`, `one_to_one`,
`med-anamnesis`, `protocol`, `template-recommendation`
