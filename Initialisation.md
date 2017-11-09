### Default

This will create a new instance a search for any item that has the `"ui-selectable"` class name.

```javascript
const selectable = new Selectable();
```

### Custom filter

If you don't add the `"ui-selectable"` class name to your items then simply tell the instance what to look for with the [`filter`](https://github.com/Mobius1/Selectable/wiki/filter) option:

```javascript
const selectable = new Selectable({
   filter: ".my-classname"
});

// or
const selectable = new Selectable({
   filter: document.querySelectorAll(".my-classname")
});
```

### No items