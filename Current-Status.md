## Animation Elements
Element | Status
--- | ---
`<animate>` | ✓
`<animateColor>` | ✗
`<animateTransform>` | ✗
`<animateMotion>` | ✗
`<mpath>` | ✗
`<set>` | ✗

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
      <td>✗</td>
    </tr>
    <tr>
      <td><code>type</code></td>
      <td>✗</td>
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
      <td>Partial<sup>[<a href="#cite-note3">3</a>]</sup></td>
    </tr>
    <tr>
      <td><code>end</code></td>
      <td>✗</td>
    </tr>
    <tr>
      <td><code>min</code></td>
      <td>✗</td>
    </tr>
    <tr>
      <td><code>max</code></td>
      <td>✗</td>
    </tr>
    <tr>
      <td><code>restart</code></td>
      <td>✗</td>
    </tr>
    <tr>
      <td><code>repeatCount</code></td>
      <td>✓</td>
    </tr>
    <tr>
      <td><code>repeatDur</code></td>
      <td>✗</td>
    </tr>
    <tr>
      <td><code>fill</code></td>
      <td>Partial<sup>[<a href="#cite-note4">4</a>]</sup></td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <th rowspan="11">Value Attributes</th>
      <td><code>accelerate</code></td>
      <td>✗</td>
    </tr>
    <tr>
      <td><code>accumulate</code></td>
      <td>✗</td>
    </tr>
    <tr>
      <td><code>additive</code></td>
      <td>✗</td>
    </tr>
    <tr>
      <td><code>calcMode</code></td>
      <td>Partial<sup>[<a href="#cite-note5">5</a>]</sup></td>
    </tr>
    <tr>
      <td><code>decelerate</code></td>
      <td>✗</td>
    </tr>
    <tr>
      <td><code>values</code></td>
      <td>✓</td>
    </tr>
    <tr>
      <td><code>keyTimes</code></td>
      <td>✓</td>
    </tr>
    <tr>
      <td><code>keySplines</code></td>
      <td>✗</td>
    </tr>
    <tr>
      <td><code>from</code></td>
      <td>✓</td>
    </tr>
    <tr>
      <td><code>to</code></td>
      <td>✓</td>
    </tr>
    <tr>
      <td><code>by</code></td>
      <td>✗</td>
    </tr>
  </tbody>
</table>

### Notes
<ol>
<li name="cite-note1">Only <code>"display"</code>,<code>"visibility"</code> supported.</li>
<li name="cite-note2">
  <ul>
    <li>Supports <a href="http://www.w3.org/TR/2001/REC-smil-animation-20010904/#Timing-EvaluationOfBeginEndTimeLists">value-list</a>, <a href="https://developer.mozilla.org/en-US/docs/Web/SVG/Content_type#Clock-value">clock-values</a>, <a href="https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/begin#Usage_context">syncbase-values</a>*</li>
    <li>Does not support offset-values, event-values, repeat-values, accessKey-values, wallclock-sync-values or <code>"indefinite"</code>.</li>
    <li>* syncbase <code>"id.begin"</code> and offset syncbases not supported. <a href="Syncbases">more on syncbases</a></li>
  </ul>
</li>
<li name="cite-note3">Supports <a href="https://developer.mozilla.org/en-US/docs/Web/SVG/Content_type#Clock-value">clock-values</a>, not <code>"indefinite"</code>.</li>
<li name="cite-note4">Supports <code>"remove"</code>, not <code>"freeze"</code>.</li>
<li name="cite-note5">Supports <code>"discrete"</code>, not <code>"linear"</code>,<code>"pace"</code>,<code>"spline"</code>.</li>
</ol>