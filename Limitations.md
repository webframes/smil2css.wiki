CSS is not compatible with some SMIL features. Most incompatibilities will throw an error, preventing useless output. However, it's possible that some may have been undetected, so be sure to check the output file in a browser.

Below is a list of unsupported SMIL features.

## Most common:
  * Motion path elements: [`<animateMotion>`](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/animateMotion),[`<mpath>`](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/mpath).
  * Unmatching `repeatCount` and `begin` per element. [read more](Independent-property-looping-per-element)
  * ~~Exact repeats. It either plays once or it plays forever.~~

## Less common:
  * [Animation event attributes](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute#Animation_event_attributes): `onbegin`,`onend`,`onload`,`onrepeat`.
  * [Additive](http://www.w3.org/TR/2001/REC-smil-animation-20010904/#FromToByAndAdditive) and [cumulative](http://www.w3.org/TR/2001/REC-smil-animation-20010904/#Accumulate) behaviors.
  * Specific time values:
    * [accessKey](http://www.w3.org/TR/2001/REC-smil-animation-20010904/#Timing-AccessKeyValueSyntax), [event](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/begin#Event_example), [repeat](http://www.w3.org/TR/2001/REC-smil-animation-20010904/#Timing-RepeatValueSyntax) and [wallclock-sync](http://www.w3.org/TR/2001/REC-smil-animation-20010904/#Timing-WallclockSyncValueSyntax),  time values.
    * ~~Any of [these time values](http://www.w3.org/TR/2001/REC-smil-animation-20010904/#Timing-ClockValueSyntax) *except* Metric.~~
    * [Syncbase](http://www.w3.org/TR/2001/REC-smil-animation-20010904/#Timing-SyncbaseValueSyntax) values (with two exceptions). [read more](Syncbases)
    * ~~[lists](http://www.w3.org/TR/2001/REC-smil-animation-20010904/#Timing-EvaluationOfBeginEndTimeLists)~~
      * ~~The *only* exception is if it's `length==2` with `[1]` being a syncbase value that results in a looped animation ([example](#soon)). Any indexes beyond `[1]` will be ignored.~~

## Current Status

| Elements           | Status     |   | Attributes    | Status  |   | Timing Attributes | Status  |   | Value Attributes | Status     |
|--------------------|------------|---|---------------|---------|---|-------------------|---------|---|------------------|------------|
| <animate>          | Partial    |   | attributeName | Partial |   | begin             | Partial |   | accumulate       | Impossible |
| <animateColor>     | No         |   | attributeType | No      |   | dur               | Yes     |   | additive         | Impossible |
| <animateTransform> | No         |   | type          | No      |   | end               | Partial |   | calcMode         | No         |
| <animateMotion>    | Impossible |   |               |         |   | min               | No      |   | values           | Yes        |
| <mpath>            | Impossible |   |               |         |   | max               | No      |   | keyTimes         | Yes        |
| <set>              | No         |   |               |         |   | restart           | No      |   | keySplines       | No         |
|                    |            |   |               |         |   | repeatCount       | Yes     |   | from             | Yes        |
|                    |            |   |               |         |   | repeatDur         | No      |   | to               | Yes        |
|                    |            |   |               |         |   | fill              | No      |   | by               | No         |

Elements | Status
--- | ---
`<animate>` | Partial
`<animateColor>` | No
`<animateTransform>` | No
`<animateMotion>` | Impossible
`<mpath>` | Impossible
`<set>` | No

Attributes | Status
--- | ---
`attributeName` | Partial
`attributeType` | No
`type` | No

Timing Attributes | Status
--- | ---
`begin` | Partial
`dur` | Yes
`end` | Partial
`min` | No
`max` | No
`restart` | No
`repeatCount` | Yes
`repeatDur` | No
`fill` | No

Value Attributes | Status
--- | ---
`accumulate` | Impossible
`additive` | Impossible
`calcMode` | No
`values` | Yes
`keyTimes` | Yes
`keySplines` | No
`from` | Yes
`to` | Yes
`by` | No