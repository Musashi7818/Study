---
tags:
  - js
Img: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fwww.tutorialspoint.com%2Fhtml%2Fimages%2Fhtml_dom.jpg&f=1&nofb=1&ipt=a74173c1ba2814cc9fcd5990463c41f81a12f4994be21d48c3ddd323bf4b76be&ipo=images
summary: A bridge where the JS can communicate with a html page.
---
short for **document object model**.

a bridge where the js can communicate with the html page.

it transforms the html into tree like structure, where each element became a node.

![html-dom](https://www.w3schools.com/js/img_htmltree_800.svg)

## accessing html elements:

```html
<html>
<body>
	<p id="demo"></p>
	
	<script>
		// access a paragraph element
		const mypara = document.getelementbuid("demo")
		
		// change the content of the element
		mypara.innerhtml = "hello wrold!";
	</script>
</body>
</html>	
```

## dom api abilities:

the dom api provides us withe the ability to:

- find and select elements
- change element content and attributes
- add, remove, or modify elements
- change css styles
- add event listeners to react to user input

## selecting html elements

by using the dom it's possible to access some html elements by the:

id:
	`document.getelementbyid(id)

tag name:
	`dodument.getelementbytagname(name)

class:
	`document.getelementbyclassname(name)

css selector(first):
	`document.queryselector(selector)

css selector(all):
	`document.queryselectorall(selector)

## accessing element content:
as it shown on the previous example, it's possible to also access and change the content of html elements:

access the content of an element
	`element.innerhtml`

access the *text* of an element.
	`element.textcontent`

## change the attribute:
we can change the attribute by selecting the element, choosing the attribute you want to change and setting a new value to it:
ex:
```js
document.getelementbyid("myelement").src = "landscape.jpg"
```

## manipulate structure

create a new html element:
	 `document.createelement()`

remove an html element:
	`document.removechild()`

add an html element:
	`document.appendchild()`

replace an html element:
	 `document.replacechild()`


## item:
a generic name of something inside a variable:

ex:
```js
const fruits = ["apple", "bannana", "orange"]
```

on this example, all the fruits are *items*.

## element:
the html elements:
- h1
- p
- a
- div
- span
...
## attribute:
is an identifier of the element:
- id
- name
- class
 ...




