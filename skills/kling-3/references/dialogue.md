# Kling 3.0 — Dialogue & Lip-Sync

Kling 3.0 умеет нативно генерировать аудио и липсинк. Чтобы получилось
осмысленно, диалог надо размечать как в сценарии.

## Базовая разметка

```
[Character A: Silver-haired CEO, 50s, deep authoritative gravelly voice]
[Character B: Young analyst, anxious, fast cadence]

Wide two-shot of a glass corner office at dusk.

*Agent slams a folder on the table.*
[Character A, angrily]: "Where is it?"

Pause. Camera pushes in on B.
[Character B, quiet, almost whisper]: "I don't know. I swear."
```

## Правила

| Правило | Делай | Не делай |
|---|---|---|
| Имена | `[Character A: Silver-haired CEO]` | `[Man] says...` |
| Якорь к действию | `*Agent slams table.* [Agent, angrily]: "..."` | Только реплики без визуала |
| Тон голоса | `[CEO, deep authoritative gravelly voice]` | Безличное «says» |
| Тайминг | «Immediately,» «Pause,» «After a beat» | Реплики встык без пауз |
| Эмоция | `[B, panicked, voice cracking]` | Только текст без эмоции |

## Шаблоны эмоций

- `[X, calm, measured]`
- `[X, angrily, voice rising]`
- `[X, whisper, almost inaudible]`
- `[X, sarcastic smirk in voice]`
- `[X, tearful, breath catching]`
- `[X, deadpan, no emotion]`
- `[X, urgent, fast cadence]`

## Тайминг и пауза

Kling реагирует на текстовые маркеры темпа:

- `Immediately,` — без паузы между репликами
- `Pause.` — ~0.5–1 сек
- `After a beat,` — ~1–2 сек, со сменой кадра
- `Long silence.` — ~2+ сек, обычно с движением камеры

## Фоновое аудио

В конце добавь блок:

```
Audio bed: rain on tin roof, distant traffic hum, faint piano theme
fading in at 8s.
```

## Антипаттерны

| Ошибка | Симптом | Лечение |
|---|---|---|
| Безымянный диалог | Модель смешивает голоса | Метка `[Character X]` на каждой реплике |
| Реплики без действия | Замороженные лица | Перед репликой `*action*` |
| Длинные монологи | Лип-синк деградирует | Разбей на 1–2 предложения, добавь cutaway |
| Одинаковый тон у всех | Голоса звучат одинаково | Уникальный voice descriptor для каждого |
