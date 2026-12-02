# BUET Term Final 7-Day Problem Bank — Differential Calculus

**Source Corpus:** All **13 unique BUET L-1/T-1 CSE Term Final Examinations** from **2010–11 through 2024–25** (MATH 141 / MATH 145; excluding 2015–16 and 2016–17 which are not in the archive, and deduplicating the 2021–22 and 2022–23 twin scans).  
**Coverage:** **118 raw `[DC]` sub-questions** consolidated into **109 unique numbered problems** (9 exact/superset repeat instances merged with all exam years cited). Zero omissions.

## Overview by Day

| Day | Topic | Raw `[DC]` Count | Merged Duplicates | Unique Problems | IDs |
|---:|---|---:|---:|---:|---|
| **Day 1** | Limits, Continuity, Differentiability & Indeterminate Forms (L'Hôpital's Rule) | 26 | 2 | **24** | `1.1` – `1.24` |
| **Day 2** | Successive Differentiation & Leibniz's Theorem | 14 | 2 | **12** | `2.1` – `2.12` |
| **Day 3** | Mean Value Theorems (Rolle, Lagrange, Cauchy) & Series Expansions (Taylor / Maclaurin & Remainders) | 22 | 1 | **21** | `3.1` – `3.21` |
| **Day 4** | Partial Differentiation, Chain Rule & Euler's Theorem | 14 | 1 | **13** | `4.1` – `4.13` |
| **Day 5** | Extrema, Concavity, Inflection Points & Applied Optimization | 18 | 1 | **17** | `5.1` – `5.17` |
| **Day 6** | Tangents, Normals, Subtangent, Subnormal & Pedal Equations | 14 | 2 | **12** | `6.1` – `6.12` |
| **Day 7** | Curvature, Circle of Curvature & Asymptotes | 10 | 0 | **10** | `7.1` – `7.10` |
| **Total** | **All 7 Days** | **118** | **9** | **109** | `1.1` – `7.10` |

---

## Day 1: Limits, Continuity, Differentiability & Indeterminate Forms (L'Hôpital's Rule)

### Part A — Limits & Existence of Limits

- **1.1** `[BUET 2012–13 Q1(b)]`  
  If
  $$f(x) = \begin{cases} \dfrac{|x - 2|}{x - 2}, & x \ne 2 \\ 0, & x = 2 \end{cases}$$
  sketch the graph of $f(x)$ and find $\displaystyle \lim_{x \to 2} f(x)$.

- **1.2** `[BUET 2010–11 Q1(b); 2020–21 Q1(b)]`  
  Test whether the limit
  $$\lim_{x \to \pi/2} \frac{e^{\tan x} - 1}{e^{\tan x} + 1}$$
  exists. If it exists, find the value of the limit.

- **1.3** `[BUET 2021–22 Q1(c)]`  
  Find $\displaystyle \lim_{x \to +\infty} \bigl[\ln x - \ln(1 + x)\bigr]$.  
  *[Printed: $n \to +\infty$; intended: $x \to +\infty$.]*

### Part B — Indeterminate Forms & L'Hôpital's Rule

- **1.4** `[BUET 2024–25 Q1(c)]`  
  Applying the hypothesis of L'Hôpital's theorem, evaluate the limit
  $$\lim_{x \to \infty} a^x \sin\!\left(\frac{b}{a^x}\right), \quad a > 1.$$

- **1.5** `[BUET 2023–24 Q1(c)]`  
  Evaluate the limit:
  $$\lim_{x \to 2} \left( \frac{1}{x - 2} - \frac{1}{\ln(x - 1)} \right).$$

- **1.6** `[BUET 2014–15 Q1(b)]`  
  Evaluate:
  - (i) $\displaystyle \lim_{x \to \pi} \left(\frac{2\pi}{x} - 1\right)^{\tan(x/2)}$
  - (ii) $\displaystyle \lim_{x \to 0} \cot x \log \frac{1 - x}{1 + x}$.

- **1.7** `[BUET 2011–12 Q1(b)]`  
  Find $\displaystyle \lim_{x \to 0} (\cos x)^{\frac{1}{x^2}}$.

- **1.8** `[BUET 2018–19 Q2(c)]`  
  Evaluate $\displaystyle \lim_{x \to 0} x^{2 \sin x}$.

- **1.9** `[BUET 2017–18 Q1(c)]`  
  Evaluate $\displaystyle \lim_{x \to \infty} (x + e^x)^{2/x}$.

- **1.10** `[BUET 2013–14 Q1(b); 2022–23 Q1(b)]`  
  Evaluate $\displaystyle \lim_{x \to 1} (1 - x^2)^{1/\log_e(1 - x)}$ *[2022–23 explicitly specifies: using L'Hôpital's rule]*.

- **1.11** `[BUET 2019–20 Q1(b)]`  
  Evaluate:
  $$\lim_{x \to \infty} \left( \frac{c_1^{1/x} + c_2^{1/x} + c_3^{1/x} + \cdots + c_n^{1/x}}{n} \right)^{nx}.$$

### Part C — Piecewise Functions: Continuity, Differentiability & Graph Sketching

- **1.12** `[BUET 2010–11 Q1(a)]`  
  Sketch the graph of the function
  $$f(x) = \begin{cases} x^2 + 1 & \text{for } x < 0 \\ 1 & \text{for } 0 \le x < 1 \\ \dfrac{1}{x} & \text{for } x \ge 1 \end{cases}$$
  and discuss the continuity and differentiability of $f(x)$ at $x = 0$ and at $x = 1$.

- **1.13** `[BUET 2020–21 Q1(a)]`  
  Sketch the graph of the function
  $$f(x) = \begin{cases} 1 - x^2 & \text{for } x < 0 \\ 1 & \text{for } 0 \le x < 1 \\ \dfrac{1}{x} & \text{for } x > 1 \end{cases}$$
  and discuss the continuity and differentiability of $f(x)$ at $x = 0$ and at $x = 1$.  
  *[Note: $f(1)$ is omitted in the printed definition ($0 \le x < 1$ and $x > 1$), making $f$ undefined—hence discontinuous—at $x = 1$.]*

- **1.14** `[BUET 2017–18 Q1(a)]`  
  A function $f(x)$ is defined as follows:
  $$f(x) = \begin{cases} x^2 + 1 & \text{when } 0 \le x < \frac{1}{2} \\ 0 & \text{when } x = \frac{1}{2} \\ x + 3 & \text{when } \frac{1}{2} < x \le 1 \end{cases}$$
  Discuss the continuity and differentiability of $f(x)$ at $x = 0$ and $x = \frac{1}{2}$. Also sketch the curve of $f(x)$.

