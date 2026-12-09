---
tags:
  - Math
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fimages.vexels.com%2Fmedia%2Fusers%2F3%2F206175%2Fisolated%2Flists%2F88a500f4193fa6fbe06b2fd507c06d02-quadratic-function-graph.png&f=1&nofb=1&ipt=6cba7b2b40135898f09676ff473d31fcb45e023419270e914404b96bfa7f42db&ipo=images
---

**A mathematical way to determine some output based on a given input and a predetermined relationship.**
 ***
# Introduction:

> [!tip] A example of how a function work:
>$$
>f(x) = 2x + 1\\\\
>f(3) = 2*3 + 1\\\\
>f(3) = 7
>$$
>In here, we get the **input (3)**, and with the **relationship (x2 + 1)** we reach the **output (7).**

| input | relationship | output |
| :---: | :----------: | :----: |
|   3   |    x2 + 1    |   7    |
|   4   |    x2 + 1    |   9    |
|   5   |    x2 + 1    |   11   |

> [!example] Examples of functions:
>-  x² (squaring).
> - x³ +1.
>-  Sine, Cosine and Tangent are functions used in trigonometry.

***
# Naming:
Functions have been used in mathematics for a very long time, and lots of different names and ways of writing functions have come about:

> [!example]
>$$f(x) = x²$$
>In here we have the **function name** $f()$, the **input** $x$ and the **output** that will replace $x²$.

__Sometimes functions has no name:__
$$y = x²$$
***
## Other names:


> [!tip] Some terms to be familiar are:
># Input:
>- Domain.
>- Domain Elements.
>- Independent Variable.
># Relationship:
>- maps to
># Outpur:
>- Range.
>- Image.
>- Range Elements.
>- Dependent Variable.
>- Value of Function.
>>[!exmaple]
>>$z = 2u³$
>>- u is the independent variable.
>>- z is the dependent variable (since depend on u)
>>
$f(4) = 16$
>>- 4 is the argument.
>>- 16 is the value of the function.
>>
>>$h(year) = 20 x year$
>>- h() is the function
>>- year could be called argument, or variable.
>>_For **software** "year" is called the parameter, and the value given to the parameter is called the variable!_

***
# Rules:

>[!tip] Functions relate two sets in a way that:
>- All x elements are related to some y element.
>- x elements are only related to one y, but y elements can be related to any x element.
>
>Because of that, when we place the output into a graph, each x value should be related to a single y value.

***
# Domain, Codomain and Range:

| X:x  | Y: x³  |
| :--: | :----: |
|  -2  |   -8   |
| -0.1 | -0.001 |
|  0   |   0    |
| 1.1  | 1.331  |
|  3   |   27   |
>[!example] In the example:
>- X is the Domain.
>- Y is the Codomain
>- The [[Math/Set|Set]] of elements that get pointed to Y (the actual values produced by the function) is called the Range.
>
>  ```tikz
>\usetikzlibrary{arrows.meta}
>
>% colors for the left figure
>\definecolor{bgA}{HTML}{050818}
>\definecolor{gridc}{HTML}{16224A}
>\definecolor{axisc}{HTML}{C8CCD8}
>\definecolor{curvec}{HTML}{3F6FB5}
>\definecolor{rangec}{HTML}{1E9BE8}
>\definecolor{domc}{HTML}{F28C28}
>
>% colors for the right figure
>\definecolor{bgB}{HTML}{03213A}
>\definecolor{Acol}{HTML}{1F9BE8}
>\definecolor{Bcol}{HTML}{7FD13B}
>\definecolor{rangeB}{HTML}{E8C56A}
>
>\begin{tikzpicture}
>
>%=========================== LEFT: domain and range ===========================
>\begin{scope}[x=1.5cm, y=1.2cm, >={Stealth[length=2.2mm]}, font=\sffamily]
>
>  \draw[gridc, line width=0.3pt, step=0.5] (0,0) grid (5.5,4.4);
>
>  \draw[->, axisc, thick] (-0.2,0) -- (5.7,0)
>        node[below left, text=rangec, font=\Large\itshape\bfseries] {$x$};
>  \draw[->, axisc, thick] (0,-0.2) -- (0,4.7)
>        node[above right, text=axisc, font=\Large\bfseries] {$f(x)$};
>
>  \draw[curvec, very thick, domain=0.7:4.8, samples=120, smooth]
>        plot (\x, {1.2*(\x^3/3 - 3*\x^2 + 8*\x) - 4.3});
>
>  % Range
>  \draw[rangec!70] (-0.6,3.7)  -- (2,3.7);
>  \draw[rangec!70] (-0.6,0.79) -- (0.7,0.79);
>  \draw[<->, rangec, thick] (-0.6,0.79) -- (-0.6,3.7);
>  \node[rangec, left, font=\large] at (-0.65,2.25) {Range};
>
>  % Domain
>  \draw[domc!70] (0.7,-0.65) -- (0.7,0.79);
>  \draw[domc!70] (4.8,-0.65) -- (4.8,3.07);
>  \draw[<->, domc, thick] (0.7,-0.65) -- (4.8,-0.65)
>        node[midway, fill=bgA, text=domc, font=\large] {Domain};
>\end{scope}
>
>%=========================== RIGHT: mapping A -> B ============================
>\begin{scope}[shift={(9.1cm,1.8cm)}, x=1cm, y=1cm, >={Stealth[length=2mm]}, font=\ttfamily]
>
>
>  % title
>  \node[Bcol!60!Acol, font=\Huge] at (1.2,4.2) {X};
>  \draw[->, Acol, thick] (2.1,4.2) -- (3.3,4.2);
>  \node[Acol, font=\Huge, anchor=west] at (3.6,4.2) {2x+1};
>
>  % sets
>  \draw[Acol, fill=Acol!35, fill opacity=0.6] (1.2,0) ellipse [x radius=1.2, y radius=3];
>  \draw[Bcol!50!black, fill=gray!50!Bcol!40!black, fill opacity=0.8]
>        (5,0) ellipse [x radius=1.1, y radius=3.3];
>  \node[Acol, font=\Huge] at (1.2,3.4) {A};
>  \node[Bcol, font=\Huge] at (5,3.7) {B};
>
>  % elements
>  \foreach \k in {1,2,3,4}
>    \node (a\k) at (1.2, {1.05-0.7*(\k-1)}) {\k};
>  \foreach \n in {1,...,10}
>    \node (b\n) at (5, {2.79-0.62*(\n-1)}) {\n};
>
>  % mapping f(x) = 2x+1
>  \foreach \k/\v in {1/3, 2/5, 3/7, 4/9}
>    \draw[->, Acol!80!black, thick] (a\k.east) -- (b\v.west);
>
>  % range
>  \node[rangeB, font=\LARGE, anchor=west] (R) at (7.2,0.2) {Range};
>  \node[rangeB, font=\itshape\small, anchor=west] at (7.2,-0.35) {(or Image)};
>  \foreach \v in {3,5,7,9}
>    \draw[rangeB!80, thin] (b\v.east) ++(0.15,0) -- (R.west);
>
>  \node[Acol, font=\Large] at (1.2,-3.75) {Domain};
>  \node[Bcol, font=\Large] at (5,-3.75) {Codomain};
>\end{scope}
>
>\end{tikzpicture}
>```

