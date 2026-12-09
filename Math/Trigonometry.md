---
tags:
  - Math
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn0.iconfinder.com%2Fdata%2Ficons%2Fmath-science-education-school%2F100%2Ftrigonometry_math_science_education_school_physics-512.png&f=1&nofb=1&ipt=1d4549cfb15cef571d7cbf192b7e20ccd0b4213d8be6ec4bdb3a4a88633c6428&ipo=images
---

The trigonometry is a mathematical way to help us on simple and complex calculus:

First of all, we need to understand where does it born:

Let's look at a Right-Angled Triangle:
```tikz
\definecolor{sidec}{HTML}{1A3FB0}
\definecolor{hypc}{HTML}{D2691E}
\definecolor{oppc}{HTML}{C9A227}
\definecolor{adjc}{HTML}{3F6FB5}
\definecolor{thc}{HTML}{F2D21E}

\begin{tikzpicture}[x=1cm, y=1cm, >=latex, font=\ttfamily]

  % vertices
  \coordinate (A) at (0,0);      % angle theta
  \coordinate (B) at (8,0);      % right angle
  \coordinate (C) at (8,3.6);    % top

  % triangle
  \draw[sidec, line width=1.4pt] (A) -- (B) -- (C) -- cycle;

  % right-angle square at B
  \draw[sidec, thick] (7.4,0) -- (7.4,0.6) -- (8,0.6);

  % angle arc at A (theta = atan2(3.6,8))
  \pgfmathsetmacro{\th}{atan2(3.6,8)}
  \draw[thc, thick, <->] (1.7,0) arc[start angle=0, end angle=\th, radius=1.7];
  \node[thc, font=\ttfamily\Huge] at (2.35,0.7) {$\theta$};

  % Adjacent: dimension arrow below the base
  \draw[adjc, <->] (0,-0.5) -- (8,-0.5);
  \draw[adjc, thin] (0,0) -- (0,-0.6);
  \draw[adjc, thin] (8,0) -- (8,-0.6);
  \node[adjc, font=\ttfamily\huge] at (4,-1.15) {Adjacent};

  % Opposite: dimension arrow right of the vertical side
  \draw[oppc, <->] (8.6,0) -- (8.6,3.6);
  \draw[oppc, thin] (8,0) -- (8.7,0);
  \draw[oppc, thin] (8,3.6) -- (8.7,3.6);
  \node[oppc, font=\ttfamily\huge, anchor=west] at (8.85,1.8) {Opposite};

  % Hypotenuse: dimension arrow parallel to the slanted side, shifted up-left
  \pgfmathsetmacro{\sx}{-0.35}
  \pgfmathsetmacro{\sy}{0.8}
  \draw[hypc, <->] (\sx,\sy) -- (8+\sx,3.6+\sy);
  \node[hypc, font=\ttfamily\huge, rotate=\th] at (3.7,3.0) {Hypotenuse};

\end{tikzpicture}
```
In here we have three sides:
- **Hypotenuse** is the largest side.
- **Adjacent** is the one that *isn't* the largest, but also touch $\theta$.
- **Opposite** is the one facing $\theta$.

By the Protagoras theorem we know that:
$$Hypotenuse² = Adjacent² + Opposite²$$

With that, we get the heart of trigonometry, the trigonometric functions, $\sin$, $cos$ and $\tan$:
$$
\sin \theta = \frac{Oposite}{Hypotenuse}\\\\
\cos \theta = \frac{Adjacent}{Hypostenuse}\\\\
\tan \theta = \frac{Oposite}{Adjacent}
$$

> [!tip] Note that:
> - **Hypotenuse** is always the divisor, never the dividend.
> - **Opposite** is always the dividend, never the divisor.

We also have three more functions:
$$
\csc\theta = \frac{1}{\sin\theta}\\\\
\sec\theta = \frac{1}{\cos\theta}\\\\
\cot\theta = \frac{1}{\tan\theta} = \frac{\cos\theta}{\sin\theta}
$$

> [!tip] Not that:
> $\csc$, $\sec$ and $\cot$ are just $\sin$, $\cos$ and $\tan$ opposite:
> $$
>\frac{1}{\csc\theta} = \frac{Hypotenuse}{Oposite}\\\\
> \frac{1}{\cos\theta} = \frac{Hypotenuse}{Adjacent}\\\\
> \frac{1}{\tan\theta} = \frac{Adjacent}{Oposite}
> $$

