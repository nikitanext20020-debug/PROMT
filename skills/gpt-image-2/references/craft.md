# GPT Image 2 — Craft Checklist

Cross-cutting принципы. Используй как чеклист после выбора категории из
`gallery-index.md`. Гибрид принципов из awesome-gpt-image-2 и
gpt_image_2_skill.

## 0. Сначала — галерея, потом — с нуля

Перед написанием промпта открой `gallery-index.md`, выбери категорию.
Не пиши с нуля, пока не убедился, что аналога нет.

## 1. Точный текст — в кавычках

GPT Image 2 рендерит типографику хорошо, **если** дать дословный текст.

**Слабо:** «Сделай постер с названием бренда и акцией».
**Сильно:** «Display verbatim, large and crisp, no garbled glyphs:
`"AURAE"` / `"Spring Drop"` / `"April 12 — May 5"`».

Правила:
- Каждая строка — в `"..."`.
- Кириллица/китайский — verbatim, не перефразировать.
- Разделяй блоки через `/`, маркеры или layout-метки.
- Для плотного текста: title, subtitle, module labels, legend, numbers,
  fine print, axes, tabs.
- Для декоративного: явно скажи «text is decorative, may be stylized».
- Для критичного: «crisp», «legible», «large enough», «no garbled
  characters».

## 2. Canvas / aspect / layout — РАНЬШЕ субъекта

Сильные промпты сначала режут пространство:

- `Landscape 16:9 academic concept figure...`
- `3:4 vertical poster...`
- `Square 3×3 grid...`
- `6-panel film storyboard laid out as 3×2 grid...`

Если структура важна — описывай её первой. Иначе модель тратит детальный
бюджет на объект и импровизирует layout.

## 3. JSON / config-style промпты

Рабочий паттерн для премиум продукта, еды, сложных сцен с многими
взаимодействующими системами (environment, subject, materials, lighting,
particles, motion, render goals).

```text
/* PRODUCT_RENDER_CONFIG: Cold Brew Hero
   VERSION: 1.0.0
   AESTHETIC: Premium Commercial Photography */
{
  "GLOBAL_SETTINGS": {
    "aspect_ratio": "2:3 vertical",
    "style": "hyper-realistic commercial photography",
    "clarity": "sharp foreground, micro-texture visibility",
    "render_flags": ["8K_UHD", "sharp_foreground", "editorial_finish"]
  },
  "ENVIRONMENT": {
    "background": "warm gradient studio backdrop",
    "lighting": "directional softbox with glossy highlights",
    "atmosphere": ["floating coffee particles", "cinematic bokeh"]
  },
  "CORE_ASSETS": {
    "primary_subject": "matte ceramic carafe of cold brew",
    "materials": ["brushed metal", "condensation droplets", "kraft paper label"],
    "composition": "diagonal zero-gravity arrangement"
  },
  "MOTION_OR_DETAIL_SYSTEMS": [
    { "object": "ice cubes", "state": "suspended mid-air" },
    { "object": "liquid splash", "behavior": "thick glossy arc" }
  ],
  "OUTPUT": {
    "mood": "premium, indulgent, editorial",
    "avoid": ["cheap e-commerce banner", "plastic CGI", "fake brand logos"]
  }
}
```

Правила:
- Ключи описывают визуальные подсистемы, не код.
- Header-комментарий с `VERSION` и `AESTHETIC` помогает модели «принять»
  спецификацию.
- Значения — конкретные визуальные констрейнты, не абстракции.
- Массивы — для перечислимых элементов; объекты — для материалов/свет/
  output.
- `render_flags`: `8K_UHD`, `sharp_foreground`, `micro_texture`,
  `editorial_finish`, `no_CGI_tell`.
- JSON не обязан быть машинно-валидным; читаемость > синтаксис.
- Aspect ratio и output mood **внутри** схемы.

## 4. Fixed-region schemas (инфографика, field-guide)

Не описание, а **layout-контракт**:

1. Назови артефакт: «museum catalog-style disassembly infographic»,
   «field guide», «classroom wall chart».
2. Зафиксируй зоны: top title / left disassembly / right summary / bottom
   legend.
3. Поведение аннотаций: lead lines, numbered labels, close-up details,
   material notes.
4. Граница стиля: «museum board», «scientific poster» — **не** «generic
   poster / anime / e-commerce».
5. Точные тексты на лейблах — где правильность важна.

## 5. Diagram grammar (paper figures)

Для академических фигур говори языком диаграмм, не иллюстрации.

- Orientation + venue: `Landscape 16:9, NeurIPS camera-ready`,
  `conference-paper figure`.
- Структурные примитивы: columns, zones, stacks, panels, nodes, ribbons,
  heatmaps, bars, dashed dividers.