- **1.15** `[BUET 2011–12 Q1(a)]`  
  A function $f(x)$ is defined as follows:
  $$f(x) = \begin{cases} 1 + x & \text{when } x \le 0 \\ x & \text{when } 0 < x < 1 \\ 2 - x & \text{when } 1 \le x \le 2 \\ 2x - x^2 & \text{when } x > 2 \end{cases}$$
  Sketch the graph of $f(x)$ and discuss the continuity and differentiability of $f(x)$ at $x = 1$ and $x = 2$.

- **1.16** `[BUET 2012–13 Q1(a)]`  
  Is $f(x)$ defined below continuous at $x = 1$ and $x = 2$? Does $f'(x)$ exist for these values?
  $$f(x) = \begin{cases} x, & 0 < x < 1 \\ 2 - x, & 1 \le x \le 2 \\ x - \dfrac{1}{2}x^2, & x > 2 \end{cases}$$
  Also sketch $f(x)$.

- **1.17** `[BUET 2018–19 Q1(a)]`  
  A function is defined by
  $$f(x) = \begin{cases} x, & 0 < x < 1 \\ 2 - x, & 1 \le x \le 2 \\ -\dfrac{1}{2}x^2, & x > 2 \end{cases}$$
  Discuss the continuity and differentiability of $f(x)$ at $x = 1$ and $x = 2$. Also sketch the graph of $f(x)$.

- **1.18** `[BUET 2013–14 Q1(a)]`  
  A function $f(x)$ is defined as follows:
  $$f(x) = \begin{cases} 5x - 4 & \text{when } 0 < x \le 1 \\ 4x^2 - 3x & \text{when } 1 < x < 2 \\ 3x + 4 & \text{when } x \ge 2 \end{cases}$$
  Discuss the continuity of $f(x)$ at $x = 1$ and the existence of $f'(x)$ at $x = 2$. Also sketch the graph of $f(x)$.

- **1.19** `[BUET 2014–15 Q1(a)]`  
  A function $f(x)$ is defined as follows:
  $$f(x) = \begin{cases} 1, & -\infty < x < 0 \\ 1 + \sin x, & 0 \le x < \pi/2 \\ 2 + (x - \pi/2)^2, & \pi/2 \le x < \infty \end{cases}$$
  Discuss the continuity and differentiability of $f(x)$ at $x = 0$ and $x = \pi/2$.

- **1.20** `[BUET 2019–20 Q1(a)]`  
  Suppose
  $$f(x) = \begin{cases} s(x), & -\infty < x \le \pi \\ \dfrac{\pi^2}{4} + 1, & \pi < x \le 2\pi \\ t(x), & 2\pi < x < \infty \end{cases}$$
  where:
  - $y = s(x)$ is found by translating the graph of $y = x^2$ by $\frac{\pi}{2}$ units to the right and then moving it $1$ unit upward.
  - $y = t(x)$ is generated sequentially by: (I) translating $y = |x|$ by $2\pi$ units to the right, (II) reflecting the result about the $x$-axis, and (III) moving the resultant $\frac{\pi^2}{4}$ units upward.

  Sketch the graph of $f(x)$ and check the differentiability of $f(x)$ at $x = \pi$.

- **1.21** `[BUET 2024–25 Q1(a)]`  
  Define the limit of a function. Suppose
  $$f(x) = \begin{cases} a + bx, & x < 1 \\ 4, & x = 1 \\ b - ax, & x > 1 \end{cases}$$
  and $\displaystyle \lim_{x \to 1} f(x) = 1$. What are the possible values of $a$ and $b$? Also, sketch the graph of $f(x)$ and discuss the continuity and differentiability of $f(x)$ at $x = 1$.

- **1.22** `[BUET 2021–22 Q1(a)]`  
  A function $f(x)$ is defined as
  $$f(x) = \begin{cases} 5x - 4, & x \le 1 \\ cx^2 - dx, & 1 < x < 2 \\ 3x + 4, & x \ge 2 \end{cases}.$$
  Find the values of $c$ and $d$ for which $f(x)$ is continuous everywhere. Also, discuss the differentiability of $f(x)$ at $x = 1$ and $x = 2$.

- **1.23** `[BUET 2022–23 Q1(a)]`  
  Find the values of the constants $k$ and $m$, if possible, that will make the function
  $$f(x) = \begin{cases} 2x^3 + x + 7 & \text{when } x \le -1 \\ m(x + 1) + k & \text{when } -1 < x \le 2 \\ x^2 + 5 & \text{when } x > 2 \end{cases}$$
  continuous everywhere. Also discuss the differentiability of $f(x)$ at $x = 2$.

- **1.24** `[BUET 2023–24 Q1(a)]`  
  Find the values of the constants $a$ and $b$, if possible, that will make the function
  $$f(x) = \begin{cases} \dfrac{x^4 + 1}{x^2}, & x < -2 \\[8pt] \dfrac{a(x + 1)^3}{2}, & -2 \le x \le -\dfrac{1}{2} \\[8pt] x^2 + b, & x > -\dfrac{1}{2} \end{cases}$$
  continuous everywhere. Also sketch the function $f(x)$ and discuss the differentiability of $f(x)$ at $x = -2$ and $x = -\dfrac{1}{2}$.

---

## Day 2: Successive Differentiation & Leibniz's Theorem

### Part A — Direct $n$-th Derivative

- **2.1** `[BUET 2013–14 Q1(c)]`  
  Find the $n$-th derivative of the function $y = \tan^{-1}\!\left(\dfrac{1 + x}{1 - x}\right)$.

### Part B — Leibniz's Theorem: Inverse Trigonometric & Algebraic Functions

- **2.2** `[BUET 2018–19 Q1(b)]`  
  State and prove Leibniz's theorem. If $y = \sin^{-1} x$, then find $y_n$ for $x = 0$.

- **2.3** `[BUET 2017–18 Q1(b)]`  
  If $x = \tan u$, find the value of
  $$(1 + x^2) u_{n+2} + 2(n + 1) x u_{n+1} + n(n + 1) u_n$$
  and hence find $(u_n)_0$.

- **2.4** `[BUET 2012–13 Q2(a); 2022–23 Q1(c)]`  
  State Leibniz's theorem *[2012–13 Q2(a)]*. For the function $y = \dfrac{1}{2}(\tan^{-1} x)^2$, use Leibniz's theorem to prove that
  $$y_{n+2}(0) + 2n^2 y_n(0) + n(n - 1)^2(n - 2) y_{n-2}(0) = 0.$$
  *[2012–13 asks to "find the value of" the left-hand side, which equals $0$.]*

- **2.5** `[BUET 2011–12 Q2(a)]`  
  If $y = \sin(a \sin^{-1} x)$, show that
  $$(1 - x^2) y_{n+2} - (2n + 1) x y_{n+1} - (n^2 - a^2) y_n = 0$$
  and find the value of $(y_n)_0$.

