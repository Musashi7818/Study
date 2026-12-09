---
tags:
  - CodingBasics
img: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fblog.codewise.fr%2Fassets%2Fimg%2Fblog%2Fjavascript-variable%2Fcover_js_variable.png&f=1&nofb=1&ipt=92dbadab0c1be6227c68e5548b87484fb8d0c6b13f832e1e800b5d27b3781f55&ipo=images
---

**Is a abstract location with a symbolic name that can be used to storage data or even more code.**

---

> [!NOTE] 
> There are two ways to create a variable:
> - By declaring it (variable declaration) and than giving it a value (variable initialization).
> - Or setting it's value on the time that's created.

# Variable Declarations:
## var:
It's a old way to create variables.
(Not recommended).

```JS
var username = "Tom";
```

## let:
Creates a variable that can be changed on the future.

```JS
let username = "Tom";

username = "David";
```

## const:
Create a constant (a variable that cannot be changed):
This one need to be created and receive a value at the same time:

```JS
const username = "Tom";
```

# Hoisting
Normally, variables can't be called before it exist, because JS read the code from the top to bottom.

The only exception is the *var* which are initialized as undefined.

# Scopes: 

## Global:
The global scope defines the value of a variable for everywhere, since it's created outside any block or function:
```js
let x = 2;

{
	var x = 2;
}
```
## Function:
The function scope defines a variable value that is valuable just inside the function.
```js
function myfunction() {
	var x = 1;
	let y = 2;
	const z = 3;
}
```
## Block:
The block scope defines a variable value that is valuable just inside the block. 
```js
const x = 10;
/// Here x is 10

{
const x = 2;
// Here x is 2
}

//Here x is 10
```