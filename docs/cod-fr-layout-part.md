# Cod Fr Layout Part

The layout the codicological fragment was part of.

🔑 `it.vedph.ndp.cod-fr-layout`

- `formula`\* (`string`): the layout formula. Usually this follows the [Bianconi-Orsini](https://github.com/vedph/cod-layout-view?tab=readme-ov-file#bianconi-orsini) syntax: see D. Bianconi, _I Codices Graeci Antiquiores tra scavo e biblioteca_, in _Greek Manuscript Cataloguing: Past, Present, and Future_, edited by P. Degni, P. Eleuteri, M. Maniaci, Turnhout, Brepols, 2018 (Bibliologia, 48), 99-135, especially 110-111.
- `dimensions` (🧱 [`PhysicalDimension[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/physical-dimension.md)): dimensions of any measurable elements in the layout, including those automatically derived from the layout formula.
- `pricking` (`string`): the pricking type (including no pricking).
- `columnCount`\* (`int`): the count of columns in the layout, when it can be defined, or 0.
- `counts` (🧱 [`DecoratedCount[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/decorated-count.md)): any type of countable elements in the layout with their value.
- `features` (`string[]`): the features of the layout.
- `note` (`string`): a free text note about the layout.

## Thesauri

🎭 This editor supports role-dependent thesauri.

- `dimensions.unit`: 📚 `physical-size-units`
- `dimensions.tag`: 📚 `physical-size-dim-tags`
- `pricking`: 📚 `cod-fr-layout-prickings`
- `counts.id`: 📚 `decorated-count-ids`
- `counts.tag`: 📚 `decorated-count-tags`
- `features`: 📚 `cod-fr-layout-features`

- pricking is not applicable to printed books, but its thesaurus has an entry for this.
- sheet formats (one or more can be selected) for printed books are defined in features using a corresponding thesaurus (`cod-fr-layout-features`), which is role-dependent. This allows defining features only for print (for sheet formats at least), if fragments do not require them.