- **2.6** `[BUET 2013–14 Q2(a)]`  
  Use Leibniz's theorem to find the value of
  $$\bigl\{1 - (ax + b)^2\bigr\} y_{n+2} - (2n + 1) a(ax + b) y_{n+1} + (m^2 - n^2) a^2 y_n$$
  if $y = A \sin\!\bigl\{m \sin^{-1}(ax + b)\bigr\}$.  
  *[Note: the $+$ in $y_{n+2}$ is faintly printed on the scan; mathematically $y_{n+2}$.]*

- **2.7** `[BUET 2020–21 Q2(a)]`  
  If $y = e^{a \sin^{-1} x}$, show that
  $$(1 - x^2) y_{n+2} - (2n + 1) x y_{n+1} - (n^2 + a^2) y_n = 0$$
  and find the value of $y_n$ at $x = 0$.

- **2.8** `[BUET 2010–11 Q2(a)]`  
  If $y = e^{m \cos^{-1} x}$, show that
  $$(1 - x^2) y_{n+2} - (2n + 1) x y_{n+1} - (n^2 + m^2) y_n = 0$$
  and find the value of $y_n$ at $x = 0$.

- **2.9** `[BUET 2014–15 Q1(c)]`  
  Use Leibniz's theorem to find $y_n(x)$ at $x = 0$ both for even and odd $n$, where
  $$y = \left(x + \sqrt{1 + x^2}\right)^m.$$

### Part C — Leibniz's Theorem: Logarithmic-Trigonometric Functions

- **2.10** `[BUET 2019–20 Q2(a); 2023–24 Q1(b)]`  
  State Leibniz's theorem *[2023–24 Q1(b)]*. If $y = a \cos(\ln x) + b \sin(\ln x)$ *[2019–20 writes $m \sin(\ln x) + r \cos(\ln x)$]*, prove that
  $$x^2 y_{n+2} + (2n + 1) x y_{n+1} + (n^2 + 1) y_n = 0.$$
  *[Exam print notes: 2019–20 omits the factor $x$ in $(2n+1) x y_{n+1}$ and asks to "find the value"; 2023–24 prints $n(n+1)y_n$ for the last term, whereas differentiating $x^2 y_2 + x y_1 + y = 0$ yields $(n^2 + 1)y_n$.]*

- **2.11** `[BUET 2021–22 Q1(b)]`  
  State Leibniz's theorem. If $y = \sin\!\bigl(a \ln(x + b)\bigr)$, prove that
  $$(b + x)^2 y_{n+2} + (2n + 1)(x + b) y_{n+1} + (n^2 + a^2) y_n = 0.$$

- **2.12** `[BUET 2024–25 Q1(b)]`  
  If $\cos^{-1}\!\left(\dfrac{y}{a}\right) = \ln\!\left(\dfrac{x}{n}\right)^n$, use Leibniz's theorem to prove that
  $$x^2 y_{n+2} + (2n + 1) x y_{n+1} + 2n^2 y_n = 0.$$

---

## Day 3: Mean Value Theorems (Rolle, Lagrange, Cauchy) & Series Expansions (Taylor / Maclaurin & Remainders)

### Part A — Rolle's Theorem

- **3.1** `[BUET 2023–24 Q2(a)]`  
  State and prove Rolle's theorem.

- **3.2** `[BUET 2020–21 Q3(a)]`  
  - (i) State and prove Rolle's theorem.
  - (ii) Find the two $x$-intercepts of the function $f(x) = x^2 - 5x + 4$ and confirm that $f'(c) = 0$ at some point $c$ between those intercepts. Sketch the graph.

- **3.3** `[BUET 2010–11 Q3(a)]`  
  State and prove Rolle's theorem and verify it for the function $f(x) = x^3 - x^2 - 4x + 4$ in the interval $(-2, 2)$.

- **3.4** `[BUET 2011–12 Q3(a)]`  
  State and prove Rolle's theorem. A function is defined as follows:
  $$f(x) = \begin{cases} x, & 0 \le x \le 1 \\ -x, & -1 \le x \le 0 \end{cases}$$
  Is Rolle's theorem applicable to the function $f(x)$ in $-1 \le x \le 1$?

- **3.5** `[BUET 2022–23 Q2(a)]`  
  Discuss the applicability of Rolle's theorem to $f(x) = \ln\!\left(\dfrac{x^2 + ab}{x(a + b)}\right)$ in the interval $[a, b]$.

- **3.6** `[BUET 2018–19 Q2(a)]`  
  State and prove Rolle's theorem. Suppose that two runners in a $100\text{ m}$ dash finish in a tie. Check whether they had the same velocity at least once during the race or not. Justify your answer.

### Part B — Lagrange's & Cauchy's Mean Value Theorems

- **3.7** `[BUET 2011–12 Q3(b)]`  
  Verify the Mean Value Theorem for the function $f(x) = Ax^2 + Bx + C$ in the interval $(a, b)$.

- **3.8** `[BUET 2017–18 Q2(b)]`  
  If the Mean Value Theorem is $f(b) - f(a) = (b - a) f'(x_1)$, find $x_1$, where $f(x) = x^2 - 3x - 1$, $a = \dfrac{11}{7}$, and $b = \dfrac{13}{7}$.

- **3.9** `[BUET 2013–14 Q3(b); 2022–23 Q2(b)]`  
  In the Mean Value Theorem $f(a + h) - f(a) = h f'(a + \theta h)$, $0 < \theta < 1$, if
  $$f(x) = \frac{1}{3}x^3 - \frac{3}{2}x^2 + 2x \quad \text{and } a = 0,\; h = 3,$$
  show that $\theta$ has two values and find them.

- **3.10** `[BUET 2021–22 Q2(b)]`  
  State the Mean Value Theorem. Verify the Mean Value Theorem for $f(x) = x^{2/3}$ on the interval $[-2, 3]$.

- **3.11** `[BUET 2024–25 Q2(a)]`  
  Explain the velocity interpretation of the Mean Value Theorem. Verify the Mean Value Theorem for the function $f(x) = \tan x$ on the interval $[0, \pi]$.

- **3.12** `[BUET 2012–13 Q3(b)]`  
  State and prove the First Mean Value Theorem. Find the value of $c$ using Cauchy's Mean Value Theorem for the functions $f(x) = e^x$ and $g(x) = e^{-x}$ in the interval $(3, 5)$.

- **3.13** `[BUET 2014–15 Q2(c)]`  
  State the Mean Value Theorem. If $f(x + h) = f(x) + h f'(x) + \dfrac{h^2}{2!} f''(x + \theta h)$ ($0 < \theta < 1$), find the value of $\theta$ for $x = a$ when $f(x) = (x - a)^{5/2}$.

