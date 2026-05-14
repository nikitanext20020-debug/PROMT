# PROMT — Hybrid Prompting Skill

Гибридный skill для написания промптов под три модели:

| Модель | Тип | Триггер-фразы (рус/eng) |
|---|---|---|
| **Kling 3.0** | видео | «промт по клингу», «kling», «клинг» |
| **Seedance 2.0** | видео | «промт по сидансу», «seedance», «сиданс», «сиденс» |
| **GPT Image 2** | картинки | «промт по gpt-2 / gpt image», «картинка», «gpt-image-2» |

## Как пользоваться

В чате Kiro (или любого агента, который умеет читать `.kiro/steering/`) пишите естественным языком:

- «сделай промт по клингу для рекламного ролика кофейни на 10 секунд»
- «нужен промт по сидансу — liquid glass анимация под iPhone»
- «промт по gpt 2.0 — постер концерта с кириллическим текстом A2»

Kiro определит модель по триггеру и пройдёт по соответствующему workflow:

1. **Классификация** запроса (режим + параметры).
2. **Сбор недостающих деталей** (минимум вопросов, максимум — 1 за раз).
3. **Сборка промпта** по формуле своей модели.
4. **Вывод** копируемого промпта + negative prompt + рекомендуемые параметры.

## Структура

```
PROMT/
├── README.md
├── SKILL.md                       # master-роутер: куда направить запрос
├── .kiro/
│   └── steering/
│       └── prompt-router.md       # авто-инклюд для Kiro: ловит триггеры
└── skills/
    ├── kling-3/
    │   ├── SKILL.md               # workflow + Master Formula
    │   └── references/
    │       ├── camera-moves.md    # 12+ движений камеры
    │       ├── lighting.md        # источники света
    │       ├── multi-shot.md      # storyboard 2-6 шотов
    │       └── dialogue.md        # лип-синк правила
    ├── seedance-2/
    │   ├── SKILL.md               # рецепт под Fal AI
    │   └── references/
    │       ├── templates.md       # 4 готовых шаблона (Liquid Glass и др.)
    │       ├── pipeline.md        # screenshot → upload → generate → download
    │       └── pricing.md         # таблица стоимости/времени
    └── gpt-image-2/
        ├── SKILL.md               # operating loop
        └── references/
            ├── gallery-index.md   # роутинг по 12 категориям
            ├── craft.md           # 6-блоковая сборка промпта
            └── style-atoms.md     # subject / light / material / layout
```

## Источники

Гибрид собран из четырёх open-source проектов:

- [aedev-tools/kling-3-prompting-skill](https://github.com/aedev-tools/kling-3-prompting-skill) — director-style формула для Kling
- [wuyoscar/gpt_image_2_skill](https://github.com/wuyoscar/gpt_image_2_skill) — operating loop и reference-loading policy
- [freestylefly/awesome-gpt-image-2](https://github.com/freestylefly/awesome-gpt-image-2) — атомарная схема и 6-блоковая сборка
- [robonuggets/seedance-skill](https://github.com/robonuggets/seedance-skill) — production pipeline под Fal AI

Содержимое адаптировано и перефразировано для соблюдения лицензионных ограничений.
