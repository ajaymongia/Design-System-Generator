---
name: design-system-generator
description: "Generate a complete Figma Variables design system using the Brand → Alias → Mapped → Responsive architecture: raw color/size/spacing/radius/type primitives (Brand), role-based tokens with swappable brand-theme modes (Alias), a Light/Dark semantic layer covering Surface/Text/Icon/Border (Mapped), and a breakpoint-aware layer for spacing and type scale across Desktop/Tablet/Phone (Responsive) — plus local Text Styles, Elevation Effect Styles, and a documentation page (6 labeled frames: Brand, Alias, Mapped, Radius, Spacing, Typography, each with a Created by/date/Company header). Use whenever the user wants a design system, design tokens, a color scale, typography styles, elevation/shadows, a token style guide, or a multi-brand/multi-theme token library built in Figma from a primary color, an optional secondary color, and a font name. Fully self-contained — no external references or scripts required."
---

# Design System Generator

This mirrors a proven 4-collection Figma Variables setup — **Brand → Alias → Mapped → Responsive** — rather than a generic Primitive/Semantic split. The distinguishing idea: raw color scales are named by hue, not by role (`Purple`, not `Primary`), and the role assignment (`Primary`, `Secondary`, `Success`...) lives in its own collection with its own modes — which means the whole file can switch brand identity by flipping one mode, the same way it switches light/dark by flipping another.

Everything needed is in this single file — no external references or scripts to load.

---

## Step 0 — Collect only what's required