With that knowledge, we can solve some mathematical problems:

> [!example]
> For any purpose, we have a triangle with $\tan = 1$ and the Adjacent side is 2.
> With that we can get all other values:
>$$
>\begin{array}{c|c}
>\begin{aligned}
>\tan\theta = 1\\\\
>1 = \frac{Oposite}{2}\\\\
>Oposite = 2
>\end{aligned}
>&
>\begin{aligned}
>\underbrace{Hypotenuse² = Oposite² + Adjacent²}\\
>Hypotenuse = \sqrt{8} = 2\sqrt{2}
>\end{aligned}
>\end{array}
>$$

One thing on trigonometry is that, no matter the size of the sides, while it's a right-angled triangle, the values of $\sin\ \cos$ and $\tan$ will always be the same for the given angle.

With that in mind, there are some specific situations that we can memorize:

|  x  |         Sin          |         Cos          |         Tan          |
| :-: | :------------------: | :------------------: | :------------------: |
| 0°  |          0           |          1           |          0           |
| 30° |    $\frac{1}{2}$     | $\frac{\sqrt{3}}{2}$ | $\frac{\sqrt{3}}{3}$ |
| 45° |  $\frac{\sqrt2}{2}$  |  $\frac{\sqrt2}{2}$  |          1           |
| 60° | $\frac{\sqrt{3}}{2}$ |    $\frac{1}{2}$     |       $\sqrt3$       |
| 90° |          1           |          0           |      Undefined       |

We also have one of the most interesting things, the trigonometric circle:

```tikz
\definecolor{circc}{HTML}{2F5FA8}
\definecolor{axisc}{HTML}{3F6FB5}
\definecolor{ptc}{HTML}{7DB86A}
\definecolor{radc}{HTML}{E83A3A}

\begin{tikzpicture}[x=2cm, y=2cm, >=latex, font=\ttfamily]

  % axes
  \draw[->, axisc, thick] (-1.5,0) -- (1.6,0) node[below right, font=\itshape\large] {x};
  \draw[->, axisc, thick] (0,-1.4) -- (0,1.45) node[above left, font=\itshape\large] {y};

  % unit circle
  \draw[circc, thick] (0,0) circle (1);

  % radius of length 1 at angle 25 degrees
  \draw[->, radc, dashed, thick] (0,0) -- ({cos(25)},{sin(25)});
  \node[radc, font=\Huge] at (0.55,0.5) {1};

  % the four points on the axes
  \foreach \px/\py in {1/0, 0/1, -1/0, 0/-1}
    \filldraw[fill=ptc, draw=ptc] (\px,\py) circle (1.8pt);
  \filldraw[fill=radc, draw=radc] (0,0) circle (1.8pt);

  % point labels
  \node[ptc, anchor=south west] at (1.0,0.02) {(1, 0)};
  \node[ptc, anchor=south] at (0,1.05) {(0, 1)};
  \node[ptc, anchor=south east] at (-1.0,0.02) {(-1, 0)};
  \node[ptc, anchor=north west] at (0.03,-1.05) {(0, -1)};

\end{tikzpicture}
```
This is a circle with radius $1$ and center at $0$.

With that we can calculate all trigonometric functions by selecting a single point and drawing a Right-Angled triangle.

```tikz
\definecolor{circc}{HTML}{2F5FA8}
\definecolor{axisc}{HTML}{3F6FB5}
\definecolor{ptc}{HTML}{7DB86A}
\definecolor{radc}{HTML}{E83A3A}

\begin{tikzpicture}[x=2cm, y=2cm, >=latex, font=\ttfamily]

  % axes
  \draw[->, axisc, thick] (-1.5,0) -- (1.6,0) node[below right, font=\itshape\large] {x};
  \draw[->, axisc, thick] (0,-1.4) -- (0,1.45) node[above left, font=\itshape\large] {y};

  % unit circle
  \draw[circc, thin] (0,0) circle (1);

  % radius of length 1 at angle 25 degrees
  \draw[-, radc, thick] (0,0) -- ({cos(25)},{sin(25)});
  
  \draw[radc, thick] ({cos(25)},{sin(25)}) -- ({cos(25)},0);
  
  \filldraw[fill=red!35, draw=red!60!black, thick]
	  (0,0) -- ({cos(25)},{sin(25)}) -- ({cos(25)},{0}) -- cycle;

  % the four points on the axes
  \foreach \px/\py in {1/0, 0/1, -1/0, 0/-1}
    \filldraw[fill=ptc, draw=ptc] (\px,\py) circle (1.8pt);
  \filldraw[fill=radc, draw=radc] (0,0) circle (1.8pt);

  % point labels
  \node[ptc, anchor=south west] at (1.0,0.02) {(1, 0)};
  \node[ptc, anchor=south] at (0,1.05) {(0, 1)};
  \node[ptc, anchor=south east] at (-1.0,0.02) {(-1, 0)};
  \node[ptc, anchor=north west] at (0.03,-1.05) {(0, -1)};

\end{tikzpicture}
```

