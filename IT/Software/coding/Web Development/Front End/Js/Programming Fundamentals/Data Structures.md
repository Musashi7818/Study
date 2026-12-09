---
tags:
  - CodingBasics
img: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Ftse3.mm.bing.net%2Fth%2Fid%2FOIP.7iqKHEfjTJDrl2pC6LGrdQHaE8%3Fr%3D0%26pid%3DApi&f=1&ipt=90b66714820af3e9e27d2567dbc4edb911772b4b8c3e72428a1ccaba14ba2ea9&ipo=images
Description: Data type refers to the type of data that a JavaScript variable can hold.
---
***
# Introduction:
As any programming language in JS we use Data Types every time to store and modify data.

>[!tip] There are some two categories of Data Types:
># [[#Primitive|Primitive Data Types:]]
>The simplest type of data:
>- Words.
>- Numbers.
>- Integres.
>- Boolean numbers.
>- Symbols.
>- Undefined.
>- Null.
># [[#Non primitive|Non Primitive Data Types:]]
>More complex data storage, contains more the one value at the same time:
>- Array.
>- Object.
>- Map / Weak Map.
>- Set / Weak Set.
>> [!example] To see what type of data a variable store, you can use the `typeoff` operator:
>> ```JS 
> let username = "Tom";
> console.log(typeof username);
>> ```
>
># [[#User-defined|User-defined:]]
>Not built in.

***
# Primitive:
**The simplest type of data.**

> [!example]
># String:
>Is a sequence of **characters**.
>Is read as a **text**.
>On JS, it's represented inside "", '' or ` `` ` .
># Number:
>Simply numbers.
>> [!question] Curiosity
>> Js number can only accurate *up to 15 digits*.
>> Anything more than this will be read as `10000000000000000`.
># BigInt:
>Short for **big integer** values.
>Useful to extrapolate the max 64-bit limits of numbers. 
># Boolean:
>Its a **binary type** that changes from `true` to `false`
># Symbol:
>It's a way to create **unique** and **primitive** identifier.
>**It's cannot be combined with strings.**
>#  Undefined:
>Some examples are variables that have been declared but didn't receive a value yet.
>#  Null
>**Simply a null value.**

***
# Non primitive:
**More complex Data types, used to store more than one value.**
## Arrays:
**Store multiple data in a array:**

Is a [[Math/Set|Set]] of indexed elements.

> [!example]
>```js
>const students = ["Davi", "Renato", "Simões", "Gabriel"];
>
>for (let i = 0; i < students.lenght; i++){
>	console.log(`Hello ${students[i]}`);
>};
>```
>On this example, *Davi*, *Renato*, *Simões* & Gabriel are *strings* inside the **array students**.

> [!warning] Attention
> Arrays can only be declared with `const`, because they can't be changed.

***
### Modifying arrays:
Not only declaring, we can modify an array using some simple operations:

> [!example]
># **Add elements:**
>```js
const fruits = ["litter"];
fruits.push('orange'); // Adds to the end
console.log(fruits);
fruits.unshift('pinaple'); // Adds to the beggining
console.log(fruits);
>```
># **Remove elements:**
>```js
let shoppingList = ["Apple", "Banana", "Eggs", "Bread", "Milk"];
>
fruits.pop(); //Remove the last
fruits.shift(); //Remove the first
fruits.splice(/*start*/, /*end*/); //Removes frome the first to the last value
>
let inxex = shoppingList.indexOf(/* Name of the fruit*/); //Get the position of the item.
shoppingList.splice(index,1);
>```
> # **Replace:**
>```js
fruits.splice(/*num*/, /*num2*/, "orange");
>```
># Transforming Arrays:
You can also make the string become an array:
>
>```js
let shoppingList = "Milk, Eggs, Bread";
let arr = shoppingList.split(", ");
console.log(arr);
>```
>
You can also make a array become a string:
>
>```js
let words = ["I", "love", "JavaScript"];
let sentence = words.join(" ");
console.log(sentence);
>```

