---
tags:
  - Math
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn3d.iconscout.com%2F3d%2Fpremium%2Fthumb%2Fsets-in-mathematics-10375406-8470481.png&f=1&nofb=1&ipt=68b541205ac12eb565ec7b790d6607546b2bb32867b2c8c640a79fce0ae35ba7&ipo=images
---
**A collection of things.**

***
# Introduction.
A set is defined by a collection of things, separated by "," and  contained by "{}":
$$\set{a,b, c}$$
A set is normally defined with uppercase letters, while it's content are represented with lowercase letters:
$$A = \set{a}$$
In the example, the *element* **a** is inside the *set* **A**.

Two sets are equal if they have the same values, no matter the order:
$$
A = \set{a, b, c}\\
B = \Set{c, b, a}\\
A = B
$$
***
# Subsets:
It's also possible to find a set inside another one:
$$B = \set{A = \set{1,2,3}}$$
```tikz
\usetikzlibrary{arrows.meta}

\definecolor{bg}{HTML}{050B1E}
\definecolor{Bfill}{HTML}{1E9BE8}
\definecolor{Bdark}{HTML}{1B5FA8}
\definecolor{Afill}{HTML}{4F86B8}
\definecolor{Ared}{HTML}{E8404A}

\begin{tikzpicture}[x=1cm, y=1cm, font=\sffamily]

  % background
  \fill[bg] (-0.4,-1.1) rectangle (7.4,4.4);

  % set B (outer ellipse)
  \draw[Bfill!60!white, thick, fill=Bfill] (3.5,2) ellipse [x radius=3.5, y radius=2.1];

  % subset A (inner ellipse)
  \draw[Ared, thick, fill=Afill] (2.2,1.9) ellipse [x radius=1.9, y radius=1.05];

  % elements of A
  \node[white, font=\LARGE] at (0.95,2.0) {1};
  \node[white, font=\LARGE] at (2.1,2.35) {2};
  \node[white, font=\LARGE] at (3.15,2.25) {3};

  % set names
  \node[Bdark, font=\Huge\bfseries] at (3.5,3.55) {B};
  \node[Ared,  font=\Huge\bfseries] at (2.2,1.15) {A};

  % labels with pointers
  \node[Ared, font=\large\itshape] (sub) at (1.3,-0.5) {Subset};
  \draw[Ared, thin] (1.3,-0.2) -- (1.3,0.95);

  \node[Bdark, font=\large\itshape] (set) at (5.2,-0.5) {Set};
  \draw[Bdark, thin] (5.2,-0.2) -- (5.2,0.85);

\end{tikzpicture}
```
## Proper Subsets:
A is a **proper** subset of B if and only if every element of A is also in B, and there exists **at least one element** in B that is **not** in A:
$$B = \set{A = \set{1,2,3}, 4, 5}$$

```tikz
\usetikzlibrary{arrows.meta}

\definecolor{bg}{HTML}{050B1E}
\definecolor{Bfill}{HTML}{1E9BE8}
\definecolor{Bdark}{HTML}{1B5FA8}
\definecolor{Afill}{HTML}{4F86B8}
\definecolor{Ared}{HTML}{E8404A}

\begin{tikzpicture}[x=1cm, y=1cm, font=\sffamily]

  % background
  \fill[bg] (-0.4,-1.1) rectangle (7.4,4.4);

  % set B (outer ellipse)
  \draw[Bfill!60!white, thick, fill=Bfill] (3.5,2) ellipse [x radius=3.5, y radius=2.1];

  % subset A (inner ellipse)
  \draw[Ared, thick, fill=Afill] (2.2,1.9) ellipse [x radius=1.9, y radius=1.05];

  % elements of A
  \node[white, font=\LARGE] at (0.95,2.0) {1};
  \node[white, font=\LARGE] at (2.1,2.35) {2};
  \node[white, font=\LARGE] at (3.15,2.25) {3};

  % elements of B that are not in A
  \node[white, font=\LARGE] at (4.7,2.45) {4};
  \node[white, font=\LARGE] at (6.0,1.7)  {5};

  % set names
  \node[Bdark, font=\Huge\bfseries] at (3.5,3.55) {B};
  \node[Ared,  font=\Huge\bfseries] at (2.2,1.15) {A};

  % labels with pointers
  \node[Ared, font=\large\itshape] (sub) at (1.3,-0.5) {Subset};
  \draw[Ared, thin] (1.3,-0.2) -- (1.3,0.95);

  \node[Bdark, font=\large\itshape] (set) at (5.2,-0.5) {Set};
  \draw[Bdark, thin] (5.2,-0.2) -- (5.2,0.85);

\end{tikzpicture}
```
***
# Symbols:

