---
tags:
  - CodingBasics
img: https://external-content.duckduckgo.com/iu/?u=http%3A%2F%2Fsprintchase.com%2Fwp-content%2Fuploads%2F2025%2F05%2FExiting-JS-Function.png&f=1&nofb=1&ipt=cc81081e0b0412a153b5a68e4b61a7ec00fe9304d21be3d117b46311e3665151&ipo=images
Description: A way to utilize a specific block of code anytime we want by calling it.
---
A function is a way to reuse a specific block of code anytime we want by calling it.

***
# Declaring Functions:

> [!example]
>  ```js
>function myfunction() {
>	console.log("hello friend.");
>}
>
>myfunction()
>```

***
# Sections:

> [!tip] There are some types of functions:
># [[#Function Parameters]]:
># [[#Arrow]]:
>#  [[#IIFEs]]:
># [[#Arguments Object]]:
># [[#Scope & Function stack]]:
># [[#Built-in Functions]]

***
# Function Parameters:


***
## Default parameters:

Give a parameter a fallback value when the argument is `undefined` (missing).

> [!example]
> ```js
> function greet(name = "stranger", greeting = "Hello") {
>  return `${greeting}, ${name}!`;
>}
>
>greet();            // "Hello, stranger!"
>greet("Ana");       // "Hello, Ana!"
>greet("Ana", "Hi"); // "Hi, Ana!"
>greet(undefined, "Yo"); // "Yo, stranger!" (undefined triggers the default)
> ```

Note that `null`, `0`, and `""` do **not** trigger a default, only `undefined` does. Defaults can also use earlier parameters: `function f(a, b = a * 2) {}`.

***
## Rest Parameters:

Collect all remaining arguments into a **real array**. It must be the last parameter.

> [!example]
> ```js
> function sum(first, ...others) {
> 	return others.reduce((acc, n) => acc + n, first);
> }
>sum(1, 2, 3, 4); //10 (first = 1, others = [2, 3, 4])
>```

The `...` here _gathers_ values. The same syntax used in a call (`Math.max(...arr)`) is **spread**, which _expands_ an array into separate arguments.

***
# Arrow:
**A shorter syntax introduced in ES6.**

> [!example]
>  You can also create arrow functions, that are stored inside variables:
>```js
>const multiply = (a, b) => {
>	return a * b;
>};
>console.log(multiply(2, 3));
>```
>
>or, shortly:
>
>```js
>const multiply = ( a, b ) => a * b;
>console.log(multiply(2, 3));
>```

How they differ from regular functions:

- **No own *this***: they inherit `this` from the surrounding scope (great for callbacks, bad for object methods).
- **No *arguments* object** (use rest params instead).
- **Can’t be used as constructors** (`new` throws an error).

> [!example]
> ```js
>const timer = {
>  seconds: 0,
>  start() {
>    setInterval(() => {
>      this.seconds++; // `this` is `timer`, because the arrow inherits it
>    }, 1000);
>  },
>};
>```

***
# IIFEs:
**Immediately Invoked Function Expression**

A function that is defined and called right away. Its main purpose is to create a **private scope**.

> [!example]
>```js
>(function () {
  const secret = "only visible in here";
  console.log("Runs immediately!");
>})();
>
>// Arrow version
>(() => {
  console.log("Also runs immediately!");
})();
>``` 

The wrapping parentheses make JS treat it as an _expression_ instead of a declaration, and the final `()` calls it. 

Before ES6 modules and `let`/`const`, IIFEs were the standard way to avoid polluting the global scope. 

Today they’re still useful for one-off setup code and for `async` code at the top level: `(async () => { await ... })();`.

***
# Arguments Object:

Inside regular functions, `arguments` is an **array-like** object holding every value passed in, regardless of declared parameters.

> [!example]
> ```js
function showArgs() {
  console.log(arguments.length); // 3
  console.log(arguments[0]);     // "a"
}
showArgs("a", "b", "c");
>```

Key points:

- It has `length` and index access, but **no array methods** (`map`, `filter`...). Convert it with `Array.from(arguments)` or `[...arguments]`.
- **Not available in arrow functions.**
- In modern code, **prefer rest parameters** (`...args`), which are real arrays and clearer.