### Part C — Taylor / Maclaurin Series, Remainders & Numerical Approximation

- **3.14** `[BUET 2013–14 Q2(b)]`  
  Expand $y = e^x \log_e(1 + x)$ in a series of ascending powers of $x$.

- **3.15** `[BUET 2014–15 Q2(b)]`  
  Expand $y = \log \sec x$ in a series of ascending powers of $x$ up to the sixth power of $x$ inclusive.

- **3.16** `[BUET 2012–13 Q4(b)]`  
  Find the infinite series of $y = \log(1 + \cos 3x)$ and also state the condition under which the expansion is valid.

- **3.17** `[BUET 2017–18 Q2(a)]`  
  Expand $(\sin^{-1} x)^2$ in a series of ascending powers of $x$.

- **3.18** `[BUET 2018–19 Q2(b)]`  
  Find Lagrange's form of remainder after $n$ terms in the expansion of $e^{ax} \cos bx$ in powers of $x$.

- **3.19** `[BUET 2021–22 Q2(c)]`  
  Consider the function $f(x) = e^x$ at $x = 0$. Find a Taylor polynomial $P_n(x)$ for $f(x)$. Hence compute $P_5(0.1)$ and compare this result with $f(0.1)$. Also, compute the error bound for $P_5(0.1)$ using Lagrange's form of remainder.

- **3.20** `[BUET 2024–25 Q2(c)]`  
  Determine the Taylor series of $f(x) = \sin x$ around $x = \dfrac{\pi}{2}$ with Lagrange's form of remainder after $n$ terms, and calculate its radius of convergence.

- **3.21** `[BUET 2023–24 Q2(b)]`  
  Expand $\cos x$ in powers of $\left(x - \dfrac{\pi}{3}\right)$ with Lagrange's form of remainder and then approximate the value of $\cos 61^\circ$ using the expanded series by taking the first seven terms and the remainder term of the series. Also estimate the accuracy of your approximation.

---

## Day 4: Partial Differentiation, Chain Rule & Euler's Theorem

### Part A — Euler's Theorem for Homogeneous Functions

- **4.1** `[BUET 2017–18 Q2(c)]`  
  Verify Euler's theorem for the function
  $$u = \frac{x^{1/4} + y^{1/4}}{x^{1/5} + y^{1/5}}.$$

- **4.2** `[BUET 2021–22 Q3(a)]`  
  State and prove Euler's theorem for homogeneous functions. Verify Euler's theorem for
  $$f(x, y) = \frac{x^{1/3} + y^{1/3}}{x^{1/2} + y^{1/2}}.$$

- **4.3** `[BUET 2014–15 Q2(a)]`  
  State Euler's theorem for homogeneous functions of two variables of degree $n$. If $u = \sin^{-1}\!\left(\dfrac{x + y}{\sqrt{x} + \sqrt{y}}\right)$, show that
  $$x \frac{\partial u}{\partial x} + y \frac{\partial u}{\partial y} = \frac{1}{2} \tan u.$$

- **4.4** `[BUET 2011–12 Q3(c); 2012–13 Q4(a)]`  
  If $u = \tan^{-1}\!\left(\dfrac{x^3 + y^3}{x + y}\right)$, show that
  $$x \frac{\partial u}{\partial x} + y \frac{\partial u}{\partial y} = \sin 2u.$$
  *[2011–12 printed $\frac{\partial u}{dx}$ in the first term; intended: $\frac{\partial u}{\partial x}$.]*

- **4.5** `[BUET 2010–11 Q3(b)]`  
  If $u = \tan^{-1}\!\left(\dfrac{x^3 + y^3}{x - y}\right)$, show that $x \dfrac{\partial u}{\partial x} + y \dfrac{\partial u}{\partial y} = \sin 2u$ and evaluate $x^2 u_{xx} + 2xy u_{xy} + y^2 u_{yy}$.

- **4.6** `[BUET 2020–21 Q3(b)]`  
  If $u = \tan^{-1}\!\left(\dfrac{x^3 - y^3}{x + y}\right)$, show that $x \dfrac{\partial u}{\partial x} + y \dfrac{\partial u}{\partial y} = \sin 2u$ and evaluate $x^2 u_{xx} + 2xy u_{xy} + y^2 u_{yy}$.

- **4.7** `[BUET 2019–20 Q2(b)]`  
  Show that
  $$x^2 \frac{\partial^2 u}{\partial x^2} + y^2 \frac{\partial^2 u}{\partial y^2} + z^2 \frac{\partial^2 u}{\partial z^2} + 2xy \frac{\partial^2 u}{\partial x \partial y} + 2yz \frac{\partial^2 u}{\partial y \partial z} + 2zx \frac{\partial^2 u}{\partial z \partial x} = n(n - 1)u,$$
  where $u = x^n f\!\left(\dfrac{y}{x}, \dfrac{z}{x}\right)$.

### Part B — Higher-Order Partial Derivatives & Multivariable Chain Rule

- **4.8** `[BUET 2018–19 Q3(b)]`  
  If $u = x^2 \tan^{-1}\!\left(\dfrac{y}{x}\right) - y^2 \tan^{-1}\!\left(\dfrac{x}{y}\right)$, find the value of $\dfrac{\partial^2 u}{\partial x \partial y}$.

- **4.9** `[BUET 2013–14 Q2(c)]`  
  Define homogeneous function. If $u = \dfrac{x}{r^3}$ and $r^2 = x^2 + y^2 + z^2$, find the value of $u_{xx} + u_{yy} + u_{zz}$.

- **4.10** `[BUET 2022–23 Q2(c)]`  
  If $V = V(r)$ and $r^2 = x^2 + y^2 + z^2$, show that
  $$\frac{\partial^2 V}{\partial x^2} + \frac{\partial^2 V}{\partial y^2} + \frac{\partial^2 V}{\partial z^2} = \frac{d^2 V}{dr^2} + \frac{2}{r} \frac{dV}{dr}.$$

- **4.11** `[BUET 2023–24 Q2(c)]`  
  If $z = x \log(x + r) - r$, where $r^2 = x^2 + y^2$, show that:
  - (i) $\dfrac{\partial^2 z}{\partial x^2} + \dfrac{\partial^2 z}{\partial y^2} = \dfrac{1}{x + r}$
  - (ii) $\dfrac{\partial^3 z}{\partial x^3} = -\dfrac{x}{r^3}$.

- **4.12** `[BUET 2014–15 Q3(a)]`  
  If $u = f(x^2 + 2yz,\, y^2 + 2zx)$, find the value of
  $$(y^2 - zx)\frac{\partial u}{\partial x} + (x^2 - yz)\frac{\partial u}{\partial y} + (z^2 - xy)\frac{\partial u}{\partial z}.$$

