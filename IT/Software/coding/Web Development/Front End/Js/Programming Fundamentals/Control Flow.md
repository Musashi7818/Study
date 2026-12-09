---
tags:
  - CodingBasics
img: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fi.pinimg.com%2Foriginals%2F4a%2F02%2F77%2F4a0277c6e065d6bc0dab1222c10bdf9f.jpg&f=1&nofb=1&ipt=e69cef45c35f0c20bd3612ff5de3c1722d8b2ae5be90dadd87798f9a1471f3ef&ipo=images
Description: Control flow refers to the order in which statements are executed in a program.
---
On any program language, one of the most famous and useful things are the control flow operations.

They help use to tell when, and how data should flow.

JavaScript provides conditional statements (`if...else`, `switch`) to branch logic, and exception handling (`try/catch/finally`, `throw`) to manage errors. 

Writing clear control flow makes code easier to follow and debug.


> [!example]
># [[#Conditional Statements]]:
>- if
>- else
>- switch
># [[#Exception Handling]]:
>- try
>- catch
>- finally
>- throw
># [[#Loops]]:
>- while
>- for
>- foreach
>- do...while

***
# Conditional Statements:
This are the most famous ones on programming.

***
## The `if...else`:

Execute some instruction if a condition is true. otherwise, execute another action.
```js
let x = 10;

if (x = 10) {
	console.log(x)
} else {
	console.log("it's differnet from 10")
}
```

***
### The ternary:

This one is like a shortcut for if else:
```js
let x = 10;

x = 10 ? console.log(x) : console.log("it's different than 10");
```
- in other words: "is `x` *equal* to `10`? if yes, do this, if not, do that."
- another way to use is:
```js
let a = true;

let b = a ? 1 : 0;
```
- here b will be 1, since a is literally true.

***
## The `switch`:

- is used to specify an alternative code blocks to be executed:
```js
let day = "monday";

switch(day) {
	case "monday":
		cosole.log("start of the week");
		breack;
	case "friday":
		colsole.log("almost weekend");
		breack;
	case "friday":
	case "saturnday":
		console.log("weekend");
		breack;
	default:
		console.log("normal day") //this one is if no value matches.
}
```
- if we try to use the if else statement, the code would be some bigger.

***
# Exception Handling:

## The `try`:
When there's an error, `try` stops block immediately, no matter where the error is.

> [!example]
> ```js
>function parseUser(json) {
>	try {
>		const user = JSON.parse(json); // may throw
>		return user.name;
>}
>```

***
## The `catch`:
Runs only if an error happened. `error` holds the details (`error.name`, `error.message`).

> [!example]
> ```js
>function parseUser(json) {
>	catch (error) {
>		console.error("Invalid JSON:", error.message);
>		return null;
>	}	
>}
>```

***
## The `finally`:
Runs always, whether there was an error or not, even if there’s a `return`. It’s good for cleanup (closing connections, hiding loading spinners).

> [!example]
> ```js
> function parseUser(json) {
> 	finally {
> 		console.log("Done parsing"); //always runs
> 	}
> }
>```


***
## The `throw`:
Creates your own error.

> [!example] 
> ```js
> function divide(a, b) {
>  if (b === 0) {
>    throw new Error("Cannot divide by zero");
>  }
>  return a / b;
>}
>
>try {
>  divide(10, 0);
>} catch (e) {
>  console.log(e.message); // "Cannot divide by zero"
>}
>```

***
# Loops:
are used to execute block code a number of times.

***
## The `while` loop:
will run while the condition is true.

> [!example]
>  ```js
>while(condition){
>	//do something
>}
>```

***
## The `for` loop:
works similar to while loop.

> [!example]
>  ```js
>const cars = ["bmw", "volvo", "audi", "ferrari", "ford", "fiat"];
>
>for (let i = 0; i < cars.lenght; i++) {
>	console.log(cars[i])
>}
>```
>we can read this code as:
>- considering that *i* = *0*; while the length of the variable *cars* is greater than *i* execute the command and increase 1 in *i*.
>
>you can move some parts of the code as well:
>```js
>let i = 0;
>
>for(; i < 10; i++) {
>	console.log(i)
>};
>```
>
>or:
>
>```js
>for (i = 0; i < 10; ) {
>	console.log(i);
>	i++;
>}
>```

***
## The `foreach` loop:

> [!example]
>  ```js
>const students = ["tom", "nils", "peter", "lisa"];
>students.foreach(function(students, i, arr){
>	arr[i] = student.toupercase();
>})
>console.log(students);
>```
>you can read this code as:
>- considering the *students* array, read each element (*i*) as the array (*arr*) as the function above.

***
## The `do...while` loop:
is a variant of the while loop.
the difference is that, it runs once even if the condition is false. than, if the condition is true, it will continue:

> [!example]
>  ```js
x = 9;
>
>do {
>	console.log("true");
>} while(x = 10)
>```

***
## Loops on Objects:
![[Data Structures#Loop objects]]

***
# Label:
![[Operators#Conditional Operators]]