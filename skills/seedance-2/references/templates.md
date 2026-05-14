# Seedance 2.0 — Prompt Templates

Готовые шаблоны под основные кейсы. Подставляй описания `@ImageN` и accent
color. Все четыре проверены на практике (источник: robonuggets).

---

## 1. Floating Desktop Screens (SaaS / dashboard)

Лучше всего работает для веб-апп / desktop SaaS. Пример: Rubric dashboard,
3 рефа (Flows + Skill Tree + Agent Icons), Pro 720p 4 с, audio on.

```
Design a motion-graphics style ad based on these images, using
multiple camera angles — close-ups that highlight the glass
reflections, various tap and click interaction animations, and a
focus on this glossy glass UI design language.

@Image1 is [a desktop dashboard showing X].
@Image2 is [a desktop view showing Y].
@Image3 is [a grid of Z].

Show the desktop screens floating in 3D space on a pure black
background, tilted at slight angles like a MacBook product shot.
The UI elements on screen become translucent glass with reflections
and refractions.

No text, no logos, no words.
Style: liquid glass morphism, Apple product ad, premium desktop app
showcase, self-luminous forms on absolute black, [orange] accent lighting.
```

---

## 2. iPad / MacBook Product Reveal

Реальное устройство со стеклянным контентом на экране. Тонкость: явно
прописать «real solid device» — иначе iPad сам станет стеклом.

```
Design a motion-graphics style ad using glossy liquid glass design
language. Pure black background, nothing else.

A realistic iPad Pro with visible black bezels and physical frame
floating in empty black space, tilted at a cinematic angle like an
Apple product shot. The iPad is a real solid device with clear
borders and edges, not made of glass. Only the screen content has
the glass effect.

The iPad screen displays @Image1 and @Image2 — [describe the dashboard,
brand color, layout]. The UI elements on the screen are translucent
glass with reflections and refractions. Light catches the physical
edges of the iPad frame. The device slowly rotates.

No text, no logos, no words.
Style: Apple keynote product reveal, real device with glass UI on
screen, premium 3D depth, floating in absolute black void, [orange]
accent lighting.
```

Для MacBook замени `iPad Pro` на `MacBook Pro, open at a cinematic angle`.

---

## 3. Abstract Glass Network (без устройства)

Когда хочется чистую абстракцию без рамки девайса. 3 рефа, Fast 720p 4 с,
audio off.

```
Design a motion-graphics style ad using glossy liquid glass design
language. Pure black background.

@Image1 is [dashboard with hexagonal grid].
@Image2 is [grid of colorful icons].
@Image3 is [network graph with radiating connections].

The hexagonal grid from Image 1 becomes translucent glass honeycomb,
each cell refracting light. Colorful icons from Image 2 appear as
glass tiles catching light. The network from Image 3 pulses with
glass fiber-optic connections, light flowing between nodes.

Multiple camera angles: close-up on glass reflections, pull back to
reveal the full network.

Style: liquid glass morphism, Apple Vision Pro aesthetic, premium 3D
depth, self-luminous forms on absolute black, [orange] accent lighting.
```

---

## 4. Abstract Motion Identity (timestamped, без рефов)

Text-to-video для брендов без скриншотов: GitHub-репо, документация,
абстрактные концепции. Используй timestamped структуру 0–8 с.

```
Ultra-sleek motion design sequence. Pure black background throughout.
White-on-black minimal aesthetic. No cuts — one single continuous
unbroken visual evolution. Locked-off static center frame, no camera
movement. All motion occurs within the subject. Self-luminous white
forms on absolute black, no grain, no shadows.

0-2s [ORIGIN]: A translucent glass [object] materializes at center,
light refracting through it.

2-4s [TRANSFORM]: Glass connections form between elements, each a
thin glass tube filling with luminous light.

4-6s [REVEAL]: The structure rotates revealing depth and glass
reflections.

6-8s [CLOSE]: A pulse of warm light passes through the entire glass
structure.

Style: [brand] motion identity, mathematical precision.
Mood: calm, inevitable, intelligent, premium.
```

---

## 5. Image-to-Video — Single Hero Animation

Для одного скриншота / hero-картинки. Без `@ImageN` нумерации.

```
The dashboard interface comes alive — UI elements gently float and
shift, glass reflections ripple across panels, accent lighting pulses
through the layout. Smooth cinematic camera drift.
No text, no logos.
```

---

## 6. Image-to-Video — A→B Transition

Со start + end frame. Для light↔dark mode, before/after, workflow steps.

```
The interface smoothly transitions — colors shift, panels rearrange,
elements morph fluidly from the starting layout to the final layout.
Cinematic, smooth, continuous motion.
```

`image_url` = старт, `end_image_url` = финал, `duration: "6"` минимум.

---

## Подстановочные слоты

В каждом шаблоне есть 3–4 переменных:

- `@ImageN is [...]` — что показано на каждом референсе (короткое описание,
  без брендов).
- `[orange] accent lighting` — заменить на цвет бренда.
- `[describe transformation]` — как элемент превращается в стекло.
- В timestamped — содержимое на каждой 2-секундной фазе.

## Когда какой шаблон

| Задача | Шаблон |
|---|---|
| Промо SaaS / desktop app | #1 Floating Desktop |
| Релиз iOS app / iPad-фокус | #2 iPad Reveal |
| Brand identity без UI | #3 Abstract Network или #4 Motion Identity |
| Репо без скриншотов | #4 Motion Identity |
| Один hero-shot оживить | #5 Image-to-Video |
| Light/dark mode reveal | #6 A→B Transition |