***
## Contains:
There's two variance of the *contains* symbol:

The $\subseteq$ symbol determine that something is a subset of other thing:
$$
A \subseteq B\\
A \not\subseteq B
$$
While the $\subset$ tells that something is a proper subset of:
$$
A \subset B\\
A \not\subset B
$$
***
## In:
To define if some element is inside a set, use the symbol $\in$:
$$
4 \in B\\
B \ni 4\\
80 \not\in B\\
B \not\ni 80
$$
***
## Null: 
It's also possible to a set to have a null value, represented by $\emptyset$.

***
## Empty:
An set can also be empty, represented by $\set{}$.

The empty set is a subset of every set, including itself.

***

# Order/Cardinality:
That's how we call the size of the set.

Ex:
In $A = \set{10, 20, 30, 40}$, A has an order of 4.

***
# Notation:
We can also build a set by describing what's in it:
$$
\set{x | x>0}
$$
This method looks like a [[IT/Software/coding/Web Development/Front End/Js/Programming Fundamentals/Functions|function]] of a program.

That's specially useful while dealing with pieced sets:
$$
\set{x \in \mathbb{R}|x\le2\ or\ x>3}
$$
```tikz
\usetikzlibrary{arrows.meta}

\definecolor{linec}{HTML}{2E9B4E}
\definecolor{axisc}{HTML}{2A8FD6}

\begin{tikzpicture}[x=1cm, y=1cm]

  % thin blue number line (the whole axis)
  \draw[axisc, thin] (0,0) -- (9,0);

  % tick marks and labels at 2 and 3
  \draw[axisc, thin] (3.5,-0.5) -- (3.5,0.5);
  \draw[axisc, thin] (5.5,-0.5) -- (5.5,0.5);
  \node[above, font=\large] at (3.5,0.5) {2};
  \node[above, font=\large] at (5.5,0.5) {3};

  % green thick pieces, with arrows at the outer ends
  \draw[linec, line width=2pt, -{Triangle[length=4mm, width=5mm]}] (3.5,0) -- (0,0);
  \draw[linec, line width=2pt, -{Triangle[length=4mm, width=5mm]}] (5.5,0) -- (9,0);

  % endpoint markers
  \filldraw[fill=linec, draw=linec] (3.5,0) circle (4.5pt);            % closed: 2 included
  \filldraw[fill=white, draw=axisc, thick] (5.5,0) circle (4.5pt);     % open: 3 excluded

\end{tikzpicture}
```
***
## Type of number:
It's also possible to filter based on the [[|type of the number]]:
$$
\set{x\in\mathbb{R}|x\ge3}
$$
***
## Defining a Domain:
The notation is commonly used to define a [[Math/Functions#Domain, Codomain and Range|domain]]:

Ex:
The domain of $1/x$:
$1/x$ is undefined at $x=0$ (because $1/0$ isn't true)

So we mus exclude $x = 0$ from the domain:

$$
Dom(1/x) = \set{x \in \mathbb{R}\ |\ x \not= 0}
$$
The domain of $g(x)=1/(x-1)$:
$1/(x-1) is undefined at $x=1$, so we must exclude it from the domain:
$$
Dom(g(x)) = \set{x \in \mathbb{R}\ |\ x \not= 1}
$$
The domain of $\sqrt{x}$:
Is all the Real numbers from 0 onward, because we can't take the square root of a negative number (unless we use [[|Imaginary Numbers]], which isn't the case).

We can define as:
$$
Dom(\sqrt{x}) = \set{x \in \mathbb{R}\ |\ x \ge 0}
$$
The domain of $f(x) = x/(x² - 1)$:
To avoid dividing by zero, we need : $x² - 1 \not= 0$.

So, we define as:
$$Dom(f(x)) = \set{x \in \mathbb{R}\ |\ x \not= 1,\ x \not= -1}$$
# Mandelbrot Set:

https://www.mathsisfun.com/numbers/mandelbrot.html
