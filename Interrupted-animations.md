Any non-discrete animation that is to be abruptly cut off—for the purpose of a repeat or not—will throw an error. This can typically be caused by the use of `repeatDur`,`end` and/or sync bases.

```xml
<rect width="100" height="100">
    <animate attributeName="x" from="0" to="100" dur="1s" end="0.5s" />
</rect>
```

Technically, this is not impossible, but I have no use for this and haven't the time the calculate the interpolations necessary to  make it happen. Feel free to submit a pull request.