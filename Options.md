A `Selectable` instance can be initialised with a number of custom options.

Just pass an `Object` to the `constructor` with your options:

```javascript
const selectable = new Selectable({
   filter: ".selectable-item",
   multiple: false,
   ...
});
```

The default options are as follows:
```javascript
{
    multiple: true,
    autoRefresh: true,

    throttle: 50,

    appendTo: document.body,

    filter: ".ui-selectable",
    tolerance: "touch",
    shiftDirection: "normal",

    autoScroll: {
        offset: 40,
        increment: 10,
    },

    lasso: {
        border: '1px dotted #000',
        backgroundColor: 'rgba(52, 152, 219, 0.2)',
    },

    classes: {
        lasso: "ui-lasso",
        multiple: "ui-multiple",
        selected: "ui-selected",
        container: "ui-container",
        selecting: "ui-selecting",
        selectable: "ui-selectable",
        unselecting: "ui-unselecting"
    }
}
```

---

## Options Reference
* [filter](https://github.com/Mobius1/Selectable/wiki/filter)
* [appendTo](https://github.com/Mobius1/Selectable/wiki/appendto)
* [tolerance](https://github.com/Mobius1/Selectable/wiki/tolerance)
* [autoRefresh](https://github.com/Mobius1/Selectable/wiki/autorefresh)
* [shiftDirection](https://github.com/Mobius1/Selectable/wiki/shiftdirection)
* [lasso](https://github.com/Mobius1/Selectable/wiki/lasso)
* [classes](https://github.com/Mobius1/Selectable/wiki/classes)