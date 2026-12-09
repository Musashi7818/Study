All my brainstorming in [[Css keyframes.canvas|Css Keyframes]].

---
# Introduction:
In [[Css]] we can use [[@Keyframes]] to create cool animations, and here you will learn how to build those animations.
# Sequence steps:
In a [[Css]] document, you will need to open a [[@Keyframes]] "section" with a name to create a events sequence that will have certain ==values== in % or with ==from/to==, as the example below:
```
@keyframes (name){
	value(0% - 100% or from/to)
	value(0% - 100% or from/to)
}
```

# Actions:
In the example above you saw how to create the steps, but now you need to know what every step can do in your animation.

---
After the value comes the action, that's a normal [[Style]] manipulation, such as [[Area size atributes]], [[Study/IT/Software/Kernel/Linux/File System/FHS/usr/share/color]], [[Geometry]] changes, etc...
Here are some examples:
```
@keyframes (name){
	0%   {top: 0px; left: 0px; background: red;}  
	25%  {top: 0px; left: 100px; background: blue;}  
	50%  {top: 100px; left: 100px; background: yellow;}  
	75%  {top: 100px; left: 0px; background: green;}  
	100% {top: 0px; left: 0px; background: red;}
}
```

# [[@property]] usage:
There are some limitations to [[@Keyframes]] that can be solved with [[@property]].
There's an example:
```
#fade{
	height: 100px;
	width: 100px;
	background-image: linear-gradient(to bottom left, var(--c1), var(--c2), var(--c3));
	margin: 20px;
	border-radius: 10px;
	animation: 3s fade linear infinite;
}
@keyframes fade{
	0% {
		--c1: blue;
		--c2: red;
		--c3: blue;
	}
	33% {
		--c1: blue;
		--c2: blue;
		--c3: red;
	}
	67% {
		--c1: red;
		--c2: blue;
		--c3: blue;
	}
		100%{
		--c1: blue;
		--c2: red;
		--c3: blue;
	}
}
@property --c1 {
	syntax: "<color>";
	inherits: false;
	initial-value: blue;
}
@property --c2 {
	syntax: "<color>";
	inherits: false;
	initial-value: red;
}
@property --c3{
	syntax: "<color>";
	inherits: false;
	initial-value: blue;
}
```