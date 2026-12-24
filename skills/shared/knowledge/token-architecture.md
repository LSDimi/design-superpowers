# Token Architecture (L2)

> Loaded by /ds-make Token Architect, /map-design Token Extractor. See `${CLAUDE_PLUGIN_ROOT}/skills/shared/examples/minimal-ds-context.example.md` for a starting-point configuration.

## 3-Tier Model

```
Primitive → Semantic → Component
```

| Tier | Purpose | Example | Mutability |
|------|---------|---------|------------|
| **Primitive** | Raw values; named by value | `color.blue.500 = #3B82F6` | Stable — rarely change |
| **Semantic** | Roles and intent; context-neutral | `color.action.primary = {color.blue.500}` | Change when brand/theme changes |
| **Component** | Specific usage in one component | `button.bg.primary.$root = {color.action.primary}` | Change when component design changes |

**Rule:** Always reference the tier above, never skip. A component token references a semantic token, which references a primitive. Never reference a primitive directly in component code.

## Naming Convention

Patterns by tier (brackets mark optional segments):

| Tier | Pattern | Example |
|------|---------|---------|
| Primitive | `<category>.<family>.<scale>` | `color.blue.500`, `space.inset.md` |
| Semantic | `<category>.<property>.<role>[.<state>]` | `color.bg.primary.hover` |
| Component | `<component>.<property>.<role>[.<state>]` | `button.bg.primary.hover` |

| Segment | Examples |
|---------|----------|
| `category` | `color`, `space`, `size`, `radius`, `shadow`, `font`, `duration` |
| `family` | `blue`, `gray`, `inset` |
| `component` | `button`, `input` |
| `property` | `bg`, `text`, `border`, `icon`, `outline`, `action` |
| `role` | `primary`, `secondary`, `danger`, `success`, `neutral`, `surface` |
| `state` | `default`, `hover`, `active`, `disabled`, `focus` |
| `scale` | `sm`, `md`, `lg`; or `100`–`900` for primitives |

**Examples:**
- `color.bg.primary.$root` → semantic base value (`color.bg.primary` is a group)
- `color.bg.primary.hover` → semantic with state
- `color.blue.500` → primitive (value-named)
- `space.inset.md` → spacing primitive
- `button.bg.primary.hover` → component token (its base value is `button.bg.primary.$root`)

A name is either a token or a group, never both. When a token has variants, make it a group and put the base value in `$root`. Token and group names cannot contain `.`, `{` or `}`, and cannot start with `$` (the reserved `$root` is the exception used here).

## Collection Structure

Organize tokens into collections by category:

| Collection | Contains |
|------------|---------|
| `color` | All primitive color scales + semantic color roles |
| `space` | Spacing scale (base 4px or 8px), inset/stack/inline variants |
| `size` | Width/height sizing scale, icon sizes |
| `typography` | Font families, sizes, weights, line heights, letter spacing |
| `radius` | Border radius scale (none, sm, md, lg, full) |
| `shadow` | Elevation levels (0–5) with shadow values |
| `duration` | Animation timing tokens (micro, small, medium, large) |
| `easing` | Named easing curves (ease-in, ease-out) as `cubicBezier`; spring is not a `cubicBezier` and has no DTCG type, so keep its parameters in `$extensions`, or label a curve as an approximation |

## Dark Mode Strategy

- **Primitive tokens are stable** — same raw values exist in both modes.
- **Semantic tokens swap** — `color.bg.surface` maps to `gray.50` in light and `gray.900` in dark.
- **Never** create separate "dark" primitive scales. Invert lightness within the same scale.
- **Implementation:** Use a `mode` collection in Figma (or CSS `prefers-color-scheme`) — swap the semantic token → value mappings, not the primitives.

## Extraction Heuristics

When looking at a design, identify what should become a token:

1. **Recurring values:** Same hex color used 3+ times → semantic token candidate
2. **Role-carrying values:** A color that always means "error" → semantic token, not primitive direct use
3. **Magic numbers:** A spacing value like `12px` not in the scale → extract to `space.inset.sm` or similar
4. **State pairs:** If you see `bg` change on hover → both states are tokens, not ad-hoc overrides
5. **Responsive values:** Size/spacing that changes at breakpoints → parameterize as scale tokens

## Storage & Sync Formats

Once an architecture is finalized, tokens need a canonical serialization so design (Figma) and code stay in sync. Recommend a format explicitly — don't leave it implicit.

| Format | What it is | Use when |
|--------|-----------|----------|
| **W3C Design Tokens (DTCG)** — `$value`/`$type` JSON | Stable since version 2025.10 (the first stable version); tool-neutral | Default recommendation for a new DS that wants longevity and portability |
| **Tokens Studio** JSON | Figma-plugin format; supports aliases, themes, math | You author/sync tokens **inside Figma** and push to code — closest to the Figma-variables mental model |
| **Style Dictionary** | Amazon's build system; consumes DTCG/JSON, emits per-platform (CSS vars, iOS, Android, JS) | You need multi-platform code outputs from one source |
| **Figma variables (native)** | Variables + modes in the file | The Figma file is source of truth; export via the adapter (`export_tokens`) |

**Sync direction:** name the source of truth (usually Figma variables **or** a tokens repo — not both authoring independently). Downstream consumers derive from it. If both sides author, you need a reconciliation/drift workflow (see `/map-design` Reconcile mode). Primitive colours are DTCG colour objects (with an optional `hex` fallback); semantic tokens should serialize as **aliases/references** (`{color.brand.500}`), not resolved values, so a rename propagates.

DTCG value shapes (colour, dimension, alias):

```json
{
  "color": {
    "blue": {
      "500": { "$type": "color", "$value": { "colorSpace": "srgb", "components": [0.231, 0.51, 0.965], "hex": "#3b82f6" } }
    },
    "action": {
      "primary": { "$type": "color", "$value": "{color.blue.500}" }
    }
  },
  "space": {
    "inset": {
      "md": { "$type": "dimension", "$value": { "value": 12, "unit": "px" } }
    }
  }
}
```

## Anti-Patterns

| Anti-Pattern | Problem | Fix |
|-------------|---------|-----|
| Primitive in component code | Bypasses semantic layer; breaks theme switching | Always go Primitive → Semantic → Component |
| Hardcoded hex in component | `background: #3B82F6` — no token | Extract to semantic token |
| Duplicate semantic roles | `action-blue` and `primary-blue` for same intent | Consolidate under one semantic name |
| Magic numbers | `padding: 13px` not in spacing scale | Round to nearest scale step |
| Over-granular component tokens | One token per component property | Only create component tokens where the semantic default is wrong for that component |
| Under-granular primitives | Jumping from `blue.100` to `blue.900` | 11-step scale: 50, 100, 200, 300, 400, 500, 600, 700, 800, 900, 950 |