***
# Scope & Function stack:

***
## Scope:
**Scope** decides where a variable can be accessed:

- **Global**: accessible everywhere.
- **Function scope**: `var`, `let`, and `const` declared inside a function stay inside it.
- **Block scope**: `let` and `const` are limited to the nearest `{ }`; `var` ignores blocks.

> [!example]
>  ```js
>const global = "G";
>
>function outer() {
>	const a = "A";
> 	function inner() {
>		const b = "B";
>		console.log(global, a, b); // inner can see all three
> 	 }
> 	 inner();
> 	 // console.log(b); // ReferenceError
>}
>```

Inner functions look outward through the **scope chain** (lexical scoping: scope is decided by where code is _written_). 

A function that remembers its outer variables even after the outer function finishes is a **closure**:

> [!example]
>  ```js
>function counter() {
>	let count = 0;
>	return () => ++count;
>}
>const next = counter();
>next(); // 1
>next(); // 2
>```

***
## Call stack:
**The call stack** tracks which function is running. Calling a function _pushes_ a frame on top; returning _pops_ it (last in, first out).

> [!example]
>  ```js
function a() { b(); }
function b() { c(); }
function c() { console.log("done"); }
a();
// Stack grows: a → b → c, then shrinks as each returns
>```

Infinite recursion keeps pushing frames until you get a **stack overflow** (`RangeError: Maximum call stack size exceeded`). 

Also related: **hoisting**. Function declarations are available before they appear in the code, while `let`/`const` are not usable before their declaration (the “temporal dead zone”).

***
# Built-in Functions:

JS ships with many ready-made functions, mostly as methods on global objects.

| Group            | Examples                                                                          |
| ---------------- | --------------------------------------------------------------------------------- |
| Global functions | `parseInt("42px")`, `parseFloat("3.14")`, `isNaN(x)`, `setTimeout`, `setInterval` |
| Math             | `Math.round`, `Math.floor`, `Math.max`, `Math.random()`                           |
| String           | `.toUpperCase()`, `.slice()`, `.split()`, `.includes()`, `.replace()`             |
| Array            | `.map()`, `.filter()`, `.reduce()`, `.forEach()`, `.find()`, `.sort()`            |
| Object           | `Object.keys()`, `Object.values()`, `Object.entries()`                            |
| JSON             | `JSON.stringify(obj)`, `JSON.parse(str)`                                          |

> [!example]
>  ```js
const nums = [1, 2, 3, 4, 5];
const result = nums
  .filter(n => n % 2 === 0) // [2, 4]
  .map(n => n * 10);        // [20, 40]
>```

`map`, `filter`, and `reduce` are _higher-order functions_ (they take functions as arguments), and they combine really well with arrow functions.

***
# Method:
is a function inside a object:
```js
const person = {
	sayhello: function() {
		console.log("hello friend!")
	}
}
```

![[Data Structures#Function inside objects]]
# 
## Return statements:
**Is used to store information inside the function so it became reusable.**

Functions can return a specific output, so it's possible to store that output and re-utilize it later.

ex:
```js
fuction multiply(num1, num2){
	let result = num1 * num2;
	return result;
}
let result = multiply(5,3);
console.log(result);
```

```js
function myfunction(inp) {
	return inp * 2;
};
let result = myfunction(3)
console.log(result);
```

> [!warning] attention
> the return is necessary if you want to set the parameter outside the function and use the code block inside it.
> because, the return give an output to the function.
## Hoisting:
**A behavior that makes certain types of declarations exist on the top of the scope.**

Differently from variables, functions don't need to exist before it's called on the code.


> [!warning] Attention
> If you declare a function with a variable name, it can't be called before it's creation.

## callback:
A function that you pass as an argument to another function.

ex:
```js
function startrace(){
	console.log("let's go");
}
function countdown(callback){
	for(let i = 3; i>0; i--){
		console.log(i);
	}
	callback;
}
countdown(startrace);
```
In other words, it's possible to chain functions to run together.

## property:
are used inside objects:
```js
const person = {
	name: "musashi"
	age: 20
};
```
here, the *name* and the *age* are properties of the *person* object.