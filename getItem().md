Returns an item reference.

The method accepts a single argument in the following forms:

* `HTMLElement` - the selectable element you want.
* `Number` - the index of the selectable element (not it's index in the `parentNode`). 
* `Array` - an array of nodes or indexes. You may also pass instances of `HTMLCollection` or `NodeList`.

and returns an `Object` of the following format:

```javascript
{
    node: HTMLElement,     // the element
    rect: DOMRect,         // the element's bounding rects
    startselected:         // item was already selected on mousedown / touchstart
    selected: Boolean,     // is the item currently selected
    selecting: Boolean,    // is the item currently being selected
    unselecting: Boolean   // is the item currently being deselected
}
```