- **4.13** `[BUET 2024–25 Q2(b)]`  
  If $u = f(x, y)$, $x = r \cosh \theta$, and $y = r \sinh \theta$, show that
  $$\left(\frac{\partial u}{\partial r}\right)^2 - \frac{1}{r^2}\left(\frac{\partial u}{\partial \theta}\right)^2 = \left(\frac{\partial u}{\partial x}\right)^2 - \left(\frac{\partial u}{\partial y}\right)^2.$$

---

## Day 5: Extrema, Concavity, Inflection Points & Applied Optimization

### Part A — Theory, Stationary Points, Concavity & Inflection Points

- **5.1** `[BUET 2023–24 Q3(a)]`  
  State and prove the necessary conditions for the existence of extremum values.

- **5.2** `[BUET 2024–25 Q3(a)]`  
  "The point of inflection is independent of the first derivative" — justify your answer with an example.

- **5.3** `[BUET 2011–12 Q4(c)]`  
  Find the intervals on which the function $f(x) = x^3 - 12x + 4$ is concave up and concave down.

- **5.4** `[BUET 2011–12 Q4(b)]`  
  If $y = (2x + 3)^2 (3x - 1)^2$, determine the nature of the stationary points.

- **5.5** `[BUET 2024–25 Q3(b)]`  
  Locate the relative maximum and minimum of $f(x) = \dfrac{4}{x} + \dfrac{36}{2 - x}$. Also, find the extremum values.

- **5.6** `[BUET 2010–11 Q4(a); 2020–21 Q4(a)]`  
  For the function $f(x) = x^4 - 8x^3 + 22x^2 - 24x + 5$, find the maximum and minimum values, discuss its concavity *[extra part in 2020–21 Q4(a)]*, and sketch the graph of $f(x)$.

- **5.7** `[BUET 2021–22 Q2(a)]`  
  If $f(x) = ax^3 + bx^2 + cx + d$ ($a \ne 0$), then:
  - (i) Prove that the cubic polynomial $f(x)$ has exactly one inflection point.
  - (ii) Prove that if a cubic polynomial has three $x$-intercepts, then the inflection point occurs at the average value of the intercepts.
  - (iii) Use the result in part (ii) to find the inflection point of $f(x) = x^3 - 3x^2 + 2x$, and check your result by using $f''$ to determine where $f(x)$ is concave up and concave down.

- **5.8** `[BUET 2022–23 Q3(c)]`  
  Find the equation of the tangent lines at the inflection points of the function
  $$y = x^4 - 6x^3 + 12x^2 - 8x.$$

- **5.9** `[BUET 2023–24 Q3(c)]`  
  Find the equation of the normal lines at the inflection points of the function
  $$y = x^4 - 8x^3 + 22x^2 - 24x + 5.$$

### Part B — Applied Optimization & Growth Models

- **5.10** `[BUET 2018–19 Q3(a)]`  
  Show that of all rectangles of given area, the square has the smallest perimeter.  
  *[Printed: "smallest area"; intended: "smallest perimeter".]*

- **5.11** `[BUET 2012–13 Q3(a)]`  
  A rectangular warehouse with a flat roof is to have a floor area of $9600\text{ square feet}$. The interior is to be divided into a store room and office space by an interior wall parallel to one pair of the sides of the warehouse. The roof and the floor area are the same. Find the dimensions that minimize the total length of the wall.

- **5.12** `[BUET 2017–18 Q3(b)]`  
  Find the largest rectangle that can be inscribed within the ellipse $\dfrac{x^2}{a^2} + \dfrac{y^2}{b^2} = 1$.

- **5.13** `[BUET 2013–14 Q3(c)]`  
  Find the radius and height of the right circular cylinder of largest volume that can be inscribed in a sphere with radius $6\text{ inches}$.

- **5.14** `[BUET 2014–15 Q3(c)]`  
  Find the volume of the greatest cylinder that can be inscribed in a right circular cone of height $h$ and semi-vertical angle $\alpha$.

- **5.15** `[BUET 2022–23 Q3(a)]`  
  A metal can with a volume of $60\text{ in}^3$ is to be constructed in the shape of a right circular cylinder. If the cost of the material for the side is $\$0.05/\text{in}^2$ and the cost for the top and bottom is $\$0.03/\text{in}^2$, find the dimensions of the can that will minimize the cost.

- **5.16** `[BUET 2019–20 Q3(a)]`  
  A man is floating in a rowboat $1\text{ mile}$ from the (straight) shoreline of a large lake. A town is located on the shoreline $1\text{ mile}$ from the point on the shoreline closest to the man. He intends to row in a straight line to some point $P$ on the shoreline and then walk the remaining distance to the town. To what point should he row in order to reach his destination in the least time if he can walk $4\text{ mi/h}$ and row $2\text{ mi/h}$?

- **5.17** `[BUET 2023–24 Q3(b)]`  
  The population of bacteria is governed by the function
  $$p(t) = \frac{p_0 k e^{rt}}{k - p_0 + p_0 e^{rt}},$$
  where $p_0$ is the initial amount of bacteria present in the medium. Find the maximum amount of bacteria in the medium. Also, find the time at which the bacteria population is growing fastest.

---

## Day 6: Tangents, Normals, Subtangent, Subnormal & Pedal Equations

### Part A — Tangents, Normals, Orthogonality, Subtangent & Subnormal

- **6.1** `[BUET 2024–25 Q3(c)]`  
  Find the equations of the tangent and normal to the curve $y(x - 2)(x - 3) - x + 7 = 0$ at the point where it intercepts the $x$-axis. Also, evaluate the subtangent, subnormal, length of tangent, and length of normal of the curve at that point.

- **6.2** `[BUET 2012–13 Q4(c)]`  
  Show that the curve $\left(\dfrac{x}{a}\right)^n + \left(\dfrac{y}{b}\right)^n = 2$ touches the straight line $\dfrac{x}{a} + \dfrac{y}{b} = 2$ at the point $(a, b)$ whatever be the value of $n$.

- **6.3** `[BUET 2018–19 Q3(c)]`  
  Find the condition that the conics $ax^2 + by^2 = 1$ and $a_1 x^2 + b_1 y^2 = 1$ shall cut orthogonally.

- **6.4** `[BUET 2011–12 Q2(b)]`  
  Find the condition that the curves $x^{2/3} + y^{2/3} = c^{2/3}$ and $\dfrac{x^2}{a^2} + \dfrac{y^2}{b^2} = 1$ may touch.

