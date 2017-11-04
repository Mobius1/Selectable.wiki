Selects an item.

The method accepts a single argument in the follwing forms:

* `HTMLElement` - the selectable element you want to select.
* `Number` - the index of the selectable element (not it's index in the `parentNode`). 
* `Object` - a reference to the `item` stored in the `items` array.

```html
<ul>
    <li class="ul-selectable"><li> // index 0
    <li><li>
    <li><li>
    <li class="ul-selectable"><li> // index 1
    <li class="ul-selectable"><li> // index 2
    <li class="ul-selectable"><li> // index 3
</ul>
```

```javascript
var item = document.querySelectorAll("li")[3];
selectable.select(item);

//or

selectable.select(1);

// or
var item = selectable.items[1];
selectable.select(item);
```