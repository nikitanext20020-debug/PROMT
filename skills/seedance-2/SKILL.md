---
name: seedance-2
description: >
  Под-скилл для написания промптов под ByteDance Seedance 2.0 (видео через Fal AI).
  Триггеры: «промт по сидансу», «seedance», «сиданс», «сиденс», «liquid glass»,
  «motion graphics», «app promo». Поддерживает image-to-video, reference-to-video,
  text-to-video.
metadata:
  parent: promt-hybrid-router
  model: seedance-2.0
  source: adapted from robonuggets/seedance-skill
---

# Seedance 2.0 — Motion Graphics Prompting

Seedance 2.0 — это **не Kling**. Сильная сторона — абстрактные motion graphics
(liquid glass, app reveal, brand identity) с многократным reference. Слабая —
любой текст и логотипы внутри кадра. Это диктует workflow.

## Workflow

### Шаг 1. Определи режим

Спроси, если режим неясен:

| Режим | Endpoint | Когда |
|---|---|---|
| **Image-to-Video** | `/seedance-2.0/image-to-video` | одна картинка, нужно оживить; A→B переходы (есть `end_image_url`); лип-синк |
| **Reference-to-Video** | `/seedance-2.0/reference-to-video` | 2–9 рефов, blend в motion graphics — основной режим под промо |
| **Text-to-Video** | `/seedance-2.0/text-to-video` | референсов нет (репо, доки, абстракция) |

### Шаг 2. Собери параметры

| Параметр | Дефолт | Опции |
|---|---|---|
| `resolution` | `720p` | `480p` (для тестов), `720p` (макс — 1080p НЕТ) |
| `duration` | `auto` | `"4"`–`"15"` секунд |
| `aspect_ratio` | `auto` | `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16` |
| `generate_audio` | `true` | **по умолчанию ставь `false`** для абстрактных визуалов (false-positive content policy) |
| `seed` | random | int |

**Tier:** по умолчанию **Pro**, не Fast — на ~25% дороже, но заметно лучше.

### Шаг 3. Собери референсы (КРИТИЧНО)

> **Никогда не описывай логотипы или текст в промпте.** Seedance мажет рендеринг
> текста — кривые формы, не те цвета, галлюцинированные детали.

Перед написанием ЛЮБОГО промпта:

1. Спроси у пользователя или найди логотип/скриншоты.
2. Сохрани локально.
3. Загрузи на Fal CDN, получи public URL (см. `references/pipeline.md`).
4. Передай как `@Image1`, `@Image2` … `@ImageN`.

Если логотипа нет — **остановись и спроси**. Не продолжай.

**Рекомендация:** генерируй motion graphics **без текста и логотипов**, потом
накладывай их в постпродакшне (Premiere / After Effects).

### Шаг 4. Соблюди golden ratio

**1 reference image = 2 секунды видео.**

| Refs | Duration | Use case | Cost (Pro 720p) |
|---|---|---|---|
| 1 | 4s | quick test | $1.21 |
| 3 | 4–6s | fast promo test | $1.21–$1.81 |
| **5** | **10s** | **production promo (sweet spot)** | **$3.03** |
| 7+ | — | **избегай** — модель размывает |

### Шаг 5. Собери промпт по шаблону

Базовая структура (Liquid Glass — флагман Seedance):

```
Design a motion-graphics style ad using glossy liquid glass design
language. Pure black background. @Image1 is [что показано].
@Image2 is [что]. @Image3 is [что]. The [элемент из Image 1]
becomes translucent glass [как трансформируется]. [Элемент из
Image 2] [как]. [...].
Multiple camera angles: close-up on glass reflections, pull back to
reveal the full scene. No text, no logos, no words.
Style: liquid glass morphism, Apple Vision Pro aesthetic, premium 3D
depth, self-luminous forms on absolute black, [accent color] accent
lighting.
```

Готовые шаблоны под разные задачи — `references/templates.md`:

- Floating Desktop Screens (SaaS)
- iPad / MacBook Product Reveal
- Abstract Glass Network
- Abstract Motion Identity (timestamped 0–8s)

### Шаг 6. Negative guidance

Всегда добавляй (часть прямо в основной промпт):

```
No text, no logos, no words.
No cuts.
No camera shake.
Pure visual motion only.
```

### Шаг 7. Покажи финал

Выведи:

1. **Промпт** (в кодблоке).
2. **JSON-боди** для curl (готовый к подстановке URL).
3. **Команду** запуска через временный файл (см. `references/pipeline.md`,
   правило: shell escaping ломает inline JSON — всегда `cat > /tmp/file.json`).
4. **Ожидаемую стоимость** (см. `references/pricing.md`).

## Правила, которые нельзя нарушать

| Правило | Почему |
|---|---|
| Никогда не пиши текст/логотипы в промпте | Seedance их корёжит |
| Pure black background для glass | Self-luminous формы работают только на чёрном |
| `@Image1`, `@Image2` нумерация | Модель ждёт явные ссылки |
| ≤ 5 рефов | 7+ → потеря чёткости |
| `generate_audio: false` для абстракции | False-positive content policy |
| Pro tier по умолчанию | Fast — только для тестов 480p |
| Временный JSON-файл для curl | Inline JSON ломается shell escaping |
| Скачать видео сразу | URL `v3b.fal.media` истекают |
| Лица людей в скриншотах вырезать | Триггерит «likenesses of real people» |

## Image-to-Video специфика

- **Одна** `image_url` (string), не массив.
- **`end_image_url`** даёт A→B переход (light↔dark mode, before/after, состояния
  workflow). Этого нет в reference-to-video.
- Лип-синк: описать речь/эмоцию в промпте, `generate_audio: true`.
- Промпт = **описание движения**, а не картинки. Модель уже видит изображение.
  Фокус: что движется, как, куда.

## Workflow выбора между Kling и Seedance

Если пользователь сомневается, верни вопросы:

- **Есть персонаж/диалог/реалистичная сцена?** → Kling.
- **Это промо приложения / абстрактный motion / glass-эстетика?** → Seedance.
- **Нужен лип-синк говорящего портрета?** → оба умеют, но Seedance image-to-video
  + `generate_audio: true` стабильнее.
- **Нужны несколько реф-картинок blend?** → только Seedance (до 5).

## Reference-loading policy

- Шаблоны промптов → `references/templates.md`
- Pipeline (screenshots → upload → generate → download) → `references/pipeline.md`
- Стоимость и tier'ы → `references/pricing.md`

> Skill адаптирован из [robonuggets/seedance-skill](https://github.com/robonuggets/seedance-skill).
> Содержимое перефразировано для соответствия лицензионным ограничениям.
