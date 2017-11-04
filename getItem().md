Returns an item reference.

The method accepts a single argument in the following forms:

* `HTMLElement` - the selectable element you want.
* `Number` - the index of the selectable element (not it's index in the `parentNode`). 
* `Array` - an array of nodes or indexes. You may also pass instances of `HTMLCollection` or `NodeList`.

and returns an `Object` of the following format:

```javascript
{
    node: HTMLElement,     // the element node
    rect: DOMRect,         // the element node's bounding rects
    startselected:         // item was already selected on mousedown / touchstart
    selected: Boolean,     // item is currently selected
    selecting: Boolean,    // item is currently being selected
    unselecting: Boolean   // item is currently being deselected
}
```