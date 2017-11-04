Adds a node to the instance making it selectable.

# Examples

```html
<ul id="list1">
    <li class="ui-selectable"></li>
    <li class="ui-selectable"></li>
    ...
</ul>
<ul id="list2">
    <li></li>
    <li></li>
    ...
</ul>
```

```javascript

var items = document.getElementById("list2").children;

selectable.add(items);

```

```html
<ul id="list1">
    <li class="ui-selectable"></li>
    <li class="ui-selectable"></li>
    ...
</ul>
<ul id="list2">
    <li class="ui-selectable"></li>
    <li class="ui-selectable"></li>
    ...
</ul>
```