1. **Primary Brand Color(s)** (required) — one hex value, or several if the product needs more than one swappable brand identity (e.g. a white-label product, or a seasonal/secondary brand). Each distinct primary color becomes its own **theme mode** in the Alias collection.
2. **Secondary Brand Color** (optional) — a hex value. Applies the same way across every theme mode (it doesn't swap per-theme unless the user says otherwise).
3. **Font Family Name** (required).

Check the conversation and the Figma file first — don't ask again for what's already given. Don't ask about breakpoint widths, scale steps, or hue choices for success/error/warning — those are decided below. Only ask about breakpoints if the product's real breakpoints are known to differ from the defaults (1440 / 1024 / 393).

Also check what's already in the file before building — an empty file gets the full build below; an existing file's variables/conventions should be matched or reconciled first, never duplicated.

---

## The four collections, and how they connect

| Collection | Holds | Modes |
|---|---|---|
| **Brand** | Raw color scales (named by hue), `Size` (type scale), `Spacing`, `Radius`, and `Type` (font/weight primitives) | 1 (Value) |
| **Alias** | Role-based tokens (Primary/Secondary/Success/Error/Warning/Neutral) | 1 per brand theme (e.g. `Purple Theme`, `Blue Theme`) |
| **Mapped** | UI-facing semantic tokens (Surface/Text/Icon/Border) | `Light`, `Dark` |
| **Responsive** | Breakpoint-aware spacing and type scale | `Desktop`, `Tablet`, `Phone` |

Inheritance is strict and one-directional: **Mapped aliases Alias, Alias aliases Brand.** Never let a Mapped token point straight at a Brand color, and never hardcode a raw value in Alias or Mapped where an alias belongs — that's what breaks the "swap one mode, whole file updates" property that makes this worth building.

---

## Collection 1 — Brand (raw primitives, single mode)

### Color groups

One 11-step scale per raw hue actually needed — named after the hue itself, not its role:

| Group | Source | Steps |
|---|---|---|
| `{Primary hue name}` (e.g. `Purple`) | each given Primary color | 50, 100, 200, 300, 400, 500, 600, 700, 800, 900, 950 |
| `{Secondary hue name}` (e.g. `Pink`) | given Secondary color, if any | same 11 steps |
| `Green` | Success — conventional unless the file already defines one | same 11 steps |
| `Red` | Error — conventional unless the file already defines one | same 11 steps |
| `Yellow` | Warning — conventional unless the file already defines one | same 11 steps |
| `Grey` | Neutral | same 11 steps **+ `White` + `Black`** (13 total) |

Name each group after the actual hue (`Purple`, `Blue`, `Pink`...), never `Primary`/`Secondary` — that naming belongs to the Alias layer, one step up. If two theme colors happen to land in the same hue family, don't create duplicate scales — reuse the one that already exists.

**Generating an 11-step scale from one hex:**

1. Convert the input hex to HSL.
2. Anchor step by input lightness (L):

   | Input lightness | Anchor step |
   |---|---|
   | L ≥ 65% | 400 |
   | 45% ≤ L < 65% | 500 |
   | 30% ≤ L < 45% | 600 |
   | L < 30% | 700 |

3. Place the input hex **exactly** at that anchor step.
4. Interpolate the rest against this target lightness curve, offset by how far the anchor's real lightness differs from the curve's value at that step:

   | Step | Target L% |
   |---|---|
   | 50 | 94 |
   | 100 | 88 |
   | 200 | 78 |
   | 300 | 66 |
   | 400 | 54 |
   | 500 | 45 |
   | 600 | 38 |
   | 700 | 31 |
   | 800 | 24 |
   | 900 | 17 |
   | 950 | 11 |

5. Slightly desaturate at the extremes (×0.75 at 100, ×0.9 at 900+) so the ramp doesn't look neon at 100 or muddy at 950.

Reference implementation (pure JS, no dependencies):

```javascript
const STEPS = [50, 100, 200, 300, 400, 500, 600, 700, 800, 900, 950];
const ANCHOR_RULES = [
  { minL: 65, step: 400 }, { minL: 45, step: 500 },
  { minL: 30, step: 600 }, { minL: 0, step: 700 },
];
const LIGHTNESS_CURVE = {
  50: 94, 100: 88, 200: 78, 300: 66, 400: 54,
  500: 45, 600: 38, 700: 31, 800: 24, 900: 17, 950: 11,
};

function hexToRgb(hex) {
  const clean = hex.replace('#', '');
  const bigint = parseInt(clean.length === 3
    ? clean.split('').map((c) => c + c).join('') : clean, 16);
  return { r: ((bigint >> 16) & 255) / 255, g: ((bigint >> 8) & 255) / 255, b: (bigint & 255) / 255 };
}
function rgbToHsl({ r, g, b }) {
  const max = Math.max(r, g, b), min = Math.min(r, g, b);
  let h, s, l = (max + min) / 2;
  if (max === min) { h = s = 0; }
  else {
    const d = max - min;
    s = l > 0.5 ? d / (2 - max - min) : d / (max + min);
    switch (max) {
      case r: h = (g - b) / d + (g < b ? 6 : 0); break;
      case g: h = (b - r) / d + 2; break;
      case b: h = (r - g) / d + 4; break;
    }
    h /= 6;
  }
  return { h: h * 360, s: s * 100, l: l * 100 };
}
function hslToRgb({ h, s, l }) {
  h /= 360; s /= 100; l /= 100;
  if (s === 0) return { r: l, g: l, b: l };
  const hue2rgb = (p, q, t) => {
    if (t < 0) t += 1; if (t > 1) t -= 1;
    if (t < 1 / 6) return p + (q - p) * 6 * t;
    if (t < 1 / 2) return q;
    if (t < 2 / 3) return p + (q - p) * (2 / 3 - t) * 6;
    return p;
  };
  const q = l < 0.5 ? l * (1 + s) : l + s - l * s;
  const p = 2 * l - q;
  return { r: hue2rgb(p, q, h + 1 / 3), g: hue2rgb(p, q, h), b: hue2rgb(p, q, h - 1 / 3) };
}
function saturationFor(step, baseS) {
  if (step <= 100) return baseS * 0.75;
  if (step >= 900) return baseS * 0.9;
  return baseS;
}
function generateColorScale(hex) {
  const rgb = hexToRgb(hex);
  const hsl = rgbToHsl(rgb);
  let anchorStep = 700;
  for (const rule of ANCHOR_RULES) { if (hsl.l >= rule.minL) { anchorStep = rule.step; break; } }
  const lightnessOffset = hsl.l - LIGHTNESS_CURVE[anchorStep];
  const scale = {};
  for (const step of STEPS) {
    if (step === anchorStep) { scale[step] = rgb; continue; }
    const targetL = Math.min(98, Math.max(2, LIGHTNESS_CURVE[step] + lightnessOffset * 0.15));
    scale[step] = hslToRgb({ h: hsl.h, s: saturationFor(step, hsl.s), l: targetL });
  }
  return { scale, anchorStep }; // add White:{r:1,g:1,b:1} / Black:{r:0,g:0,b:0} yourself for the Grey group
}
```

For Neutral, run the given (or default brand-tinted) grey through the same algorithm, then add flat `White` (#FFFFFF) and `Black` (#000000) tokens to complete the 13.

Default hues when Success/Error/Warning/Neutral aren't already defined elsewhere in the file: Green ≈ 142°/45% sat, Red ≈ 4°/72% sat, Yellow ≈ 38°/92% sat, Grey = same hue as Primary at 4–8% saturation (a brand-tinted gray).

### Size group (24 steps, px)

One flat scale, reserved for the Typography Text Styles below (layout spacing now has its own `Spacing` group, right after this one) — expanded here to include the finer steps small/medium text sizes need, plus a couple of odd line-height values a real type scale ends up wanting:

```
size-2   size-4   size-8   size-10  size-12  size-14  size-16  size-18
size-20  size-24  size-28  size-32  size-36  size-40  size-48  size-56
size-64  size-68  size-72  size-76  size-80  size-88  size-96  size-128
```

If a later size falls between two existing steps, add the step here — never as a one-off number wherever it's needed.

### Spacing group (34 steps, px)

A dedicated layout-spacing scale, separate from `Size` (which is reserved for typography) — a clean 4px grid from 0 to 128, plus one exception (`10`) for the odd in-between gap real UIs end up needing:

```
spacing-0   spacing-4   spacing-8   spacing-10  spacing-12  spacing-16
spacing-20  spacing-24  spacing-28  spacing-32  spacing-36  spacing-40
spacing-44  spacing-48  spacing-52  spacing-56  spacing-60  spacing-64
spacing-68  spacing-72  spacing-76  spacing-80  spacing-84  spacing-88
spacing-92  spacing-96  spacing-100 spacing-104 spacing-108 spacing-112
spacing-116 spacing-120 spacing-124 spacing-128
```

This is what `Responsive/Jumper` aliases (not `Size` — see Collection 4) and what any component's internal padding/gap should alias too.

### Radius group (34 steps, px)

Same shape as Spacing — 4px grid from 0 to 128, plus the `10` exception — kept as its own group because corner radius and layout spacing are different decisions that happen to share a scale, not the same decision:

```
radius-0   radius-4   radius-8   radius-10  radius-12  radius-16
radius-20  radius-24  radius-28  radius-32  radius-36  radius-40
radius-44  radius-48  radius-52  radius-56  radius-60  radius-64
radius-68  radius-72  radius-76  radius-80  radius-84  radius-88
radius-92  radius-96  radius-100 radius-104 radius-108 radius-112
radius-116 radius-120 radius-124 radius-128
```

Most components will only ever reach for the low end of this (`radius-4` through `radius-16` cover the vast majority of buttons/cards/inputs) — the scale runs the full range for the rare fully-rounded/pill case, not because every component needs a 128px option.

### Type group

- `Font/Primary` = the given font name. Add `Font/Secondary` only if the product needs a companion face — e.g. the primary is a display/headline font (like a Black-weight-only face) and body copy needs a separate, more legible family. Don't add one speculatively.

**Check the font's real available weights before creating any Weight token.** Don't assume a fixed set (like "every font has Regular/Medium/Semibold/Bold") — query the actual font family (in Figma, `figma.listAvailableFontsAsync()` filtered to `Font/Primary`'s family) and see exactly which styles it ships. A display face might only have `Black`; a full workhorse family might ship all nine.

Create one `Brand/Type/Weight/*` token **only** for each weight the font actually has, named from the standard scale:

| Token | Numeric weight |
|---|---|
| Weight/Thin | 100 |
| Weight/ExtraLight | 200 |
| Weight/Light | 300 |
| Weight/Regular | 400 |
| Weight/Medium | 500 |
| Weight/Semibold | 600 |
| Weight/Bold | 700 |
| Weight/ExtraBold | 800 |
| Weight/Black | 900 |

The Typography Text Styles need `Regular`, `Medium`, `Semibold`, and `Bold` at minimum (Title uses Regular/Medium/Bold, Label uses all four, Body/Caption use a subset — see below). **If the font is missing one of those**, don't fabricate it or silently substitute a system font — pick the nearest numeric weight the font actually has (e.g. needs `Semibold`/600 but the font only ships `Regular`/400 and `Bold`/700 → fall back to `Bold`) and record the substitution wherever that Weight token is documented, so it's traceable rather than silently wrong.

---

## Collection 2 — Alias (role mapping, one mode per brand theme)

Groups: `Primary` (11), `Secondary` (11), `Success` (11), `Error` (11), `Warning` (11), `Neutral` (13).

Modes: one per given Primary color, named `{Hue} Theme` (e.g. `Purple Theme`). If only one Primary color was given, still name its mode after the hue rather than `Default` — that keeps the file ready to add a second brand theme later without restructuring anything, which is the whole point of separating this layer from Brand.

| Alias token | Aliases | Varies per theme mode? |
|---|---|---|
| `Primary/{step}` | `Brand/Color/{ThemeHue}/{step}` | **Yes** — this is the one thing that actually changes between modes |
| `Secondary/{step}` | `Brand/Color/{SecondaryHue}/{step}` | No — fixed across all modes |
| `Success/{step}` | `Brand/Color/Green/{step}` | No |
| `Error/{step}` | `Brand/Color/Red/{step}` | No |
| `Warning/{step}` | `Brand/Color/Yellow/{step}` | No |
| `Neutral/{step or White/Black}` | `Brand/Color/Grey/{step or White/Black}` | No |

---

## Collection 3 — Mapped (semantic UI layer, Light/Dark modes)

Every token here aliases an Alias token — never Brand directly. Four groups, 10 tokens each = 40 total.

**Surface**

| Token | Light | Dark |
|---|---|---|
| page | Neutral/White | Neutral/950 |
| primary | Neutral/50 | Neutral/900 |
| secondary | Neutral/100 | Neutral/800 |
| action | Primary/500 | Primary/500 |
| action-hover | Primary/700 | Primary/700 |
| action-hover-light | Primary/50 | Primary/950 |
| disabled | Neutral/300 | Neutral/300 |
| success | Success/50 | Success/800 |
| error | Error/50 | Error/800 |
| warning | Warning/50 | Warning/800 |

**Text** (Icon uses the identical mapping — icons follow text color roles 1:1 by default)

| Token | Light | Dark |
|---|---|---|
| primary | Neutral/900 | Neutral/White |
| secondary | Neutral/700 | Neutral/50 |
| tertiary | Neutral/500 | Neutral/400 |
| on-action | Neutral/White | Neutral/White |
| action | Primary/500 | Primary/500 |
| action-hover | Primary/700 | Primary/400 |
| disabled | Neutral/300 | Neutral/300 |
| success | Success/700 | Success/400 |
| error | Error/700 | Error/400 |
| warning | Warning/800 | Warning/400 |

**Border**

| Token | Light | Dark |
|---|---|---|
| primary | Neutral/300 | Neutral/700 |
| secondary | Neutral/200 | Neutral/800 |
| subtle | Neutral/100 | Neutral/900 |
| action | Primary/500 | Primary/500 |
| action-hover | Primary/700 | Primary/700 |
| disabled | Neutral/200 | Neutral/800 |
| focus | Primary/500 | Primary/400 |
| success | Success/500 | Success/500 |
| error | Error/500 | Error/500 |
| warning | Warning/500 | Warning/500 |

---

## Collection 4 — Responsive (breakpoint-aware, Desktop/Tablet/Phone modes)

**Ungrouped, top-level:**

| Token | Desktop | Tablet | Phone |
|---|---|---|---|
| Screen-size | 1440 | 1024 | 393 |
| ShowFullMenu *(optional — only if the nav actually collapses)* | True | True | False |

`Screen-size` documents the pixel width each mode represents rather than being consumed directly — use it as the reference when deciding which frames map to which mode. Booleans like `ShowFullMenu` are an optional pattern for breakpoint-driven layout behavior (e.g. `ShowSidebar`, `StackColumns`) — add them only for behavior the product genuinely has; don't fabricate one for every possible layout switch.

**Jumper** (5) — large section-spacing pairs, aliasing `Brand/Spacing/*` per breakpoint (not `Brand/Size` — that group is reserved for typography now that Spacing exists on its own):

| Token | Desktop | Tablet | Phone |
|---|---|---|---|
| 64-48 | spacing-64 | spacing-48 | spacing-24 |
| 32-24 | spacing-32 | spacing-32 | spacing-28 |
| 64-20 | spacing-64 | spacing-36 | spacing-20 |
| 96-48 | spacing-96 | spacing-64 | spacing-48 |
| 128-12 | spacing-128 | spacing-56 | spacing-12 |

**Typescale** (18) — every value here is an **alias to `Brand/Size/*`**, exactly like Jumper, not a raw number. This is what keeps type sizes and spacing on one shared scale instead of two disconnected ones: bump a `Brand/Size` step and everything built from it — Jumpers and Typescale alike — updates together.

*heading-scale* (each mode aliases the `Brand/Size` step shown)

| Token | Desktop | Tablet | Phone |
|---|---|---|---|
| h1 | size-96 | size-64 | size-40 |
| h2 | size-72 | size-56 | size-36 |
| h3 | size-56 | size-48 | size-32 |
| h4 | size-48 | size-40 | size-28 |
| h5 | size-40 | size-32 | size-24 |
| h6 | size-32 | size-28 | size-20 |

*heading-lineheight* — the rule: **alias the next step up** in `Brand/Size` from the matching font-size step (e.g. h1 Desktop font-size is `size-96`, so its line-height aliases `size-128`, the next step up). Note the expanded scale above changes a couple of these versus a coarser scale — `size-68` and `size-76` now sit between steps that used to be adjacent:

| Token | Desktop | Tablet | Phone |
|---|---|---|---|
| h1-lineheight | size-128 | size-68 | size-48 |
| h2-lineheight | size-76 | size-64 | size-40 |
| h3-lineheight | size-64 | size-56 | size-36 |
| h4-lineheight | size-56 | size-48 | size-32 |
| h5-lineheight | size-48 | size-36 | size-28 |
| h6-lineheight | size-36 | size-32 | size-24 |

*paragraph-scale*

| Token | Desktop | Tablet | Phone |
|---|---|---|---|
| body-lg | size-20 | size-20 | size-16 |
| body-md | size-16 | size-16 | size-16 |
| body-sm | size-12 | size-12 | size-12 |

*paragraph-lineheight* (same "next step up" rule — also shifted by the new `size-14`/`size-18` steps)

| Token | Desktop | Tablet | Phone |
|---|---|---|---|
| body-lg-lineheight | size-24 | size-24 | size-18 |
| body-md-lineheight | size-18 | size-18 | size-18 |
| body-sm-lineheight | size-14 | size-14 | size-14 |

If a product needs a font size between two `Brand/Size` steps, the fix is to add that step to `Brand/Size` itself (so Jumper and other consumers can use it too) — never add a one-off raw number just for Typescale.

---

## Local Styles (Figma Styles panel, built on top of the variables above)

Two things belong in Figma's native **Styles** — Text Styles and Effect Styles — rather than as Variables, because that's what the rest of the design (and any consumer library) actually applies to layers. Bind their properties to the variables above so they still update automatically when a mode switches; don't hardcode values into them.

### Typography — standard Text Styles

This is a static, non-breakpoint scale (separate from the Desktop/Tablet/Phone `Responsive/Typescale` variables above) — five groups, each with its own size steps and its own weight range, matching a real production type scale rather than an evenly-spaced generic one. Every size and line-height aliases `Brand/Size`; nothing is typed in as a raw number.

Naming: `{Group}/{Group}-{Level}/{Weight}`, e.g. `Title/Title-1/Bold`, `Label/Label-2/Semi Bold`.

**Title** — Regular, Medium, Bold

| Style | Size | Line height | Notes |
|---|---|---|---|
| Title-1 | size-72 | **Regular/Bold: Auto** · Medium: size-88 | The only group with an Auto line-height — Regular and Bold ride the font's natural leading, Medium is pinned to a fixed value. Double-check this asymmetry is intentional in the real file rather than a one-off inconsistency before reproducing it. |
| Title-2 | size-64 | size-76 (all 3 weights) | Pixel line-height, not percent |
| Title-3 | size-56 | size-68 (all 3 weights) | Pixel line-height, not percent |

**Heading** — *sizes not visible in the shared screenshot (the group was collapsed).* Structure it the same way as Title (3 levels, likely Regular/Medium/Bold, pixel line-heights) once you have the real Heading-1/2/3 size and line-height values — don't invent numbers for this group.

**Label** — Regular, Medium, Semi Bold, Bold (all four weights, at every size)

| Style | Size | Line height |
|---|---|---|
| Label-1 | size-16 | 160% |
| Label-2 | size-14 | 160% |
| Label-3 | size-12 | 160% |

**Body** — Regular, Medium only

| Style | Size | Line height |
|---|---|---|
| Body-1 | size-18 | 160% |
| Body-2 | size-16 | 160% |
| Body-3 | size-14 | 160% |
| Body-4 | size-12 | 160% |

**Caption** — Medium, Semi Bold only (no Regular — captions start one weight up for legibility at small sizes)

| Style | Size | Line height |
|---|---|---|
| Caption-1 | size-10 | 160% |
| Caption-2 | size-8 | 160% |

**Line-height units matter here — don't blur the two:** Title uses **Pixels** line-height (a fixed number, bound to a `Brand/Size` step, same as font size). Label/Body/Caption use **Percent** line-height fixed at 160% — that's a ratio, not a discrete size, so it isn't bound to a Brand/Size variable at all; set "160%" directly in the style's line-height field for every one of those styles. Title-1's Auto rows aren't bound to anything either — leave line-height on its default mode.

### Bind every property — don't just match the number

This is the step that gets skipped most often: typing `72` into a Font Size field produces the same visible result as *binding* that field to `Brand/Size/size-72`, but only the bound version updates when the token changes — and it's the whole reason this scale exists. Before considering any Text Style done, confirm each property shows the bound-variable indicator (not a plain typed value):

| Text Style property | Variable type | Bind to |
|---|---|---|
| Font family | String | `Brand/Type/Font/Primary` |
| Font style / weight | String | matching `Brand/Type/Weight/*` — use the exact weight requested (Regular/Medium/Semibold/Bold) if that token exists; otherwise the nearest-available fallback token from the Type group check, never a re-typed weight name |
| Font size | Number | matching `Brand/Size/*` step |
| Line height (Pixels rows only — Title) | Number | matching `Brand/Size/*` step |
| Line height (Percent rows — Label/Body/Caption) | *(not bindable — it's a ratio)* | type `160%` directly |

Go back through Title/Label/Body/Caption once all four bindable properties are wired and spot-check a few: change `Brand/Type/Font/Primary` or a `Brand/Size` step and confirm the Text Style actually moves. If it doesn't, something was typed instead of bound. Also re-check every style's weight row specifically — this is where a substitution from the Type group (e.g. Semibold falling back to Bold) most easily slips through unmapped; if a style shows a hardcoded weight name instead of a bound `Brand/Type/Weight/*` token, fix that before moving on.

Known style count: Title (3 sizes × 3 weights = 9) + Label (3 × 4 = 12) + Body (4 × 2 = 8) + Caption (2 × 2 = 4) = **33**, plus Heading once its values are confirmed.

### Elevation — Effect Styles (shadows)

Create 6 drop-shadow Effect Styles, `Elevation/0`–`Elevation/5`, all sharing one shadow color bound to **`Alias/Neutral/950`** (an Alias token, not a raw `Brand/Color` value — so if Neutral's hue ever changes upstream, shadows update with it). Blur/spread/offset and the style's own opacity are static per level (there's no Opacity collection in this architecture, so opacity lives on the effect itself, not as a bound variable):

| Level | Y-offset | Blur | Spread | Opacity |
|---|---|---|---|---|
| Elevation/0 | 0 | 0 | 0 | 0% |
| Elevation/1 | 1 | 2 | 0 | 8% |
| Elevation/2 | 2 | 8 | 0 | 12% |
| Elevation/3 | 4 | 16 | 0 | 16% |
| Elevation/4 | 8 | 24 | 0 | 16% |
| Elevation/5 | 16 | 32 | 0 | 24% |

`Elevation/0` exists so "no shadow" is still a selectable style rather than removing the effect entirely — keeps elevation swappable via style, same reasoning as everything else here. If the product wants shadows to shift in Dark mode (lighter shadow, different opacity), bind the color to `Mapped/Surface/*` or a dedicated Mapped token instead of `Alias/Neutral/950` directly — flag that as a deliberate deviation if you make it, since the default here is intentionally mode-invariant.

---

## Documentation (build this last, after every variable and style above exists)

A single Figma page — name it `📖 Documentation` — containing **6 separate top-level frames**, one per section: `Brand`, `Alias`, `Mapped`, `Radius`, `Spacing`, `Typography`. Each is its own independent frame (not one long stacked page) so any section can be opened, shared, or exported on its own. Arrange them in a grid (e.g. 3 columns × 2 rows) with `spacing-128` between frames — a wider gap than anything used *inside* a frame, so the eye reads them as separate documents at a glance.

Build every frame *using* the design system it documents: frame background bound to `Mapped/Surface/page`, `radius-16` corners, a `Border/subtle` stroke around the whole frame, headers using `Title`/`Heading` text styles, body/labels using `Body`/`Label`/`Caption` styles, every internal gap using `Spacing` — this both looks professional and doubles as a live test that the tokens actually work.

### Header — identical structure at the top of all 6 frames

| Element | Content | Style |
|---|---|---|
| Section title | the frame's own name (`Brand`, `Alias`, `Mapped`, `Radius`, `Spacing`, `Typography`) | `Title-3` |
| Created by | `Ajay Mongia` | `Label-1`, `Text/secondary` |
| Created date | the actual date this file was generated | `Label-1`, `Text/secondary` |
| Company | `Appinventiv` | `Label-1`, `Text/secondary` |

Layout: section title on its own line, then the three metadata items (`Created by`, `Created date`, `Company`) on one row beneath it, separated by `spacing-16`, each as a `Label: Value` pair. `spacing-24` below the title before the metadata row, `spacing-32` below the metadata row, then a `Border/subtle` divider spanning the frame's width, then `spacing-32` before the section's content begins. Keep the header's own left/right padding equal to the frame's outer padding (`spacing-48`) so nothing in the header hangs outside the content column below it.

**Layout rules inside each frame's content area:**

- Outer padding: `spacing-48` on all sides.
- Between a content sub-section and the next: `spacing-64`.
- Between a sub-section header and its content: `spacing-32`.
- Between swatches/cards inside a grid: `spacing-16` gutter, wrapped into rows.
- Every label pulls its text live from the variable (name + resolved value) — never type a hex code, px number, or style name by hand. If a swatch's label doesn't match its own value, the documentation has already drifted.
- Sub-section header style (Brand's hue groups, Alias's role groups, etc.): `Label-1`. Captions under swatches: `Caption-1`.

### Frame 1 — Brand

One row per raw hue group (`Purple`, `Pink`/whichever hue is Secondary, `Green`, `Red`, `Yellow`, `Grey`). Each row: the group name as a `Label-1` heading, then its swatches left-to-right in step order (`50…950`, plus `White`/`Black` for Grey) as `radius-8`-rounded squares (~`spacing-64` a side), each with its step number and hex value in `Caption-1` beneath.

### Frame 2 — Alias

One row per role (`Primary`, `Secondary`, `Success`, `Error`, `Warning`, `Neutral`), same swatch treatment as Brand. If more than one brand-theme mode exists, repeat the `Primary` row once per theme, each row labeled with its mode name (`Purple Theme`, `Blue Theme`...) so the swap is visible side-by-side rather than only togglable.

### Frame 3 — Mapped

One row per category (`Surface`, `Text`, `Icon`, `Border`), shown as **Light | Dark pairs**: two swatches side-by-side per token (not a single row), since this is the layer where the mode actually changes the value. Label each pair with the token name once, "Light" / "Dark" once each beneath their own swatch.

### Frame 4 — Radius

A single wrapped row of shapes, one per `Radius` step (all 34, or the commonly-used subset if 34 gets visually noisy — use judgment, but don't silently drop steps without saying so). Each shape: a fixed-size square (e.g. `spacing-80`) with its corner radius bound to that step, a flat `Mapped/Surface/secondary` fill, labeled with the step name and px value beneath in `Caption-1`.

### Frame 5 — Spacing

The classic ruler pattern: one horizontal bar per `Spacing` step, stacked vertically, left-aligned. Each bar's width is bound to that step's value (cap the display width sensibly for the largest steps if `128px` etc. would force horizontal scrolling — note the cap rather than silently rescaling everything). Bar fill: `Mapped/Surface/action`. Label to the right of each bar: step name + px value.

### Frame 6 — Typography

Grouped exactly like the Text Styles themselves — `Title`, `Heading`, `Label`, `Body`, `Caption` — each as its own sub-section, largest size first. For every style: render one line of real sample text *using that actual bound Text Style* (not a re-typed approximation), with a `Caption-1` label beside or beneath it stating the style's full path, size, line-height, and weight (e.g. `Title/Title-2/Bold — 64px / 76px / Bold`).

---

## Naming convention

`{Group}/{Subgroup}/{Step}` scoped inside each collection — e.g. `Color/Purple/500`, `Size/size-64`, `Spacing/spacing-16`, and `Radius/radius-10` in **Brand**; `Primary/500` and `Neutral/White` in **Alias**; `Surface/action` and `Text/tertiary` in **Mapped**; `Jumper/64-48` and `Typescale/heading-scale/h1` in **Responsive**.

---

## Do not

- Add a fifth collection, or extra modes beyond the ones each collection is defined with above (no Light/Dark on Brand or Alias, no per-breakpoint modes outside Responsive).
- Let a Mapped token alias a Brand token directly — always through Alias.
- Name a Brand color group by role (`Primary`, `Secondary`) — that belongs to Alias; Brand groups are named by hue.
- Create a duplicate raw color scale for a hue that already exists under a different name.
- Invent Success/Error/Warning/Neutral hues without checking whether the file already defines them.
- Fabricate breakpoint-behavior booleans (`ShowFullMenu`-style) the product doesn't actually have.
- Store a raw px number anywhere in Typescale or the Typography Text Styles — every font-size and pixel line-height aliases a `Brand/Size` step; add a new `Brand/Size` step if one is missing rather than typing in a one-off number. Percent line-heights (160%) are the one exception — they're a ratio, set directly, not aliased.
- Invent Heading-1/2/3 values — that group wasn't visible in the reference; get the real numbers before building it rather than guessing round numbers under the real category name.
- Reuse `Size` steps for layout spacing or corner radius, or `Spacing`/`Radius` steps for type sizes — the three exist separately on purpose, even where their numbers overlap.
- Assume a font has Regular/Medium/Semibold/Bold — check the family's real available styles first and create `Brand/Type/Weight/*` tokens only for what's actually there; fabricating a weight that doesn't exist produces a font Figma will silently fall back on, not the weight you asked for.
- Bind a Text Style's or Effect Style's color/size properties to static values instead of variables — that defeats the point of building them on top of the token system. A typed number that visually matches the token is not the same as a bound one — verify the binding, don't just eyeball the result.
- Type a hex code, px number, or style name into the Documentation page by hand — every label there reads live off the variable/style it's documenting, or it will drift out of sync the first time a token changes.
- Build the Documentation page before the variables and styles it documents exist — it's the last phase, not a parallel one.
- Merge the 6 Documentation frames into one long stacked page, or skip the header block on any of them — every frame stands alone and needs its own title + Created by/Created date/Company row.
- Build everything in one pass — confirm the plan, then Brand, then Alias, then Mapped, then Responsive, then Local Styles, then Documentation, checkpointing along the way.

---

## Deliverables checklist

**Brand** (Color + Size + Spacing + Radius + Type — Weight tokens matching only the font's real available styles, 1 mode) · **Alias** (role mapping, 1 mode per brand theme) · **Mapped** (Surface/Text/Icon/Border, Light/Dark) · **Responsive** (Jumper aliasing Brand/Spacing + Typescale aliasing Brand/Size + breakpoint flags, Desktop/Tablet/Phone) · **Local Styles** (33+ Typography Text Styles — every property, including weight, actually bound and mapped to a real Brand/Type/Weight token, not typed — 6 Elevation Effect Styles bound to Alias/Neutral) · **Documentation page** (6 separate frames — Brand, Alias, Mapped, Radius, Spacing, Typography — each with its own header: section name, Created by, Created date, Company, all built with the system's own tokens, labels pulled live from source).

Counts scale with the inputs — more Size steps (added here for finer typography control) means a larger Brand collection than a minimal spacing-only scale would; more brand-theme colors means a larger Alias collection.

---

## Author

Design System Generator by **Ajay Mongia**
Copyright © 2026 Ajay Mongia. All rights reserved.
LinkedIn: [linkedin.com/in/imajaymongia](https://www.linkedin.com/in/imajaymongia/)
