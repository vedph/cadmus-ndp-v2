# Drawing Tech Part

The technical description of a drawing: material and techniques.

🔑 `it.vedph.ndp.drawing-tech`

- `material`\* (`string`): the support's material.
- `features` (`string[]`): general binary features.
- `measurements` (🧱 [`PhysicalMeasurement[]`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/physical-measurement.md)): various measurements.
- `techniques` (`string[]`): techniques used in the drawing.
- `colors` (`string[]`): colors used in the drawing.
- `note` (`string`): a generic note.

## Thesauri

- `material`: 📚 `drawing-tech-materials`
- `features`: 📚 `drawing-tech-features`
- `measurements.name`: 📚 `drawing-tech-measure-names`
- `measurements.unit`: 📚 `drawing-tech-size-units`
- `measurements.tag`: 📚 `drawing-tech-dim-tags`
- `techniques`: 📚 `drawing-tech-techniques`
- `colors`: 📚 `drawing-tech-colors`
