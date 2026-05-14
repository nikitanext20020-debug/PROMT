# Kling 3.0 — Multi-Shot Storyboards

Multi-shot — связка из 2–6 шотов общей длиной до 15 секунд. Каждый шот
описывается отдельно, с маркером длительности.

## Шаблон структуры

```
Shot 1 (0-5s): [Wide establishing] — [subject] [action] [camera]
Shot 2 (5-10s): [Medium/CU] — [progression] [camera]
Shot 3 (10-15s): [Resolution/reaction] — [payoff] [camera]

Atmosphere: [overall mood, color grade]
Audio: [sound design, music, dialogue]
Aspect: 16:9
```

## Шаблон A — Reveal-Action-Reaction (3 шота)

```
Shot 1 (0-4s): Wide establishing — empty Tokyo alley at dusk, wet asphalt
reflecting neon vending machines, slow tracking shot pushing forward.

Shot 2 (4-9s): Medium — courier on a kei truck pulls up, kills engine,
steps out with a paper bag; handheld follows him across frame.

Shot 3 (9-13s): Close-up — bag opens, steam rises from a single bowl of
ramen; rack focus from steam to courier's tired smile.

Atmosphere: warm tungsten interior vs cold blue exterior, anamorphic flares.
Audio: rain on tin roof, distant train chime, no dialogue.
Aspect: 21:9.
```

## Шаблон B — Hook-Build-Drop (3 шота под рекламу)

```
Shot 1 (0-3s): Crash zoom on product packaging — hands tear it open.
Shot 2 (3-8s): Wide tracking — user walks through cityscape with product,
golden hour, lens flare cuts across frame.
Shot 3 (8-12s): Static logo card — minimal type, ambient ringtone.
```

## Шаблон C — Dialogue Two-Hander (4 шота)

```
Shot 1 (0-3s): Two-shot — characters at a cafe table, espresso cups steam.
Shot 2 (3-7s): OTS on character A — [Character A]: "We're not the same."
Shot 3 (7-11s): OTS on character B — [Character B, quiet, hurt]: "I know."
Shot 4 (11-14s): Wide pull-back — both alone in frame, rain starts on window.
```

## Правила

- **Метить шоты** явно: `Shot 1 (0-5s)`, `Shot 2 (5-10s)`.
- **Длительности** должны суммироваться ≤ 15 с.
- На каждый шот: framing + subject + motion.
- **Atmosphere** и **Audio** — отдельными строками в конце.
- При переходе между шотами Kling сам подберёт cut/dissolve, **не описывай
  переход** в тексте, если это не критично.

## Антипаттерны

| Ошибка | Лечение |
|---|---|
| Все шоты в одном абзаце | Разделить, пронумеровать, дать длительность |
| Несвязный субъект между шотами | В каждом шоте упомянуть тот же якорь («courier», «she») |
| Слишком много шотов на 15с | Лучше 3 хороших, чем 6 невнятных |
