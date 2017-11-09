Fires on `mouseup` / `touchend` and `touchcancel`.

The callback has one paramater which returns an `Array` of selected items from the current selection - i.e, the items selected since the last `mousedown` / `touchstart` event.

```javascript
selectable.on("selectable.end", function(items) {

});
```