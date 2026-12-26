# Print Font

A font used for printing.

- `eid` (`string`): the optional font entity ID.
- `family`\* (`string`): the font's family. This is usually a descriptive conventional ID like "R13" for a Roman font using a specific size.
- `sections` (`string[]`): the list of sections where the font is used (e.g. title, body, comment, proem).
- `features` (`string[]`): the features of the font, especially useful when the family can't be specified (e.g. uppercase, lowercase, etc.).
- `ids` (🧱 [`AssertedCompositeId[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/asserted-composite-id.md)): external identifiers of the font.
- `note` (`string`): free text note.
