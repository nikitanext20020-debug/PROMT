# Seedance 2.0 — Pricing & Tier Reference

## Endpoints и стоимость

| Тип | Tier | Endpoint | $/сек 720p |
|---|---|---|---|
| Image-to-video | **Pro** | `fal.run/bytedance/seedance-2.0/image-to-video` | $0.30 |
| Reference-to-video | **Pro** (default) | `fal.run/bytedance/seedance-2.0/reference-to-video` | $0.30 |
| Reference-to-video | Fast (testing) | `fal.run/bytedance/seedance-2.0/fast/reference-to-video` | $0.24 |
| Text-to-video | **Pro** (default) | `fal.run/bytedance/seedance-2.0/text-to-video` | $0.30 |
| Text-to-video | Fast (testing) | `fal.run/bytedance/seedance-2.0/fast/text-to-video` | $0.24 |

## Стоимость по длительности (Pro 720p)

| Duration | Cost |
|---|---|
| 4 с | $1.21 |
| 5 с | $1.51 |
| 8 с | $2.42 |
| 10 с | $3.03 |
| 12 с | $3.63 |
| 15 с | $4.54 |

Fast tier дешевле на ~20%. 480p — ещё ~30% дешевле 720p.

## Формула быстрой оценки

```
Cost ≈ duration_seconds × $0.30  (Pro)
Cost ≈ duration_seconds × $0.24  (Fast)
×0.7 — если 480p вместо 720p
```

## Sweet spot

| Цель | Tier | Resolution | Duration | Refs | Стоимость |
|---|---|---|---|---|---|
| Concept test | Fast | 480p | 4 с | 1–3 | ~$0.81 |
| Single screenshot test | Pro | 720p | 4 с | 1 | ~$1.21 |
| Short promo | Pro | 720p | 6 с | 3 | ~$1.81 |
| **Production promo** | **Pro** | **720p** | **10 с** | **5** | **~$3.03** |
| Long showcase | Pro | 720p | 15 с | 5 | ~$4.54 |

## Batch workflow

Когда нужно сгенерировать промо для нескольких проектов:

1. **Test batch:** все проекты на Fast 480p 4 с — каждый под $0.81. Пять
   проектов → ~$4–5.
2. **Review:** просмотри тестовые результаты.
3. **Promote winners:** перегенерируй удачные на Pro 720p 8–10 с — здесь
   реальный бюджет.
4. **Post-production:** логотипы и текст накладывай поверх.

Пример 5-проектного теста:

| # | Проект | Тип | Почему |
|---|---|---|---|
| 1 | GitHub repo (без UI) | text-to-video | нет скриншотов |
| 2 | Dark landing page | ref-to-video | dark hero хорошо ложится в glass |
| 3 | Docs site | text-to-video | нет визуала |
| 4 | Abstract repo | text-to-video | геометрия идёт промптом |
| 5 | iOS app | ref-to-video | App Store скриншоты + лого |

Total: ~$5.50 на тест.

## Чеклист перед генерацией

1. **Tier** выбран — Fast (test) или Pro (production)?
2. **Resolution** — 480p (test) или 720p (keeper)?
3. **Duration** — минимум 4 с, sweet spot 10 с, максимум 15 с?
4. **Refs** — ≤ 5, и 1 ref = 2 секунды?
5. **Audio** — `false` для абстракции, `true` для лип-синка?
6. **Прикинуть стоимость** — duration × rate.
