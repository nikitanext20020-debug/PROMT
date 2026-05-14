---
name: gpt-image-2
description: >
  Под-скилл для написания промптов под OpenAI GPT Image 2 (gpt-image-2).
  Триггеры: «промт по gpt-2», «gpt image», «gpt-image-2», «нужна картинка»,
  «сделай постер», «иллюстрация», «UI mockup», «инфографика», «iconpack».
  Поддерживает text-to-image, reference-edit (один или несколько референсов),
  inpainting (с маской).
metadata:
  parent: promt-hybrid-router
  model: gpt-image-2
  source: hybrid of wuyoscar/gpt_image_2_skill + freestylefly/awesome-gpt-image-2
---

# GPT Image 2 — Hybrid Prompting

Гибрид двух подходов: **operating loop** из wuyoscar (классификация → поиск
по галерее → craft) и **atomic 6-block schema** из awesome-gpt-image-2.

## Operating Loop (главный алгоритм)

1. **Классифицируй запрос:** `generate` (text→image) | `edit` (есть рефы) |
   `inpaint` (рефы + маска) | `multi-reference` (несколько рефов).
   Зафиксируй: тип артефакта, точный текст для рендера, aspect ratio,
   референсы, ограничения, бюджет/качество.
2. **Сначала ищи в gallery-index.** Открой `references/gallery-index.md` и
   выбери 1 категорию (для гибридов — 2–3). Не загружай все.
3. **Доработай через craft.** `references/craft.md` — чеклист для слотов,
   которые галерея не покрыла: точный текст, multi-panel консистентность,
   UI specs, JSON-config промпты.
4. **Уточни перед дорогим вызовом.** Если запрос неоднозначный — выведи
   1–3 варианта направления (со ссылками на категории) и задай **один**
   короткий вопрос. Если запрос точный («сгенери прямо сейчас») — пропусти
   обсуждение.
5. **Собери по 6-блоковой схеме** (см. ниже).
6. **Выведи финал:** копируемый промпт, рекомендации по `size`/`quality`,
   negative-доработки.

## 6-Block Schema (из awesome-gpt-image-2)

Любой промпт собирается по шести блокам в этом порядке:

```
1. Subject + task           — что и зачем
2. Composition + layout     — canvas, aspect, зоны, сетка, иерархия
3. Visual style + materials — стиль-якоря, материалы, освещение, палитра
4. Text + label requirements — точные строки в кавычках, шрифты, читаемость
5. Aspect ratio + output    — 3:4, 16:9, 1024×1024, формат
6. Constraints + negatives  — что НЕ должно быть в кадре
```

Пример (постер с китайским текстом):

```
1. Vertical poster for a tea shop seasonal promo.
2. 3:4 canvas. Top 1/3 — title block. Middle — hero photo of cold-brew
   pitcher. Bottom — price grid in 2 columns.
3. Editorial Asian minimalism. Cream paper texture, soft top-light,
   muted celadon and ink-black palette. Hand-drawn brush motifs.
4. Display the following copy verbatim, large and crisp, no garbled
   characters: "山川茶事" / "冷泡系列" / "中杯 16 元" / "大杯 19 元".
5. Aspect 3:4, 1536×2048, PNG.
6. No fake brand logos, no cheap e-commerce banner aesthetic, no
   pixelated text.
```

## Параметры модели

| Параметр | Дефолт | Когда менять |
|---|---|---|
| `size` | `1024×1024` | `1024×1536` под постер; `1536×1024` под landscape; `2048×2048` под print/paper figure; `4096×2304` под widescreen hero |
| `quality` | `medium` | `low` для черновиков и широкого explore; `high` для финалов, китайского текста, постеров, диаграмм, UI, paper figures, плотных надписей |
| `n` | `1` | 2–4 для variant exploration |
| `background` | `auto` | `opaque` если надо плотный фон |
| `format` | `png` | `webp` для веба; `jpeg` если важен размер |

**Quality policy (из wuyoscar):**

- `low` — дешёвые черновики, broad exploration, много вариантов.
- `medium` — обычная разведка стиля, баланс.
- `high` — финалы; **обязательно** для китайского/кириллического текста,
  плотных постеров, paper figures, инфографики, точной типографики.

**Size policy:**

| Сцена | Size |
|---|---|
| соцсеть, аватар, простой square | `1024×1024` |
| постер, мобильное, beauty | `portrait` (1024×1536) |
| landscape, photo, gameplay | `landscape` (1536×1024) |
| paper figure, дисплейное чтение | `2048×2048` |
| widescreen hero, обои | `4096×2304` |
| story / banner вертикальный | `tall` |

## Endpoint routing

| Mode | Триггер | OpenAI endpoint |
|---|---|---|
| Text-to-image | нет рефов | `/v1/images/generations` |
| Reference edit | один или несколько `image` | `/v1/images/edits` |
| Inpaint | `image` + `mask` (PNG alpha) | `/v1/images/edits` с маской |
| Multi-reference | несколько `image[]` | `/v1/images/edits` |

> Skill сам **не вызывает** API. Он генерирует промпт и параметры. Сам
> вызов делается отдельным CLI / SDK в окружении пользователя.

## Reference-loading policy (КРИТИЧНО)

Не грузи всё. Грузи минимально полезное:

