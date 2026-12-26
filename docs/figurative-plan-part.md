# Figurative Plan Part

The figurative plan for the book, in general terms and for each item composing the figurative plan. As a plan, it is an _abstraction_ as well as the edition. Departures from this plan are described in [`FigurativePlanImplPart`](figurative-plan-impl-part.md), which is an implementation of the plan for a specific print instance.

🔑 `it.vedph.ndp.print-fig-plan`

- `artistIds` (🧱 [`AssertedCompositeId[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/asserted-composite-id.md)): artists identifiers, from external or internal resources, or even simple arbitrary names for unidentified artists.
- `techniques`\* (`string[]`): techniques used in the figurative plan (e.g. copper engraving, woodcut, lithograph, etching).
- `items` (🧱 [`FigPlanItem[]`](fig-plan-item.md)): an ordered list of items in the figurative plan (e.g. illustration, initial, etc.).
- `description` (`string`): a free text description of the figurative plan.
- `features` (`string[]`): a set of features of the figurative plan.

## Thesauri

🎭 This editor supports role-dependent thesauri.

- `artistIds.scope`: 📚 `asserted-id-scopes`
- `artistIds.tag`: 📚 `asserted-id-tags`
- `artistIds.assertion.tag`: 📚 `assertion-tags`
- `artistIds.assertion.references.type`: 📚 `doc-reference-types`
- `artistIds.assertion.references.tag`: 📚 `doc-reference-tags`
- `techniques`: 📚 `fig-plan-techniques`
- `features`: 📚 `fig-plan-features`
- `items.type`: 📚 `fig-plan-types`

>⚠️ The editor requests these thesauri, but its UI does not use them yet in the items editor: `fig-plan-types`.

## Settings

Optional editor settings, under key `it.vedph.ndp.print-fig-plan` (or `it.vedph.ndp.print-fig-plan_ROLE` for a part with role `ROLE`):

- `lookupProviderOptions`: options for the lookup providers.
