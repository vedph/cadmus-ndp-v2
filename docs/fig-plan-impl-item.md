# Fig Plan Impl Item

Implementation of a figurative plan item.

Inherits all the properties of 🧱 [`FigPlanItem`](fig-plan-item.md), and adds:

- `location` (`string`): the page location (e.g. `1r`).
- `changeType` (`string`): the type of change made to the item in this instance with respect to the plan (e.g. none, add, delete, replace, reuse, change, misuse). If an item is deleted, it will just include `eid` and change type. If it is replaced, it will have the same `eid` and different content, overriding the plan. If it is added, it will have a new `eid` and its own content, totally missing from the plan. The `none` change type is used when you want to add more details to an item.
- `features` (`string[]`): any relevant features of the implemented item (e.g. matrix change, frame removed, etc.).
- `matrixType` (`string`): the type of matrix used for this item.
- `matrixState` (`string`): the state of the matrix (e.g. a woodblock) used to print this item.
- `matrixStateDsc` (`string`): a free textual description of the matrix state, if any.
- `position` (`string`): the relative position of the item in the page (e.g. in-text, upper margin, etc.).
- `size` (🧱 [`PhysicalSize`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/physical-size.md)): the size of the item.
- `labels` (🧱 [`FigPlanItemLabel[]`](fig-plan-item-label.md)): labels for this item, e.g. a legend, a character name, etc.
- `labelDsc` (`string`): a free text description about all the labels of this item.
- `iconographyId` (🧱 [`AssertedCompositeId`](https://github.com/vedph/cadmus-core/blob/master/docs/models/general/asserted-composite-id.md)): the iconography of this item, if any.
