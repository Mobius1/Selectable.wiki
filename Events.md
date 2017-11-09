Selectable fires a number of custom events that the end-user can listen for.

To do so the end-user can attach a number of custom event listeners using the [`on()`](https://github.com/Mobius1/Selectable/wiki/on()) method and pass the event name and a callback as the first two arguments:

```javascript
const selectable = new Selectable(options);

const fn = function(/* params */) {
    //
};

// Listen for the 'selectable.XXXX' event
selectable.on('selectable.XXXX', fn);
```

Event listeners can be detached by calling the [`off()`](https://github.com/Mobius1/Selectable/wiki/off()) method with the same arguments:

```javascript
selectable.off('selectable.XXXX', fn);
```

---

## Event reference

* [selectable.init](https://github.com/Mobius1/Selectable/wiki/selectable.init)
* [selectable.start](https://github.com/Mobius1/Selectable/wiki/selectable.start)
* [selectable.drag](https://github.com/Mobius1/Selectable/wiki/selectable.drag)
* [selectable.end](https://github.com/Mobius1/Selectable/wiki/selectable.end)
* [selectable.select](https://github.com/Mobius1/Selectable/wiki/selectable.select)
* [selectable.unselect](https://github.com/Mobius1/Selectable/wiki/selectable.unselect)
* [selectable.update](https://github.com/Mobius1/Selectable/wiki/selectable.update)
* [selectable.recalculate](https://github.com/Mobius1/Selectable/wiki/selectable.recalculate)