***
### Typed Arrays:
Fixed-length, single-numeric-type arrays (`Int8Array`, `Uint8Array`, `Float32Array`, `BigInt64Array`...) backed by an `ArrayBuffer`, a block of raw binary memory.

```js
const bytes = new Uint8Array(4); // 4 bytes, all start at 0
bytes[0] = 255;
bytes[1] = 256;                  // overflows: wraps to 0
```

`Uint8Array` only stores integers 0 to 255, so out-of-range values wrap around instead of being kept as-is. They have no `push` or `pop`, because their size is fixed. Use them for binary data such as files, network data, canvas pixels and WebGL.

***
## Objects:
**Block Level data structures that is used to store related data together.**
- On JS, almost everything is a object, even functions.
- The work on key: value; logic:

***
### Declaring Objects:
The Long way to create a object is by declaring it with a variable, setting it's name and than make its equal to *new Object*.

> [!example]
>  ```js
const me = new Object();
>```

It's not the better way to create a object, since you can just insert keys and values to it on the next lines, but if you want to add `__proto__` from other object, you can name the object of the `__proto__` inside *Object()*

> [!example] 
>  ```js
>const me = {
>	Say: "Hello",
>};
>
>const Davi = new Object(me);
>// or:
>const Davi = new me();
>```
>To understand more about [[#Prototype| Prototypes]], check out the section.

As you can see, the most common way to create a object is by making the variable equal to {}.

>[!example]
>```js
>const student = {
>	name: "Peter Parker",
>	age: 18,
>}
>console.log(student.name);
>```

***
### Modifying Objects:
Not only declaring, we can also modify objects with simple operations:

> [!example]
> # **Add or change object values:**
>```js
>const student = {
>	name: "Peter Parker",
>	age: 28,
>}
>student["name"] = "Jhon";
>student.age = 20;
>student.job = "Hacker";
>```
># **Remove object vales:**
>```js
>const student = {
>	name: Davi,
>	age: 18,
>}
>delete student.age;
>```

***
### Loop objects:
One of the most useful things to do with objects is loop it:

> [!example]
>  # Loop with *for in*:
>```js
>const student = {
>	name: "Peter Parker",
>	age: 18,
>	email: "peter@gmail.com",
>}
>for(const key in student){
>	console.log(key), //The Key
>	console.log(student[key]), //The value
>}
>```
> # Loop with *forEach* arrow loop:
>```js
>const student = {
>	name: "Peter Parker",
>	age: 18,
>	email: "peter@gmail.com"
>}
>const studentKeys = Object.keys(student)
>studentKeys.forEach((key)=> {
>	console.log(key);
>	console.log(student[key]);
>})
>```

***
### Function inside objects:


> [!example]
>#  **Insert function inside objects:**
>```js
>const student = {
>	name: "Peter Parker",
>	age: 18,
>	email: "peter@gmail.com"
>	sayHello: function(){
>		console.log(`Hello, my name is ${student.name}`)
>	}
>}
>```
 ># **Function that affect multiple objects:**
>```js
>function sayHello(){
>	console.log(`Hello, my name is ${this.name}`)
>}
>const student = {
>	name: "Peter Parker",
>	age: 18,
>	email: "peter@gmail.com",
>	sayHello: sayHello,	
>}
>
>const student1 = {
>	name: "Peter Parker",
>	age: 18,
>	email: "peter@gmail.com",
>	sayHello: sayHello,
>}
>
>person2.sayHello();
>```
># **Nested Objects:**
>```js
>const products = [
>	{name: "Laptop", price: 499, color: "wthite"},
>	{name: "Smartphone", price: 899, color: "black"},
>	{name: "Headphonew", price: 50, color: "white"},
>	{name: "Keyboard", price: 210, color: "blue"},
>];
>products.forEach((product)=> {
>	product.price = product.price * 0.5;
>});
>console.log(products)
>```

### Prototype:
As it sown [[#Declaring Objects|before]], we create objects by using `const = new Object()`.

But, how does it works?

For this we have two tings that work together but on different direction:

> [!tip]
># Proto:
It's like a key subcategory that some object receive from another and is used when the key called doesn't exist inside the called object.
>
>Is on **objects**: it points to the object they inherit from.
>
>It's represented on js as `__proto__`.
># Prototype:
>
>is on **functions** (constructors and classes): it is the object that will become the `__proto__` of the instances they create with `new`.
>
>Represented on js as `prototype`>

```js
function Person(name) {
  this.name = name;
}

// Shared by all instances (stored once, not copied)
Person.prototype.greet = function () {
  return `Hi, I'm ${this.name}`;
};

const ana = new Person("Ana");

ana.greet();                              // "Hi, I'm Ana"
ana.__proto__ === Person.prototype;       // true  <- the key link
Person.prototype.constructor === Person;  // true
```

```js
Object.getPrototypeOf(ana);            // read
Object.setPrototypeOf(obj, proto);     // write (avoid; slow)
const child = Object.create(parent);   // create with a chosen prototype
```

```js
class Person {
  constructor(name) { this.name = name; }
  greet() { return `Hi, I'm ${this.name}`; }  // goes on Person.prototype
}

typeof Person;                                 // "function"
Object.getPrototypeOf(new Person("Ana")) === Person.prototype; // true
```



>[!example]
>```js
>const ben = {
>	Job: "Software Engeneering",
>};
>
>const jhon = new Object(ben);
>
>console.log(jhon.Job);
>
>console.log(__proto__.ben === jhon.prototype);
>```

***
### Built-in Objecs:

Math
Date
#### JSON:

Array 
RegExp 
Promise

***
### Inheritance:
**Is a way to do the same thing with less code.**
***

> [!example]
>  ```js
>class Person {
>	talk() {
>		return 'Talking';
>	}
>};
>Object.setPrototypeOf(me, person);
>```

Object.keys() .values() .entries()

***
## Map:
A **key-value** collection that *remembers insertion order*. 

Its main difference from an Object is that **keys can be of any type**, including objects and functions.

Keyed Collection.

***
### Declaration:

> [!example]  You can call it by:
>```js
>const person = new Map();
>
>const person = new Map([["name", "Davi"], ['age', 20]]);
>```

***
### Modify Maps:

> [!example]
># **Add elements:**
>```js
>const map = new Map();
>
>map.set("name", "Davi");
>map.set("Age", 20); // Add or update
>```
># **Get the value of a key:**
>```js
>const map = new Map([["age", 20]]);
>
>map.get("age");
>```
># **Check if it's here:**
>```js
>const map = new Map();
>
>map.has("height");
>```
># **Delete element:**
>```js
>const map = new Map([["Name", "Davi"]]);
>
>map.delete("age");
>```
># **Clear map:**
>```js
>const map = new Map([["Name", "Davi"]]);
>
>map.clear();
>```
># **Clear Map**
>```js
>const map = new Map();
>
>console.log(map.size);
>```

***
###  Loops on Maps:


> [!example]
>  ```js
>const students = new Map([
>	[101, "Davi"],
>	[102, "Renato"],
>	[103, "Gabriel"]
>]);
>
>for (cosnt [key, value] of students) {
>	console.log(key, value);
>};
>
>// or:
>for (const entry of students.entries()) {
>	console.log(entry)
>};
>student.keys();
>students.values();
>students.entries();
>```

***
### WeakMap:
A Map with two restrictions: keys must be objects or non-registered symbols, and it does not create strong references to its keys. 

This means an object’s presence as a key doesn’t prevent it from being garbage collected.

- Not interable and no size: a key list would depend on the state of garbage collection, which would make results non-deterministic.
- Use cases: caching or metadata tied to an objects lifetime, and private data. MDN notes that the private-data use case can now be done with classes and private fields.
https://www.youtube.com/watch?v=iSt5iLwqtdI

```js
const meta = new WeakMap();

function track(el) {
  meta.set(el, { clicks: 0 });  // data attached to el, but el isn't "owned" by the map
}

let button = document.createElement("button");
track(button);
button = null; // no other references: the entry can now be garbage collected
```

With a regular Map, the entry would keep `button` in memory forever, which is a memory leak. WeakMap lets the data disappear together with the object.

***
#### Declaration:


> [!example]
> ```sh
> const person = new WeakMap();
>
>const person = new Map([["name", "Davi"], ['age', 20]]);
>```

***
#### Modify Weak Map:

> [!example]
> # **Add Elements:**
># **Get Key Value:**
># **Check if its there:**
># **Delete Element:**

***
## Set:
**A collection of values where each one can only appear once.**

The key thing in here is that there's no two equal elements.

***
### Declaration:

> [!example]
>```js
>const set = new Set();
>
>const fullSet = new Set([10, 20, 30]);
>```

***
### Modify Set:

> [!example]
># **Add elements:**
>```js
>const numbers = new Set();
>numbers.add(10);
>```
># **Delete elements:**
>```js
>const number = new Set([10]);
>numbers.delete(10)
>```
># **Clear set:**
>```js
>number.clear()
>```
>**Check if it has the element:**
>```js
>const numbers = new Set();
>numbers.has(50);
>```
># **Check the size of a set:**
>```js
>const numbers = new Set([10, 20, 30, 40])
>numbers.size;
>```

***
### Loops in set:

>[!example]
>```js
>const number = new Set([10, 20, 30, 40]);
>
>for (const number of numbers){
>	console.log(number)
>}
>```
>
>```js
>const number = new Set([10, 20, 30, 40]);
>
>numbers.forEach(number => {
>	console.log(number);
>});
>```

`union()`

`intersection()`

`difference()`

`symmeticDifference()`

`isSubsetOf()`

`isSupersetOf()`

`isDisjoinFrom()`

***
### Weak Set:
It holds only objects or symbols, and objects stored in it can be garbage collected.



***
#### Declaring Weak Set:

***
#### Modify Weak Set:

> [!example]
># **Add:** 
># **Delete:**
># **Check if its there:**


***
#### Declaration:

***

#### Modify Weak Set:

***
# User-defined:
## Filter
**Allow you to filter data inside an array based on a certain condition.**

```js
const numbers = [1, 2, 3, 4, 5, 6, 7, 8]

numbers.filter(n => n % 2 === 0)
// or
numbers.filter(isPrime)
```

## Reduce
**Summarize a list of values into a single one** 

```js
const numbers = [1, 2, 3, 4, 5];

const sum = numbers.reduce((total, num) => {
	return total + num;
}, 0);

console.log(sum);
```

concat

slice

splice

## Stack:
**A sequential collection of elements that follows the principle of Last In First Out (LIFO)**

```js

```

## Queue:
**A sequential collection of elements that follows the principle of First In First Out (FIFO)**

It's manually built.

```js
enqueue(element) //add element
dequeue() //remove queue
peek() // gete value of the first element.
isEmpty() // checke if it's empty
size() // get the number of elements
print() // visualize the elemtner
```

**With arrays:**
```js
class Queue {
	constructor(){
		this.items = []
	}
	
	enqueue(element){
		this.imtems.push(element)
	}
	
	dequeue(){
		return this.items.shift()
	}
	
	isEmpty(){
		return this.items.length === 0
	}
	
	peek(){
		if(!this.isEmpty()){
			return this.items[0]
		}
		return null
	}
	
	size(){
		return this.items.lenght
	}
	
	print() {
		console.log(this.items.toString())
	}
}

const queue = new Queue()
console.log(queue.isEmpty())
```

**With Objecs:**
```js
class Queue{
	constructor(){
		this.items = {}
		this.rear = 0
		this.front = 0
	}
	
	enqueue(element) {
		this.items[this.rear] = element
		this.rear++
	}
	
	dequeue(element) {
		const items = this.items[this.front]
		delete this.items[this.front]
		this.front++
		return item
	}
	
	isEmpty() {
		return this.rear - this.front === 0
	}
	
	peek() {
		return this.items[this.front]
	}
	
	size() {
		return this.rear - this.front
	}
	
	print() {
		cosole.log(this.items)
	}
}

const queue = new Queue()
console.log(queue.isEmpty())
```

## Circular Queue:
**An extended  version of Queue**
It have a maximum size and re-utilize the free space.

```js
enqueue(element) //add element
dequeue() //remove the oldest element
isFull() //check if it's full
isEmpty() //chechk if it's empty
peek() //get the first element
size() //get the number of elements
print() //see all elements
```

With arrays:

```js
class CircularQueue{
	constructor(capacity){
		this.items = new array(capacity)
		this.capacity = capacity;
		this.currentLenght = 0;
		this.rear = -1;
		this.fornt = -1;
	}
	
	isFull() {
		return this.currntLenght === this.capacity
	}
	
	isEmpty() {
		return this.currentLenght === 0
	}
	
	enqueue(element) {
		if(!this.isFull()){
			this.rear = (this.rear + 1) % this.capacity
			this.items[this.rear] = elements
			this.currentLenght += 1
			if(this.font === -1) {
				this.front = this.rear
			}	
		}	
	}
	
	dequeue() {
		if(this.isEmpty()) {
			return null	
		}
		const item = this.items[this.front]
		this.items[this.front] = null
		this.front = (this.front + 1) % this.capacity
		this.currentLenght -= 1
		if(this.isEmpty()){
			this.front = -1
			this.rear = -1
		}
		return item
	}
	
	peak() {
		if(!this.isEmpty()) {
			return this.items[this.front]
		}
		return null
	}
	
	print() {
		if(this.isEmpty()) {
			console.log("Queue is empty")
		}else{
			let i
			let str = ''
			for(i = this.front; i !== this.rear; i = (i+1) % this.capacity) {
				str += this.items[i] + " "
			}
			str += this.items[i]
			console.log(str)
		}
	}
}

const queue = new CircularQueue(5)
console.log(queue.isEmpty())
```

## Linked List:
**A linear data structure that includes a series of connected nodes**

```js
class Node {
	constructor(value) {
		this.value = value
		this.next = null
	}
}

class LinkedList {
	constructor() {
		this.head = null
		this.size = 0
	}
	
	isEmpty(){
		return this.size === 0
	}
	
	getSize() {
		return this.size
	}
	
	prepend(value) {
		const node = new Node(value)
		this.isEmpty()?this.head = node: node.next = this.head; this.head = node;
		this.size++
	}
	
	append(value) {
		const node = new Node(value)
		if(this.isEmpty()) {
			this.head = node
		} else {
			let prev = this.head
			while(prev.next) {
				prev = prev.next
			}
			prev.next = node
		}
		this.size++
	}
	
	print() {
		if(this.isEmpty()) {
			console.log('List is empty')
		} else {
			let curr = this.head
			let listValues = ''	
			while(curr) {
				listValues += `#{curr.value} `
				curr = curr.next
			}
			console.log(listValues)
		}
	}
}

const list = new LinkedList()
console.log('List is empty? ', list.isEmpty())
console.log('List size ' , list.getSize())
list.prepend(10)
```

# Type Conversion:
**The process to change datatype of a value to another.**
## Type Coercion:
**Automatic Conversion between a datatype to another.**
(Implicit Type Conversion)

Ex: 
Number -> Boolean
0 = false, !0 = true.

Ex2:
Number -> string:
```js
const sum = "20" + 3;
```

Ex3:
Boolean -> Number:
```js
const sum = true + true
```

## Type Casting:
**When you convert datatypes manualy**.
(Explicit Type Conversion)

Transform into a Number:
```js
age = Number(age) //Set a modified view to the variable.
```

Transform into a String:
```js
name.toString() // Transform the variable with a function.
name = String(name)
```

Transform into a Boolean:
```js
awnser = Boolean(awnser)
```

Transform Arrays into stings:
```js
words = words.join();
```

Transform Strings into Arrays:
```js
shoppingList.split();
```

# Class
**Is a blue print to create objects.**

```js
class Person {
	constructor(name, age){
		this.name = name;
		this.age = age;
	}
}

const Davi = new Person("Davi", 20);
const Tiago = new Person("Tiago", 17);
```

