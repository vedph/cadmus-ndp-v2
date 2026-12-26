# Figurative Plan Impl Part

Implementation of a figurative plan (see [`FigurativePlanPart`](figurative-plan-part.md)). This contains some general data about the implementation, and specific data for each item of the implementation which with reference to the plan was changed, removed, or added.

🔑 `it.vedph.ndp.print-fig-plan-impl`

- `isComplete` (`boolean`): true if the implementation is complete with reference to the plan.
- `techniques`\* (`string[]`): the techniques, specified only to override the corresponding techniques in the plan. If no technique is specified, all the plan's techniques are implied. If any technique is specified, this implies that these techniques fully replace the plan's techniques.
- `items` (🧱 [`FigPlanImplItem[]`](fig-plan-impl-item.md)): the ordered list of items (illustrations, initials, etc.). Only those items which override the plan's items are specified here. If an item is not specified, it is assumed that the implementation is the same as in the plan.
- `description` (`string`): free text description of the figurative plan implementation.
- `features` (`string[]`): the features, e.g. centre, frame, initial, frieze. These override the plan's features: if not specified, all the plan's features are implied. If any feature is specified, this implies that these features fully replace the plan's features.

## Thesauri

🎭 This editor supports role-dependent thesauri.

- `techniques`: 📚 `fig-plan-techniques`
- `features`: 📚 `fig-plan-impl-features`
- `items.type`: 📚 `fig-plan-types`
- `items.changeType`: 📚 `fig-plan-impl-change-types`
- `items.features`: 📚 `fig-plan-impl-item-features`
- `items.matrixType`: 📚 `fig-plan-impl-matrix-types`
- `items.matrixState`: 📚 `fig-plan-impl-matrix-states`
- `items.position`: 📚 `fig-plan-impl-positions`
- `items.size.tag`: 📚 `physical-size-tags`
- `items.size.w.unit`: 📚 `physical-size-units`
- `items.size.w.tag`: 📚 `physical-size-dim-tags`
- `items.size.h.unit`: 📚 `physical-size-units`
- `items.size.h.tag`: 📚 `physical-size-dim-tags`
- `items.size.d.unit`: 📚 `physical-size-units`
- `items.size.d.tag`: 📚 `physical-size-dim-tags`
- `items.labels.type`: 📚 `fig-plan-item-label-types`
- `items.labels.languages`: 📚 `fig-plan-item-label-languages`
- `items.labels.fonts.family`: 📚 `print-font-families`
- `items.labels.fonts.sections`: 📚 `print-layout-sections`
- `items.labels.fonts.features`: 📚 `print-font-features`
- `items.labels.fonts.ids.scope`: 📚 `asserted-id-scopes`
- `items.labels.fonts.ids.tag`: 📚 `asserted-id-tags`
- `items.labels.fonts.ids.assertion.tag`: 📚 `assertion-tags`
- `items.labels.fonts.ids.assertion.references.type`: 📚 `doc-reference-types`
- `items.labels.fonts.ids.assertion.references.tag`: 📚 `doc-reference-tags`
- `items.iconographyId.scope`: 📚 `asserted-id-scopes`
- `items.iconographyId.tag`: 📚 `asserted-id-tags`
- `items.iconographyId.features`: 📚 `asserted-id-features`
- `items.iconographyId.assertion.tag`: 📚 `assertion-tags`
- `items.iconographyId.assertion.references.type`: 📚 `doc-reference-types`
- `items.iconographyId.assertion.references.tag`: 📚 `doc-reference-tags`

>⚠️ The editor requests these thesauri, but its UI does not use them yet in the items editor: `fig-plan-impl-change-types`, `fig-plan-impl-matrix-types`, `fig-plan-impl-matrix-states`, `asserted-id-scopes`, `fig-plan-item-label-types`, `print-font-families`, `print-layout-sections`, `print-font-features`, and `assertion-tags` for `items.labels.fonts.ids`.
