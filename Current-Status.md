## Animation Elements
Element | Status
--- | ---
`<animate>` | Partial
`<animateColor>` | No
`<animateTransform>` | No
`<animateMotion>` | Impossible
`<mpath>` | Impossible
`<set>` | No

## Animation Attributes
| Attributes      | Status  |   | Timing Attributes | Status  |   | Value Attributes | Status     |
|-----------------|---------|---|-------------------|---------|---|------------------|------------|
| `attributeName` | Partial |   | `begin`           | Partial |   | `accumulate`     | Impossible |
| `attributeType` | No      |   | `dur`             | Yes     |   | `additive`       | Impossible |
| `type`          | No      |   | `end`             | Partial |   | `calcMode`       | Partial    |
|                 |         |   | `min`             | No      |   | `values`         | Yes        |
|                 |         |   | `max`             | No      |   | `keyTimes`       | Yes        |
|                 |         |   | `restart`         | No      |   | `keySplines`     | No         |
|                 |         |   | `repeatCount`     | Yes     |   | `from`           | Yes        |
|                 |         |   | `repeatDur`       | No      |   | `to`             | Yes        |
|                 |         |   | `fill`            | No      |   | `by`             | No         |