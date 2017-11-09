#### Type `Object`

Enables auto-scrolling when dragging in an scrollable container.

The option has two properties:

* `offset` - the number of pixels from the edge of the container before auto-scrolling is started
   ff
* `increment` - the amount in pixels to scroll the container

```javascript
const selectable = new Selectable({
    autoScroll: {
        offset: 50,
        increment: 30,
    }
});
```