# NOTICE — Attribution

The skills in this series (Lean Review Lite and Review Pipeline Pro)
are original works. Their *mechanisms* were inspired by two open-source
projects, both released under the MIT License. No text, code, prompts,
or documentation were copied from either project; the workflows,
criteria, wording, and the token-ledger script were designed and
written independently for this series.

## Ponytail — by DietrichGebert

- Project: Ponytail (GitHub: DietrichGebert/ponytail), MIT License.
- Inspiration taken: the idea of a dedicated minimalism pass in code
  review — systematically asking what can be deleted or simplified —
  and the general principle that an agent which writes and reads less
  code spends fewer tokens.
- What is ours: the deletability criteria and their wording, the
  load-bearing-code exceptions, and the integration of the minimalism
  pass into a larger correctness/fix/verify pipeline. (Ponytail's own
  review command covers deletability of a diff; it does not perform
  cross-file correctness review, auto-fix, re-verification, or token
  accounting — those stages are original to this series.)

## agy-fast — by INK-Q

- Project: agy-fast (GitHub: INK-Q/agy-fast), MIT License.
- Inspiration taken: the idea of reducing model round-trips by batching
  tool calls and reading file outlines / targeted slices instead of
  whole files.
- What is ours: the outline-first gathering procedure, blast-radius
  mapping, batching discipline, and stop rules are reimplemented as
  plain agent instructions with no MCP dependency, and extended with a
  token-ledger script that quantifies the effect. (agy-fast is an MCP
  plug-in for one agent family; this series is agent-agnostic and
  ships no MCP component.)

## MIT License note

The MIT License permits reuse of ideas and, with attribution, of code.
This notice is provided voluntarily as attribution for the mechanism
inspirations above, and to make the boundary clear: inspiration —
yes; copied material — none.

Copyright holders of the respective projects retain all rights in
their own works. This series claims no affiliation with, or
endorsement by, either project.
