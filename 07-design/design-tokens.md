# Design Tokens Explained

## What Are Design Tokens?

Design tokens are the **building blocks** of a visual design system. Instead of writing colors, sizes, and fonts directly in code, you define them as named values and reference them everywhere.

Think of tokens like variables for design. Just as you'd name a function `calculateTotal()` instead of writing `x + y + z` everywhere, you name a color `--color-primary` instead of writing `#FF6B00` everywhere.

Without tokens:
```css
.button { background-color: #FF6B00; font-size: 14px; border-radius: 6px; }
.card { background-color: #FF6B00; font-size: 14px; border-radius: 6px; }
```

With tokens:
```css
:root {
    --color-primary: #FF6B00;
    --font-size-sm: 14px;
    --radius-md: 6px;
}
.button { background-color: var(--color-primary); }
.card { background-color: var(--color-primary); }
```

The difference is clear: if you want to change the primary color, you change it in **one place** instead of hunting through every file.

## The Token Hierarchy

Tokens are organized in layers, from primitive to semantic to component-level:

```mermaid
graph TD
    subgraph "Primitive Tokens (raw values)"
        P1["#0D0D0D"]
        P2["#141414"]
        P3["#FF6B00"]
        P4["14px"]
        P5["6px"]
    end

    subgraph "Semantic Tokens (meaning)"
        S1["--bg-primary"]
        S2["--bg-surface"]
        S3["--accent-primary"]
        S4["--font-size-sm"]
        S5["--radius-md"]
    end

    subgraph "Component Tokens (usage)"
        C1["--button-bg"]
        C2["--card-bg"]
        C3["--sidebar-bg"]
        C4["--button-font-size"]
        C5["--card-radius"]
    end

    P1 --> S1
    P2 --> S2
    P3 --> S3
    P4 --> S4
    P5 --> S5

    S1 --> C1
    S1 --> C2
    S1 --> C3
    S4 --> C4
    S5 --> C5

    style P1 fill:#0D0D0D,color:#E8E8E8
    style P2 fill:#141414,color:#E8E8E8
    style P3 fill:#FF6B00,color:#000
```

**Primitive tokens** are raw values — `#0D0D0D`, `14px`, `6px`. They have no meaning, just numbers.

**Semantic tokens** give those values meaning — `--bg-primary` tells you *what the color is for*, not *what color it is*. This is the most important layer.

**Component tokens** tie semantic tokens to specific components — `--button-bg` tells you *which component uses this value*.

## How Tokens Propagate

Tokens flow from design decisions through the entire stack:

```mermaid
flowchart LR
    Design["Design decisions<br/>(Figma, docs)"]
    CSS["CSS Variables<br/>(design-tokens.css)"]
    React["React Components<br/>(var(--token))"]
    Canvas["Canvas 2D<br/>(read CSS vars)"]
    User["User sees consistent UI"]

    Design -->|"define tokens"| CSS
    CSS -->|"import & use"| React
    CSS -->|"read values"| Canvas
    React -->|"render"| User
    Canvas -->|"draw"| User

    style Design fill:#FF6B00,color:#000
    style User fill:#00E5CC,color:#000
```

When you change a token value in CSS, every component that references it automatically updates. This is the power of the system: **one change propagates everywhere**.

## Astera's Token System

### Color Tokens

```
Background:
  --bg-primary:    #0D0D0D  (OLED black — main background)
  --bg-surface:    #141414  (slightly lighter — cards, panels)
  --bg-elevated:   #1C1C1C  (hover states, active elements)

Text:
  --text-primary:  #E8E8E8  (main body text)
  --text-secondary:#999999  (labels, secondary info)
  --text-muted:    #555555  (disabled, placeholder)

Accent:
  --accent-primary:#FF6B00  (deep orange — primary actions, selection)
  --accent-glow:   #FF6B0033 (translucent orange — glows, highlights)

Edge:
  --edge-color:    #00E5CC  (electric cyan — graph edges)

Status:
  --status-error:  #FF4444  (errors, broken refs)
  --status-warning:#FFAA00  (warnings, dead imports)
  --status-success:#44DD44  (success, healthy)
```

