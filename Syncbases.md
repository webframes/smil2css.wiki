Syncbases are asynchronous time values that essentially create event listeners without the use of JavaScript. As a result of their core functionality, converting them to synchronous timelines that CSS can handle only covers a few common uses.

## Accepted Uses
```xml
<g>
	<animate id="frame0" attributeName="visibility" values="visible" dur="1s" begin="0s;frame2.end" />
	<rect width="100" height="100" x="30" y="30" />
</g>
<g>
	<animate id="frame1" attributeName="visibility" values="visible" dur="1s" begin="frame0.end" />
	<circle r="45" cx="80" cy="80" />
</g>
<g>
	<animate id="frame2" attributeName="visibility" values="visible" dur="1s" begin="frame1.end" />
	<path d="M 105,105 47,89 89,46 105,105 z" />
</g>
```
This will play frames: 0, 1, 2 ... 0, 1, 2, etc.