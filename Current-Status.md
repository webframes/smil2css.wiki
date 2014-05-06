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
<table>
  <thead>
    <tr>
      <th></th>
      <th>Attributes</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th rowspan="3"></th>
      <td><code>attributeName</code></td>
      <td>Partial<sup>[<a href="#cite-note1">1</a>]</sup></td>
    </tr>
    <tr>
      <td><code>attributeType</code></td>
      <td>No</td>
    </tr>
    <tr>
      <td><code>type</code></td>
      <td>No</td>
    </tr>
  </tbody>
</table>

| Attributes      | Status  |   | Timing Attributes | Status  |   | Value Attributes | Status  |
|-----------------|---------|---|-------------------|---------|---|------------------|---------|
| `attributeName` | Partial<sup>[[1](#cite-note1)]</sup> |   | `begin`           | Partial<sup>[[2](#cite-note2)]</sup> |   | `accumulate`     | No      |
| `attributeType` | No      |   | `dur`             | Yes     |   | `additive`       | No      |
| `type`          | No      |   | `end`             | Partial<sup>[[3](#cite-note3)]</sup> |   | `calcMode`       | Partial<sup>[[4](#cite-note4)]</sup> |
|                 |         |   | `min`             | No      |   | `values`         | Yes     |
|                 |         |   | `max`             | No      |   | `keyTimes`       | Yes     |
|                 |         |   | `restart`         | No      |   | `keySplines`     | No      |
|                 |         |   | `repeatCount`     | Yes     |   | `from`           | Yes     |
|                 |         |   | `repeatDur`       | No      |   | `to`             | Yes     |
|                 |         |   | `fill`            | No      |   | `by`             | No      |

### Notes
<ol>
<li name="cite-note1">Only <code>"display"</code>,<code>"visibility"</code> supported.</li>
<li name="cite-note2">Syncbase <code>"id.begin"</code> not supported.</li>
<li name="cite-note3">Syncbases not supported.</li>
<li name="cite-note4">Only <code>"discrete"</code> supported.</li>
</ol>