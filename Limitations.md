CSS is not compatible with some SMIL features. Most incompatibilities will throw an error, preventing useless output. However, it's possible that some may have been undetected, so be sure to check the output file in a browser.

Below is a list of unsupported SMIL features.

## Most common:
  * Motion path elements: [`<animateMotion>`](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/animateMotion),[`<mpath>`](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/mpath).
  * Unmatching `repeatCount` and `begin` per display element. [read more](Independent-property-looping-per-element)
  * Reptitions that do not start at 0s. [read more](CSS-animation-delays)
  * Repeating or ending an animation before it has finished playing its current iteration.

## Less common:
  * [Animation event attributes](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute#Animation_event_attributes): `onbegin`,`onend`,`onload`,`onrepeat`.
  * [Additive](http://www.w3.org/TR/2001/REC-smil-animation-20010904/#FromToByAndAdditive) and [cumulative](http://www.w3.org/TR/2001/REC-smil-animation-20010904/#Accumulate) behaviors.
  * Specific time values:
    * [accessKey](http://www.w3.org/TR/2001/REC-smil-animation-20010904/#Timing-AccessKeyValueSyntax), [event](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/begin#Event_example), [repeat](http://www.w3.org/TR/2001/REC-smil-animation-20010904/#Timing-RepeatValueSyntax) and [wallclock-sync](http://www.w3.org/TR/2001/REC-smil-animation-20010904/#Timing-WallclockSyncValueSyntax),  time values.
    * ~~Any of [these time values](http://www.w3.org/TR/2001/REC-smil-animation-20010904/#Timing-ClockValueSyntax) *except* Metric.~~
    * [Syncbase](http://www.w3.org/TR/2001/REC-smil-animation-20010904/#Timing-SyncbaseValueSyntax) values (with two exceptions). [read more](Syncbases)
    * ~~[lists](http://www.w3.org/TR/2001/REC-smil-animation-20010904/#Timing-EvaluationOfBeginEndTimeLists)~~