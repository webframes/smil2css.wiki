Syncbases are asynchronous time values that essentially create event listeners without the use of JavaScript. As a result of their core functionality, converting them to synchronous timelines that CSS can handle only covers a few common uses.

## Accepted Uses
```xml
<rect width="100" height="100">
    <animate attributeName="opacity" from="0" to="1" dur="1s" begin="0s;box2.end" id="box1" />
    <animate attributeName="opacity" from="1" to="0" dur="1s" begin="box1.end" />
</rect>
<rect width="100" height="100" x="100" y="100" opacity="0">
    <animate attributeName="opacity" from="0" to="1" dur="1s" begin="box1.end" id="box2" />
    <animate attributeName="opacity" from="1" to="0" dur="1s" begin="box2.end" />
</rect>
```