In that circle, there are some kind of rules that are given:

```tikz
\definecolor{circc}{HTML}{2F5FA8}
\definecolor{axisc}{HTML}{3F6FB5}
\definecolor{ptc}{HTML}{7DB86A}
\definecolor{radc}{HTML}{E83A3A}

\begin{tikzpicture}

\begin{scope}[x=2cm, y=2cm, >=latex, font=\ttfamily]

\node[ptc, font=\Huge] at (0,2) {$\sin\alpha$};

\filldraw[fill=blue!35, draw=blue!60!Black, line width=1.4pt]
	(0,0) -- (1,0) arc[start angle=0, end angle=180, radius=1] -- cycle;

\filldraw[fill=red!35, draw=red!60!Black, line width=1.4pt]
	(-1,0) -- (-1,0) arc[start angle=180, end angle=360, radius=1] -- cycle;

  % axes
  \draw[->, axisc, thick] (-1.5,0) -- (1.6,0) node[below right, font=\itshape\large] {x};
  \draw[->, axisc, thick] (0,-1.4) -- (0,1.45) node[above left, font=\itshape\large] {y};


  % unit circle
  \draw[circc, thick] (0,0) circle (1);

  % the four points on the axes
  \foreach \px/\py in {1/0, 0/1, -1/0, 0/-1}
    \filldraw[fill=ptc, draw=ptc] (\px,\py) circle (1.8pt);
  \filldraw[fill=radc, draw=radc] (0,0) circle (1.8pt);

  % point labels
  \node[ptc, anchor=south west] at (1.0,0.02) {(1, 0)};
  \node[ptc, anchor=south] at (0,1.05) {(0, 1)};
  \node[ptc, anchor=south east] at (-1.0,0.02) {(-1, 0)};
  \node[ptc, anchor=north west] at (0.03,-1.05) {(0, -1)};

\end{scope}

%========================================================================

\begin{scope}[shift={(9.1cm,0cm)}, x=2cm, y=2cm, >=latex, font=\ttfamily]

\node[ptc, font=\Huge] at (0,2) {$\cos\alpha$};

\filldraw[fill=blue!35, draw=blue!60!Black, line width=1.4pt]
	(0,-1) -- (0,-1) arc[start angle=270, end angle=450, radius=1] -- cycle;

\filldraw[fill=red!35, draw=red!60!Black, line width=1.4pt]
	(0,1) -- (0,1) arc[start angle=90, end angle=270, radius=1] -- cycle;

  % axes
  \draw[->, axisc, thick] (-1.5,0) -- (1.6,0) node[below right, font=\itshape\large] {x};
  \draw[->, axisc, thick] (0,-1.4) -- (0,1.45) node[above left, font=\itshape\large] {y};


  % unit circle
  \draw[circc, thick] (0,0) circle (1);

  % the four points on the axes
  \foreach \px/\py in {1/0, 0/1, -1/0, 0/-1}
    \filldraw[fill=ptc, draw=ptc] (\px,\py) circle (1.8pt);
  \filldraw[fill=radc, draw=radc] (0,0) circle (1.8pt);

  % point labels
  \node[ptc, anchor=south west] at (1.0,0.02) {(1, 0)};
  \node[ptc, anchor=south] at (0,1.05) {(0, 1)};
  \node[ptc, anchor=south east] at (-1.0,0.02) {(-1, 0)};
  \node[ptc, anchor=north west] at (0.03,-1.05) {(0, -1)};
  
\end{scope}

%=========================================================================

\begin{scope}[shift={(18.1cm,0cm)}, x=2cm, y=2cm, >=latex, font=\ttfamily]

\node[ptc, font=\Huge] at (0,2) {$\tan\alpha$};

\filldraw[fill=blue!35, draw=blue!60!Black, line width=1.4pt]
	(0,0) -- (1,0) arc[start angle=0, end angle=90, radius=1] -- cycle;

\filldraw[fill=red!35, draw=red!60!Black, line width=1.4pt]
	(0,0) -- (0,1) arc[start angle=90, end angle=180, radius=1] -- cycle;

\filldraw[fill=blue!35, draw=blue!60!Black, line width=1.4pt]
	(0,0) -- (-1,0) arc[start angle=180, end angle=270, radius=1] -- cycle;

\filldraw[fill=red!35, draw=red!60!Black, line width=1.4pt]
	(0,0) -- (0,-1) arc[start angle=270, end angle=360, radius=1] -- cycle;

  % axes
  \draw[->, axisc, thick] (-1.5,0) -- (1.6,0) node[below right, font=\itshape\large] {x};
  \draw[->, axisc, thick] (0,-1.4) -- (0,1.45) node[above left, font=\itshape\large] {y};


  % unit circle
  \draw[circc, thick] (0,0) circle (1);

  % the four points on the axes
  \foreach \px/\py in {1/0, 0/1, -1/0, 0/-1}
    \filldraw[fill=ptc, draw=ptc] (\px,\py) circle (1.8pt);
  \filldraw[fill=radc, draw=radc] (0,0) circle (1.8pt);

  % point labels
  \node[ptc, anchor=south west] at (1.0,0.02) {(1, 0)};
  \node[ptc, anchor=south] at (0,1.05) {(0, 1)};
  \node[ptc, anchor=south east] at (-1.0,0.02) {(-1, 0)};
  \node[ptc, anchor=north west] at (0.03,-1.05) {(0, -1)};
  
\end{scope}

\end{tikzpicture}
```