- **6.5** `[BUET 2010–11 Q2(b); 2017–18 Q3(a); 2020–21 Q2(b)]`  
  If the normal to the curve $x^{2/3} + y^{2/3} = a^{2/3}$ makes an angle $\phi$ with the axis of $x$, show that its equation is
  $$y \cos \phi - x \sin \phi = a \cos 2\phi.$$
  *[2017–18 Q3(a) uses angle $\theta$ and asks to find the value of $(y \cos \theta - x \sin \theta)$.]*

- **6.6** `[BUET 2013–14 Q3(a)]`  
  If $p_1$ and $p_2$ be the perpendiculars from the origin to the tangent and normal respectively at any point $(x, y)$ on the curve $x^{2/3} + y^{2/3} = a^{2/3}$, show that $4p_1^2 + p_2^2 = a^2$.

- **6.7** `[BUET 2014–15 Q3(b)]`  
  In the curve $x = \dfrac{y^2 - a^2}{4a} - \dfrac{a}{2} \log\dfrac{y}{a}$, show that the difference between the lengths of the tangent and the subtangent is constant.

- **6.8** `[BUET 2022–23 Q3(b)]`  
  Show that in the curve $a^2 y^5 = k(bx + c)^4$, the cube of the subtangent varies as the fifth power of the subnormal.

### Part B — Pedal Equations

- **6.9** `[BUET 2019–20 Q3(b)]`  
  Find the pedal equation of the parabola $y^2 = 4bx$ with respect to its focus.

- **6.10** `[BUET 2013–14 Q4(b)]`  
  Find the pedal equation of the curve $\dfrac{2r}{a} = 1 - \cos \theta$.

- **6.11** `[BUET 2021–22 Q3(b)]`  
  Find the pedal equation of the curve $x^{2/3} + y^{2/3} = r^{2/3}$.  
  *[Printed with constant parameter $r$ on the RHS; rename the constant to $a$ when denoting radial distance from the origin by $r$.]*

- **6.12** `[BUET 2014–15 Q4(b)]`  
  Show that the pedal equation of the curve $r^m = a^m \sin m\theta + b^m \cos m\theta$ is
  $$r^{m+1} = p\sqrt{a^{2m} + b^{2m}}.$$

---

## Day 7: Curvature, Circle of Curvature & Asymptotes

### Part A — Radius, Centre & Circle of Curvature

- **7.1** `[BUET 2010–11 Q4(b)]`  
  Find the radius of curvature and equation of the circle of curvature at the point $(3, 1)$ on the curve $y = x^2 - 6x + 10$.

- **7.2** `[BUET 2011–12 Q2(c)]`  
  Find the radius of curvature of the curve $\sqrt{x} + \sqrt{y} = \sqrt{a}$ at the point where $y = x$ cuts it.

- **7.3** `[BUET 2014–15 Q4(a)]`  
  If $(\alpha, \beta)$ be the coordinates of the centre of curvature of the curve $\sqrt{x} + \sqrt{y} = \sqrt{a}$ at $(x, y)$, show that $\alpha + \beta = 3(x + y)$.

- **7.4** `[BUET 2012–13 Q2(c)]`  
  Find the radii of curvature of the curve $y^2 = \dfrac{x^2(a + x)}{a - x}$ at the origin.

- **7.5** `[BUET 2013–14 Q4(a)]`  
  If $\rho_1$ and $\rho_2$ are the radii of curvature at the ends of a focal chord of the parabola $y^2 = 4ax$, show that
  $$\rho_1^{-2/3} + \rho_2^{-2/3} = (2a)^{-2/3}.$$
  *[Note: exponent on $\rho_1$ corrected by hand on the original exam paper to $-2/3$.]*

### Part B — Asymptotes

- **7.6** `[BUET 2010–11 Q4(c)]`  
  Find the asymptotes of the curve $x^3 - 2y^3 + xy(2x - y) + y(x - y) + 1 = 0$.

- **7.7** `[BUET 2013–14 Q4(c)]`  
  Find all the asymptotes of the curve $x^3 + 3x^2y - xy^2 - 3y^3 + x^2 - 2xy + 3y^2 + 4x + 5 = 0$.

- **7.8** `[BUET 2014–15 Q4(c)]`  
  Find all the asymptotes of the curve $x^3 - x^2y - xy^2 + y^3 + 2x^2 - 4y^2 + 2xy + x + y + 1 = 0$.

- **7.9** `[BUET 2011–12 Q4(a)]`  
  Find the area of the triangle formed by the asymptotes of the curve
  $$(x^2 - y^2) y - 2ay^2 + 5x - 7 = 0.$$

- **7.10** `[BUET 2012–13 Q2(b)]`  
  Find the area of the region formed by the asymptotes of the curve
  $$(x^2 - y^2)^2 = 2(x^2 + y^2).$$

---

## Complete Verification Table (All 118 Raw `[DC]` Sub-Questions Mapped)

