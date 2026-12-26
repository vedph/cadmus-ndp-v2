# Notable Word Form

A notable word form.

- `eid` (`string`): the entity ID of the word form, useful when cross-referencing it or projecting data into RDF.
- `value`\* (`string`): the word form value.
- `language` (`string`): the language of the word form.
- `rank` (`short`): a frequency rank for the word form. Lower is more frequent, 0 is not specified.
- `tags` (`string[]`): tags associated to the word form.
- `note` (`string`): an optional note about the word form.
- `referenceForm` (`string`): a reference form for the word form. For instance, if the word form is misspelled, this can contain the correct form.
- `operations` (`string[]`): operations to be performed to transform the word form into the reference form, or vice-versa (according to `isValueTarget`).
- `isValueTarget` (`boolean`): true if the operations are to be applied starting from the reference form to get the word form; false to go from the word form to the reference form.
- `references` (🧱 [`DocReference[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/doc-reference.md)): documental references about the word form.
- `links` (🧱 [`AssertedCompositeId[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/asserted-composite-id.md)): links to other entities.
