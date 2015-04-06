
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
Creting nested elemetn can be done with two ways. First way is write all as a function parametres (below) or create helper variables and then pass it as parametres.

##### JS code

```javascript
var div = dom.div(
  dom.attr("id", "template"),
  dom.div(
    dom.dataAttr("what", "template")
    dom.div(
      dom.text("Title")),
      dom.div(
         dom.classes("body", "template"),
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
  <div data-what="template">
    <div>Title</div>
    <div class="body template">
      <span>Content</span>
    </div>
  </div>
</div>
```

## Creating variables attributes, styles, classes and text
This is example how to create variable attribute, class, style, text or whatever. We just use data contract `dom.contract("InitialValue")` that has method `setValue` and `getValue`. Method `setValue` cause render of all elements where is data contract use. Here is an example.

##### JS code

```javascript
var element,
	color = dom.contract("blue"),
	elementName = dom.contract("Name");

element = dom.div(
	dom.attr(AttributeType.ID, elementName),
	dom.div(
		dom.classes(color, "title"),
		dom.text(elementName)
	),
	dom.div(
		dom.css(
			dom.cssProperty(CssPropertyType.BACKGROUND, color)
		),
		dom.classes(color, "content"),
		dom.text("This is content")
	)
);
document.body.appendChild(element.getLive());
```

##### Html output

```html
<div id="Name">
  <div class="blue title">Name</div>
  <div class="blue content" style="background: blue;">This is content</div>
</div>
```

Now if we call `color.setValue("red")` we get this html:

##### Html output

```html
<div id="Name">
  <div class="red title">Name</div>
  <div class="red content" style="background: red;">This is content</div>
</div>
```