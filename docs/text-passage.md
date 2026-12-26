# Text Passage

A single passage of a text.

- `citation`\* (`string`): the text passage citation (single or range), like `@dc:If. I 23`. In range, two citations are separated by " - ", like `@dc:If. I 23 - @dc:If. I 45`.
- `tag` (`string`): a generic tag for the passage.
- `features` (`string[]`): the optional features of the passage, like "poetic", "prose", "epic", etc.
- `text` (`string`): the passage's text. It may be null if the passage is not transcribed.
- `note` (`string`): a generic free text note about the passage.
