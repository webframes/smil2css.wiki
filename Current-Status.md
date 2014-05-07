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
      <th align="left">Attribute</th>
      <th align="left">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th rowspan="3">Attributes</th>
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
  <tbody>
    <tr>
      <th rowspan="9">Timing Attributes</th>
      <td><code>begin</code></td>
      <td>Partial<sup>[<a href="#cite-note2">2</a>]</sup></td>
    </tr>
    <tr>
      <td><code>dur</code></td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>end</code></td>
      <td>Partial<sup>[<a href="#cite-note3">3</a>]</sup></td>
    </tr>
    <tr>
      <td><code>min</code></td>
      <td>No</td>
    </tr>
    <tr>
      <td><code>max</code></td>
      <td>No</td>
    </tr>
    <tr>
      <td><code>restart</code></td>
      <td>No</td>
    </tr>
    <tr>
      <td><code>repeatCount</code></td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>repeatDur</code></td>
      <td>No</td>
    </tr>
    <tr>
      <td><code>fill</code></td>
      <td>No</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <th rowspan="9">Value Attributes</th>
      <td><code>accumulate</code></td>
      <td>No</td>
    </tr>
    <tr>
      <td><code>additive</code></td>
      <td>No</td>
    </tr>
    <tr>
      <td><code>calcMode</code></td>
      <td>Partial<sup>[<a href="#cite-note4">4</a>]</sup></td>
    </tr>
    <tr>
      <td><code>values</code></td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>keyTimes</code></td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>keySplines</code></td>
      <td>No</td>
    </tr>
    <tr>
      <td><code>from</code></td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>to</code></td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>by</code></td>
      <td>No</td>
    </tr>
  </tbody>
</table>

### Notes
<ol>
<li name="cite-note1">Only <code>"display"</code>,<code>"visibility"</code> supported.</li>
<li name="cite-note2">Syncbase <code>"id.begin"</code> not supported. <a href="Independent-property-looping-per-element">more info on syncbase support</a></li>
<li name="cite-note3">Syncbases not supported. <a href="Independent-property-looping-per-element">more info on syncbase support</a></li>
<li name="cite-note4">Only <code>"discrete"</code> supported.</li>
</ol>