- Направленные связи: arrows, residual arcs, feedback loops, dashed
  attack paths, numbered flow markers.
- Точные лейблы: module names, axes, legend values, titles, subtitles.
- Visual semantics: color meanings, line styles, thickness ∝ quantity,
  benign vs attack flows.
- Чистота: «large readable labels», «white background», «uncluttered»,
  «publication-grade».

## 6. UI prompts = product specs

Не «modern clean UI», а:

- Fictional product name (без leakage реальных брендов).
- Device/canvas: `1290×2796 smartphone screen`, `16:10 monitor canvas`.
- Палитра + component-система.
- Header-копия дословно: `"AURAE" / "Good morning, Lina" / "Total balance $12,480.36"`.
- Cards / charts / nav / transaction rows.
- Точные значения: balances, percentages, axis labels, button names.
- Quality: `crisp typography`, `clean spacing`, `precise icon alignment`,
  `production-quality mockup`.

## 7. Multi-panel boards: consistency

Для grids, proof-sheets, storyboards — ключ не «много картинок», а
**консистентность** между панелями:

- Общая палитра, общая толщина обводки, общий уровень детализации.
- Имя стиля/якорь повторяется в каждом описании.
- Если 3×3 — назови координаты, что в какой ячейке.
- «Maintain identical line weight, palette, and stroke style across all
  panels».

## 8. Camera & capture context (фотореализм)

Дай камеру = получишь фото:

- «Shot on Hasselblad H6D, 80mm, f/2.8, ISO 100».
- «Sony A7 IV, 35mm, f/4, golden hour».
- «Polaroid SX-70, soft flash, 70s warmth, slight grain».
- «Fujifilm GFX 100, macro 120mm, f/8, focus stacking».

## 9. Density > adjectives

Замени «beautiful» / «amazing» / «epic» на 3 конкретных детали:

- ❌ «Beautiful office»
- ✅ «Open-plan office, exposed concrete ceiling, walnut desks, brass
  pendant lights, late-afternoon sun across the floor»

## 10. Style anchors — конкретные и ограниченные

Не «cartoon», а: «1980s anime cel, thick black lines, halftone shading,
limited 6-color palette».

Не «minimalist», а: «Swiss editorial, Helvetica display, generous
whitespace, single accent color (Pantone 7547 navy), 12-column grid
visible as light gridlines».

## 11. Promotional hierarchy (commercial posters)

Иерархия для коммерческой коммуникации:

1. Hero copy (огромный размер, чёткая позиция).
2. Sub-headline (средний размер, ясный смысл).
3. Body / details (мелкий, упорядоченный).
4. Date / CTA / fine print (минимальный, угол/низ).
5. Logo zone (фиксированная позиция, обычно низ или угол).

Прямо опиши размеры: «hero copy 200pt», «sub 60pt», «body 14pt».

## 12. Material / lighting / palette — три раздельных контроллера

Никогда не смешивай в одном слове:

- **Material:** brushed metal, condensation, kraft paper, frosted glass,
  raw concrete, polished marble.
- **Lighting:** directional softbox, hard noon sun, candlelight, single
  bare bulb, golden hour.
- **Palette:** muted celadon and ink, magenta-cyan duotone, warm sepia,
  Pantone 7547 navy + cream.

Каждый — на своей строке.

## 13. Edit endpoint: invariants

Когда передаёшь референс на edit, обязательно зафиксируй, что **не должно
измениться**:

- «Preserve the subject's facial identity, eye color, and hairstyle».
- «Keep the original framing and composition; only change the lighting».
- «Preserve product label text and orientation».

## 14. Negation — против сильных приоров

Negation работает, когда модель имеет сильный default. Бесполезно писать
«no cats», если котов в промпте нет. Полезно:

- «no fake brand logos»
- «no garbled characters»
- «no Latin letterforms in Cyrillic blocks»
- «no cheap e-commerce banner aesthetic»
- «no plastic CGI tell»
- «no extra fingers»

## 15. Кириллица / multilingual

Доп. констрейнты для нелатинских раскладок:

- `quality: high` обязательно.
- Точные строки в `"..."`.
- Шрифт-якорь: «Bold sans-serif Cyrillic, similar to PT Root», «Editorial
  serif Cyrillic».
- Negation: «no garbled letters, no Latin letterforms in Cyrillic
  blocks, all glyphs must be Russian Cyrillic».
- Если текст плотный — лучше выноси в постпродакшн.

## 16. Safety / copyright

- Не воспроизводить узнаваемые логотипы реальных брендов; используй
  fictional name.
- Не имитировать стили живых художников по имени без явного запроса; для
  «manga» / «cinematic» — описывай эстетику, не персону.
- Для NSFW — отказ; модель сама заблокирует, но и промпт чище без таких
  слотов.
