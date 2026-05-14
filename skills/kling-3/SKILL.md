---
name: kling-3
description: >
  Под-скилл для написания промптов под Kling 3.0 (видео-генерация).
  Триггеры: «промт по клингу», «kling», «клинг», «клингу», «клингом».
  Поддерживает text-to-video, image-to-video, multi-shot (2-6 шотов до 15с),
  keyframe transition.
metadata:
  parent: promt-hybrid-router
  model: kling-3.0
  source: adapted from aedev-tools/kling-3-prompting-skill
---

# Kling 3.0 — Director-Style Prompting

**Главный сдвиг:** не описывай картинку, а **режиссируй сцену**. Зритель должен
видеть, слышать и чувствовать что-то на дистанции 3–15 секунд.

## Workflow

### Шаг 1. Определи режим

Спроси пользователя, если режим неясен:

- **Text-to-Video** — промпт с нуля.
- **Image-to-Video** — оживить референсное изображение.
- **Multi-Shot Sequence** — раскадровка из 2–6 шотов (общая длина до 15с).
- **Keyframe Transition** — start frame → end frame с интерполированным
  движением.

### Шаг 2. Собери детали

Задавай вопросы по одному, не списком. Покрой все слоты:

| Слот | Вопрос | Зачем |
|---|---|---|
| Subject | Кто/что в фокусе? Отличительные черты? | Якорь идентичности |
| Action | Что происходит? Опиши таймлайн «сначала → потом → в финале» | Kling силён в 15-секундной арке |
| Environment | Где? Конкретно (не «улица», а «узкий переулок Токио, пар из решёток») | Пространство |
| Camera | Тип кадра + движение (см. `references/camera-moves.md`) | Кинематографичность |
| Lighting | Какие источники света? Назови их (см. `references/lighting.md`) | «Flickering neon» > «dramatic lighting» |
| Mood | Что должен почувствовать зритель? | Цветокор + темп |
| Audio | Диалог? Эмбиент? Музыка? | Kling 3.0 умеет нативно лип-синк |
| Duration | 3–15 с | Чем длиннее — тем подробнее прогрессия |
| Aspect | 16:9 / 9:16 / 1:1 / 21:9 | 16:9 кино, 9:16 соц, 21:9 ультра |

**Image-to-Video:** фокусируйся на **эволюции сцены из** изображения —
движение, ход камеры, изменения среды. Идентичность модель сохранит сама.

**Keyframe:** нужен стартовый и финальный кадр; они должны совпадать по
палитре, свету и стилю. Промпт пиши скупо — Kling сам выводит движение.

**Multi-Shot:** каждый шот описывай отдельно, с длительностью и обрамлением.
См. `references/multi-shot.md`.

### Шаг 3. Собери по Master Formula

```
[Scene/Environment] + [Subject & Appearance] + [Action Timeline] +
[Camera Movement] + [Audio & Atmosphere] + [Technical Specs]
```

**Правила письма:**

- Кинематографические глаголы движения: dolly push, whip-pan, crash zoom,
  rack focus, tracking shot — **не** «moves», «goes».
- Имена источников света: neon signs, candlelight, golden hour, LED panels —
  **не** «dramatic lighting».
- Текстура для достоверности: grain, lens flares, condensation, fabric sheen,
  smoke, sweat, breath.
- Временной поток: начало → середина → конец.
- 1–3 насыщенных предложения на шот; конкретика > длина.
- Для диалогов: метки персонажей, тон голоса, переходные слова. См.
  `references/dialogue.md`.

### Шаг 4. Покажи и уточни

Выведи промпт. Спроси, нужно ли:

- скорректировать любой из слотов;
- добавить negative prompt;
- сгенерировать вариации (другая длительность / камера / настроение).

## Negative Prompt по умолчанию

```
smiling, laughing, cartoonish, bright saturated colors, low resolution,
morphing, blurry text, disfigured hands, extra fingers, static pose,
frozen expression, stock photo aesthetic
```

Кастомизируй: убирай то, что конфликтует с замыслом.

## Weak → Strong (антипаттерны)

| Слот | Weak | Strong |
|---|---|---|
| Camera | «Camera follows person» | «Handheld shoulder-cam drifts behind subject with subtle sway» |
| Subject | «A woman walking» | «Woman in red dress, heels clicking wet cobblestone» |
| Environment | «In a city» | «Narrow Tokyo alley, steam from grates, glowing vending machines» |
| Lighting | «Dramatic lighting» | «Flickering neon casting magenta/cyan across wet pavement» |
| Texture | «Looks realistic» | «Rain beading on leather jacket, condensation on glass, visible breath» |
| Motion | «She walks away» | «She turns slowly, hair catches light, disappears around corner» |

## Типичные ошибки

| Ошибка | Как лечить |
|---|---|
| Список тегов вместо сцены | Пиши как режиссёр: subject + action + camera + environment |
| Размытое движение («moves», «goes») | Кинематографические глаголы из `camera-moves.md` |
| Общее освещение («dramatic») | Назови источник: neon, candle, golden hour, LED panel |
| Слишком длинный промпт | 1–3 предложения на шот, специфика > длина |
| Нет временной арки | Опиши начало → середину → конец |
| Несовпадающие keyframes | Подбирай палитру/свет/стиль для start и end |
| Безымянный диалог | Метка спикера + тон + эмоция |
| Multi-shot одним абзацем | Раздели и пронумеруй шоты с длительностями |

## Reference-loading policy

Грузи только нужное:

- движения камеры → `references/camera-moves.md`
- свет/цветокор → `references/lighting.md`
- multi-shot шаблоны → `references/multi-shot.md`
- лип-синк диалоги → `references/dialogue.md`

> Skill адаптирован из [aedev-tools/kling-3-prompting-skill](https://github.com/aedev-tools/kling-3-prompting-skill).
> Содержимое перефразировано для соответствия лицензионным ограничениям.