- $\sin$ is positive when $y$ is positive.
- $\cos$ is positive when $x$ is positive.
- $\tan$ is positive when $x$ and $y$ are *both* negative or positive.

The movement from the circle can be read as a function that grows infinitely:

```tikz
\definecolor{bg}{HTML}{050818}
\definecolor{wavec}{HTML}{1EA0F0}
\definecolor{axisc}{HTML}{C9A227}
\definecolor{envc}{HTML}{3F6FB5}
\definecolor{dimc}{HTML}{1EA0F0}
\definecolor{zeroc}{HTML}{3E9B3E}

\begin{tikzpicture}[x=0.5cm, y=1cm, >=latex, font=\ttfamily]

  % horizontal axis (dash-dot) and vertical line at x = 0
  \draw[axisc, dash dot, thick, ->] (-1.5,0) -- (24.5,0);
  \node[axisc, font=\itshape\large, anchor=north] at (24.5,-0.1) {x};
  \draw[zeroc!60!black, thin] (0,-2.4) -- (0,2.4);
  \node[zeroc, font=\itshape\large, anchor=north west] at (0.1,-0.05) {0};

  % envelope: the growing amplitude +-r(t), r(t) = 0.15 + 0.06 t
  \draw[envc, dashed, thin] plot[domain=0:22, samples=2] (\x, {0.15+0.06*\x});
  \draw[envc, dashed, thin] plot[domain=0:22, samples=2] (\x, {-(0.15+0.06*\x)});

  % the wave, split in short segments: brighter when nearer to the viewer
  \foreach \i in {0,...,219}{
    \pgfmathsetmacro{\ta}{\i*0.1}
    \pgfmathsetmacro{\tb}{(\i+1)*0.1}
    \pgfmathsetmacro{\ya}{(0.15+0.06*\ta)*cos(\ta r)}
    \pgfmathsetmacro{\yb}{(0.15+0.06*\tb)*cos(\tb r)}
    \pgfmathtruncatemacro{\pct}{55+40*sin(\ta r)}
    \draw[wavec!\pct!bg, line width=1.3pt, line cap=round] (\ta,\ya) -- (\tb,\yb);
  }

  % continuation to infinity
  \draw[wavec!60!bg, dotted, line width=1.3pt, ->]
        plot[domain=22:24, samples=40] (\x, {(0.15+0.06*\x)*cos(\x r)});
  \node[dimc, font=\Huge, anchor=west] at (24.7,0) {$\infty$};

  % one period marked, as in the cosine figure
  \pgfmathsetmacro{\P}{2*pi}
  \pgfmathsetmacro{\Pm}{pi}
  \draw[dimc, thick] (0,2.5) -- (0,3.4);
  \draw[dimc, thick] (\P,2.5) -- (\P,3.4);
  \draw[dimc, <->, thick] (0,2.95) -- (\P,2.95);
  \node[dimc, font=\large, anchor=south] at (\Pm,3.0) {360$^\circ$};
  \node[dimc, font=\large, anchor=north] at (\Pm,2.9) {2$\pi$ radians};

\end{tikzpicture}
```

