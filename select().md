Selects an item.


```html
<ul>
    <li class="ul-selectable"><li>
    <li class="ul-selectable"><li>
    <li class="ul-selectable"><li>
    <li class="ul-selectable"><li>
</ul>
```

```javascript
var item = document.querySelectorAll("li")[1];

selectable.select(item);

//or

selectable.select(1);
```