| # | Exam Session | Course | Sub-Question | Marks | Day | Bank ID | Merge Status |
|---:|---|---|---|---:|---:|---|---|
| 1 | 2010–11 | MATH 141 | Q1(a) | 25 | Day 1 | `1.12` | Unique |
| 2 | 2010–11 | MATH 141 | Q1(b) | 10 | Day 1 | `1.2` | Merged with 2020–21 Q1(b) |
| 3 | 2010–11 | MATH 141 | Q2(a) | 20 | Day 2 | `2.8` | Unique |
| 4 | 2010–11 | MATH 141 | Q2(b) | 15 | Day 6 | `6.5` | Merged with 2017–18 Q3(a), 2020–21 Q2(b) |
| 5 | 2010–11 | MATH 141 | Q3(a) | 17 | Day 3 | `3.3` | Unique |
| 6 | 2010–11 | MATH 141 | Q3(b) | 18 | Day 4 | `4.5` | Unique |
| 7 | 2010–11 | MATH 141 | Q4(a) | 13 | Day 5 | `5.6` | Merged with 2020–21 Q4(a) |
| 8 | 2010–11 | MATH 141 | Q4(b) | 12 | Day 7 | `7.1` | Unique |
| 9 | 2010–11 | MATH 141 | Q4(c) | 10 | Day 7 | `7.6` | Unique |
| 10 | 2011–12 | MATH 141 | Q1(a) | 25 | Day 1 | `1.15` | Unique |
| 11 | 2011–12 | MATH 141 | Q1(b) | 10 | Day 1 | `1.7` | Unique |
| 12 | 2011–12 | MATH 141 | Q2(a) | 13 | Day 2 | `2.5` | Unique |
| 13 | 2011–12 | MATH 141 | Q2(b) | 12 | Day 6 | `6.4` | Unique |
| 14 | 2011–12 | MATH 141 | Q2(c) | 10 | Day 7 | `7.2` | Unique |
| 15 | 2011–12 | MATH 141 | Q3(a) | 15 | Day 3 | `3.4` | Unique |
| 16 | 2011–12 | MATH 141 | Q3(b) | 10 | Day 3 | `3.7` | Unique |
| 17 | 2011–12 | MATH 141 | Q3(c) | 10 | Day 4 | `4.4` | Merged with 2012–13 Q4(a) |
| 18 | 2011–12 | MATH 141 | Q4(a) | 15 | Day 7 | `7.9` | Unique |
| 19 | 2011–12 | MATH 141 | Q4(b) | 12 | Day 5 | `5.4` | Unique |
| 20 | 2011–12 | MATH 141 | Q4(c) | 8 | Day 5 | `5.3` | Unique |
| 21 | 2012–13 | MATH 141 | Q1(a) | 20 | Day 1 | `1.16` | Unique |
| 22 | 2012–13 | MATH 141 | Q1(b) | 15 | Day 1 | `1.1` | Unique |
| 23 | 2012–13 | MATH 141 | Q2(a) | 10 | Day 2 | `2.4` | Merged with 2022–23 Q1(c) |
| 24 | 2012–13 | MATH 141 | Q2(b) | 15 | Day 7 | `7.10` | Unique |
| 25 | 2012–13 | MATH 141 | Q2(c) | 10 | Day 7 | `7.4` | Unique |
| 26 | 2012–13 | MATH 141 | Q3(a) | 20 | Day 5 | `5.11` | Unique |
| 27 | 2012–13 | MATH 141 | Q3(b) | 15 | Day 3 | `3.12` | Unique |
| 28 | 2012–13 | MATH 141 | Q4(a) | 10 | Day 4 | `4.4` | Merged with 2011–12 Q3(c) |
| 29 | 2012–13 | MATH 141 | Q4(b) | 15 | Day 3 | `3.16` | Unique |
| 30 | 2012–13 | MATH 141 | Q4(c) | 10 | Day 6 | `6.2` | Unique |
| 31 | 2013–14 | MATH 141 | Q1(a) | 15 | Day 1 | `1.18` | Unique |
| 32 | 2013–14 | MATH 141 | Q1(b) | 10 | Day 1 | `1.10` | Merged with 2022–23 Q1(b) |
| 33 | 2013–14 | MATH 141 | Q1(c) | 10 | Day 2 | `2.1` | Unique |
| 34 | 2013–14 | MATH 141 | Q2(a) | 12 | Day 2 | `2.6` | Unique |
| 35 | 2013–14 | MATH 141 | Q2(b) | 10 | Day 3 | `3.14` | Unique |
| 36 | 2013–14 | MATH 141 | Q2(c) | 13 | Day 4 | `4.9` | Unique |
| 37 | 2013–14 | MATH 141 | Q3(a) | 12 | Day 6 | `6.6` | Unique |
| 38 | 2013–14 | MATH 141 | Q3(b) | 11 | Day 3 | `3.9` | Merged with 2022–23 Q2(b) |
| 39 | 2013–14 | MATH 141 | Q3(c) | 12 | Day 5 | `5.13` | Unique |
| 40 | 2013–14 | MATH 141 | Q4(a) | 12 | Day 7 | `7.5` | Unique |
| 41 | 2013–14 | MATH 141 | Q4(b) | 10 | Day 6 | `6.10` | Unique |
| 42 | 2013–14 | MATH 141 | Q4(c) | 13 | Day 7 | `7.7` | Unique |
| 43 | 2014–15 | MATH 141 | Q1(a) | 12 | Day 1 | `1.19` | Unique |
| 44 | 2014–15 | MATH 141 | Q1(b) | 12 | Day 1 | `1.6` | Unique |
| 45 | 2014–15 | MATH 141 | Q1(c) | 11 | Day 2 | `2.9` | Unique |
| 46 | 2014–15 | MATH 141 | Q2(a) | 11 | Day 4 | `4.3` | Unique |
| 47 | 2014–15 | MATH 141 | Q2(b) | 12 | Day 3 | `3.15` | Unique |
| 48 | 2014–15 | MATH 141 | Q2(c) | 12 | Day 3 | `3.13` | Unique |
| 49 | 2014–15 | MATH 141 | Q3(a) | 12 | Day 4 | `4.12` | Unique |
| 50 | 2014–15 | MATH 141 | Q3(b) | 12 | Day 6 | `6.7` | Unique |
| 51 | 2014–15 | MATH 141 | Q3(c) | 11 | Day 5 | `5.14` | Unique |
| 52 | 2014–15 | MATH 141 | Q4(a) | 11 | Day 7 | `7.3` | Unique |
| 53 | 2014–15 | MATH 141 | Q4(b) | 12 | Day 6 | `6.12` | Unique |
| 54 | 2014–15 | MATH 141 | Q4(c) | 12 | Day 7 | `7.8` | Unique |
| 55 | 2017–18 | MATH 145 | Q1(a) | 12 | Day 1 | `1.14` | Unique |
| 56 | 2017–18 | MATH 145 | Q1(b) | 13 | Day 2 | `2.3` | Unique |
| 57 | 2017–18 | MATH 145 | Q1(c) | 10 | Day 1 | `1.9` | Unique |
| 58 | 2017–18 | MATH 145 | Q2(a) | 14 | Day 3 | `3.17` | Unique |
| 59 | 2017–18 | MATH 145 | Q2(b) | 11 | Day 3 | `3.8` | Unique |
| 60 | 2017–18 | MATH 145 | Q2(c) | 10 | Day 4 | `4.1` | Unique |
| 61 | 2017–18 | MATH 145 | Q3(a) | 18 | Day 6 | `6.5` | Merged with 2010–11 Q2(b), 2020–21 Q2(b) |
| 62 | 2017–18 | MATH 145 | Q3(b) | 17 | Day 5 | `5.12` | Unique |
| 63 | 2018–19 | MATH 145 | Q1(a) | 18 | Day 1 | `1.17` | Unique |
| 64 | 2018–19 | MATH 145 | Q1(b) | 17 | Day 2 | `2.2` | Unique |
| 65 | 2018–19 | MATH 145 | Q2(a) | 18 | Day 3 | `3.6` | Unique |
| 66 | 2018–19 | MATH 145 | Q2(b) | 10 | Day 3 | `3.18` | Unique |
| 67 | 2018–19 | MATH 145 | Q2(c) | 7 | Day 1 | `1.8` | Unique |
| 68 | 2018–19 | MATH 145 | Q3(a) | 10 | Day 5 | `5.10` | Unique |
| 69 | 2018–19 | MATH 145 | Q3(b) | 10 | Day 4 | `4.8` | Unique |
| 70 | 2018–19 | MATH 145 | Q3(c) | 15 | Day 6 | `6.3` | Unique |
| 71 | 2019–20 | MATH 145 | Q1(a) | 15 | Day 1 | `1.20` | Unique |
| 72 | 2019–20 | MATH 145 | Q1(b) | 15 | Day 1 | `1.11` | Unique |
| 73 | 2019–20 | MATH 145 | Q2(a) | 15 | Day 2 | `2.10` | Merged with 2023–24 Q1(b) |
| 74 | 2019–20 | MATH 145 | Q2(b) | 15 | Day 4 | `4.7` | Unique |
| 75 | 2019–20 | MATH 145 | Q3(a) | 15 | Day 5 | `5.16` | Unique |
| 76 | 2019–20 | MATH 145 | Q3(b) | 15 | Day 6 | `6.9` | Unique |
| 77 | 2020–21 | MATH 145 | Q1(a) | 25 | Day 1 | `1.13` | Unique |
| 78 | 2020–21 | MATH 145 | Q1(b) | 10 | Day 1 | `1.2` | Merged with 2010–11 Q1(b) |
| 79 | 2020–21 | MATH 145 | Q2(a) | 20 | Day 2 | `2.7` | Unique |
| 80 | 2020–21 | MATH 145 | Q2(b) | 15 | Day 6 | `6.5` | Merged with 2010–11 Q2(b), 2017–18 Q3(a) |
| 81 | 2020–21 | MATH 145 | Q3(a) | 17 | Day 3 | `3.2` | Unique |
| 82 | 2020–21 | MATH 145 | Q3(b) | 18 | Day 4 | `4.6` | Unique |
| 83 | 2020–21 | MATH 145 | Q4(a) | 15 | Day 5 | `5.6` | Merged with 2010–11 Q4(a) (superset) |
| 84 | 2021–22 | MATH 141 | Q1(a) | 15 | Day 1 | `1.22` | Unique |
| 85 | 2021–22 | MATH 141 | Q1(b) | 15 | Day 2 | `2.11` | Unique |
| 86 | 2021–22 | MATH 141 | Q1(c) | 5 | Day 1 | `1.3` | Unique |
| 87 | 2021–22 | MATH 141 | Q2(a) | 15 | Day 5 | `5.7` | Unique |
| 88 | 2021–22 | MATH 141 | Q2(b) | 10 | Day 3 | `3.10` | Unique |
| 89 | 2021–22 | MATH 141 | Q2(c) | 10 | Day 3 | `3.19` | Unique |
| 90 | 2021–22 | MATH 141 | Q3(a) | 15 | Day 4 | `4.2` | Unique |
| 91 | 2021–22 | MATH 141 | Q3(b) | 10 | Day 6 | `6.11` | Unique |
| 92 | 2022–23 | MATH 141 | Q1(a) | 15 | Day 1 | `1.23` | Unique |
| 93 | 2022–23 | MATH 141 | Q1(b) | 8 | Day 1 | `1.10` | Merged with 2013–14 Q1(b) |
| 94 | 2022–23 | MATH 141 | Q1(c) | 12 | Day 2 | `2.4` | Merged with 2012–13 Q2(a) |
| 95 | 2022–23 | MATH 141 | Q2(a) | 10 | Day 3 | `3.5` | Unique |
| 96 | 2022–23 | MATH 141 | Q2(b) | 10 | Day 3 | `3.9` | Merged with 2013–14 Q3(b) |
| 97 | 2022–23 | MATH 141 | Q2(c) | 15 | Day 4 | `4.10` | Unique |
| 98 | 2022–23 | MATH 141 | Q3(a) | 13 | Day 5 | `5.15` | Unique |
| 99 | 2022–23 | MATH 141 | Q3(b) | 11 | Day 6 | `6.8` | Unique |
| 100 | 2022–23 | MATH 141 | Q3(c) | 11 | Day 5 | `5.8` | Unique |
| 101 | 2023–24 | MATH 141 | Q1(a) | 18 | Day 1 | `1.24` | Unique |
| 102 | 2023–24 | MATH 141 | Q1(b) | 11 | Day 2 | `2.10` | Merged with 2019–20 Q2(a) |
| 103 | 2023–24 | MATH 141 | Q1(c) | 6 | Day 1 | `1.5` | Unique |
| 104 | 2023–24 | MATH 141 | Q2(a) | 10 | Day 3 | `3.1` | Unique |
| 105 | 2023–24 | MATH 141 | Q2(b) | 13 | Day 3 | `3.21` | Unique |
| 106 | 2023–24 | MATH 141 | Q2(c) | 12 | Day 4 | `4.11` | Unique |
| 107 | 2023–24 | MATH 141 | Q3(a) | 8 | Day 5 | `5.1` | Unique |
| 108 | 2023–24 | MATH 141 | Q3(b) | 17 | Day 5 | `5.17` | Unique |
| 109 | 2023–24 | MATH 141 | Q3(c) | 10 | Day 5 | `5.9` | Unique |
| 110 | 2024–25 | MATH 141 | Q1(a) | 13 | Day 1 | `1.21` | Unique |
| 111 | 2024–25 | MATH 141 | Q1(b) | 12 | Day 2 | `2.12` | Unique |
| 112 | 2024–25 | MATH 141 | Q1(c) | 10 | Day 1 | `1.4` | Unique |
| 113 | 2024–25 | MATH 141 | Q2(a) | 10 | Day 3 | `3.11` | Unique |
| 114 | 2024–25 | MATH 141 | Q2(b) | 13 | Day 4 | `4.13` | Unique |
| 115 | 2024–25 | MATH 141 | Q2(c) | 12 | Day 3 | `3.20` | Unique |
| 116 | 2024–25 | MATH 141 | Q3(a) | 10 | Day 5 | `5.2` | Unique |
| 117 | 2024–25 | MATH 141 | Q3(b) | 12 | Day 5 | `5.5` | Unique |
| 118 | 2024–25 | MATH 141 | Q3(c) | 13 | Day 6 | `6.1` | Unique |

### Paper-by-Paper Integrity Summary

| Session | Course | Raw `[DC]` Count |
|---|---|---:|
| 2010–11 | MATH 141 | 9 |
| 2011–12 | MATH 141 | 11 |
| 2012–13 | MATH 141 | 10 |
| 2013–14 | MATH 141 | 12 |
| 2014–15 | MATH 141 | 12 |
| 2017–18 | MATH 145 | 8 |
| 2018–19 | MATH 145 | 8 |
| 2019–20 | MATH 145 | 6 |
| 2020–21 | MATH 145 | 7 |
| 2021–22 | MATH 141 | 8 |
| 2022–23 | MATH 141 | 9 |
| 2023–24 | MATH 141 | 9 |
| 2024–25 | MATH 141 | 9 |
| **Total (13 Unique Papers)** | — | **118** |
