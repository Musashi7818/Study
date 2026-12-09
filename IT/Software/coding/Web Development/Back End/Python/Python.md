---
tags:
  - ProgramingLanguage
  - Code
---
# What is:
[[Python]] [is a popular](https://www.w3schools.com/python/python_intro.asp#:~:text=Python%20is%20a%20popular%20programming%20language%2E%20It%20was%20created%20by%20Guido%20van%20Rossum%2C%20and%20released%20in%201991) [[programming language]]. [It was created by](https://www.w3schools.com/python/python_intro.asp#:~:text=Python%20is%20a%20popular%20programming%20language%2E%20It%20was%20created%20by%20Guido%20van%20Rossum%2C%20and%20released%20in%201991) [[Guido van Rossum]], [and released in ](https://www.w3schools.com/python/python_intro.asp#:~:text=Python%20is%20a%20popular%20programming%20language%2E%20It%20was%20created%20by%20Guido%20van%20Rossum%2C%20and%20released%20in%201991)[[1991]].

```sh
python3
```

```sh
python3 --version
```

```py
print("Hello World")
```

# [[Indentation]]:
Indentation refers to the spaces at the beginning of a code line.
```py
if 5 > 2:
	print("Five is greater than two!")
else:
	print("Five isn't greater than two!")
```

# [[Variable]]s:

```py
x = 5
y = "hello world"
print(x)
print(y)
```

```py
x, y, z = "Orange", "Banana", "Cherry"
print(x, y, z)
```

```py
fruits = ["apple", "banana", "cherry"]
x, y, z = fruits
print(x, y, z)
```

## [[Global Variable]]s:

```py
x = "awsome"

def myfunc():
	print("Python is " + x)
	
myfunc()
```

```py
def myfunc():
	global x
	x = "fantastic"
myfunc()

print("Python is " + x)
```

# [[Comments]]:

```py
# This is a comments.
print("Hello World!")
```

```py
"""
This is a comment
written in
more than just one line
"""
print("Hello World!")
```


# print:

```py
print("Hello World!", end="")
print("This is two lines code in one line output!")
```

```py
print(2*5)
```

```py
x = 5
y = "Jhon"
print(type(x))
print(type(y))
```
# [[Data Type]]s:

## String:
`Text`

```py
x = string("Hello World")
print(x)
print(type(x))
```

## Numeric:
`int`, `float`, `complex`

```py
x = int(20)
print(x)
print(type(x))
```

```py
x = float(20.5)
print(x)
print(type(x))
```

```py
x = complex(1j)
print(x)
print(type(x))
```
## Sequence
`list`, `tuple`, `range`

```py
x = list(("apple", "banana", "cherry"))
print(x)
print(type(x))
```

```py
x = table(("apple", "banana", "cherry"))
print(x)
print(type(x))
```

```py
x = range(6)
print(x)
print(list(x))
```

## Mapping:
`dict`

```
>>> x = dict(name="Jhon", age=36)
>>> print(x)
>>> print(type(x))

{'name': 'Jhon', 'age:' 36}
<class 'dict'>
```
## Set:
`set`, `frozenset`

```
>>> x = set(("apple", "banana", "cherry"))
>>> print(x)
>>> print(type(x))

{'banana', 'cherry', 'apple'}
<class 'set'>
```

```
>>> x = frozenset(("apple", "banana", 'cherry"))
>>> print(x)
>>> print(type(x))

frozenset({'cherry', 'banana', 'apple'})
<class 'frozenset'>
```

## boolean:
`bool`

```
>>> x = bool(5)
>>> print(x)
>>> print(type(x))

True
<class 'bool'>
```
## binary:
`bytes` `byterray` `memoryview` 

```
>>> x = bytes(5)
>>> print(x)
>>> print(type(x))

b'\x00\x00\x00\x00\x00'
<class 'bytes'>
```

```
>>> x = byterray(5)
>>> print(x)
>>> print(type(x))

byterray('b\x00\x00\x00\x00\x00\')
<class 'byterray'>
```

```
>>> x = memoryview(bytes(5))
>>> print(x)
>>> print(type(x))

<memory at 0x013D8FA0>
<class 'memoryview'>
```

## none:
`none`

```
>>> x = None
>>> print(x)
>>> print(type(x))

None
<class 'NoneType'
```

type()

# [[Array]]s:
```
>>> a = "Hello, World!"  
>>> print(a[1])

e
```

# [[Loop]]ing:

```
>>> for x in "banana":
>>> 	print(x)

b
a
n
a
n
a
```

# checking:

```
>>> txt = "The best things in life are free!"
>>> print("free" in txt)

True
```

```
>>> txt = "The best things in life are free!"
>>> print("expensive" not in txt)

True
```

# slicing:

```
>>> b = "Hello, World!"
>>> print(b[2:5])

llo
```

## negative:

```
>>> b = "Hello, World!"
>>> print(b[-5:-2])

orl
```

# Modify Strings:

## Uppercase

```
>>> a = "Hello, World!"
>>> print(a.upper())

HELLO, WORLD!
```

## Lowercase

```
>>> a = "Hello, World!"
>>> print(a.lower())

hello, world!
```

## Replace:

```
>>> a = "Hello, World!"
>>> print(a.replace("H", "J"))

Jello, World!
```

## split:

```
>>> a = "Hello, World!"
>>> print(a.split(","))

['Hello', 'World!']
```

## 