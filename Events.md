Selectable fires a number of custom events that the end-user can listen for.

To do so the end-user can attach a number of custom event listeners using the [`on()`](https://github.com/Mobius1/Selectable/wiki/on()) method and pass the event name and a callback as the first two arguments:

```javascript
const selectable = new Selectable(options);

const fn = function(/* params */) {
    //
};

selectable.on('selectable.XXXX', fn);
```

Event listeners can be detached by calling the [`off()`](https://github.com/Mobius1/Selectable/wiki/off()) method with the same arguments:

```javascript
selectable.off('selectable.XXXX', fn);
```

---

Both the `on()` and `off()` methods function the same as the native [`addEventListener`](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener) and [`removeEventListener`](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/removeEventListener) methods respectively. 

This means that in order to remove a custom event listener from the instance, you must pass the same [function expression](https://developer.mozilla.org/en-US/docs/web/JavaScript/Reference/Operators/function) to the `off()` method as you did to the `on()` method - [declared / anonymous functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function) cannot be removed.

### Incorrect
```javascript
selectable.on('selectable.end', function(selected, unselected) {
    counter.innerHTML = selected.length;
});

// or


selectable.on('selectable.end', function(selected, unselected) {
    counter.innerHTML = selected.length;
});
```

### Correct
```javascript
const updateCounter = function(selected, unselected) {
    counter.innerHTML = selected.length;
};

// attach the event listener
selectable.on('selectable.end', updateCounter);

// detach the event listener
selectable.off('selectable.end', updateCounter);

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