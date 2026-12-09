---
tags:
  - Math
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Ftse2.mm.bing.net%2Fth%2Fid%2FOIP.eSV4xlJqlzdGQcz8CLi_7wHaFC%3Fr%3D0%26pid%3DApi&f=1&ipt=4bcf40bd7193ca3b49484850dc2bbe8abe219f4ebd9f6db3b01a24b715e12229&ipo=images
---
Numbers are logic quantifier elements that are used to represent real things into readable mathematical notation.

***
# Introduction:

```tikz
\definecolor{Cfill}{HTML}{EAEEF9}
\definecolor{Ifill}{HTML}{DDFBEF}
\definecolor{Rfill}{HTML}{C2F8D2}
\definecolor{Qfill}{HTML}{D3F8B5}
\definecolor{Zfill}{HTML}{BCD1F5}
\definecolor{Nfill}{HTML}{D0DFF7}
\definecolor{symcol}{HTML}{0B3D91}
\definecolor{labcol}{HTML}{444444}
\definecolor{numcol}{HTML}{B3261E}

\begin{tikzpicture}[
    x=1cm, y=1cm,
    set/.style={draw=gray!70, line width=0.4pt},
    sym/.style={font=\Large\bfseries, text=symcol},
    lab/.style={font=\ttfamily\itshape\small, text=labcol},
    num/.style={font=\small, text=numcol}
  ]

  % background

  % ---------- sets, from the largest to the smallest ----------
  \draw[set, fill=Cfill] (8.1,6.4)  ellipse [x radius=8.1, y radius=6.4];   % Complex
  \draw[set, fill=Ifill] (8.2,3.0)  ellipse [x radius=5.7, y radius=2.5];   % Imaginary
  \draw[set, fill=Rfill] (8.4,8.8)  ellipse [x radius=5.75, y radius=2.55]; % Real
  \draw[set, fill=Qfill] (9.3,8.9)  ellipse [x radius=4.65, y radius=2.1];  % Rational
  \draw[set, fill=Zfill] (10.5,8.9) ellipse [x radius=2.9,  y radius=1.6];  % Integer
  \draw[set, fill=Nfill] (11.7,8.9) ellipse [x radius=1.5,  y radius=1.25]; % Natural

  % ---------- Natural ----------
  \node[sym] at (11.7,9.8)  {N};
  \node[lab] at (11.7,9.25) {Natural};
  \node[num] at (11.1,8.55) {1};
  \node[num] at (11.7,8.55) {2};
  \node[num] at (12.3,8.55) {7};

  % ---------- Integer (not natural) ----------
  \node[sym] at (8.6,9.7)  {Z};
  \node[lab] at (8.6,9.2)  {Integer};
  \node[num] at (8.1,8.55) {$-3$};
  \node[num] at (8.9,8.55) {$-1$};
  \node[num] at (9.6,8.55) {$0$};

  % ---------- Rational (not integer) ----------
  \node[sym] at (6.1,9.85) {Q};
  \node[lab] at (6.1,9.35) {Rational};
  \node[num] at (5.5,8.7)  {$\frac{1}{2}$};
  \node[num] at (6.9,8.7)  {$-\frac{3}{4}$};
  \node[num] at (6.2,8.0)  {$0.333\ldots$};

  % ---------- Real (not rational) ----------
  \node[sym] at (3.65,9.5) {R};
  \node[lab] at (3.65,9.0) {Real};
  \node[num] at (3.3,8.4)  {$\sqrt{2}$};
  \node[num] at (4.2,8.4)  {$\pi$};
  \node[num] at (3.75,7.8) {$e$};

  % ---------- Complex (not real) ----------
  \node[sym] at (1.5,7.6)  {C};
  \node[lab] at (1.5,7.05) {Complex};
  \node[num] at (1.6,6.4)  {$2+3i$};
  \node[num] at (14.7,7.4) {$1+2i$};
  \node[num] at (8.4,12.05){$-1-i$};

  % ---------- Imaginary ----------
  \node[sym] at (8.2,4.0)  {I};
  \node[lab] at (8.2,3.4)  {Imaginary};
  \node[num] at (5.6,2.5)  {$i$};
  \node[num] at (7.2,2.5)  {$-2i$};
  \node[num] at (8.9,2.5)  {$\frac{3}{2}i$};
  \node[num] at (10.8,2.5) {$\pi i$};

\end{tikzpicture}
```

***
# Natural Numbers:
**The simplest ones.**

Those are the numbers that we use on most of things of our life:
- Days, Months and Years.
- Food.
- Existing inter things...
$$\set{0,\ 1,\ 2,\ 3,\ 4\ ...}$$

```tikz
\usetikzlibrary{arrows.meta}

\definecolor{linec}{HTML}{2E9B4E}
\definecolor{axisc}{HTML}{2A8FD6}

\begin{tikzpicture}[x=1cm, y=1cm]

  % thin blue number line (the whole axis)
  \draw[axisc, thin] (-2.5,0) -- (6.5,0);

  % tick marks and labels at 2 and 3
  \draw[axisc, thin] (0,-0.5) -- (0,0.5);
  \draw[axisc, thin] (1,-0.5) -- (1,0.5);
  \draw[axisc, thin] (2,-0.5) -- (2,0.5);
  \draw[axisc, thin] (3,-0.5) -- (3,0.5);
  \draw[axisc, thin] (4,-0.5) -- (4,0.5);
  \node[above, font=\large] at (0,0.5) {0};
  \node[above, font=\large] at (1,0.5) {1};
  \node[above, font=\large] at (2,0.5) {2};
  \node[above, font=\large] at (3,0.5) {3};
  \node[above, font=\large] at (4,0.5) {4};

  % green thick pieces, with arrows at the outer ends
  \draw[linec, line width=2pt] (0,0) -- (4,0);

  % endpoint markers

\end{tikzpicture}
```
***
# Integer Numbers:
**No comma.**

Those are the numbers that don't have comma, but can be negative.

They are used to calculate anything that can be negative:
- Temperature.
- Some physic calculations.
$$\set{-3,\ -2,\ -1,\ 0,\ 1,\ 2,\ 3\ ...}$$
```tikz
\usetikzlibrary{arrows.meta}

\definecolor{linec}{HTML}{2E9B4E}
\definecolor{axisc}{HTML}{2A8FD6}

\begin{tikzpicture}[x=1cm, y=1cm]

  % thin blue number line (the whole axis)
  \draw[axisc, thin] (-4.0,0) -- (5,0);

  % tick marks and labels at 2 and 3
  \draw[axisc, thin] (-3,-0.5) -- (-3,0.5);
  \draw[axisc, thin] (-2,-0.5) -- (-2,0.5);
  \draw[axisc, thin] (-1,-0.5) -- (-1,0.5);
  \draw[axisc, thin] (-0,-0.5) -- (-0,0.5);
  \draw[axisc, thin] (1.0,-0.5) -- (1.0,0.5);
  \draw[axisc, thin] (2.0,-0.5) -- (2.0,0.5);
  \draw[axisc, thin] (3.0,-0.5) -- (3.0,0.5);
  \draw[axisc, thin] (4.0,-0.5) -- (4.0,0.5);
  \node[above, font=\large] at (-3,0.5) {-3};
  \node[above, font=\large] at (-2,0.5) {-2};
  \node[above, font=\large] at (-1,0.5) {-1};
  \node[above, font=\large] at (0,0.5) {0};
  \node[above, font=\large] at (1.0,0.5) {1};
  \node[above, font=\large] at (2.0,0.5) {2};
  \node[above, font=\large] at (3.0,0.5) {3};
  \node[above, font=\large] at (4.0,0.5) {4};

  % green thick pieces, with arrows at the outer ends
  \draw[linec, line width=2pt] (-3,0) -- (4,0);

  % endpoint markers

\end{tikzpicture}
```
***
# Rational Numbers:
**With comma.**

