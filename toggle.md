#### Type: `Boolean`
#### Default: `false`

Allows toggling of the item state. 

If an item is selected clicking the item will unselect it and vice versa.

```javascript
const selectable = new Selectable({
    toggle: true
});
```

With `toggle` enabled only clicking / tapping will toggle the item state. If you want the state of the item to be toggled during drag select, just set the option to `"drag"` instead of `true`.

```javascript
const selectable = new Selectable({
    toggle: "drag"
});
```

---

## [Demo with toggle](https://codepen.io/Mobius1/full/jamBzV/)