```tikz
\definecolor{bg}{HTML}{050818}
\definecolor{axisc}{HTML}{C9A227}
\definecolor{dimc}{HTML}{1EA0F0}
\definecolor{ringc}{HTML}{16224A}
\definecolor{zeroc}{HTML}{3E9B3E}

\begin{tikzpicture}[
    x={(0.5cm,0cm)},      % x axis: to the right
    y={(0cm,1cm)},        % y axis: up
    z={(-0.45cm,-0.3cm)}, % z axis: toward the viewer (down-left)
    >=latex, font=\ttfamily
  ]


  % ---------- faint rings: the cross-section grows with x ----------
  \foreach \xr in {4,8,12,16,20}{
    \pgfmathsetmacro{\rr}{0.15+0.06*\xr}
    \draw[ringc, thin] plot[domain=0:6.2832, samples=60, smooth]
          ({\xr},{\rr*cos(\x r)},{\rr*sin(\x r)});
  }

  % ---------- axes ----------
  \draw[axisc, dash dot, thick, ->] (-1,0,0) -- (26.5,0,0);
  \node[axisc, font=\itshape\large, anchor=north] at (26.5,0,0) {x};
  \draw[zeroc!70!black, dotted] (0,-2,0) -- (0,2,0);
  \draw[zeroc!70!black, dotted] (0,0,-2) -- (0,0,2);
  \node[zeroc, font=\itshape\large] at (0,2.3,0) {y};
  \node[zeroc, font=\itshape\large] at (0,0,2.4) {z};

  % ---------- spiral: many short segments, brighter when nearer ----------
  \foreach \i in {0,...,439}{
    \pgfmathsetmacro{\ta}{\i*0.05}
    \pgfmathsetmacro{\tb}{(\i+1)*0.05}
    \pgfmathsetmacro{\ra}{0.15+0.06*\ta}
    \pgfmathsetmacro{\rb}{0.15+0.06*\tb}
    \pgfmathsetmacro{\ya}{\ra*cos(\ta r)}
    \pgfmathsetmacro{\za}{\ra*sin(\ta r)}
    \pgfmathsetmacro{\yb}{\rb*cos(\tb r)}
    \pgfmathsetmacro{\zb}{\rb*sin(\tb r)}
    \pgfmathtruncatemacro{\pct}{55+40*sin(\ta r)}
    \draw[dimc!\pct!bg, line width=1.3pt, line cap=round]
          (\ta,\ya,\za) -- (\tb,\yb,\zb);
  }

  % ---------- continuation to infinity ----------
  \draw[dimc!60!bg, dotted, line width=1.3pt, ->]
        plot[domain=22:26, samples=60]
        ({\x},{(0.15+0.06*\x)*cos(\x r)},{(0.15+0.06*\x)*sin(\x r)});
  \node[dimc, font=\Huge, anchor=west] at (26.8,0,0) {$\infty$};

\end{tikzpicture}
```
If we change our view, it's possible to see waves:

