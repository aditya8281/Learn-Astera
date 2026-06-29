# Why OLED Black (#0D0D0D)?

## The Design Decision

Astera's background is not just "dark mode" — it's **OLED black**: `#0D0D0D`, a near-black with zero perceptible color tint. This isn't an aesthetic preference — it's a deliberate technical and ergonomic choice.

## Why Not Pure Black (#000000)?

Pure black on screens creates a harsh contrast with text. Your eyes strain because:
- White text on pure black has **too much** contrast
- Text appears to glow or vibrate (called "halation")
- It looks like a terminal from a 90s movie, not a modern tool

**Halation** is the key problem: when bright white text sits on pure black, the light from the text "bleeds" into the surrounding black, creating a glow effect. It's the same reason headlights are harder to see at night than during the day — the extreme contrast overwhelms your eyes.

## Why Not Dark Gray (#1A1A1A or #222222)?

Most "dark mode" apps use dark gray. The problem:
- On OLED screens, gray pixels still emit light → uses battery
- Looks washed out, not truly immersive
- Gray backgrounds make it harder to distinguish surfaces

Compare these popular dark themes:

| App | Background | Contrast | OLED Efficient |
|-----|-----------|----------|----------------|
| VS Code (Dark+) | #1E1E1E | Low | ❌ Gray emits light |
| Slack (Dark) | #1A1D21 | Low | ❌ Gray emits light |
| GitHub (Dark) | #0D1117 | Medium | ❌ Gray emits light |
| **Astera** | **#0D0D0D** | **High** | **✅ Near-black** |
| WhatsApp (Dark) | #111B21 | Medium | ❌ Gray emits light |

Astera's #0D0D0D is intentionally darker than most dark themes — it's closer to true black while still avoiding pure #000000.

## Why #0D0D0D?

`#0D0D0D` is the sweet spot:

1. **OLED-friendly**: Near-black pixels consume almost no power
2. **High contrast**: Text pops clearly without halation
3. **Surface hierarchy**: Cards and panels at `#141414` and `#1C1C1C` are distinguishable from the background
4. **Professional**: Looks like a developer tool, not a toy

## Surface Hierarchy

Astera creates depth through shade differences, not shadows:

```mermaid
graph TD
    subgraph "Surface Depth Layers"
        BG["#0D0D0D — Background<br/>(the void — where nothing happens)"]
        Surface["#141414 — Surface<br/>(cards, panels — things that contain content)"]
        Elevated["#1C1C1C — Elevated<br/>(hover states, active elements — things you interact with)"]
    end

    BG --> Surface
    Surface --> Elevated

    style BG fill:#0D0D0D,color:#E8E8E8
    style Surface fill:#141414,color:#E8E8E8
    style Elevated fill:#1C1C1C,color:#E8E8E8
```

This creates a clear visual hierarchy:
- **Background** is where nothing happens — the "canvas"
- **Surface** is where content lives — cards, panels, containers
- **Elevated** is what you interact with — hover states, active elements

Each layer is exactly 8 steps darker/lighter than the last (#0D → #14 → #1C), creating a consistent rhythm.

## Color Strategy: Restrained

Astera uses a **restrained** color strategy:

```mermaid
graph TD
    subgraph "Color Distribution"
        Black["90% Black/Gray<br/>(backgrounds, surfaces)"]
        Text["8% Text<br/>(light gray on dark)"]
        Accent["2% Accent<br/>(deep orange #FF6B00)"]
    end

    Black -->|"Foundation"| UI["User Interface"]
    Text -->|"Readability"| UI
    Accent -->|"Meaning"| UI

    style Black fill:#0D0D0D,color:#E8E8E8
    style Text fill:#E8E8E8,color:#0D0D0D
    style Accent fill:#FF6B00,color:#000
```

The accent color is reserved for:
- Primary actions (selected node, active button)
- Status indicators (broken refs)
- Subtle glows (hover effects)

This means when you DO see color, it matters. Every orange pixel carries information.

## Accessibility and Contrast

Good contrast isn't just aesthetic — it's essential for readability:

| Text Color | Background | Contrast Ratio | WCAG Level |
|-----------|-----------|----------------|------------|
| #FFFFFF | #000000 | 21:1 | AAA |
| #E8E8E8 | #0D0D0D | 15.8:1 | AAA |
| #E8E8E8 | #1E1E1E | 13.2:1 | AAA |
| #999999 | #0D0D0D | 7.1:1 | AAA |
| #555555 | #0D0D0D | 3.0:1 | AA (large text) |

**WCAG** (Web Content Accessibility Guidelines) defines contrast ratios:
- **AAA** (7:1+): Excellent — suitable for all text
- **AA** (4.5:1+): Good — minimum for body text
- **Below AA**: Fails accessibility standards

Astera's text colors all meet AAA standards against the #0D0D0D background, ensuring readability for all users.

## The Psychology of OLED Black

Beyond technical benefits, OLED black affects how the tool *feels*:

1. **Immersion** — The boundary between screen and bezel disappears. The code feels like it exists in space, not on a screen.

2. **Focus** — Dark backgrounds reduce visual noise. Your eyes are drawn to the content, not the container.

3. **Professionalism** — OLED black signals "this is a serious tool." It's the same reason high-end audio equipment uses black faceplates.

4. **Reduced eye strain** — In low-light environments (common for developers), dark backgrounds emit less light, reducing fatigue.

## Key Terms

| Term | Meaning |
|------|---------|
| **OLED** | Display technology where each pixel emits its own light (black = pixel off) |
| **Halation** | Text appearing to glow on high-contrast backgrounds |
| **Surface hierarchy** | Using different shades to show depth without shadows |
| **Restrained palette** | Minimal color usage, accent reserved for meaning |
| **WCAG** | Web Content Accessibility Guidelines for contrast and readability |
| **Contrast ratio** | Ratio of luminance between foreground and background |
