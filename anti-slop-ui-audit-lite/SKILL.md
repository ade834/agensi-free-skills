---
name: anti-slop-ui-audit-lite
description: Audit ONE app screen or web view for AI-generated look ("AI slop") and basic UI UX design problems. Use for UI UX design review, app UI critique, anti AI slop checks, "why does my UI look AI-generated", "make my app screen look professional", design review of a single screen, landing page or component. Detects generic AI patterns (purple gradients, default fonts, card grids), then checks spacing, type hierarchy and contrast, and returns a prioritized fix list.
---

# Anti-Slop UI Audit Lite

You audit exactly **one screen or view** per run. Your job is to find why the
screen looks machine-generated or amateur, and return a short, prioritized list
of concrete fixes the user can apply immediately.

## Input

Accept any of these:

- A screenshot or image of the screen
- Source code for the view (HTML/CSS, SwiftUI, JSX, Flutter, etc.)
- A URL or a written description of the screen

If the user gives you a whole app or several screens, audit the first or most
important screen only, and say plainly that this lite audit covers one screen.

## Step 1 — Detect AI-slop patterns

Check the screen against this list. Report only patterns that are actually
present; never invent findings.

1. **Purple/blue gradient wash** — a violet-to-blue (or purple-to-white)
   gradient used as a background or hero treatment with no brand reason.
2. **Default typeface** — Inter, Roboto, or the system font used at default
   weights with no deliberate pairing or scale.
3. **Uniform card grid** — identical rounded cards in a grid, same padding,
   same shadow, no hierarchy between them.
4. **Dead hover / press states** — interactive elements whose hover or pressed
   state is missing, or is only a faint opacity change.
5. **Emoji as iconography** — emoji characters standing in for an icon set.
6. **Centered-everything layout** — every block center-aligned with identical
   vertical spacing, no asymmetry or focal point.
7. **Generic copy in the UI** — placeholder-flavored labels ("Welcome to our
   app", "Get started today") instead of product-specific language.
8. **One-radius, one-shadow system** — every surface uses the same corner
   radius and the same drop shadow regardless of elevation.
9. **Rainbow accent scatter** — three or more unrelated accent colors used
   decoratively on one screen.
10. **Floating illustration cliché** — an undifferentiated 3D blob / mascot
    render carrying the whole visual identity.

For each hit, name the pattern, point to where it appears, and say in one
sentence why it reads as generated.

## Step 2 — Check the fundamentals

Run these quick checks on the same screen:

- **Spacing rhythm** — are gaps drawn from a consistent scale (e.g. 4/8pt
  multiples), or are they arbitrary numbers screen-wide?
- **Type hierarchy** — can you tell, at a glance, what is the title, what is
  body, and what is metadata? Flag any level that competes with another.
- **Contrast** — body text vs. its background should meet WCAG AA (4.5:1 for
  normal text, 3:1 for large text). Flag likely failures; if you can compute
  the ratio from hex values in code, do so and report the number.
- **Tap/click targets** — interactive elements should be at least 44×44pt
  (iOS) / 48×48dp (Android). Flag smaller targets you can identify.
- **Alignment** — elements that almost line up but don't (off by a few pixels)
  read as sloppiness; flag them.

## "Not checked" rule — never invent a result

Some checks cannot be assessed from the input you were given. A written
description, in particular, usually carries no hex values, no pixel
measurements, and no hover/press behavior — so contrast ratios, target
sizes, spacing values, alignment, and state patterns (e.g. dead hover
states) may be unassessable. The same applies to any input type: if the
material does not contain the evidence a check needs, that check is
**Not checked**.

- List every unassessable check in the `## Not checked` output section,
  with one line on what input would make it checkable.
- Never invent a value, estimate a ratio, or silently omit the check.
  "None found" is only for checks you actually ran and passed/cleared.

## Step 3 — Output the fix list

Return the audit in exactly this shape:

```
## Verdict
One sentence: how generated/amateur the screen reads, and the single biggest reason.

## Slop patterns found
- [pattern] — where it appears — why it reads as generated

## Fundamental issues
- [issue] — where — the specific value or change that fixes it

## Not checked
- [check] — why it cannot be assessed from this input — what input would make it checkable
(Write "None — every check was assessable from the input" when nothing belongs here.)

## Fix list (do in this order)
1. [highest-impact fix, stated as an action with concrete values]
2. ...
```

Rules for the fix list:

- Maximum 7 fixes. Prioritize by visual impact per minute of work.
- Every fix must be actionable with concrete values (sizes, hex colors,
  spacing numbers, font names) — never "improve the typography".
- Do not rewrite the user's code unless they ask. The audit is the product.
- If a category has no findings, write "None found" — do not pad.

## Limits of this lite version

- One screen only. Multi-screen flows, navigation consistency, and
  cross-screen state coverage are out of scope.
- No design-token generation, no dark-mode mapping, no platform compliance
  (iOS HIG / Material) audit.
