#### Type `Mixed`
#### Default `".ui-selectable"`

Defines the element nodes that are selectable.

One of the following can be passed as a filter:

* `String` - a CSS3 selector string
* `Array` - and array of nodes or an instance of `HTMLCollection` / `NodeList`

# Examples

```javascript
new Selectable({
    filter: "li"
});

// or

new Selectable({
    filter: document.querySelectorAll("li")
});
``