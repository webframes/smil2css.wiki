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
| Attributes      | Status  |   | Timing Attributes | Status  |   | Value Attributes | Status  |
|-----------------|---------|---|-------------------|---------|---|------------------|---------|
| `attributeName` | Partial |   | `begin`           | Partial |   | `accumulate`     | No      |
| `attributeType` | No      |   | `dur`             | Yes     |   | `additive`       | No      |
| `type`          | No      |   | `end`             | Partial |   | `calcMode`       | Partial<sup>[[1](#cite-note1)]</sup> |
|                 |         |   | `min`             | No      |   | `values`         | Yes     |
|                 |         |   | `max`             | No      |   | `keyTimes`       | Yes     |
|                 |         |   | `restart`         | No      |   | `keySplines`     | No      |
|                 |         |   | `repeatCount`     | Yes     |   | `from`           | Yes     |
|                 |         |   | `repeatDur`       | No      |   | `to`             | Yes     |
|                 |         |   | `fill`            | No      |   | `by`             | No      |

<ol>
<li name="cite-note1">Only <code>"discrete"</code> supported.</li>
</ol>