With the integer numbers, the rational numbers are the ones that can be divided a infinite number of times, **and** are defined in a non-infinite expression, or in a fraction.

Used to calculate things with more specificity:
- Money.
- Height.
- Fractions.
$$\set{-1,\ -0.5,\ 0,\ \frac{1}{2},\ 1,\ 2.3333,\ \frac{1}{3},\ 5}$$
```tikz
\usetikzlibrary{arrows.meta}

\definecolor{linec}{HTML}{2E9B4E}
\definecolor{axisc}{HTML}{2A8FD6}

\begin{tikzpicture}[x=1cm, y=1cm]

  % thin blue number line (the whole axis)
  \draw[axisc, thin] (-4.0,0) -- (5,0);

  % tick marks and labels at 2 and 3
  \draw[axisc, thin] (-3,-0.5) -- (-3,0.5);
  \draw[axisc, thin] (-2,-0.5) -- (-2,0.5);
  \draw[axisc, thin] (-1,-0.5) -- (-1,0.5);
  \draw[axisc, thin] (-0,-0.5) -- (-0,0.5);
  \draw[axisc, thin] (1.0,-0.5) -- (1.0,0.5);
  \draw[axisc, thin] (2.0,-0.5) -- (2.0,0.5);
  \draw[axisc, thin] (3.0,-0.5) -- (3.0,0.5);
  \draw[axisc, thin] (4.0,-0.5) -- (4.0,0.5);
  \node[above, font=\large] at (-3,0.5) {-1};
  \node[above, font=\large] at (-2,0.5) {-0.5};
  \node[above, font=\large] at (-1,0.5) {0};
  \node[above, font=\large] at (0,0.5) {$\frac12$};
  \node[above, font=\large] at (1.0,0.5) {1};
  \node[above, font=\large] at (2.0,0.5) {2.3333};
  \node[above, font=\large] at (3.0,0.5) {$\frac13$};
  \node[above, font=\large] at (4.0,0.5) {5};

  % green thick pieces, with arrows at the outer ends
  \draw[linec, line width=2pt] (-3,0) -- (4,0);

  % endpoint markers

\end{tikzpicture}
```
***
# Irrational Numbers:
Are number that, differently from Rational Numbers, can't be defined by a fraction or a non-infinite expression.


$$\set{\sqrt{2},\ \pi,\ e\ ...}$$
```tikz
\usetikzlibrary{arrows.meta}

\definecolor{linec}{HTML}{2E9B4E}
\definecolor{axisc}{HTML}{2A8FD6}

\begin{tikzpicture}[x=1cm, y=1cm]

  % thin blue number line (the whole axis)
  \draw[axisc, thin] (-4.0,0) -- (5,0);

  % tick marks and labels at 2 and 3
  \draw[axisc, thin] (-3.0,-0.5) -- (-3.0,0.5);
  \draw[axisc, thin] (0.0,-0.5) -- (0.0,0.5);
  \draw[axisc, thin] (3.0,-0.5) -- (3.0,0.5);
  \node[above, font=\large] at (-3.0,0.5) {$\sqrt{2}$};
  \node[above, font=\large] at (0.0,0.5) {$\pi$};
  \node[above, font=\large] at (3.0,0.5) {e};

  % green thick pieces, with arrows at the outer ends
  \draw[linec, line width=2pt] (-3,0) -- (3,0);

  % endpoint markers

\end{tikzpicture}
```
***
# Real Numbers:
The Real Numbers set includes all Rational and Irrational Numbers.

$$\set{-2,\ 0,\ 1.5,\ \pi,\ \frac{12}{5}}$$
```tikz
\usetikzlibrary{arrows.meta}

\definecolor{linec}{HTML}{2E9B4E}
\definecolor{axisc}{HTML}{2A8FD6}

\begin{tikzpicture}[x=1cm, y=1cm]

  % thin blue number line (the whole axis)
  \draw[axisc, thin] (-4.0,0) -- (5,0);

  % tick marks and labels at 2 and 3
  \draw[axisc, thin] (-1,-0.5) -- (-1,0.5);
  \draw[axisc, thin] (-0,-0.5) -- (-0,0.5);
  \draw[axisc, thin] (1.0,-0.5) -- (1.0,0.5);
  \draw[axisc, thin] (2.0,-0.5) -- (2.0,0.5);
  \draw[axisc, thin] (3.0,-0.5) -- (3.0,0.5);
  \node[above, font=\large] at (-1,0.5) {-2};
  \node[above, font=\large] at (0,0.5) {0};
  \node[above, font=\large] at (1.0,0.5) {1.5};
  \node[above, font=\large] at (2.0,0.5) {$\pi$};
  \node[above, font=\large] at (3.0,0.5) {$\frac{12}{5}$};

  % green thick pieces, with arrows at the outer ends
  \draw[linec, line width=2pt] (-1,0) -- (3,0);

  % endpoint markers

\end{tikzpicture}
```
***
# Imaginary Numbers:
In here a hole new world opens.

It start with a simple question, what's the result to $\sqrt{-1}$?

For centuries this was a non-mathematical thing.

But nowadays we read it a a hole new thing, we replace it to $i$.

Because of that, we have:
$$
i * i = -1\\
-1 * i = -i\\
-i * i = 1\\
1 * i = i
$$

```tikz
\usetikzlibrary{arrows.meta}

\definecolor{linec}{HTML}{2E9B4E}
\definecolor{linec2}{HTML}{FE2706}
\definecolor{axisc}{HTML}{2A8FD6}

\begin{tikzpicture}[x=1cm, y=1cm]

  % thin blue number line (the whole axis)
  \draw[axisc, thin] (-5,0) -- (5,0);
  \draw[axisc, thin] (0,5) -- (0,-5);
  
  % circle
  \draw[axisc, thin] (0,0)  ellipse [x radius=2, y radius=2];   % Complex

  % tick marks and labels at i.
  \draw[axisc, thin] (-0.5,-2) -- (0.5,-2);
  \draw[axisc, thin] (-0.5,-4) -- (0.5,-4);
  \draw[axisc, thin] (-0.5,2) -- (0.5,2);
  \draw[axisc, thin] (-0.5,4) -- (0.5,4);
  \node[above, font=\large] at (1.2,1.8) {$i$};
  \node[above, font=\large] at (1.2,3.8) {$2i$};
  \node[above, font=\large] at (1,-2.3) {$-i$};
  \node[above, font=\large] at (1,-4.3) {$-2i$};

% normal tick marks and labels.
\draw[axisc, thin] (2,-0.5) -- (2,0.5);
\draw[axisc, thin] (4,-0.5) -- (4,0.5);
\draw[axisc, thin] (-2,-0.5) -- (-2,0.5);
\draw[axisc, thin] (-4,-0.5) -- (-4,0.5);
\node[above, font=\large] at (2,0.6) {1};
\node[above, font=\large] at (-2,0.6) {-1};

  % green thick line
  \draw[linec, line width=2pt] (-2,0) -- (2,0);
  
  % red thick line
  \draw[linec2, line width=2pt] (0,2) -- (0,-2);

  % endpoint markers

\end{tikzpicture}
```
Imaginary number are really are really useful on most imaginable things:
- Design Airplanes.
- Special Effects in Movies.
- Waves Analyze.

