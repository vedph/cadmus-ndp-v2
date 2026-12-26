# Fig Plan Item Label

A label for a figurative plan item.

- `type`\* (`string`): the type of label, e.g. legend, topographic indication, etc.
- `languages` (`string[]`): the language(s) used in the label.
- `value` (`string`): the label value, e.g. the legend text, the character name, etc.
- `note` (`string`): a free text note about the label.
- `fonts` (🧱 [`PrintFont[]`](print-font.md)): the fonts used in the label.
- `labels` (🧱 [`FigPlanItemLabel[]`](fig-plan-item-label.md)): the labels nested in this label.
