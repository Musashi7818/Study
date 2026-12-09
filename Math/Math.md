---
tags:
  - Study
ImgUrl: https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fwww.datakabinet.cz%2Ffiles%2Fimg%2Fproducts%2Fpos_archimedes_ze_syrakus.png%3Fw%3D500&f=1&nofb=1&ipt=4bab8e4538991283e15e4ba86fb818097a2bb5dbb1ef5669bb4f0fe680535408&ipo=images
---
A Matemática é a arte de explicar o universo, com ela definimos conceitos complexos em fórmulas legíveis e de fácil interpretação.

Estudar a matemática não deve restringir-se a decorar fórmulas e nomeclaturas, isso apenas limita o entendimento do estudante à sua capacidade de lembrar detalhes específicos. Ao contrário, estas são apenas ferramentas para facilitar a explicação de assuntos mais complexos, portanto, não devem ser considerados fins em si mesmos.

O caminho das artes exatas deve ser seguido como um meio de desenvolvimento pessoal. Quanto mais praticamos, refletimos e aprendemos, melhor nos tornamos nos outros aspectos de nossas vidas.

![[Math.base]]
$$
\left.
\begin{aligned}
x + 3 &= 7 \\
x &= 4
\end{aligned}
\right\}
\text{ solved by subtracting } 3
$$

$$
\underbrace{a + b + c}_{\text{three terms}}\\\\
\overbrace{a + b + c}^{\text{three terms}}
$$

$$
\overbrace{\underbrace{1 + 2 + \cdots + n}_{n \text{ terms}}}^{\text{sum}} = \frac{n(n+1)}{2}
$$

$$
\underbrace{\frac{1}{2}mv^2}_{\text{kinetic energy}} + \underbrace{mgh}_{\text{potential energy}} = E
$$
# Fatoração:
$$
(a + b)² = a² + 2ab + b² \\
(a - b)² = a² -2ab + b² \\
(a + b)(a - b) 2a - 2b \\
(a + b)³ = a³ + 3a²b + 3ab² + b³ \\
(a - b)³ = a³ - 3a²b + 3ab² - b³ \\
a³ + b³ = (a+b)(a² - ab + b²) \\
a³ - b³ = (a - b)(a² + ab + b²)
$$

# Albebra:
$$
x = \frac{-b \pm \sqrt{ b² - 4ac }}{2a} \\
S_{n} = \frac{(a_{1} + a_{n})n}{2} \\
S_{n} = a_{1}\frac{q^n - 1}{q - 1} \\
a^\frac{p}{q} = (^q\sqrt{a}^p) \\
\ln(ab) = \ln a + \ln b \\
\ln (a^x) = x \ln a
$$

# Geometry:

## Degrees:
A really useful thing in geometry is calculate the angulation of something, we do it with a measure value called $degrees°$, also called $angles$:

```tikz
\definecolor{circc}{HTML}{2F5FA8}
\definecolor{axisc}{HTML}{4F6FB5}
\definecolor{ptc}{HTML}{7D886A}
\definecolor{radc}{HTML}{E83A3A}

\begin{tikzpicture}[x=2cm, y=2cm, >=latex, font=\ttfamily]

\draw[circc, thin] (0,0) circle (2);

\draw[axisc, thick] (-2,0) node[left, font=\itshape\large] {$180°$} -- (2,0) node[right, font=\itshape\large] {$0°$};

\draw[axisc, thick] (0,2) node[above, font=\itshape\large] {$90°$} -- (0,-2) node[below, font=\itshape\large] {$270°$};

\draw[axisc, thick] (1.4,1.4) node[above right, font=\itshape\large] {$45°$} -- (-1.4,-1.4) node[below left, font=\itshape\large] {$225°$};

\draw[axisc, thick] (-1.4,1.4) node[above left, font=\itshape\large] {$135°$} -- (1.4,-1.4) node[below right, font=\itshape\large] {$315°$};

\draw[axisc, thick] (1,1.732) node[above right, font=\itshape\large] {$60°$} -- (-1,-1.732) node[below, font=\itshape\large] {$240°$};

\draw[axisc, thick] (1.732,1) node[above right, font=\itshape\large] {$30°$} -- (-1.732,-1) node[below left, font=\itshape\large] {$210°$};

\draw[axisc, thick] (1.732,-1) node[above right, font=\itshape\large] {$150°$} -- (-1.732,1) node[below left, font=\itshape\large] {$330°$};

\draw[axisc, thick] (-1,1.732) node[above, font=\itshape\large] {$120°$} -- (1,-1.732) node[below, font=\itshape\large] {$300°$};

\end{tikzpicture}
```
***
## Radians:
The radians is another way to measure angles:

