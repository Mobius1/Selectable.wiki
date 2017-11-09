Selectable fires a number of custom events that the end-user can listen for.

To do so just call the [`on()`]() method and pass the event name and a callback as the first two arguments:

```javascript
const selectable = new Selectable(options);

// Listen for the 'selectable.XXXX' event
selectable.on('selectable.XXXX', function(/* params */) {
    // Do something when 'selectable.XXXX' fires
});
```

Event listeners can be removed by calling the [`off()`]() method with the name of the event:

```javascript
selectable.off('selectable.XXXX');
```

---

## Event reference

* [selectable.init](https://github.com/Mobius1/Selectable/wiki/selectable.init)
* [selectable.enable](https://github.com/Mobius1/Selectable/wiki/selectable.enable)
* [selectable.disable](https://github.com/Mobius1/Selectable/wiki/selectable.disable)
* [selectable.start](https://github.com/Mobius1/Selectable/wiki/selectable.start)
* [selectable.drag](https://github.com/Mobius1/Selectable/wiki/selectable.drag)
* [selectable.end](https://github.com/Mobius1/Selectable/wiki/selectable.end)
* [selectable.select](https://github.com/Mobius1/Selectable/wiki/selectable.select)
* [selectable.unselect](https://github.com/Mobius1/Selectable/wiki/selectable.unselect)
* [selectable.update](https://github.com/Mobius1/Selectable/wiki/selectable.update)
* [selectable.recalculate](https://github.com/Mobius1/Selectable/wiki/selectable.recalculate)