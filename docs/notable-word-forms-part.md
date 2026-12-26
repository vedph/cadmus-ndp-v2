# Notable Word Forms Part

A collection of linguistically or philologically notable word forms.

🔑 `it.vedph.ndp.notable-word-forms`

- `forms`\* (🧱 [`NotableWordForm[]`](notable-word-form.md)): the forms.

## Thesauri

🎭 This editor supports role-dependent thesauri.

- `forms.language`: 📚 `notable-word-forms-languages`
- `forms.tags`: 📚 `notable-word-forms-tags`
- `forms.operations.tags`: 📚 `notable-word-forms-op-tags`
- `forms.references.type`: 📚 `doc-reference-types`
- `forms.references.tag`: 📚 `doc-reference-tags`
- `forms.links.scope`: 📚 `pin-link-scopes`
- `forms.links.tag`: 📚 `pin-link-tags`
- `forms.links.features`: 📚 `asserted-id-features`
- `forms.links.assertion.tag`: 📚 `pin-link-assertion-tags`
- `forms.links.assertion.references.type`: 📚 `pin-link-docref-types`
- `forms.links.assertion.references.tag`: 📚 `pin-link-docref-tags`

`notable-word-forms-tags` and `notable-word-forms-op-tags` are hierarchical.

`forms.operations.tags` refers to the tags inside the string representing each operation.

## Settings

Optional editor settings, under key `it.vedph.ndp.notable-word-forms` (or `it.vedph.ndp.notable-word-forms_ROLE` for a part with role `ROLE`):

- `lookupProviderOptions`: options for the lookup providers.
