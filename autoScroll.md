#### Type `Object`

Enables auto-scrolling when dragging in an scrollable container.

The option has two properties:

* `threshold` - the number of pixels from the edge of the container before auto-scrolling is started. Defaults to `50`
* `increment` - the amount in pixels to scroll the container. Defaults to `30`.

```javascript
const selectable = new Selectable({
    autoScroll: {
        threshold: 50,
        increment: 30,
    }
});
```

### Disable

To disable the feature just set the option to `false`.

```javascript
const selectable = new Selectable({
    autoScroll: false
});
```