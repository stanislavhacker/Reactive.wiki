
## Create dom element
The basic element in making use in DOM. All the most popular elements have shortened own function. So for `<span>` it is `dom.span()` and for `<b>` it is `dom.b();`.

##### JS code

```javascript
var div = dom.div();
document.body.appendChild(div.getLive());
```

##### Html output

```html
<div></div>
```

## Creating nested element

##### JS code

```javascript
var div = dom.div(
  dom.attr("id", "template"),
  dom.div(
    dom.div(
      dom.text("Title")),
      dom.div(
         dom.classes("body"),
         dom.span(
           dom.text("Content")
         )
      )
  )
);
document.body.appendChild(div.getLive());
```

##### Html output

```html
<div id="template">
  <div>
    <div>Title</div>
    <div class="body">
      <span>Content</span>
    </div>
  </div>
</div>
```