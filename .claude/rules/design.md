---
paths:
  - "docs/design.md"
  - "docs/design-2026.md"
  - "docs/product.md"
  - "src/components/**"
  - "src/pages/**"
  - "src/routes/**"
  - "src/layouts/**"
  - "src/styles/**"
---

# Design workflow: docs/design.md as the law

**`docs/design.md`** is the binding record of the live site's system, the
aether: `BaseLayout.astro` and every page on it. **`docs/design-2026.md`**
binds the frozen `archive/2026/` (never restyled) and the flagged surfaces
not yet reskinned (the lineup, ticket, invoice, workshop, invitation,
share-card, partner and venue surfaces); such a flag stays off until its
surface follows `docs/design.md`. Never mix the two systems on one page.
`docs/product.md` is the product truth. There is no design canvas in the
repo.

## The loop for a new or redesigned surface

1. **Code it.** Build in Astro + SCSS per `docs/design.md` (primitives by
   class name, recipes from `_aether.scss` and `_type.scss`, tokens only).
   Every text uses a `--fs-*` step, every colour a token, every gap a
   spacing token. A value
   the tokens lack goes into `BaseLayout.scss` and `docs/design.md`
   (frontmatter + prose).
2. **Check the build.** `npm run a11y` (zero violations).
3. **Record.** If the build changed a token, a primitive or a rule, update
   `docs/design.md` in the same PR.