***
## History:

- Heron of  Alexandria (60 AD)
	$$h = \sqrt{c²-\frac{(a-b)²}{2}}$$
	==🟡CORRECT THIS SHIT LATER!!
	https://cklixx.people.wm.edu/teaching/math400/Complex.pdf
	```tikz
	\definecolor{facec}{HTML}{E8C9BC}
	\definecolor{edgec}{HTML}{B8836F}
	
	\begin{tikzpicture}[
	    x={(1.6cm,-0.5cm)},
	    y={(-1.6cm,-0.5cm)},
	    z={(0cm,2.2cm)}
	  ]
	  % ---------- sizes ----------
	  \pgfmathsetmacro{\a}{2.0}              % base side
	  \pgfmathsetmacro{\s}{0.7}              % top side
	  \pgfmathsetmacro{\h}{1.1}              % height
	  \pgfmathsetmacro{\d}{(\a-\s)/2}        % horizontal offset (this is b)
	  \pgfmathsetmacro{\e}{\d+\s}            % far edge of the top square
	  \pgfmathsetmacro{\mida}{\a/2}
	  \pgfmathsetmacro{\midd}{(\e+\a)/2}
	  \pgfmathsetmacro{\midh}{\h/2}
	  \pgfmathsetmacro{\midc}{(\a+\e)/2}
	
	  % ---------- visible faces ----------
	  \filldraw[fill=facec, draw=edgec, fill opacity=0]
	        (0,\a,0) -- (\a,\a,0) -- (\e,\e,\h) -- (\d,\e,\h) -- cycle;      % front-left face
	  \filldraw[fill=facec, draw=edgec, fill opacity=0]
	        (\a,0,0) -- (\a,\a,0) -- (\e,\e,\h) -- (\e,\d,\h) -- cycle;      % front-right face
	  \filldraw[fill=facec!70!white, draw=edgec, fill opacity=0]
	        (\d,\d,\h) -- (\e,\d,\h) -- (\e,\e,\h) -- (\d,\e,\h) -- cycle;   % top face
	
	  % ---------- hidden edges (dashed) ----------
	  \draw[edgec, dashed] (0,0,0) -- (\a,0,0);
	  \draw[edgec, dashed] (0,0,0) -- (0,\a,0);
	  \draw[edgec, dashed] (0,0,0) -- (\d,\d,\h);
	  \draw[edgec] (0,\a,0) -- (\d,\e,\h);
	  \draw[edgec] (\a,0,0) -- (\e,\d,\h);
	
	  % ---------- height h (dashed) ----------
	  \draw[dashed] (\e,\e,\h) -- (\e,\e,0);
	  \node[left] at (\e,\e,\midh) {$h$};
	
	  % ---------- b and x (dotted, on the base) ----------
	  \draw[dotted, thick] (\e,\e,0) -- (\a,\e,0);
	  \draw[dotted, thick] (\e,\e,0) -- (\a,\a,0);
	  \node[above] at (\midd,\e,0) {\small $b$};
	  \node[below] at (\midd,\midd,0) {\small $x$};
	
	  % ---------- a and c ----------
	  \node[below] at (\mida,\a,0) {$a$};
	  \node[right] at (\midc,\midc,{\h/2}) {$c$};
	\end{tikzpicture}
	```