- общая стратегия → только `SKILL.md`
- ищу подходящую категорию → `references/gallery-index.md`
- неясно как описать стиль/материал/свет → `references/craft.md`
- нужны атомы стиля для миксования → `references/style-atoms.md`

Для нормального запроса: 1 категория из gallery-index. Для гибрида: 2–3.

## Pre-flight: что собрать перед промптом

Перед сборкой ответа подтверди для себя:

- [ ] `Subject` и его роль (постер / UI / диаграмма / иллюстрация / фото)
- [ ] `Aspect ratio` и `size` (см. таблицу)
- [ ] `Quality` (low/medium/high) — выбран по policy выше
- [ ] Точный **текст** в `"..."` (если рендер текста требуется)
- [ ] **Категория** из gallery-index подобрана
- [ ] Референсы прикреплены (если режим edit/inpaint/multi-ref)
- [ ] Маска готова (если inpaint)

## Топ-10 правил (cross-cutting из обоих источников)

1. **Точный текст в кавычках.** «Title: "..."». Без перефразирования.
2. **Canvas/aspect/layout — раньше субъекта.** Сначала пространство, потом
   что в нём.
3. **JSON/config-промпты** — рабочий паттерн для премиум продукта/еды и
   сложных систем (см. `craft.md` секция «JSON config»).
4. **Fixed-region schemas** для инфографики, field-guides, классных стенгазет.
5. **Diagram grammar** для paper figures: zones, arrows, ribbons,
   benign/attack semantics, exact labels.
6. **UI prompts читаются как product spec** — реальные значения, балансы,
   проценты, имена секций.
7. **Multi-panel boards** требуют constraints на консистентность палитры,
   стиля, логики.
8. **Camera + capture context** включают фотореализм — «shot on Hasselblad
   H6D, 80mm, f/2.8, golden hour».
9. **Materials, lighting, palette — три отдельных контроллера**, не
   смешивай в одном слове.
10. **Negation работает только против сильных приоров.** Не пиши «no cats»
    в портрете без кота. Пиши «no fake brand logos», «no garbled text».

## Workflow для типовых задач

### Постер (с текстом)

1. Категория `Typography & Posters` (или соответствующая).
2. Canvas 3:4 / aspect ratio первым.
3. Точный текст в `"..."`, разбитый по зонам через `/`.
4. Style anchor: editorial / vintage / brutalist / Asian minimal / ...
5. Quality: `high` (для текста — обязательно).

### UI mockup

1. Категория `UI/UX Mockups`.
2. Device + canvas: `1290×2796 smartphone screen` / `16:10 monitor`.
3. Header copy дословно: `"AURAE" / "Good morning, Lina" / "Total balance $12,480.36"`.
4. Component spec: cards, charts, nav, transaction rows + точные значения.
5. Quality: `high`.

### Paper figure / диаграмма

1. Категория `Research Paper Figures` или `Data Visualization`.
2. Orientation + venue: `Landscape 16:9, NeurIPS camera-ready`.
3. Diagram grammar: columns, nodes, arrows, ribbons, color semantics.
4. Exact labels на всех узлах.
5. Quality: `high`, size `2048×2048` или `2:3`.

### Инфографика / field guide

1. Категория `Infographics & Field Guides` или `Scientific & Educational`.
2. Fixed-region schema: top title / left disassembly / right summary /
   bottom legend.
3. Lead lines, numbered labels, close-up details.
4. Style boundary: museum board, scientific poster — НЕ generic poster.
5. Quality: `high`.

### Продукт / еда (премиум)

1. Категория `Product & Food`.
2. **JSON-config промпт** (см. craft.md секция 3).
3. Слоты: ENVIRONMENT / CORE_ASSETS / MATERIALS / MOTION_OR_DETAIL /
   OUTPUT.
4. `render_flags`: `8K_UHD`, `sharp_foreground`, `editorial_finish`.
5. Quality: `high`.

## Ключевая особенность для русского текста

GPT Image 2 рендерит кириллицу хуже латиницы. Делай:

- `quality: high` всегда.
- Точные строки в `"..."`.
- Шрифт-якорь: «Bold sans-serif Cyrillic, similar to PT Root», «Editorial
  serif Cyrillic».
- Дополни: «no garbled letters, no Latin letterforms, all glyphs must be
  Russian Cyrillic».
- Если текст критичен — выноси в постпродакшн (как Seedance).

## Antipatterns

| Ошибка | Лечение |
|---|---|
| «Beautiful poster about coffee» | Conv → 6-блоковая схема + точный текст в кавычках |
| Текст без кавычек | Все строки в `"..."`, разделить через `/` |
| «Modern, clean UI» без специфики | Реальные числа, имена секций, палитра |
| Aspect ratio в конце | Aspect/canvas/layout — первыми |
| Стиль одним словом («cinematic») | 3 контроллера: material + lighting + palette |
| Рендеринг логотипа реального бренда | Замени на fictional name |
| Большой блок текста ожидаешь от модели | Разнеси по зонам, сократи, quality: high |

> Skill — гибрид [wuyoscar/gpt_image_2_skill](https://github.com/wuyoscar/gpt_image_2_skill)
> и [freestylefly/awesome-gpt-image-2](https://github.com/freestylefly/awesome-gpt-image-2).
> Содержимое перефразировано для соответствия лицензионным ограничениям.