***
# Ordered Pairs:
Write the **input** and the **output** of a function as an ordered pair:
$$(x,f(x)\\(4,16)$$
***
## Set of Ordered Pairs:

A function can then be defined as a [[Math/Set|Set]] of ordered pairs:

> [!example] 
>  {(2,4),(3,5),(7,3)}
>"2 is related to 4", "3 is related to 5" and "7 is related 3".

>[!tip] Also, notice that:
>- the domain is **{2,3,7}** (the input values)
>- and the range is **{4,5,3}** (the output values)
>
>But the function has to be **single valued**, so we also say
>
> __"if it contains (a, b) and (a, c), then b must equal c"__
>
>Which is just a way of saying that an input of "a" cannot produce two different results.

***
# Function in pieces:
We can create functions that behave differently depending on the input value.

> [!example]
>  - When less than 0, return 5.
>- When equal or greater than 0, square it.
>```tikz
>\usetikzlibrary{arrows.meta}
>
>\definecolor{gridc}{HTML}{C9E3F0}
>\definecolor{curvec}{HTML}{1E9BE8}
>\definecolor{dotc}{HTML}{2E9B4E}
>
>\begin{tikzpicture}[x=1cm, y=0.8cm, >={Stealth[length=2.5mm]}]
>
>  % grid
>  \draw[gridc, thin, step=1] (-3.5,-1) grid (2.5,7);
>
>  % axes
>  \draw[->, thick] (-3.5,0) -- (2.8,0)
>        node[below right, font=\Huge\bfseries\itshape] {x};
>  \draw[->, thick] (0,-1) -- (0,7.4)
>        node[above left, font=\Huge\bfseries\itshape] {y};
>
>  % piece 1: y = 5 for x < 0
>  \draw[curvec, very thick] (-3.5,5) -- (0,5);
>  \node[curvec, font=\large] at (-2.4,5.7) {y=5};
>
>  % piece 2: y = x^2 for x >= 0 (arrow at the end)
>  \draw[curvec, very thick, ->, domain=0:2.4, samples=60, smooth]
>        plot (\x, {\x*\x});
>  \node[curvec, font=\large, rotate=72] at (2.2,3.2) {y\,=\,$x^2$};
>
>  % endpoint markers
>  \filldraw[fill=white, draw=dotc, thick] (0,5) circle (3pt);  % open: x = 0 excluded
>  \filldraw[fill=dotc,  draw=dotc]        (0,0) circle (3pt);  % closed: x = 0 included
>
>\end{tikzpicture}
>```

Some possible values:

|  x  |  y  |
| :-: | :-: |
| -3  |  5  |
| -1  |  5  |
|  0  |  0  |
|  2  |  4  |
|  4  | 16  |
***
# Explicit vs Implicit:

Explicit is when the function shows us how to go directly from x to y:
$$y = x³ - 3$$
Implicit is when it is not given directly:
$$x² - 3xy + y³ = 0$$

![[IT/Software/coding/Web Development/Front End/Js/Programming Fundamentals/Functions#Arrow]]