```tikz
\definecolor{discc}{HTML}{E6F3FC}
\definecolor{sectc}{HTML}{BFE0F7}
\definecolor{bluec}{HTML}{2F6FDC}
\definecolor{orangec}{HTML}{FF5A1F}

\begin{tikzpicture}[x=1cm, y=1cm, >=latex, font=\ttfamily]

  % radius, angle of 1 radian in degrees (180/pi), and half of it
  \pgfmathsetmacro{\R}{2.2}
  \pgfmathsetmacro{\oneRad}{180/pi}
  \pgfmathsetmacro{\halfRad}{\oneRad/2}

  % full disc
  \filldraw[fill=discc, draw=discc] (0,0) circle (\R);

  % sector of 1 radian
  \filldraw[fill=sectc, draw=bluec, line width=1.4pt]
        (0,0) -- (\R,0) arc[start angle=0, end angle=\oneRad, radius=\R] -- cycle;

  % thicker arc: its length equals the radius
  \draw[bluec, line width=2.2pt] (\R,0) arc[start angle=0, end angle=\oneRad, radius=\R];

  % radius dimension arrow below the horizontal radius
  \draw[bluec, <->, thick] (0,-0.45) -- (\R,-0.45);
  \node[bluec, font=\ttfamily\huge] at (1.1,-0.95) {radius};

  % angle arrow inside the sector
  \draw[orangec, <->, thick] (1.5,0) arc[start angle=0, end angle=\oneRad, radius=1.5];
  \node[orangec, font=\ttfamily\huge] at (-0.5,1.3) {1 Radian};

  % label for the arc length, with a curved pointer
  \node[bluec, font=\ttfamily\large, anchor=south] at (1.4,3.2) {length = radius};
  \draw[bluec, ->, thick] (2.7,2.9) to[bend left=25]
        ({\R*cos(\halfRad)+0.1},{\R*sin(\halfRad)+0.1});

  % center point
  \filldraw[black] (0,0) circle (2pt);

\end{tikzpicture}
```
It's calculated by using the radius of the circle, using it's value to get a point on the circle:
```tikz
\definecolor{discc}{HTML}{141414}
\definecolor{lowc}{HTML}{9CC4E4}
\definecolor{bluec}{HTML}{1010E0}
\definecolor{goldc}{HTML}{E0A818}

\begin{tikzpicture}[x=1cm, y=1cm, >=latex, font=\ttfamily]

\pgfmathsetmacro{\R}{3.0}
  \pgfmathsetmacro{\oneRad}{180/pi}   % 1 radian in degrees (about 57.3)

% upper half disc (dark fill)
  \filldraw[fill=discc, draw=bluec, line width=1.4pt]
        (\R,0) arc[start angle=0, end angle=180, radius=\R] -- cycle;

\end{tikzpicture}
```
A radian is related to the value of $\pi$:

```tikz
\definecolor{discc}{HTML}{141414}
\definecolor{lowc}{HTML}{9CC4E4}
\definecolor{bluec}{HTML}{1010E0}
\definecolor{goldc}{HTML}{E0A818}

\begin{tikzpicture}[x=1cm, y=1cm, >=latex, font=\ttfamily]


  \pgfmathsetmacro{\R}{3.0}
  \pgfmathsetmacro{\oneRad}{180/pi}   % 1 radian in degrees (about 57.3)

  % upper half disc (dark fill)
  \filldraw[fill=discc, draw=bluec, line width=1.4pt]
        (\R,0) arc[start angle=0, end angle=180, radius=\R] -- cycle;

  % lower half circle (thin, light outline)
  \draw[lowc, thin] (\R,0) arc[start angle=0, end angle=-180, radius=\R];

  % three radius-length slices of 1 radian each, measured from the right
  \foreach \k in {1,2,3}{
    \pgfmathsetmacro{\ang}{\k*\oneRad}
    \draw[bluec, line width=1.4pt] (0,0) -- ({\R*cos(\ang)},{\R*sin(\ang)});
  }

  % the leftover 0.1416... radian, drawn up to 180 degrees
  \draw[bluec, line width=1.4pt] (0,0) -- (-\R,0);

  % semicircular double arrow (180 degrees) in gold
  \draw[goldc, <->, line width=1.2pt] (1.2,0) arc[start angle=0, end angle=180, radius=1.2];

  % text under the diameter
  \node[goldc, font=\ttfamily\huge] at (0,-0.55) {3.1416... Radians};
  \node[goldc, font=\ttfamily\huge] at (0,-1.2)  {= {\boldmath$\pi$} Radians};
  \node[goldc, font=\ttfamily\huge] at (0,-1.85) {= 180$^\circ$};

\end{tikzpicture}
```
So, $\pi Radians = 180°$ 
https://www.mathsisfun.com/geometry/degrees.html
$$
y - y_{0} = m(x - x_{0}) \\
\tan \theta = \\
(x - x_{0})² + (y - y_{0})² = r² \\
d = \sqrt{ (x_{2} - x_{1})^2 + (y_{2} - y_{1})²} 
$$

# Log:
