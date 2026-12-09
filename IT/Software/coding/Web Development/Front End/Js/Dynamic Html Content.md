---
tags:
  - js
img: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Ferudyt.net%2Fwp-content%2Fuploads%2F2020%2F09%2F158546827218459594.jpg&f=1&nofb=1&ipt=ecc2e1eae89515329403847cb14c037ec7165ec8040461920da6962ebba0e87f&ipo=images
---

# dynamic html content:
it's possible to add a simple script inside the html text:

## on elements:
if you want a small piece of code to affect a single element on html, you can insert it directly:
```html
<html>
<body>
	<button onclick="document.getelementbyid('demo').innerhtml=date()"> date </button>
	
	<p id="demo"></p>
</body>
</html>
```

## on the page:
if you want to insert a code but don't want it to be inside a element, you can open a *script* section:

```html
<body>
	<h1 id="demo"> this is my script </h1>
	
	<script>
		document.getelementbyid("demo").innerhtml = "date : " + date();
	</script>
</body>
```
