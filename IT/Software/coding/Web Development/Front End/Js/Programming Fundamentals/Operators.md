---
tags:
  - CodingBasics
img: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fmiro.medium.com%2Fmax%2F1400%2F1*jKdQdEWMbRvgriXypDOyrA.jpeg&f=1&nofb=1&ipt=08ab3bcc92d750972b6be30fa75ed70c7837edbd6b4b534cd373000584e40fd6&ipo=images
Description: Used for mathematical and logical computations.
---
On programming, we use operators for almost everything.

With them we can use math in any useful situation.


> [!tip] There are some types of operations:
> # [[#Arithimetic Opertors]]:
> # [[#Logical Operators]]:
># [[# Assignment Operators]]:
># [[#Comparison Operators]]:
># [[#Bitwise Operators]]:
># [[#BigInt Operators]]:
># [[#Conditional Operators]]:
># [[#Comma Operators]]:
># [[#Unary Operators]]:

***
# Arithmetic Operators:

- the **addition operator** " + ".
- the **increment operator** " ++ "
- the **subtraction operator** " - ".
- the **decrement operator** " -- ".
- the **multiplication operator** " * ".
- the **exponential operator** " ** ".
- the **division operator** " / ".
- the **modular operator** " % ".

# Logical Operators:

- the **and operator** " && ", true if both are true.
- the **or operator** " || ", true if at least one is true.
- the **not operator** " ! ", true if it's false.
# Assignment Operators:

- the **assignment operator** " = " are used to define a value to a variable.
- the **addition assignment operator** "+=" adds a value to a variable.
	- ex:
```js
let x = 10;
x +=5;
```
- the **subtraction assignment operator** "-=" remove a value to a variable.
- the **multiplication assignment operator** " `*=`" multiplies a variable.
...

##### logical assignment operators:
normally, the juniors don't know how to use it and chose conditional statements every single time.

- the **logical and assignment operator** " &&= " makes the second valued true, if the first one is true:
```js
let x = true;
let y = x &&= 10;
```

its another way to write:
```js
let x = true;

if (x == true){
	y = 10
}
```

- the **logical or assignment operator** " ||= " if the first value is false, the second one is assigned.
- the **nullish coalescing assignment** " ??= " if the first value is undefined or null, the second value is assigned.

# Comparison Operators:

| operator | description              |
| -------- | ------------------------ |
| ==       | Loosely Equal            |
| ===      | Strictly Equal           |
| !=       | not equal                |
| !==      | not equal value and type |
| <        | smaller than             |
| >        | greater than             |
| <=       | smaller or equal         |
| >=       | greater or equal         |
There's also functions for those operators:

`isLooselyEqual()`

`isStrictlyEqual()`

`SameValueZero()`
Used on `Array.prototype.includes()`and Map key comparison.
Behave like `===` but Treats `NaN` as equal to itself.
Consider `+0` and `-0` as equal.

`SameValue()`
Used by `Object.is()`.
The strictest equality comparison in JS: returns `true` only when two values are identical, treating `NaN` as equals to `NaN` and `+0` as not equal to `-0`.
Used in a few specific internal operations.

# Bitwise Operators:

| &   | AND                   |
| --- | --------------------- |
| \|  | OR                    |
| ^   | XOR                   |
| ~   | NOT                   |
| <<  | Zero fill left shift  |
| >>  | Signed right shift    |
| >>> | Zero fill right shift |

***
# BigInt Operators:

***
# Conditional Operators:
is a way to give a name to a statement.
so you can control it from nested statements inside it.

> [!example] Declaring
>  ```js
labelname: statement;
>
>labelname: {
>	statements
>}
>```


>[!example]
>```js
>loop1: for (let i = 1; i < 5; i++) {
>	loop2: for (let j = i; j < 5; j++) {
>			if (i == 3) {
>				break loop1;
>				console.log(i);
>			}
>		}
>	}
>```

# Comma Operators:

The comma operator evaluates each of its operands from left to right and **returns the value of the last one**.

> [!example]
>```js
>let x = (1, 2, 3);
>console.log(x); // 3
>```

How it works: JS evaluates `1`, throws the result away, evaluates `2`, throws it away, then evaluates `3` and returns it. 

The parentheses matter here. 

Without them, `let x = 1, 2, 3` would be parsed as a variable declaration list, not the operator.

Where it’s actually useful is when you need several expressions where only one is allowed, most commonly in `for` loops:

> [!example]
>```js
>for (let i = 0, j = 10; i < j; i++, j--) {
 > console.log(i, j);
>}
>```

Here `i++, j--` is the comma operator: both run each iteration, and the combined result is ignored.

Another example is running a side effect, then returning a value:

> [!example]
> ```js
>const result = (console.log("calculating..."), 42);
>// logs "calculating...", result is 42 
>```

**Watch out:** the comma in `[1, 2, 3]`, `fn(a, b)`, and `let a = 1, b = 2` is **not** the comma operator. It’s just a separator. The operator only appears in expression contexts.

***
# Unary Operators:

JavaScript Unary Operators are the special operators that consider a single operand and perform all the types of operations on that single operand. 

These operators include unary plus, unary minus, prefix increments, postfix increments, prefix decrements, and postfix decrements.

A unary operator takes **one operand**. The main ones in JS:

| Operator    | What it does                                    | Example        | Result      |
| ----------- | ----------------------------------------------- | -------------- | ----------- |
| `+`         | Converts to number                              | `+"5"`         | `5`         |
| `-`         | Converts to number and negates                  | `-"5"`         | `-5`        |
| `!`         | Logical NOT (converts to boolean, then inverts) | `!0`           | `true`      |
| `~`         | Bitwise NOT                                     | `~5`           | `-6`        |
| `typeof`    | Returns the type as a string                    | `typeof 42`    | `"number"`  |
| `void`      | Evaluates the expression, returns `undefined`   | `void 0`       | `undefined` |
| `delete`    | Removes an object property                      | `delete obj.a` | `true`      |
| `++` / `--` | Increment / decrement                           | `i++`          |             |

>[!example]
>```js
>console.log(+"42");        // 42  (string -> number)
>console.log(+true);        // 1
>console.log(+"abc");       // NaN
>console.log(!!"hello");    // true (double NOT = convert to boolean)
>console.log(typeof null);  // "object" (a famous historical quirk)
>```

 Prefix vs. postfix `++` / `--`

> [!example]
>  ```js
>let a = 5;
>console.log(a++); // 5  (returns old value, THEN increments)
>console.log(a);   // 6
>
>let b = 5;
>console.log(++b); // 6  (increments FIRST, then returns new value)
>```

 `delete` and `typeof` details

> [!example]
>  ```js
>const obj = { name: "Ana", age: 20 };
>delete obj.age;
>console.log(obj); // { name: "Ana" }
>
>console.log(typeof undeclaredVar); // "undefined" (no error thrown!)
>```

`typeof` is the only operator that’s safe to use on an undeclared variable. Anything else would throw a `ReferenceError`.