- [Luca Pacioli](https://en.wikipedia.org/wiki/Luca_Pacioli) (1447 - 1517) Italian.
	![Luca Pacioli|178](https://thumb.wikimedia.org/wikipedia/commons/thumb/2/2a/Pacioli.jpg/250px-Pacioli.jpg?utm_source=en.wikipedia.org&utm_campaign=parser&utm_content=thumbnail)
	Leonardo da Vinci math teacher.
	Father of accounting and bookkeeping.
	His first published book was _[Summa de arithmetica, geometria, Proportioni et proportionalita](https://en.wikipedia.org/wiki/Summa_de_arithmetica "Summa de arithmetica")_, in 1494.
		It contains a comprehensive summary of Renaissance mathematics, including piratical arithmetic, basic algebra, basic geometry and accounting, written for use as a textbook and reference work.
		In it, there's a section on the cubic, an equation that we know today as:
		$ax³ + bx² + cx + d = 0$.
	The general solution to this equation has been tried for at least 40000 years.
	He ended with the solution to the cubic equation is impossible.
	But, note that without the $x³$ term, the equation is just a quadratic:
	$ax² + bx + c = 0$.
	An equation solved thousand of years early:
	$$
	\frac{-b\pm\sqrt{b²-4ac}}{2a}
	$$
	Which returns two solutions, a positive and a negative one.
	And, for thousand of years, mathematicians ignored the negative.
- [Scipione del Ferro](https://en.wikipedia.org/wiki/Scipione_del_Ferro) (1465 - 1526)
	A mathematics professor of the university of Apollonian.
	Some time around 1510, he finds a method to reliably solve depressed cubics.
		A subset of cubic equation that has no $x²$ term:
		$$ax³ + bx + c = 0$$
	Than he tells no one to protect his position.
	Telling only on his merely death to his student, Antonio Fior.
- Antinio Fior
	On febuary 12 of 1535, he challange Noccoló Fontana giving question of depressed cubics.
- [Niccoló Fontana Tartaglia](https://en.wikipedia.org/wiki/Nicolo_Tartaglia) ( 1499 - 1557) Italian.
	![Niccoló Tartaglia|192](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fs3.amazonaws.com%2Fs3.timetoast.com%2Fpublic%2Fuploads%2Fphoto%2F11250402%2Fimage%2Fc90d882953c8a5c35859aa6f4f602a02&f=1&nofb=1&ipt=c554bc1c7e3ee6c2745bda1711ee4b0f30c26a357e665cfc57c44dec3bdcd9c2&ipo=images)
	He accepted the Fior challenge, and solved all of the questions on 2 hours, but wasn't able to create a rule about this question.
	And, with the knowledge that a solution exists, he set himself to discover it, and for that, he extend the idea to complete the square in 3 dimensions:
	Imagine you have a cube with the volume of $x$ and by adding $9x$ you get 26:
	$$x³ + 9x = 26$$
	```tikz
	\usetikzlibrary{decorations.pathreplacing}
	
	\definecolor{topc}{HTML}{7B6A95}
	\definecolor{leftc}{HTML}{9585A8}
	\definecolor{rightc}{HTML}{5E4B6E}
	\definecolor{brc}{HTML}{9B7FB5}
	\definecolor{btop}{HTML}{4AA8CC}
	\definecolor{bfront}{HTML}{53A1BE}
	\definecolor{bend}{HTML}{2F7690}
	
	\begin{tikzpicture}
	
	
	  %=========================== LEFT: cube with braces ===========================
	  \begin{scope}[scale=0.5]
	    \coordinate (F)  at (-1,0);
	    \coordinate (Lb) at (-4.8,0.9);
	    \coordinate (Rb) at (2.8,0.9);
	    \coordinate (Ft) at (-1,5.2);
	    \coordinate (Lt) at (-4.8,6.1);
	    \coordinate (Rt) at (2.8,6.1);
	    \coordinate (Bt) at (-1,7.0);
	
	    \filldraw[fill=leftc,  draw=leftc]  (F) -- (Lb) -- (Lt) -- (Ft) -- cycle;
	    \filldraw[fill=rightc, draw=rightc] (F) -- (Rb) -- (Rt) -- (Ft) -- cycle;
	    \filldraw[fill=topc,   draw=topc]   (Ft) -- (Lt) -- (Bt) -- (Rt) -- cycle;
	
	    \draw[decorate, decoration={brace, amplitude=5pt}, brc, thick]
	          (-5.3,0.9) -- (-5.3,6.1);
	    \draw[decorate, decoration={brace, amplitude=5pt, mirror}, brc, thick]
	          (-4.8,0.45) -- (-1.2,-0.45);
	    \draw[decorate, decoration={brace, amplitude=5pt, mirror}, brc, thick]
	          (-0.8,-0.45) -- (2.8,0.45);
	
	    \node[brc!80!black] at (-6.4,3.5)   {\small $x$};
	    \node[brc!80!black] at (-3.1,-0.95) {\small $x$};
	    \node[brc!80!black] at (1.7,-0.95)  {\small $x$};
	  \end{scope}
	
	  %=========================== RIGHT: rectangular box ===========================
	  \begin{scope}[shift={(5.4,0.8)}]
	    % edge vectors: length L, depth W, height H
	    \coordinate (A0) at (0,0);
	    \coordinate (A1) at (3.4,-1.0);   % A0 + L
	    \coordinate (A2) at (4.6,0.3);    % A0 + L + W
	    \coordinate (A3) at (1.2,1.3);    % A0 + W
	    \coordinate (B0) at (0,2.0);      % A0 + H
	    \coordinate (B1) at (3.4,1.0);
	    \coordinate (B2) at (4.6,2.3);
	    \coordinate (B3) at (1.2,3.3);
	
	    \filldraw[fill=bfront, draw=bfront] (A0) -- (A1) -- (B1) -- (B0) -- cycle; % long face
	    \filldraw[fill=bend,   draw=bend]   (A1) -- (A2) -- (B2) -- (B1) -- cycle; % end face
	    \filldraw[fill=btop,   draw=btop]   (B0) -- (B1) -- (B2) -- (B3) -- cycle; % top
	  \end{scope}
	
	\end{tikzpicture}
	```
	Imagine extended 3 sides of this cube a distance $y$:
	```tikz
		\definecolor{topc}{HTML}{7B6A95}
	\definecolor{leftc}{HTML}{9585A8}
	\definecolor{rightc}{HTML}{5E4B6E}
	
	\begin{tikzpicture}[x=1cm, y=1cm]
	
	
	  % ---- corners (same projection as before) ----
	  \coordinate (F)  at (0,-2.5);    % front bottom
	  \coordinate (Lb) at (-2.5,-1.6); % left bottom
	  \coordinate (Rb) at (2.5,-1.6);  % right bottom
	  \coordinate (Ft) at (0,0.5);     % front top
	  \coordinate (Lt) at (-2.5,1.4);  % left top
	  \coordinate (Rt) at (2.5,1.4);   % right top
	  \coordinate (Bt) at (0,2.3);     % back top
	
	  % ---- faces ----
	  \filldraw[fill=leftc,  draw=leftc]  (F) -- (Lb) -- (Lt) -- (Ft) -- cycle;
	  \filldraw[fill=rightc, draw=rightc] (F) -- (Rb) -- (Rt) -- (Ft) -- cycle;
	  \filldraw[fill=topc,   draw=topc]   (Ft) -- (Lt) -- (Bt) -- (Rt) -- cycle;
	
	  % ---- dotted axes sticking out of the three far corners ----
	  \draw[dotted, line width=1.6pt] (0,2.3)    -- (0,3.6);       % up, from back top
	  \draw[dotted, line width=1.6pt] (-2.5,1.4) -- (-3.6,1.1);    % left, from left top
	  \draw[dotted, line width=1.6pt] (2.5,-1.6) -- (3.9,-2.0);    % right, from right bottom
	
	  % ---- axis labels ----
	  \node[font=\Huge] at (0.5,3.2)   {$y$};
	  \node[font=\Huge] at (-3.4,1.8)  {$y$};
	  \node[font=\Huge] at (3.5,-1.4)  {$y$};
	
	  % ---- edge labels ----
	  \node[font=\Huge] at (-2.9,-0.4) {$x$};
	  \node[font=\Huge] at (-1.3,-2.55) {$x$};
	  \node[font=\Huge] at (1.5,-2.5)  {$x$};
	
	\end{tikzpicture}
	```
	With that, creating a larger cube with the length $z$ which is just $x + y$:
	$$z = x + y$$
	```tikz
	\usetikzlibrary{decorations.pathreplacing}
	
	\definecolor{BL}{HTML}{E58A74}   % big cube, left face
	\definecolor{BR}{HTML}{B5604C}   % big cube, right face
	\definecolor{BT}{HTML}{DC6E55}   % big cube, top face
	\definecolor{sL}{HTML}{9585A8}   % small cube, left face
	\definecolor{sR}{HTML}{5E4B6E}   % small cube, right face
	\definecolor{sT}{HTML}{7B6A95}   % small cube, top face
	\definecolor{brc}{HTML}{FF8A75}  % braces and z labels
	
	\begin{tikzpicture}[
	    x={(2.1cm,0.68cm)},     % direction of the x axis on the page
	    y={(-2.1cm,0.68cm)},    % direction of the y axis on the page
	    z={(0cm,2.4cm)},        % direction of the z axis on the page
	    font=\Huge
	  ]
	
	  % ---------- small cube: from (sa,sa,sh) to (se,se,st) ----------
	  \pgfmathsetmacro{\sa}{0.22}   % where the small cube starts (x and y)
	  \pgfmathsetmacro{\ss}{0.50}   % edge length of the small cube
	  \pgfmathsetmacro{\sh}{0.12}   % height above the floor
	  \pgfmathsetmacro{\se}{\sa+\ss}
	  \pgfmathsetmacro{\st}{\sh+\ss}
	
	  \filldraw[fill=sL, draw=sL] (\sa,\sa,\sh) -- (\sa,\se,\sh) -- (\sa,\se,\st) -- (\sa,\sa,\st) -- cycle; % left
	  \filldraw[fill=sR, draw=sR] (\sa,\sa,\sh) -- (\se,\sa,\sh) -- (\se,\sa,\st) -- (\sa,\sa,\st) -- cycle; % right
	  \filldraw[fill=sT, draw=sT] (\sa,\sa,\st) -- (\sa,\se,\st) -- (\se,\se,\st) -- (\se,\sa,\st) -- cycle; % top
	
	  % ---------- big translucent cube, edge 1 ----------
	  \filldraw[fill=BL, draw=BL, fill opacity=0.8, draw opacity=0.8]
	        (0,0,0) -- (0,1,0) -- (0,1,1) -- (0,0,1) -- cycle;   % left
	  \filldraw[fill=BR, draw=BR, fill opacity=0.8, draw opacity=0.8]
	        (0,0,0) -- (1,0,0) -- (1,0,1) -- (0,0,1) -- cycle;   % right
	  \filldraw[fill=BT, draw=BT, fill opacity=0.8, draw opacity=0.8]
	        (0,0,1) -- (0,1,1) -- (1,1,1) -- (1,0,1) -- cycle;   % top
	
	  % ---------- dotted axes leaving the small cube ----------
	  \draw[dotted, line width=1.8pt] (\se,\se,\st) -- ++(0,0,0.38);    % up
	  \draw[dotted, line width=1.8pt] (\sa,\se,\st) -- ++(-0.22,0,0);   % left-down
	  \draw[dotted, line width=1.8pt] (\se,\sa,\sh) -- ++(0,-0.35,0);   % right-down
	
	  \node at (0.55,0.55,1.3)  {$y$};
	  \node at (-0.2,0.95,0.7)  {$y$};
	  \node at (0.9,-0.3,0.3)   {$y$};
	
	  % ---------- labels of the small cube ----------
	  \node at (\sa,{\se+0.15},{\sh+\ss/2})   {$x$};   % vertical edge
	  \node at (\sa,{\sa+\ss/2},{\sh-0.12})   {$x$};   % bottom-left edge
	  \node at ({\sa+\ss/2},\sa,{\sh-0.12})   {$x$};   % bottom-right edge
	
	  % ---------- braces of the big cube ----------
	  \draw[decorate, decoration={brace, amplitude=9pt}, brc, line width=1.6pt]
	        (-0.12,1,0) -- (-0.12,1,1);                         % vertical
	  \draw[decorate, decoration={brace, amplitude=9pt, mirror}, brc, line width=1.6pt]
	        (0,1,-0.08) -- (0,0,-0.08);                         % bottom left
	  \draw[decorate, decoration={brace, amplitude=9pt, mirror}, brc, line width=1.6pt]
	        (0,0,-0.08) -- (1,0,-0.08);                         % bottom right
	
	  \node[brc, font=\LARGE]      at (-0.4,1,0.5)   {$z$};
	  \node[brc, font=\normalsize] at (0,0.5,-0.35)  {$z$};
	  \node[brc, font=\normalsize] at (0.5,0,-0.35)  {$z$};
	
	\end{tikzpicture}
	```
	Breaking up this new square to revel the original cube, we get 7 new pieces:
	```tikz
	\usetikzlibrary{decorations.pathreplacing}
	
	% purple x^3
	\definecolor{pL}{HTML}{9585A8} \definecolor{pR}{HTML}{5E4B6E} \definecolor{pT}{HTML}{7B6A95}
	% blue x^2 y
	\definecolor{bL}{HTML}{5BA3BD} \definecolor{bR}{HTML}{0F5F7A} \definecolor{bT}{HTML}{1F86A8}
	% green x y^2
	\definecolor{gL}{HTML}{8FAE85} \definecolor{gR}{HTML}{4C6E3A} \definecolor{gT}{HTML}{6B9553}
	% yellow y^3
	\definecolor{yL}{HTML}{C9B26B} \definecolor{yR}{HTML}{957A22} \definecolor{yT}{HTML}{C0A43A}
	\definecolor{bluec}{HTML}{1E9BE8}
	\definecolor{greenc}{HTML}{7DB86A}
	\definecolor{yellowc}{HTML}{F2C230}
	
	% \cuboid{x0}{y0}{z0}{dx}{dy}{dz}{left color}{right color}{top color}
	\newcommand{\cuboid}[9]{{%
	  \pgfmathsetmacro{\xa}{#1+#4}%
	  \pgfmathsetmacro{\ya}{#2+#5}%
	  \pgfmathsetmacro{\za}{#3+#6}%
	  \filldraw[fill=#7, draw=#7] (#1,#2,#3) -- (#1,\ya,#3) -- (#1,\ya,\za) -- (#1,#2,\za) -- cycle;
	  \filldraw[fill=#8, draw=#8] (#1,#2,#3) -- (\xa,#2,#3) -- (\xa,#2,\za) -- (#1,#2,\za) -- cycle;
	  \filldraw[fill=#9, draw=#9] (#1,#2,\za) -- (#1,\ya,\za) -- (\xa,\ya,\za) -- (\xa,#2,\za) -- cycle;
	}}
	
	\begin{tikzpicture}[
	    x={(1.35cm,0.45cm)},
	    y={(-1.35cm,0.45cm)},
	    z={(0cm,1.5cm)}
	  ]
	
	  % ---------- sizes ----------
	  \pgfmathsetmacro{\bs}{1.0}          % x
	  \pgfmathsetmacro{\bt}{0.5}          % y
	  \pgfmathsetmacro{\bg}{0.35}         % gap between pieces
	  \pgfmathsetmacro{\pf}{\bt+\bg}      % start of the "x part" along x and y
	  \pgfmathsetmacro{\zt}{\bs+\bg}      % start of the "y part" along z
	  \pgfmathsetmacro{\pfe}{\pf+\bs}     % end of the x part
	  \pgfmathsetmacro{\zte}{\zt+\bt}     % top
	
	  % ---------- pieces, drawn from far to near ----------
	  \cuboid{\pf}{\pf}{0}{\bs}{\bs}{\bs}{pL}{pR}{pT}      % x^3   (purple)
	  \cuboid{\pf}{\pf}{\zt}{\bs}{\bs}{\bt}{bL}{bR}{bT}    % x^2 y (blue, top)
	  \cuboid{\pf}{0}{0}{\bs}{\bt}{\bs}{bL}{bR}{bT}        % x^2 y (blue, right)
	  \cuboid{\pf}{0}{\zt}{\bs}{\bt}{\bt}{gL}{gR}{gT}      % x y^2 (green, top right)
	  \cuboid{0}{\pf}{0}{\bt}{\bs}{\bs}{bL}{bR}{bT}        % x^2 y (blue, left)
	  \cuboid{0}{\pf}{\zt}{\bt}{\bs}{\bt}{gL}{gR}{gT}      % x y^2 (green, top left)
	  \cuboid{0}{0}{0}{\bt}{\bt}{\bs}{gL}{gR}{gT}          % x y^2 (green, front)
	  \cuboid{0}{0}{\zt}{\bt}{\bt}{\bt}{yL}{yR}{yT}        % y^3   (yellow)
	
	  % ---------- blue braces (left blue box) ----------
	  \draw[decorate, decoration={brace, amplitude=7pt}, bluec, line width=1.4pt]
	        (-0.15,\pfe,0) -- (-0.15,\pfe,\bs);
	  \draw[decorate, decoration={brace, amplitude=7pt, mirror}, bluec, line width=1.4pt]
	        (0,\pfe,-0.12) -- (0,\pf,-0.12);
	  \node[bluec, font=\Large] at (-0.45,\pfe,0.5*\bs) {$x$};
	  \node[bluec, font=\normalsize] at (0,{(\pf+\pfe)/2},-0.4) {$x$};
	
	  % ---------- green braces (front green box) ----------
	  \draw[decorate, decoration={brace, amplitude=7pt}, greenc, line width=1.4pt]
	        (-0.15,\bt,0) -- (-0.15,\bt,\bs);
	  \draw[decorate, decoration={brace, amplitude=7pt, mirror}, greenc, line width=1.4pt]
	        (0,\bt,-0.12) -- (0,0,-0.12);
	  \draw[decorate, decoration={brace, amplitude=7pt, mirror}, greenc, line width=1.4pt]
	        (0,0,-0.12) -- (\bt,0,-0.12);
	  \node[greenc, font=\Large] at (-0.45,\bt,0.5*\bs) {$x$};
	  \node[greenc, font=\normalsize] at (0,0.5*\bt,-0.4) {$y$};
	  \node[greenc, font=\normalsize] at (0.5*\bt,0,-0.4) {$y$};
	
	  % ---------- yellow braces (yellow cube) ----------
	  \draw[decorate, decoration={brace, amplitude=6pt}, yellowc, line width=1.4pt]
	        (-0.12,\bt,\zt) -- (-0.12,\bt,\zte);
	  \node[yellowc, font=\Large] at (-0.4,\bt,\zt+0.5*\bt) {$y$};
	
	\end{tikzpicture}
	```
	- 3 blue rectangles with dimensions $x * x * y$.
	- 3 green rectangles with dimensions $x * y * y$.
	- 1 cube with volume $y³$.
	
	By rearranging it we get a new block with dimensions of $z * 3y * x$ (with $z = x + y$).
	So the volume is $3yzx$.
	$$
	V = 3yzx\\
	x³ + 9x = 26\\
	3yz = 9
	$$
	```tikz
	\usetikzlibrary{decorations.pathreplacing}
	
	% blue x^2 y
	\definecolor{bL}{HTML}{4A9BB8}
	\definecolor{bR}{HTML}{1B6F8C}
	\definecolor{bT}{HTML}{2A8CB0}
	% green x y^2
	\definecolor{gL}{HTML}{8FAE85}
	\definecolor{gR}{HTML}{4C6E3A}
	\definecolor{gT}{HTML}{6B9553}
	% purple x^3
	\definecolor{pL}{HTML}{AE9CBC}
	\definecolor{pR}{HTML}{5E4B6E}
	\definecolor{pT}{HTML}{7B6A95}
	\definecolor{bluec}{HTML}{1E9BE8}
	\definecolor{greenc}{HTML}{7DB86A}
	\definecolor{orangec}{HTML}{FF7A5C}
	
	% \cuboid{x0}{y0}{z0}{dx}{dy}{dz}{left}{right}{top}
	\newcommand{\cuboid}[9]{{%
	  \pgfmathsetmacro{\xa}{#1+#4}%
	  \pgfmathsetmacro{\ya}{#2+#5}%
	  \pgfmathsetmacro{\za}{#3+#6}%
	  \filldraw[fill=#7, draw=black!60, line width=0.2pt] (#1,#2,#3) -- (#1,\ya,#3) -- (#1,\ya,\za) -- (#1,#2,\za) -- cycle;
	  \filldraw[fill=#8, draw=black!60, line width=0.2pt] (#1,#2,#3) -- (\xa,#2,#3) -- (\xa,#2,\za) -- (#1,#2,\za) -- cycle;
	  \filldraw[fill=#9, draw=black!60, line width=0.2pt] (#1,#2,\za) -- (#1,\ya,\za) -- (\xa,\ya,\za) -- (\xa,#2,\za) -- cycle;
	}}
	
	\begin{tikzpicture}[
	    x={(1.2cm,0.35cm)},
	    y={(-1.2cm,0.35cm)},
	    z={(0cm,1.5cm)}
	  ]
	  \pgfmathsetmacro{\bx}{1.0}
	  \pgfmathsetmacro{\by}{0.6}
	  \pgfmathsetmacro{\bxy}{\bx+\by}
	  \pgfmathsetmacro{\halfx}{0.5*\bx}
	  \pgfmathsetmacro{\halfy}{0.5*\by}
	  \pgfmathsetmacro{\halfxy}{0.5*\bxy}
	  \pgfmathsetmacro{\midb}{\by+0.5*\bx}
	  \pgfmathsetmacro{\threey}{3*\by}
	  \pgfmathsetmacro{\midthree}{1.5*\by}
	  % ---------- blue slabs (x^2 y), far to near ----------
	  \foreach \i in {2,1,0}{
	    \pgfmathsetmacro{\px}{\i*\by}
	    \cuboid{\px}{\by}{0}{\by}{\bx}{\bx}{bL}{bR}{bT}
	  }
	  % ---------- green bars (x y^2), far to near ----------
	  \foreach \i in {2,1,0}{
	    \pgfmathsetmacro{\px}{\i*\by}
	    \cuboid{\px}{0}{0}{\by}{\by}{\bx}{gL}{gR}{gT}
	  }
	  % ---------- blue brace: height x ----------
	  \draw[decorate, decoration={brace, amplitude=7pt}, bluec, line width=1.4pt]
	        (-0.1,\bxy,0) -- (-0.1,\bxy,\bx);
	  \node[bluec, font=\Large] at (-0.5,\bxy,\halfx) {$x$};
	  \node[bluec] at (-0.05,\midb,-0.15) {\small $x$};
	  \node[greenc] at (-0.05,\halfy,-0.15) {\small $y$};
	  % ---------- orange brace: depth z = x + y ----------
	  \draw[decorate, decoration={brace, amplitude=7pt, mirror}, orangec, line width=1.4pt]
	        (0,\bxy,-0.35) -- (0,0,-0.35);
	  \node[orangec] at (0,\halfxy,-0.8) {\small $z$};
	  % ---------- green brace along the front: 3y ----------
	  \draw[decorate, decoration={brace, amplitude=7pt, mirror}, greenc, line width=1.4pt]
	        (0,-0.12,0) -- (\threey,-0.12,0);
	  \node[greenc] at (\midthree,-0.12,-0.5) {\large $3y$};
	  % ---------- separate purple cube x^3 ----------
	  \begin{scope}[shift={(5.6cm,2.3cm)}]
	    \cuboid{0}{0}{0}{\bx}{\bx}{\bx}{pL}{pR}{pT}
	  \end{scope}
	
	\end{tikzpicture}
	```
	First, let's solve out the first part of the equation break down the $9x$:
	$$
	(x + y)³=\\\\
	x³ + 3x²y + 3xy³ + y³\\\\
	z³ = (x + y)³\\\\
	z³ = x³ + y³ + 3xy(x + y)\\\\
	z³ = x³ + y³ + 3yzx\\\\
	3yzx = x(3yz) = x * 9 = 9x 
	$$
	Now we can continue:
	$$
	x³ +\ 9x + y³ = 26 + y³\\\\
	z³ = 26 + y³\\\\
	z³ = \frac{27}{y³}\\\\
	y³ + 26 = \frac{27}{y³}\\\\
	y⁶ + 26y³ = 27\\\\
	(y³)² + 26(y³) = 27
	$$
	And, in the end, it's a quadratic equation: $(y³)²\ +\ 26(y³)\ -\ 27\ =\ 0$:
	$$
	1²\ +\ 26\ -\ 27\ =\ 0
	$$
	With that, we got:
	$$
	y³ = 1\\
	y = 1\\\\
	z = \frac{3}{y}\\
	z = 3\\\\
	x + y = z\\
	x = 2
	$$
	And, with that, Tartalia was the second human to solve the depressed cubic equation.
	
	Than, he summarize his method in a algorithm set of instructions, inside a poem.
	
	All mathematician of its time come to him to learn about his method, and he refuses, telling only to Gerolamo Cardano.
- [Gerolamo Cardano](https://en.wikipedia.org/wiki/Gerolamo_Cardano) (1501 - 1576) Italian.
	![Gerolamo Cardano|187](https://thumb.wikimedia.org/wikipedia/commons/thumb/2/2f/Girolamo_Cardano._Stipple_engraving_by_R._Cooper._Wellcome_V0001004.jpg/250px-Girolamo_Cardano._Stipple_engraving_by_R._Cooper._Wellcome_V0001004.jpg?utm_source=en.wikipedia.org&utm_campaign=parser&utm_content=thumbnail)
	A polymath whose interest and proficiency ranged through those of mathematician, physician, biologist, physicist, chemist, astrologer, astronomer, philosopher, music theorist, writer and gambler.
	
	Cardano promissed to Tartaglia to never tell anyone about his method if he tells it.
	
	But he has a higher goal in mind, find a solution to the full cubic equation, and he find out that if you substitute $x$ for $(x-\frac{b}{3a}$) all the $x²$ cancel out making any cubic equation into a depressed cubic, which can than be solved by Tartaglia method:
	$$
	ax³ + bx² + cx + d = 0\\\\
	a(x-\frac{b}{3a})³ + b(x-\frac{b}{3a})² + c(x-\frac{b}{3a}) + d = 0\\\\
	ax³ + \frac{b²x}{9} + \frac{2b²x}{3} - \frac{b³}{27a} - \frac{2b²x}{3a} + \frac{b³}{9a²}\ ... = 0\\\\
	ax³ + (c - \frac{b²}{3a})x + (d+\frac{2b³}{27a²} - \frac{bc}{3a}) = 0
	$$
	In 1542 he traveled to Apollonian and meet a mathematician who is a sun in law of del Ferro, in here Cardano finds the solution in del Ferros old notebook. And now he could publish the solution.
	
	3 Years later, Cardano publish [Artis Magna](https://en.wikipedia.org/wiki/Ars_Magna_(Cardano_book)) here write a chapter with a unique geometric prove of each of the 13 arrangements of the cubic equation.
	
	But he find some cubic equations that can't be solved easily:
	$$
	x³ = 15x + 4\\\\
	³\sqrt{\frac{d}{2}+\sqrt{\frac{d²}{4}-\frac{c³}{27}}} + ³\sqrt{\frac{d}{2}-\sqrt{\frac{d²}{4}-\frac{c³}{27}}}\\\\
	³\sqrt{\frac{4}{2}+\sqrt{\frac{4²}{4}-\frac{15³}{27}}} + ³\sqrt{\frac{4²}{2}+\sqrt{\frac{4²}{4}-\frac{15³}{27}}}\\\\
	³\sqrt{2+\sqrt{-121}}+³\sqrt{2-\sqrt{-121}}
	$$
	Than Cardano walks back to the geometric derivation of a similar problem to see what's going wrong.
	$$
	x + y = 10\\
	x * a = 40\\\\
	x + 40 = 10x\\\\
	x = \frac{-(10) \pm \sqrt{(-10)²-4*40}}{2}\\\\
	x = 5 \pm \sqrt{-15}
	$$
	For some time, it was considered a mess way to find out there's no solution.
	But, for this one, $x = 4$ is a solution!
	$$
	x³ = 15x + 4\\
	4³ = 15 * 4 + 5\\
	64 = 60 + 4
	$$
	So why the formula doesn't work in here if there's a solution?
	Unable to see a solution, he just give up.
	"As subtle as it is useless."
- [Rafael Bombelli](https://en.wikipedia.org/wiki/Rafael_Bombelli) (1526 - 1572)
	![Rafael Bombelli|207](https://thumb.wikimedia.org/wikipedia/commons/thumb/1/1f/Algebra_by_Rafael_Bombelli.gif/250px-Algebra_by_Rafael_Bombelli.gif?utm_source=en.wikipedia.org&utm_campaign=parser&utm_content=thumbnail)
	10 years later, he picks up what Cardano lefts of.
	By looking at it, he decides to declare the negative square, a hole new element:
	$$
	³\sqrt{2 + \sqrt{-121}} + ³\sqrt{2-\sqrt{121}}\\
	³\sqrt{2+\sqrt{-121}} = a + b\sqrt{-1}\\
	³\sqrt{2-\sqrt{-121}} = a - b\sqrt{-1}
	$$
	On this way, Bombelli figures out that:
	$$
	2 = a³ - 3ab²\\
	11 = b(3a² - b²)\\\\
	³\sqrt{2-\sqrt{-121}} = 2 - \sqrt{-1}\\
	³\sqrt{2+\sqrt{-121}} = 2 + \sqrt{-1}\\
	$$
	And by placing those two elements together, they cancel out:
	$$
	2 + \sqrt{-1} + 2 - \sqrt{-1}\\
	2 + 2 = 4
	$$

| 1 * i = i   | -1 * i = -i  |
| ----------- | ------------ |
| 1 * -i = -i | -1 * -i = i  |
| i * i = -1  | i * -i = 1   |
| -i * i = 1  | -i * -i = -1 |

- [René Descartes](https://en.wikipedia.org/wiki/Ren%C3%A9_Descartes) (1596 - 1650)
	![René Descartes|211](https://thumb.wikimedia.org/wikipedia/commons/thumb/7/73/Frans_Hals_-_Portret_van_Ren%C3%A9_Descartes.jpg/250px-Frans_Hals_-_Portret_van_Ren%C3%A9_Descartes.jpg?utm_source=en.wikipedia.org&utm_campaign=parser&utm_content=thumbnail)
	Makes heavy use of this new element, being the first to call it imaginary numbers.
- Abraham de Moivre (1667 - 1754)
	 $$(\cos\ x + i\ sin\ x)^n = \cos(nx) + i\ \sin(nx)$$
- [Leonhard Euler](https://en.wikipedia.org/wiki/Leonhard_Euler) (1707 - 1783)
	![Leonhard Euler|199](https://thumb.wikimedia.org/wikipedia/commons/thumb/f/f9/Leonhard_Euler_-_Jakob_Emanuel_Handmann_%28Kunstmuseum_Basel%29.jpg/250px-Leonhard_Euler_-_Jakob_Emanuel_Handmann_%28Kunstmuseum_Basel%29.jpg?utm_source=en.wikipedia.org&utm_campaign=parser&utm_content=thumbnail)
	Introduced the letter $i$ to the imaginary numbers:
	$$i = \sqrt{-1}$$
	$$e^{i\varphi} = \cos + i \sin\varphi$$
- Caspar Wessel (1745 - 1818)
	● Caspar Wessel (1745–1818) — Danish-Norwegian mathematician and cartographer
	● While surveying, decided to use a real axis and imaginary axis to make coordinates
		○ Others before had theorized this without actually implementing it
	● Om directionens analytiske betegning (1797): outlined this procedure
		○ Published only in Danish! No-one read it for years!
	● This was discovered in the 1890’s
- Joyhann Carl Friedrich Gauss (1777 - 1855)
	● Johann Carl Friedrich Gauss (1777–1855) — German mathematician
		○ Proved fundamental theorem of algebra, etc.
	● More principles of complex numbers, termed “complex numbers”
	● “Theoria residuorum biquadraticorum. Commentatio secunda” (1831): popularized the complex plane
- Augustin-Louis Cauchy (1789 - 1857)
	● Augustin-Louis Cauchy (1789–1857) — French mathematician
		○ Rigorous proofs of theorems of calculus, etc.
- Brenhard Riemann (1826 - 1866)
	● Bernhard Riemann (1826–1866) —German mathematician
		○ Riemann integral, Riemann hypothesis, etc.
	● Along with others, really developed complex analysis
	● Greatly improved the usefulness of complex numbers
$$\oint_C f(z)\,dz = 0, \qquad f(a) = \frac{1}{2\pi i} \oint_C \frac{f(z)}{z-a}\,dz, \qquad \operatorname{Res}_{z=a} f(z) = \lim_{z \to a} (z-a)\,f(z),$$
- Erwin Schrödinger 
	The Schrödinger equation.
![Imaginary Numbers](https://www.youtube.com/watch?v=cUzklzVXJwo)

![Imaginary Numbers](https://www.youtube.com/watch?v=_o1EVaLMF74)

https://cklixx.people.wm.edu/teaching/math400/Complex.pdf

https://www.sciencefocus.com/science/a-brief-introduction-to-imaginary-numbers

***
# Complex Numbers:
A complex number is done by using a Real number and a Imaginary number in the same sentence.

## Notation:
$$
z = a + bi
$$
Where $z$ is a Complex Number, $a$ and $b$ are Real Numbers and $i$ is the Imaginary Number.

To refer for than we use:
$$
Re(z) = a\\
Im(z) = b
$$

We can see that in a graph:

```tikz
\definecolor{bg}{HTML}{050818}
\definecolor{gridc}{HTML}{1A2350}
\definecolor{realc}{HTML}{1010E0}
\definecolor{imagc}{HTML}{E01818}
\definecolor{ptc}{HTML}{3F6FB5}
\definecolor{segc}{HTML}{F2C230}

\begin{tikzpicture}[x=0.75cm, y=0.75cm, >=latex, font=\ttfamily]

  % background
  \fill[bg] (-5.6,-5.6) rectangle (6.2,6.6);

  % grid
  \draw[gridc, line width=0.3pt, step=1] (-5,-5) grid (6,6);

  % real axis (blue)
  \draw[->, realc, line width=1.6pt] (-5.2,0) -- (6.1,0);
  \foreach \n in {-4,-3,-2,-1,1,2,3,4,5}
    \node[realc, below=2pt] at (\n,-0.1) {\large \n};
  \node[realc, below=2pt] at (0,-0.1) {\large 0};
  \node[realc, font=\ttfamily\Large] at (3,-1.15) {Real};

  % imaginary axis (red)
  \draw[->, imagc, line width=1.6pt] (0,-5.2) -- (0,6.4);
  \foreach \n in {-4,-3,-2,-1,1,2,3,4,5}
    \node[imagc, left=2pt] at (-0.05,\n) {\large \n i};
  \node[imagc, left=2pt] at (-0.05,0.35) {\large 0};
  \node[imagc, rotate=90, font=\ttfamily\Large] at (-1.35,3) {Imaginary};

  % the complex number 3 + 4i
  \draw[segc, thick] (0,0) -- (3,4);
  \filldraw[fill=ptc, draw=ptc!60!white, thick] (3,4) circle (3.5pt);
  \node[ptc, font=\itshape\Large, anchor=west] at (3.3,4.7) {$3+4i$};

\end{tikzpicture}
```
Because of that, we can determine some things, like the $z$ angle distance:

```tikz
\definecolor{bg}{HTML}{050818}
\definecolor{gridc}{HTML}{1A2350}
\definecolor{realc}{HTML}{1010E0}
\definecolor{imagc}{HTML}{E01818}
\definecolor{ptc}{HTML}{3F6FB5}
\definecolor{segc}{HTML}{F2C230}
\definecolor{angc}{HTML}{1EA0F0}

\begin{tikzpicture}[x=0.75cm, y=0.75cm, >=latex, font=\ttfamily]

  % background
  \fill[bg] (-5.6,-5.6) rectangle (6.2,6.6);

  % grid
  \draw[gridc, line width=0.3pt, step=1] (-5,-5) grid (6,6);

  % angle sector (drawn first so the lines go on top)
  \pgfmathsetmacro{\ang}{atan2(4,3)}
  \fill[angc] (0,0) -- (2.5,0) arc[start angle=0, end angle=\ang, radius=2.5] -- cycle;

  % real axis (blue)
  \draw[->, realc, line width=1.6pt] (-5.2,0) -- (6.1,0);
  \foreach \n in {-4,-3,-2,-1,1,2,3,4,5}
    \node[realc, below=2pt] at (\n,-0.1) {\large \n};
  \node[realc, below=2pt] at (0,-0.1) {\large 0};
  \node[realc, font=\ttfamily\Large] at (3,-1.15) {Real};

  % imaginary axis (red)
  \draw[->, imagc, line width=1.6pt] (0,-5.2) -- (0,6.4);
  \foreach \n in {-4,-3,-2,-1,1,2,3,4,5}
    \node[imagc, left=2pt] at (-0.05,\n) {\large \n i};
  \node[imagc, left=2pt] at (-0.05,0.35) {\large 0};
  \node[imagc, rotate=90, font=\ttfamily\Large] at (-1.35,3) {Imaginary};

  % the complex number 3 + 4i
  \draw[segc, thick] (0,0) -- (3,4);
  \filldraw[fill=ptc, draw=ptc!60!white, thick] (3,4) circle (3.5pt);

  % modulus label and angle label
  \node[segc, font=\ttfamily\huge] at (2.1,4.0) {5};
  \node[angc, font=\ttfamily\huge, anchor=west] at (3.2,1.3) {0.927};

\end{tikzpicture}
```
The Magnitude of $z$ is:
$$|z| = \sqrt{(a²+b²)}$$
The angle of $z$, also called Arg(z) is:
$$
Arg(z) = \tan^{-1}(b/a)\\
(for\ a>0)$$

> [!example]
> ```tikz
> \definecolor{bg}{HTML}{03213A}
>\definecolor{gridc}{HTML}{14405E}
>\definecolor{realc}{HTML}{1E5CF0}
>\definecolor{imagc}{HTML}{F01818}
>\definecolor{ptc}{HTML}{4A7DBF}
>\definecolor{vecc}{HTML}{4A7DBF}
>\definecolor{modc}{HTML}{C9A227}
>\definecolor{angc}{HTML}{6AA8F0}
>
>\begin{tikzpicture}[x=0.75cm, y=0.75cm, >=latex, font=\ttfamily]
>
>  % background
>  \fill[bg] (-4.3,-3.9) rectangle (6.2,6.4);
>
>  % grid
>  \draw[gridc, line width=0.3pt, step=1] (-4,-3.5) grid (6,6);
>
>  % angle sector (drawn first so the lines sit on top)
>  \pgfmathsetmacro{\ang}{atan2(4,3)}
 > \filldraw[fill=angc, draw=angc!70!white] (0,0) -- (1.6,0)
 >       arc[start angle=0, end angle=\ang, radius=1.6] -- cycle;
>
>  % real axis
>  \draw[->, realc, line width=1.4pt] (-4.2,0) -- (6.1,0);
>  \foreach \n in {-3,-2,-1,1,2,3,4,5}
>    \node[realc, below=2pt] at (\n,-0.1) {\large \n};
>  \node[realc, below=2pt] at (0,-0.1) {\large 0};
>  \node[realc, font=\ttfamily\Large] at (3,-1.2) {Real};
>
>  % imaginary axis
>  \draw[->, imagc, line width=1.4pt] (0,-3.6) -- (0,6.3);
>  \foreach \n in {-3,-2,-1,1,2,3,4,5}
>    \node[imagc, left=2pt] at (-0.05,\n) {\large \n i};
>  \node[imagc, left=2pt] at (-0.05,0.35) {\large 0};
>  \node[imagc, rotate=90, font=\ttfamily\Large] at (-1.35,2.5) {Imaginary};
>
>  % the vector z = 3 + 4i
>  \draw[vecc, thick] (0,0) -- (3,4);
>  \filldraw[fill=ptc, draw=ptc!60!white, thick] (3,4) circle (3.5pt);
>  \node[ptc, anchor=west, font=\ttfamily\Large] at (3.4,4.4) {$z\,=\,3+4i$};
>
>  % modulus: double arrow parallel to the vector, shifted to the upper left
>  \draw[<->, modc] (-0.45,0.35) -- (2.55,4.35);
>  \node[modc, font=\ttfamily\huge] at (1.0,2.7) {$|z|$};
>
>  % argument label
>  \node[angc, anchor=west, font=\ttfamily\Large] at (1.8,0.75) {Arg(z)};
>
>\end{tikzpicture}
> ```
> - $z$ is a Complex Number.
> - $3$ and $4$ are Real Numbers.
>- $Re(z) = 3$.
>- $Im(z) = 4$.
>- $|z| = \tan^{-1}(4/3) = 0.927...\ radians$.
>- $z^* = 3 -4i$

***