```tikz
\definecolor{wavec}{HTML}{1F4E8C}
\definecolor{axisc}{HTML}{C9A227}
\definecolor{dimc}{HTML}{1EA0F0}
\definecolor{zeroc}{HTML}{3E9B3E}

\begin{tikzpicture}[x=0.6cm, y=1.4cm, >=latex, font=\ttfamily]


  % horizontal axis (dash-dot) and vertical line at x = 0
  \draw[axisc, dash dot, thick] (-6.6,0) -- (11,0);
  \draw[zeroc!60!black, thin] (0,-1.05) -- (0,1.5);
  \node[zeroc, font=\itshape\large, anchor=north west] at (0.05,-0.05) {0};

  % the cosine curve (the "r" after \x tells TikZ the angle is in radians)
  \draw[wavec, thick, domain=-6.6:11, samples=200, smooth]
        plot (\x, {cos(\x r)});
  \node[wavec!80!white, font=\itshape\large] at (2.9,0.45) {cosine};

  % period dimension: from x = 0 to x = 2 pi
  \pgfmathsetmacro{\P}{2*pi}
  \pgfmathsetmacro{\Pm}{pi}
  \draw[dimc, thick] (0,1.1) -- (0,2.0);
  \draw[dimc, thick] (\P,1.1) -- (\P,2.0);
  \draw[dimc, <->, thick] (0,1.55) -- (\P,1.55);
  \node[dimc, font=\large, anchor=south] at (\Pm,1.6) {360$^\circ$};
  \node[dimc, font=\large, anchor=north] at (\Pm,1.5) {2$\pi$ radians};

\end{tikzpicture}
```


```tikz
\definecolor{gridc}{HTML}{121C40}
\definecolor{wavec}{HTML}{3F7FD0}
\definecolor{axisc}{HTML}{C9A227}
\definecolor{dimc}{HTML}{1EA0F0}
\definecolor{zeroc}{HTML}{3E9B3E}

\begin{tikzpicture}[
    x={(0.9cm,-0.3cm)},
    y={(0.9cm,0.3cm)},
    z={(0cm,1cm)},
    >=latex, font=\ttfamily
  ]


  % floor grid (the xy plane)
  \foreach \g in {-2,-1,0,1,2}{
    \draw[gridc, thin] (\g,-2.5,0) -- (\g,2.5,0);
    \draw[gridc, thin] (-2.5,\g,0) -- (2.5,\g,0);
  }

  % axes (dash-dot like the cosine figure)
  \draw[axisc, dash dot, thick, ->] (-2.6,0,0) -- (2.8,0,0) node[below right, font=\itshape\large] {x};
  \draw[axisc, dash dot, thick, ->] (0,-2.6,0) -- (0,2.8,0) node[above right, font=\itshape\large] {y};
  \draw[zeroc!70!black, thick, ->] (0,0,0) -- (0,0,3.5) node[above, zeroc, font=\itshape\large] {z};
  \node[zeroc, font=\itshape\large, anchor=north east] at (0,0,0) {0};

  % shadow of the spiral on the floor (Archimedean spiral r = a t)
  \draw[dimc!60!black, dashed, domain=0:18.85, samples=250, smooth, variable=\t]
        plot ({0.1*\t*cos(\t r)},{0.1*\t*sin(\t r)},0);

  % drop lines: one every quarter turn
  \foreach \k in {1,...,12}{
    \pgfmathsetmacro{\tv}{\k*pi/2}
    \pgfmathsetmacro{\px}{0.1*\tv*cos(\tv r)}
    \pgfmathsetmacro{\py}{0.1*\tv*sin(\tv r)}
    \pgfmathsetmacro{\pz}{0.12*\tv}
    \draw[dimc!50!black, dotted] (\px,\py,0) -- (\px,\py,\pz);
  }

  % the spiral itself; the arrow says "it keeps going"
  \draw[wavec, very thick, ->, domain=0:18.85, samples=300, smooth, variable=\t]
        plot ({0.1*\t*cos(\t r)},{0.1*\t*sin(\t r)},{0.12*\t});

  % labels
  \node[wavec!80!white, font=\itshape\large, anchor=west] at (2.3,0,2.45) {$r\to\infty,\ z\to\infty$};
  \node[wavec!80!white, font=\itshape\large] at (-1.5,-2.4,2.2) {spiral};

\end{tikzpicture}
```

https://www.mathsisfun.com/algebra/trigonometry.html
$$
\sin²(\theta) + \cos²(\theta) = 1 \\
1 + \tan²(\theta) = \frac{}{} \\
1 + \cot²(\theta) = \csc²(\theta)
\sin(2\theta) = 2\sin(\theta)\cos(\theta) \\
\cos(2\theta) = \cos²(\theta) - \sin²(\theta) \\
\sin(a \pm b) = \sin(a) \cos(b) \pm \cos(a) \sin(b) \\
\cos(a \pm b) = \cos(a) \mp \sin(a) \sin(b)
$$