### Spacing Tokens

Based on a 4px grid — every spacing value is a multiple of 4:

```
--space-1:   4px
--space-2:   8px
--space-3:  12px
--space-4:  16px
--space-5:  20px
--space-6:  24px
--space-8:  32px
--space-10: 40px
--space-12: 48px
```

Why a 4px grid? It divides evenly into most screen sizes, creates consistent vertical rhythm, and prevents "almost aligned" spacing that looks sloppy.

### Typography Tokens

```
--font-family:     'Inter', -apple-system, sans-serif
--font-mono:       'JetBrains Mono', 'Fira Code', monospace

--font-size-xs:    11px
--font-size-sm:    12px
--font-size-base:  13px
--font-size-md:    14px
--font-size-lg:    16px
--font-size-xl:    20px
--font-size-2xl:   24px

--font-weight-normal: 400
--font-weight-medium: 500
--font-weight-bold:   700

--line-height-tight:  1.25
--line-height-normal: 1.5
--line-height-loose:  1.75
```

### Radius Tokens

```
--radius-sm:   4px
--radius-md:   6px
--radius-lg:   8px
--radius-xl:  12px
--radius-full: 9999px (pill shape)
```

### Shadow Tokens

```
--shadow-sm:   0 1px 2px rgba(0,0,0,0.3)
--shadow-md:   0 4px 8px rgba(0,0,0,0.4)
--shadow-lg:   0 8px 24px rgba(0,0,0,0.5)
--shadow-glow: 0 0 12px var(--accent-glow)
```

### Z-Index Scale

```
--z-base:     0
--z-dropdown: 10
--z-sticky:   20
--z-overlay:  30
--z-modal:    40
--z-toast:    50
--z-tooltip:  60
```

## Token Usage Examples

### Changing a Color System-Wide

Want to change the primary color from orange to blue? One line:

```css
:root {
    --accent-primary: #0088FF; /* was #FF6B00 */
}
```

Every component that uses `var(--accent-primary)` automatically updates. No need to find-and-replace across 50 files.

### Dark Mode Adaptation

Design tokens make dark mode trivial — just swap the primitive values:

```css
/* Light mode (if you ever add it) */
:root {
    --bg-primary: #FFFFFF;
    --bg-surface: #F5F5F5;
    --text-primary: #1A1A1A;
    --text-secondary: #666666;
}

/* Dark mode (current) */
:root {
    --bg-primary: #0D0D0D;
    --bg-surface: #141414;
    --text-primary: #E8E8E8;
    --text-secondary: #999999;
}
```

The components don't change at all — they reference `var(--bg-primary)`, and the CSS variable system handles the rest.

### Responsive Spacing

```css
/* Mobile */
:root {
    --space-4: 12px; /* tighter spacing on small screens */
}

/* Desktop */
@media (min-width: 768px) {
    :root {
        --space-4: 16px; /* standard spacing */
    }
}
```

## Why Tokens Matter

1. **Consistency** — change a color in one place, it updates everywhere
2. **Themeability** — swap tokens for different themes (dark/light, OLED-optimized)
3. **Maintainability** — designers and developers use the same vocabulary
4. **Performance** — CSS variables are resolved at render time, not compile time
5. **Scalability** — new components automatically inherit the design system
6. **Collaboration** — tokens create a shared language between design and code

## Key Terms

| Term | Meaning |
|------|---------|
| **Design tokens** | Named values for visual properties |
| **CSS variables** | `--name: value` in CSS `:root` |
| **Primitive token** | Raw value with no semantic meaning (#0D0D0D) |
| **Semantic token** | Value with meaning (--bg-primary) |
| **Component token** | Value tied to a specific component (--button-bg) |
| **Spacing scale** | Systematic set of spacing values |
| **Typography scale** | Systematic set of font sizes |
| **Z-index** | Layering order for overlapping elements |
| **Themeability** | Ability to swap entire visual themes via tokens |
