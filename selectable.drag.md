Fires on `mousemove` / `touchmove`.

The callback has one paramater which returns the coordinates of the selection area (lasso) as an `Object`.

```javascript
selectable.on("selectable.drag", function(coords) {

});
```

The `coords` param returns an `Object` of the following format:
```javascript
{
    x1: Number, // the origin x offset
    y1: Number, // the origin y offset
    x2: Number, // the x offset from x1
    y2: Number, // the y offset from y1
}
```

```
----- x1 ----|                              -
|                                           |
y1                                           y2
|                                           |
|                                           |
-            +---------------------------+  |
             |                           |  |
             |                           |  |
             |                           |  |
             |                           |  |
             |                           |  |
             |                           |  |
             |                           |  |
             |                           |  |
             +---------------------------+  -

----- x2 ---------------------------------|
```