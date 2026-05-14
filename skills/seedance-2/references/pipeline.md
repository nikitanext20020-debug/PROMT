# Seedance 2.0 — Production Pipeline

От скриншота до готового файла. Все команды используют bash + curl + Fal AI.

## Шаг 1. Получить скриншоты

### A) Скриншот сайта (Playwright)

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page(viewport={"width": 1920, "height": 1080})
    page.goto("https://example.com", wait_until="networkidle", timeout=30000)
    page.wait_for_timeout(2000)
    page.screenshot(path="screenshot.png")
    browser.close()
```

### B) App Store скриншоты (iOS app)

```python
import json, urllib.request

# 1. Найти app ID
r = urllib.request.urlopen(
    "https://itunes.apple.com/search?term=APP_NAME&entity=software&limit=3"
)
app_url = json.loads(r.read())["results"][0]["trackViewUrl"]

# 2. Скрейп <source srcset="..."> из страницы Playwright'ом.
# Ищи URL с mzstatic.com.
# Формат /460x996bb.webp → подмени на /1290x2796bb.jpg для full-res.
```

### C) Ручные скриншоты — просто положи файлы локально.

## Шаг 2. Загрузить и получить public URL

Seedance требует **публично доступные** URL для рефов. Используй Fal CDN —
твой `FAL_KEY` уже работает с ним, доп. аккаунтов не надо.

### Fal AI CDN (рекомендуется)

```bash
# 2.1. Инициировать загрузку
INIT=$(curl -s -X POST "https://rest.alpha.fal.ai/storage/upload/initiate" \
  -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" \
  -d '{"file_name":"shot.png","content_type":"image/png"}')

FILE_URL=$(echo "$INIT" | python -c "import sys,json;print(json.load(sys.stdin)['file_url'])")
UPLOAD_URL=$(echo "$INIT" | python -c "import sys,json;print(json.load(sys.stdin)['upload_url'])")

# 2.2. Залить файл
curl -s -X PUT "$UPLOAD_URL" \
  -H "Content-Type: image/png" \
  --data-binary @/path/to/shot.png

# Используй $FILE_URL в дальнейшем
```

URL живёт долго, хостинг — `v3b.fal.media`.

### Fallback: Kie AI (если есть ключ)

```bash
curl -s -X POST "https://kieai.redpandaai.co/api/file-stream-upload" \
  -H "Authorization: Bearer $KIE_API_KEY" \
  -F "file=@shot.png" \
  -F "uploadPath=generations" \
  -F "fileName=shot.png"
```

`downloadUrl` живёт 3 дня.

### Fallback: Litterbox (без аккаунта, 1 час)

```bash
curl -s -F "reqtype=fileupload" -F "time=1h" \
  -F "fileToUpload=@shot.png" \
  https://litterbox.catbox.moe/resources/internals/api.php
```

## Шаг 3. Сгенерировать видео

> **Правило:** всегда через временный JSON-файл. Inline JSON в curl ломается
> shell-escapingом.

### Reference-to-Video (основной)

```bash
cat > /tmp/seedance_body.json << 'ENDJSON'
{
  "prompt": "<твой промпт по шаблону из templates.md>",
  "image_urls": [
    "https://v3b.fal.media/.../shot1.png",
    "https://v3b.fal.media/.../shot2.png",
    "https://v3b.fal.media/.../shot3.png"
  ],
  "resolution": "720p",
  "duration": "4",
  "aspect_ratio": "16:9",
  "generate_audio": false
}
ENDJSON

curl -s -X POST "https://fal.run/bytedance/seedance-2.0/reference-to-video" \
  -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" \
  -d @/tmp/seedance_body.json
```

### Image-to-Video (один кадр)

```bash
cat > /tmp/seedance_i2v.json << 'ENDJSON'
{
  "prompt": "<описание движения, не картинки>",
  "image_url": "https://v3b.fal.media/.../hero.png",
  "resolution": "720p",
  "duration": "4",
  "aspect_ratio": "16:9",
  "generate_audio": false
}
ENDJSON

curl -s -X POST "https://fal.run/bytedance/seedance-2.0/image-to-video" \
  -H "Authorization: Key $FAL_KEY" \
  -H "Content-Type: application/json" \
  -d @/tmp/seedance_i2v.json
```

### Image-to-Video с end_image_url (A→B)

Добавь в JSON:

```json
"end_image_url": "https://v3b.fal.media/.../state_after.png",
"duration": "6"
```

### Text-to-Video (без рефов)

Endpoint: `/seedance-2.0/text-to-video`. Параметры те же минус
`image_url(s)`/`video_urls`/`audio_urls`.

## Шаг 4. Скачать результат немедленно

Ответ:

```json
{ "video": { "url": "https://v3b.fal.media/files/.../video.mp4" }, "seed": 42 }
```

```bash
curl -sL -o "output.mp4" "$VIDEO_URL"
```

URL может протухнуть — качай сразу, не позже.

## Шаг 5. Постпродакшн

Логотипы, текст, апскейл до 1080p — в Premiere / After Effects / DaVinci.
Seedance даёт визуальную базу, бренд и типографика идут поверх.

## Auth header

Fal AI принимает **`Authorization: Key`** (не Bearer):

```
Authorization: Key YOUR_FAL_KEY
```

## Bounds

- ≤ 12 файлов всех модальностей вместе.
- Reference images: до 9 (`@Image1`–`@Image9`), но качество падает после 5.
- Reference videos: до 3 (`@Video1`–`@Video3`).
- Reference audio: до 3 (`@Audio1`–`@Audio3`).
- Max resolution: 720p. 1080p апскейль в посте.

## Гочи (выстраданные)

| Гоча | Лечение |
|---|---|
| Seedance корёжит текст | Никогда не описывай текст; накладывай в посте |
| Audio content-policy false-positive | `generate_audio: false` для абстракции |
| Лица людей → «likenesses» policy | Кропни лица из скриншотов |
| Inline JSON ломается escapingom | Всегда `cat > /tmp/file.json` |
| Kie URL мёртв через 3 дня | Перезагрузить |
| 7+ рефов = размыто | ≤ 5 рефов |
| Fast tier дешевле, но хуже | Pro по умолчанию, Fast только для тестов |
