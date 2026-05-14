# GPT Image 2 — Style Atoms

«Атомы» — сменные части, из которых собирается стиль. Принцип взят из
awesome-gpt-image-2: каждый атом — отдельный контроллер.

## Subject atoms (что в кадре)

- Hero product
- Single character with clear pose
- Two-character interaction (composition matters)
- Crowd / ensemble (specify focal point)
- Architectural element (facade / interior corner / detail)
- Abstract motif (logo mark / pattern / sigil)
- Diagram subject (system / process / network)

## Composition atoms

- Centered, single-point perspective
- Rule of thirds with subject in right third
- Symmetric two-point perspective (Kubrick corridor)
- Diagonal zero-gravity (suspended elements)
- 3×3 grid / 4×3 small multiples
- Top-down flat lay
- Worm's eye / heroic low angle
- Bird's eye / map-style

## Lighting atoms

- Hard noon sun, sharp shadows
- Golden hour, long warm shadows, lens flare
- Blue hour, residual streetlight glow
- Overcast soft daylight, no shadows
- Single key (Rembrandt triangle)
- Split lighting (half face shadow)
- Backlight rim only (silhouette)
- Three-point studio (key/fill/rim)
- Practical-only (lamps in scene, no studio)
- Hard top-light, interrogation feel
- Volumetric haze with god rays
- Single bare bulb, swinging shadows

## Material atoms

- Brushed aluminium / anodized
- Frosted / clear glass
- Polished marble / matte stone
- Kraft paper / handmade paper texture
- Cream cardstock with deboss
- Worn leather / patina brass
- Wet asphalt / rain-beaded surface
- Velvet / satin / silk fabric
- Concrete / exposed rebar
- Hand-drawn ink, brush, halftone
- Risograph print, two-color overprint

## Palette atoms

- Muted celadon + ink black + cream
- Magenta + cyan duotone (cyberpunk)
- Pantone 7547 navy + cream + accent gold
- Warm sepia, single tone
- Desaturated teal + crushed blacks
- High-key pastel (mint / peach / lilac)
- Mono red on white
- Terracotta + olive + cream (mediterranean)

## Typography atoms

- Swiss editorial (Helvetica/Inter, 12-col grid)
- Editorial serif (Caslon, Didot)
- Brutalist mono (IBM Plex Mono, raw)
- Bold display sans (Druk, Compacta)
- Hand-lettered brush
- Cyrillic display (PT Root style)
- Chinese sans (Noto Sans CJK)
- Vintage condensed (early 20th century poster)

## Camera/lens atoms

- Hasselblad H6D, 80mm, f/2.8 — fashion editorial
- Sony A7 IV, 35mm, f/4 — reportage
- Fujifilm GFX 100, macro 120mm, f/8 — product
- Polaroid SX-70 — 70s nostalgia
- Vintage Super 8 — grain + jitter
- Drone DJI Mavic 3, 24mm — aerial
- iPhone 15 Pro, ultrawide — casual

## Render-flag atoms (для JSON-config)

- `8K_UHD`
- `sharp_foreground`
- `micro_texture`
- `editorial_finish`
- `no_CGI_tell`
- `production_grade_mockup`
- `publication_grade_labels`
- `print_ready`

## Negation atoms (часто-нужные)

- `no fake brand logos`
- `no garbled characters / glyphs`
- `no extra fingers / disfigured hands`
- `no Latin letterforms in Cyrillic blocks`
- `no cheap e-commerce banner aesthetic`
- `no plastic CGI tell`
- `no stock photo aesthetic`
- `no anime tropes` (если нужно отрезать)
- `no excessive realism / gore` (для educational)

## Сборка из атомов

Один промпт = по 1 атому из каждой категории, плюс канва и текст:

```
Subject:      Hero ceramic carafe, single object
Composition:  Diagonal zero-gravity, suspended ice cubes around it
Lighting:     Single directional softbox, glossy highlight on rim
Material:     Matte ceramic, condensation droplets, kraft paper label
Palette:      Warm sepia + cream + brass accent
Typography:   Editorial serif, all caps display
Camera:       Hasselblad H6D, 80mm, f/2.8
Render flags: 8K_UHD, sharp_foreground, editorial_finish
Negation:     No fake brand logos, no plastic CGI tell
Canvas:       2:3 vertical, 1024×1536
Text:         "Cold Brew Reserve" / "Lot 04" / "Spring Drop"
```

→ Превращай в 6-блоковую схему из `SKILL.md` или JSON-config из `craft.md`.
