#### Type `String|Object`
#### Default `document.body`

Defines the container to append the lasso to.

You can pass either a CSS3 selector string or a nod reference.

---

It's best to define the container as the closest parent to the items as possible and not have any other interactive elements (buttons, inputs, etc) within it as interacting with them will unselect the selectable items.

---

# Examples

```javascript
new Selectable({
    appendTo: "#container"
});

// or

new Selectable({
    appendTo: document.getElementById("container")
});
```