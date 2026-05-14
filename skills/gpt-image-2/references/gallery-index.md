# GPT Image 2 — Gallery Index (роутинг по категориям)

Этот индекс — **навигатор**. Не описание стилей, а указатель «при таком
запросе грузи такую категорию». Объединяет 12 верхнеуровневых категорий из
awesome-gpt-image-2 и 31 атомарную категорию из gpt_image_2_skill.

## Top-level категории (12)

| # | Категория | Когда выбирать |
|---|---|---|
| 1 | **UI & Interfaces** | apps, dashboards, веб-страницы, screenshot mocks |
| 2 | **Charts & Infographics** | диаграммы, инфографика, field guides, классные стенгазеты |
| 3 | **Typography & Posters** | афиши, постеры, обложки, билборды, рекламные ключи |
| 4 | **Products & Food** | hero-рендеры товара, food photography, packaging |
| 5 | **Brand Systems** | логотипы, identity, brand guidelines, иконпак |
| 6 | **Architecture & Interior** | здания, планировки, интерьерные шоты, сечения |
| 7 | **Photography** | фотореалистичные снимки с camera context |
| 8 | **Illustration** | редакционная иллюстрация, watercolor, ink, vector |
| 9 | **Characters** | char design sheets, expression grids, концепты |
| 10 | **Scenes** | cinematic, animation, storyboards, environment art |
| 11 | **History / Classical** | свитки, гравюры, fine-art референсы |
| 12 | **Documents** | research paper figures, технические схемы, agent flow |

## Атомарные слайсы (31, под микропотребности)

Бери, когда запрос узкий.

| Slice | Когда |
|---|---|
| `anime-and-manga` | манга, аниме, multi-panel boards |
| `gaming` | game UI, item icons, key visuals |
| `retro-and-cyberpunk` | 80s, neon, VHS, cyberpunk vibe |
| `cinematic-and-animation` | кадры из «фильма», animation stills |
| `cinematic-film-references` | референсы конкретных режиссёров/фильмов |
| `character-design` | concept art, model sheets |
| `typography-and-posters` | афиши + плотный текст |
| `illustration` | редакционка / book cover |
| `more-illustration-styles` | альтернативные стилевые ветки |
| `watercolor` | акварель, мягкая |
| `ink-and-chinese` | тушь, шрифт-каллиграфия, китайский эстетик |
| `pixel-art` | NES/SNES, modern pixel art |
| `isometric` | iso-комнаты, iso-карты |
| `product-and-food` | премиум hero-рендеры (см. JSON-config паттерн) |
| `brand-systems-and-identity` | logo + style guide |
| `photography` | фотореализм с camera spec |
| `infographics-and-field-guides` | плотная инфографика, fixed-region |
| `research-paper-figures` | NeurIPS/conference camera-ready |
| `official-openai-cookbook-examples` | паттерны из официального cookbook |
| `edit-endpoint-showcase` | reference→edit (примеры) |
| `ui-ux-mockups` | smartphone/desktop UI |
| `data-visualization` | charts, networks, choropleth |
| `technical-illustration` | exploded view, инженерная схема |
| `architecture-and-interior` | дома, планировки, интерьер |
| `scientific-and-educational` | анатомия, периодическая таблица, школа |
| `fashion-editorial` | fashion editorial / lookbook |
| `fine-art-painting` | классические живописные стили |
| `beauty-and-lifestyle` | skincare, lifestyle hero |
| `events-and-experience` | мероприятия, эмоциональные ключи |
| `tattoo-design` | flash, blackwork, neo-trad |
| `screen-photography` | фото экрана/устройства |

## Loading policy

- **Один** category-slice на нормальный запрос.
- **Два-три** только для гибридов («cinematic isometric», «watercolor fashion»).
- Никогда не загружай всё сразу — это съедает контекст.
- В Kiro можно подсказать: «открой только нужную категорию из
  `references/gallery-index.md`» (этот файл) — и не лезть глубже.

## Match-rules: какой триггер → какая категория

| Если в запросе видишь… | Подразумеваемая категория |
|---|---|
| «UI», «mockup», «дизайн приложения», «лендинг» | `ui-ux-mockups` |
| «постер», «афиша», «обложка», «билборд» | `typography-and-posters` |
| «инфографика», «cheat sheet», «field guide» | `infographics-and-field-guides` |
| «диаграмма для статьи», «figure for paper» | `research-paper-figures` |
| «график», «chart», «small multiples» | `data-visualization` |
| «иконпак», «логотип», «бренд» | `brand-systems-and-identity` |
| «фото продукта», «реклама еды» | `product-and-food` |
| «персонаж», «character sheet», «expression grid» | `character-design` |
| «комикс», «manga», «storyboard» | `anime-and-manga` |
| «iso», «3D-комната», «iso map» | `isometric` |
| «акварель» | `watercolor` |
| «тушь», «китайская живопись», «иероглифы» | `ink-and-chinese` |
| «пиксельный», «8-bit», «pixel art» | `pixel-art` |
| «фото в …», «macro», «golden hour», «35mm» | `photography` |
| «кадр из фильма», «cinematic shot» | `cinematic-and-animation` |
| «анатомия», «школьный плакат», «периодическая таблица» | `scientific-and-educational` |
| «интерьер», «планировка», «архитектура» | `architecture-and-interior` |
| «мода», «editorial», «lookbook» | `fashion-editorial` |
| «татуировка», «tattoo flash» | `tattoo-design` |

## Если не уверен

Спроси: «Это ближе к [A] или [B]?», предложив две категории из таблицы.
Никогда не гружай больше 3 файлов одновременно.
