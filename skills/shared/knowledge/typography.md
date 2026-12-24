# Typography (L2)

> Loaded by /creative Typography Director, /map-design Token Extractor. Covers type scale generation, font pairing, readability, hierarchy, and responsive type.

## Type Scale Generation

A type scale uses a modular ratio — each step is the previous multiplied by the ratio. Pick the ratio based on density need.

| Ratio | Name | Best for | Steps in rem (px at 16px root) |
|-------|------|----------|----------------------|
| **1.125** | Major Second | Dense UIs, data tables, compact dashboards | 0.6875 (11), 0.75 (12), 0.875 (14), 1 (16), 1.125 (18), 1.25 (20), 1.4375 (23), 1.625 (26) |
| **1.2** | Minor Third | General product UI | 0.6875 (11), 0.8125 (13), 1 (16), 1.1875 (19), 1.4375 (23), 1.75 (28), 2.0625 (33) |
| **1.25** | Major Third | Marketing, editorial-leaning product | 0.625 (10), 0.8125 (13), 1 (16), 1.25 (20), 1.5625 (25), 1.9375 (31), 2.4375 (39) |
| **1.333** | Perfect Fourth | Landing pages, editorial, high visual hierarchy | 0.5625 (9), 0.75 (12), 1 (16), 1.3125 (21), 1.75 (28), 2.3125 (37), 3.125 (50) |

**Scale roles — map to semantic names, not pixel sizes:**

| Role | Typical size (1.25 ratio; px at 16px root) | Usage |
|------|--------------------------------------|-------|
| `text-xs` | 0.625rem (10px) | Labels, captions, metadata |
| `text-sm` | 0.8125rem (13px) | Secondary body, helper text |
| `text-base` | 1rem (16px) | Primary body copy |
| `text-lg` | 1.25rem (20px) | Large body, card intros |
| `text-xl` | 1.5625rem (25px) | Section headings (h3) |
| `text-2xl` | 1.9375rem (31px) | Page headings (h2) |
| `text-3xl` | 2.4375rem (39px) | Display headings (h1) |

Never expose pixel values in components. Reference semantic tokens only.

## Font Pairing

**Pairing principles:**
- Maximum 2 typefaces in product UI (display + body). A third face is decorative-only and rare.
- Contrast on axis: pair a geometric sans with a humanist sans, or a serif with a sans — not two similar styles.
- Variable fonts preferred: single file, weight + optical size axes reduce load and tokens.

| Pairing type | Display | Body | Character |
|-------------|---------|------|-----------|
| Technical / precise | Geist, Inter | Inter, DM Sans | Developer tools, B2B |
| Editorial / warm | Playfair Display | Source Serif 4 | Content, publishing |
| Brand-forward | Custom / display face | System sans | Consumer, marketing |
| Neutral / system | System UI | System UI | Performance-first, utility |

**Fallback stacks:**
```
Sans: Inter, "Helvetica Neue", Arial, sans-serif
Serif: "Georgia", "Times New Roman", serif
Mono: "JetBrains Mono", "Fira Code", Consolas, monospace
System: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif
```

## Readability

**Line length:** 45–75 characters per line for body text. Wider than 75ch causes eye fatigue tracking line starts. Narrower than 45ch causes choppy reading rhythm.
- Apply via `max-width: 65ch` on prose containers.
- Tables, forms, and data views are exempt — measure based on content.

**Line height:**
| Context | Line height | Reason |
|---------|------------|--------|
| Body text (14–18px) | 1.5–1.6 | Reading comfort, adequate leading |
| Small text (<14px) | 1.4–1.5 | Tighter at small sizes avoids gaps |
| Headings (≥24px) | 1.1–1.3 | Large type needs less leading |
| Display (≥40px) | 1.0–1.1 | Tightest — decorative, not read in paragraphs |

**Letter spacing:**
- Body: 0 to +0.01em (default tracking is usually correct)
- All-caps labels: +0.05em to +0.1em — all-caps text requires loose tracking to read
- Display headings: -0.01em to -0.02em for geometric/display faces

## Hierarchy

Three levers — use all three, not just size:

| Lever | Strong | Weak | Note |
|-------|--------|------|------|
| **Size** | 2–3 clear tiers visible at a glance | One size for everything | Use scale roles, not arbitrary px |
| **Weight** | Bold (600–700) vs. regular (400) for contrast | Medium (500) everywhere | Avoid weights 100–300 for UI text |
| **Color** | High-contrast primary, mid-contrast secondary, low-contrast tertiary | Same color for all text | Map to semantic tokens: `text-primary`, `text-secondary`, `text-tertiary` |

Rule: **never use size alone to establish hierarchy.** A large, low-weight, low-contrast heading will not read as heading. Combine at least two levers.

**Lead with weight + color, not size.** Most UI text can stay one comfortable size while weight and color do the hierarchy work — this reads more refined than a ladder of sizes. De-emphasize secondary content (softer color) rather than bolding everything primary. Don't let the HTML tag level dictate visual weight — an `<h3>` used as sidebar metadata should look like metadata. When aligning text of mixed sizes on one line, align by **baseline**, not center or top. Prefer a hand-picked scale over a purely mathematical ratio (math ratios generate steps you never use).

## Responsive Type

**Fluid type with `clamp()`:**

```css
/* Syntax: clamp(min, preferred, max) */
font-size: clamp(1rem, 0.9rem + 0.5vw, 1.25rem);
```

- `min`: smallest readable size at narrowest viewport
- `preferred`: scales linearly with viewport width
- `max`: caps growth at wide viewports

**Breakpoint-based approach (simpler):**

```css
/* Mobile first */
font-size: var(--text-base);        /* 16px */
@media (min-width: 768px) {
  font-size: var(--text-lg);        /* 20px */
}
```

Use `clamp()` for display headings where smooth scaling matters most. Use breakpoints for body/UI text where precise control is needed.

## Anti-Patterns

| Anti-pattern | Problem | Fix |
|-------------|---------|-----|
| **More than 7 type sizes** | Hierarchy becomes noise; no clear tiers | Audit and merge — group similar sizes into one role |
| **Weights below 400 in UI** | Thin strokes fail contrast at small sizes; inaccessible | Min weight 400 for all functional text; 500+ preferred for small labels |
| **Decorative fonts for body copy** | Legibility fails at paragraph length; not accessible | Decorative faces for 1–3 word display only; body always uses readable face |
| **Pixel-locked type** | Ignores user browser font size preferences | Use `rem` units based on 16px root; never `px` for font-size |
| **Missing fallback stack** | Flash of unstyled text; broken layout before font loads | Always declare 3-level fallback: custom → generic → system |
| **All-caps body text** | Slows reading; fails readability | Reserve all-caps for labels ≤3 words and UI chrome only |
