# BUET MATH 141 — Differential & Integral Calculus Teaching Materials Audit

**Source Repository:** `/home/mushpi/IAM/Department of Mathematics/MATH111/MATH141/`
**Reference Syllabus:** `MATH141 Course Outline.pdf` (July 2023 session, Level-1 Term-1, CSE; Instructors: Mr. Md. Nahid Hasan [IC], Dr. Ishrat Zahan [DC], Dr. Md. Abdul Hakim Khan [ODE])
**Purpose:** Exhaustive audit of every DC & IC slide deck, student/senior class note, suggestion sheet, and primary BUET textbook TOC so the 7-day DC and IC curricula capture every required definition, theorem, proof technique, formula, classic BUET curve, and exam trap.

---

## 1. Executive Summary & Syllabus Reconciliation (2023 Course Outline vs. Class Materials)

### 1.1 Differential Calculus (DC) Comparison

| Topic | 2023 Course Outline | 14 DC Slide PDFs | `_DC Slides Combined.pdf` (132p) | DC Notes (`Mahee A`, `Adib`) | `DC - Motin` (15 Ch.) | Curriculum Priority |
|---|---|---|---|---|---|---|
| Functions & Limits (review) | Prerequisite | Embedded in Expansion (`lim (x^n-a^n)/(x-a)`) | Yes | Yes (`Mahee A`) | Ch. 1–2 | Quick review |
| **Continuity & Differentiability** | **Week 1** | **MISSING (no slide deck!)** | **No** | **Yes (`Mahee A`, 5p)** | Ch. 3 | **CORE (must add!)** |
| **Successive Differentiation & De Moivre** | **Week 2–3** | `Successive Differentiation.pdf` (8p) | Yes (p. 1–8) | Yes (`Mahee A` p. 5) | Ch. 6 | **CORE** |
| **Leibniz's Theorem & $(y_n)_0$** | **Week 2–3** | `Leibniz.pdf` (13p) + Ch. IV p. 6–8 | Yes (p. 9–21) | Proof in `Adib` | Ch. 7 | **CORE** |
| **Rolle's, Lagrange MVT, Cauchy MVT** | **Week 4–5** | `ROLLE, MVT THEOREM.pdf` (16p) | Yes (p. 22–37) | Proofs + ex. in `Adib` | Ch. 8 | **CORE** |
| **Maxima, Minima, Concavity, Inflection, Optimization** | **Week 4–5** | `Maximun and Minimum.pdf` (24p) | Yes (p. 57–80) | — | Ch. 12 | **CORE** |
| **Indeterminate Forms & L'Hôpital's Rule** | **Week 6** | `Expansion of Function.pdf` (11p) | Yes (p. 38–48) | — | Ch. 10 | **CORE** |
| **Taylor & Maclaurin (Lagrange & Cauchy Remainders)** | **Week 8–9** | `Taylor Series in Finite Form.pdf` (8p) | Yes (p. 49–56) | Proof in `Adib` | Ch. 9 | **CORE** |
| **Partial Differentiation** | **Week 10–11** | `Partial Derivatives.pdf` (8p) | Yes (p. 95–102) | — | Ch. 11 | **CORE** |
| **Euler's Theorem (Homogeneous Functions) & Chain Rule** | **Week 12** | `Eulers Theorem.pdf` (6p) | Yes (p. 103–108) | Proof in `Adib` | Ch. 11 | **CORE** |
| **Tangent & Normal (Cartesian, Implicit, Parametric)** | **Week 13** | `Tangent and Normal.pdf` (11p) | Yes (p. 109–119) | — | Ch. 13 | **CORE** |
| **Tangent & Normal in Polar Form** | Implicit under "Tangent, normal" | `Tangent and Normal in polar form.pdf` (9p, scanned) | Yes (p. 120–128) | Also in Farzin IC-2! | Ch. 13 | **HIGH (explicitly taught!)** |
| **Pedal Equation** | Not explicitly named | `Pedal Equation.pdf` (4p, scanned) | Yes (p. 129–132) | — | Ch. 13–14 | **MEDIUM-HIGH (in combined slides + Curvature)** |
| **Curvature, Radius & Circle of Curvature** | **NOT in 2023 outline** | `Curvature.pdf` (14p) | **Yes (p. 81–94)** | — | Ch. 14 | **MEDIUM-HIGH (in combined slides!)** |
| **Asymptotes (Algebraic Curves)** | **NOT in 2023 outline** | `Asymptotes.pdf` (9p) | **NO (excluded)** | — | Ch. 15 | **OPTIONAL / BONUS** |
| **Envelopes (1- & 2-Parameter Families)** | **NOT in 2023 outline** | `Envelope.pdf` (10p) | **NO (excluded)** | — | Not in Motin | **OPTIONAL / BONUS** |

> **Key Verification on `_DC Slides Combined.pdf`:**
> The 14 individual DC slide PDFs total **151 pages**, whereas `_DC Slides Combined.pdf` has **132 pages**. It is the exact concatenation of **12 of the 14 decks** in lecture order (`Successive Differentiation` → `Leibniz` → `ROLLE, MVT` → `Expansion of Function` → `Taylor Series in Finite Form` → `Maximun and Minimum` → `Curvature` → `Partial Derivatives` → `Eulers Theorem` → `Tangent and Normal` → `Tangent and Normal in polar form` → `Pedal Equation`). The two excluded decks are **`Asymptotes.pdf` (9p)** and **`Envelope.pdf` (10p)** ($132 + 9 + 10 = 151$).
> **Critical Gap in DC Slides:** Week 1 (**Continuity and Differentiability**) has **no slide deck**, but IS covered in `Mahee A/Class Note (DC).pdf` and the 2023 syllabus!

---

### 1.2 Integral Calculus (IC) Comparison

| Topic | 2023 Course Outline | Nahid Sir's Syllabus (`Sudipta B/01- Intro.pdf` & `int 1_merged`) | IC Slides & Notes Coverage | `AK Hazra` Ch. | Curriculum Priority |
|---|---|---|---|---|---|
| **Reduction Formulas** ($\sin^n, \cos^n, \tan^n, \cot^n, \sec^n, \csc^n, \sin^m\cos^n, (x^2+a^2)^{-n}, x^n e^{ax}, x^n\sin mx, x\sin^n x, e^{ax}\sin^n bx$) | Implicit under Week 1–2 | **Explicitly taught first!** (Before Wallis) | `Sudipta B`, `Adib`, `Arjo`, `Farzin 1`, `int 1_merged` | Ch. 6 | **CORE** |
| **Wallis's Formula** | **Week 1–2** | Item 2 | All IC notes | Ch. 8.12 | **CORE** |
| **Definite Integrals, Properties, MVT, FTC, Leibniz Integral Rule** | **Week 1–2** | Item 1 | `141B_C_14_12_23.pdf`, `Adib`, `Arjo`, `Farzin 1`, `int 1_merged` | Ch. 8 | **CORE** |
| **Definite Integral as Limit of a Sum (Riemann Sums)** | Implicit in Week 1–2 | Taught heavily (`141B_C_14_12_23.pdf`) | `141B_C_14_12_23.pdf`, `Adib`, `Arjo`, `Farzin 1`, `int 1_merged` | Ch. 8.11 | **CORE** |
| **Improper Integrals (Types 1, 2, 3 & Convergence Tests)** | **Week 3** | Item 3 | `Adib`, `Arjo`, `Farzin 3 & 4`, `int 1_merged` | Ch. 9 | **CORE** |
| **Beta & Gamma Functions (incl. Jacobian proof of $\Gamma(1/2)$, Duplication & Reflection formulas)** | **Week 4–5** | Item 4 | `Adib`, `Arjo`, `Bhagwan`, `Farzin 2`, `Integration-Full-Merged`, `int 1_merged` | Ch. 10 | **CORE** |
| **Parametric Equations & Polar Coordinates (Curve Tracing & Symmetry)** | **Week 6–7** | Item 5 | `Adib`, `Arjo`, `Farzin 1 & 2`, `Integration-Full-Merged`, `int 1_merged` | Ch. 11 | **CORE** |
| **Applications: Plane Area (Cartesian, Loops, Asymptotes, Polar)** | **Week 8–9** | Item 6.1–6.2 | `Integration Area Suggestion.pdf`, all IC notes | Ch. 11 | **CORE** |
| **Applications: Arc Length (Cartesian, Parametric, Polar) + Intrinsic Eq.** | **Week 8–9** | Item 6.3 | `Integration Area Suggestion.pdf`, all IC notes (`Integration-Full-Merged` adds Intrinsic Eq.) | Ch. 12 | **CORE** (Intrinsic Eq. = bonus) |
| **Applications: Volume of Solids (Disk, Washer, Shell, Cross-Section Slicing, Non-axis Revolution, Parametric & Polar Volume)** | **Week 10–12** | Item 6.4 | `Integration Area Suggestion.pdf`, all IC notes | Ch. 13 | **CORE** |
| **Applications: Surface Area of Revolution (Cartesian, Parametric, Polar)** | **Week 10–12** | Item 6.4 | `Integration Area Suggestion.pdf`, all IC notes | Ch. 13.4–13.5 | **CORE** |
| **Multiple Integrals (Double & Triple Integrals)** | **Week 13** | **OMITTED in Nahid Sir's 2023 `01- Intro.pdf` & `Farzin`/`Arjo`/`Adib`!** | **Present ONLY in Senior note `Integration-Full-Merged.pdf` (p. 131–153)** (plus 2D Polar Jacobian used for $\Gamma(1/2)$ in all 2023 notes!) | Part II, Ch. 15–16 | **INCLUDE (Brief/Day 7 module + 2D Jacobian)** |

> **Notable IC Syllabus Finding:**
> 1. **Reduction Formulas** are NOT explicitly named in the 2023 Course Outline text ("Definite integrals and its properties; Walli's formula"), yet in actual BUET classes (Nahid Hasan Sir, 2022 & 2023) they occupy the **first 2–3 lectures** before Wallis's formula!
> 2. **Multiple Integrals** is listed in Week 13 of the 2023 Course Outline, is **absent** from Nahid Sir's 2023 topic list (`Sudipta B/01- Intro.pdf`) and all 2023 student notebooks (`Adib`, `Arjo`, `Farzin`), EXCEPT for the **2D Jacobian ($dx\,dy = r\,dr\,d\theta$)** taught to prove $\Gamma(1/2) = \sqrt{\pi}$. However, Double and Triple Integrals ARE extensively covered in the senior archive `Integration-Full-Merged.pdf` (p. 131–153) and AK Hazra Part II. Including a focused Multiple Integrals module (double integrals over Type I/II regions, polar Jacobian, and basic triple-integral volumes) ensures 100% alignment with the official syllabus without bloating the 7-day plan.

---

## 2. Detailed Audit of Differential Calculus (DC) Materials

### 2.1 Audit of All 14 DC Slide PDFs (`Differential Calculus (DC)/Slides-Sheets/`)

#### 1. `Successive Differentiation.pdf` (8 pages; in Combined p. 1–8)
*Note: Text layer is vertically fragmented by MathType; visually audited across all 8 pages.*
- **Standard $n$-th derivatives ($y_n$):**
  - $x^n \to n!$; $(ax+b)^m \to m(m-1)\cdots(m-n+1)a^n(ax+b)^{m-n}$; $(ax+b)^{-m}$; $\frac{1}{x+a}$; $e^{ax} \to a^n e^{ax}$
  - $\ln(ax+b) \to \frac{(-1)^{n-1}(n-1)!a^n}{(ax+b)^n}$
  - $\sin(ax+b) \to a^n\sin\left(\frac{n\pi}{2}+ax+b\right)$; $\cos(ax+b) \to a^n\cos\left(\frac{n\pi}{2}+ax+b\right)$
- **Partial Fractions technique:** $y = \frac{2x+3}{x^2+3x+2} = (x+1)^{-1}+(x+2)^{-1}$; exercises $\frac{1}{1-5x+6x^2}$, $\frac{1}{x^2+5x+6}+\cos x\cos 2x$, $\frac{x^2}{(x-1)^2(x+2)}$.
- **De Moivre's Theorem technique for $\frac{1}{x^2+a^2}$:**
  - Complex partial fractions $\frac{1}{2ia}\left(\frac{1}{x-ia}-\frac{1}{x+ia}\right)$ + substitution $x = r\cos\theta, a = r\sin\theta$ ($\theta = \tan^{-1}(a/x)$) gives:
    $$y_n = \frac{(-1)^n n!}{a^{n+2}}\sin^{n+1}\theta \sin(n+1)\theta$$
  - Exercise: $y = \frac{1}{x^2+16}$.
- **Trigonometric Products, Powers & Damped Sinusoids (using $z+z^{-1}=2\cos x$, $z-z^{-1}=2i\sin x$):**
  - $y = \cos x \cos 2x \cos 3x$ (product-to-sum)
  - $y = e^{ax}\sin bx \implies y_n = (a^2+b^2)^{n/2} e^{ax}\sin\left(bx + n\tan^{-1}\frac{b}{a}\right)$
  - $y = \cos^4 x$, $y = \cos^5 x$, $y = \sin^6 x$ (binomial expansion via De Moivre!)
- **Higher-Order ODEs & Parametric Second Derivatives:**
  - Involute of circle $x=a(\cos\theta+\theta\sin\theta), y=a(\sin\theta-\theta\cos\theta)$: find $y_2$.
  - $y = \sin(\sin x) \implies y'' + \tan x\,y' + y\cos x = 0$.
  - $y = x\ln[(ax)^{-1}+a^{-1}] \implies x(x+1)y''+xy'+1=y$.
  - $y = e^{-x}\sin x \implies y^{(4)}+4y=0$.
- **Leibniz Theorem (p. 6–8, overlaps & extends `Leibniz.pdf`):**
  - $\cos^{-1}(y/b) = \ln(x/m)^m \implies x^2 y_{n+2}+(2n+1)xy_{n+1}+(m^2+n^2)y_n=0$ (and $\ln(x/n)^n$ exercise)
  - $x = \sin\left(\frac{\ln y}{m}\right) \implies (1-x^2)y_{n+2}-(2n+1)xy_{n+1}-(n^2+m^2)y_n=0$
  - **Legendre polynomial identity:** $y = (x^2-1)^n \implies (x^2-1)y_{n+2}+2xy_{n+1}-n(n+1)y_n=0$
  - $y = \left[x+\sqrt{1+x^2}\right]^m \implies (1+x^2)y_{n+2}+(2n+1)xy_{n+1}+(n^2-m^2)y_n=0$
  - Exercises: $y=e^{m\cos^{-1}x}$; $x=\sin\left(\frac{1}{m}\sin^{-1}y\right)$; $y=\sin(m\sin^{-1}x)$; $y=A\cos\{m\sin^{-1}(ax+b)\}$; $y^{1/m}+y^{-1/m}=2x$; $y=a\cos(\ln x)+b\sin(\ln x)$.

#### 2. `Leibniz.pdf` (13 pages; in Combined p. 9–21)
- **Statement & Proof by Mathematical Induction** (using Pascal's identity ${}^m C_{r-1} + {}^m C_r = {}^{m+1}C_r$).
- **Direct product $n$-th derivative:** $y = x^3 \sin 2x$ (choose $v=x^3$ so $v_4=0$).
- **Classic 2nd-order ODE $\to$ $n$-th differentiation pattern** (differentiate once, clear radical/square, differentiate again, divide by $2y_1$, apply Leibniz $n$ times):
  - $y = e^{a\cos^{-1}x} \implies (1-x^2)y_{n+2}-(2n+1)xy_{n+1}-(n^2+a^2)y_n=0$
  - $y = \sin(a\sin^{-1}x) \implies (1-x^2)y_{n+2}-(2n+1)xy_{n+1}-(n^2-a^2)y_n=0$
  - $y = \ln(x+\sqrt{x^2+a^2}) \implies (x^2+a^2)y_{n+2}+(2n+1)xy_{n+1}+n^2 y_n=0$
  - $y = a\sin^{-1}x + b\cos^{-1}x \implies (1-x^2)y_{n+2}-(2n+1)xy_{n+1}-n^2 y_n=0$
  - $y = e^{2\sin^{-1}x}$; $y = (\cos^{-1}x)^2$
  - $x = \tan(\ln y) \implies (1+x^2)y_{n+2}+(2nx+2x-1)y_{n+1}+n(n+1)y_n=0$
  - $(1+x)y = \ln(1+x) \implies (1+x)^2 y_{n+2}+(2n+3)(1+x)y_{n+1}+(n+1)^2 y_n=0$
- **Evaluating $(y_n)_0$ (value of $n$-th derivative at $x=0$, split into even & odd $n$):**
  - $x = \sin\left(\frac{\ln y}{m}\right)$ $\implies (y_n)_0 = \{(n-2)^2+m^2\}(y_{n-2})_0$ for $n\ge 3$; closed products for $n$ odd and $n$ even!
  - Practice: $y = e^{-k\sin^{-1}x}$ (find $(y_n)_0$; note sign of $(y_1)_0 = -k$).

#### 3. `ROLLE, MVT THEOREM.pdf` (16 pages; in Combined p. 22–37)
- **Rolle's Theorem:** Statement, geometric meaning (horizontal tangent), **full proof** via Extreme Value Theorem ($M=m$ constant case vs. $M\neq m$ using $Rf'(c)\le 0$ and $Lf'(c)\ge 0$).
- **Lagrange's First Mean Value Theorem:** Statement, geometric meaning (tangent parallel to secant), **Velocity Interpretation** (highway police radar speeding problem: 5 miles in 5 min $\implies v_{\text{avg}}=60\text{ mph} > 55\text{ mph}$), **full proof** via auxiliary function $\varphi(x) = f(x) - Ax$ reducing to Rolle's theorem.
- **Cauchy's Mean Value Theorem:** Statement ($\frac{f(b)-f(a)}{F(b)-F(a)} = \frac{f'(c)}{F'(c)}$ with $F'(x)\neq 0$ / not simultaneously zero).
- **Worked Problems & Edge Cases:**
  - Verify Rolle's: $x^2+5x-6$ on $[-6,1]$; $x(x-1)^2$ on $[0,1]$ ($c=1/3$); $x^3-x^2-4x+4$ on $[-2,1]$ ($c\approx -0.87$).
  - **Classic Counterexample (Practice 1):** $f(x)=x^{2/3}$ on $[-1,1]$ (fails differentiability at $x=0$!). Practice 2: $e^x\cos x$ on $[-\pi/2,\pi/2]$.
  - Verify Lagrange MVT: $x-2\sin x$ on $[-\pi,\pi]$ ($c=\pm\pi/2$); $(x-1)(x-2)(x-3)$ on $[0,4]$.
  - **MVT Inequality Proof (Classic BUET exam problem!):** Prove $\sqrt{\frac{1-x}{1+x}} < \frac{\ln(1+x)}{\sin^{-1}x} < 1$ for $0<x<1$ (apply MVT separately to $\ln(1+x)$ and $\sin^{-1}x$ on $[0,x]$, then multiply inequalities!).
  - Verify Cauchy MVT: $f(x)=x^2, g(x)=x^3$ on $[1,2]$ ($c=14/9$).

#### 4. `Expansion of Function.pdf` (11 pages; in Combined p. 38–48)
- **Algebraic & Series Limits (before L'Hôpital):**
  - $\lim_{x\to a}\frac{x^n-a^n}{x-a}=na^{n-1}$ and $\lim_{x\to -a}\frac{x^n+a^n}{x+a}=na^{n-1}$ ($n$ odd).
  - Series expansion limits: $\lim_{x\to 0}\frac{1-\cos(x^2)}{x^4}=\frac{1}{2}$; $\lim_{x\to 0}\frac{x^2-\sin(x^2)}{x^6}=\frac{1}{6}$; $\lim_{x\to 0}\frac{\tan x - x}{x^2\tan x}=\frac{1}{3}$.
- **All 7 Indeterminate Forms & L'Hôpital's Rule:**
  - $\frac{0}{0}$: $\frac{\tan x}{x}$, $\frac{\ln(1-x^2)}{\ln(\cos x)}=2$, $\frac{\sin x - \sin x\cos x}{x^3}=\frac{1}{2}$, HW $\frac{x-\sin x}{\tan^3 x}$ (note: true limit is $1/6$, slide typo prints $1/3$ — flag this!).
  - $\frac{\infty}{\infty}$: $\lim_{x\to 0}\frac{\ln(\sin 2x)}{\ln(\sin x)}=1$.
  - $0\times\infty$: $\lim_{x\to 0^+} \sin x \ln x = 0$.
  - $\infty-\infty$: $\lim_{x\to 1}\left(\frac{x}{x-1}-\frac{1}{\ln x}\right)=\frac{1}{2}$; HW $\lim_{x\to\pi/2}(\sec x-\tan x)=0$.
  - $1^\infty, 0^0, \infty^0$ (logarithmic conversion): $\lim_{x\to 0}(\cos x)^{\cot^2 x}=e^{-1/2}$; $\lim_{x\to 0^+} x^x = 1$.
- **Parameter-Finding Series Limit (Classic BUET Problem 08!):**
  - If $\lim_{x\to 0}\frac{x(a+b\cos x)-c\sin x}{x^5}=1$, find $a,b,c$ ($a=120, b=60, c=180$ via Maclaurin expansion up to $x^5$ and equating lower powers to $0$).

#### 5. `Taylor Series in Finite Form.pdf` (8 pages; in Combined p. 49–56)
- **Finite Taylor's Theorem with Lagrange's Remainder** ($R_{n+1} = \frac{h^{n+1}}{(n+1)!}f^{(n+1)}(a+\theta h)$, $0<\theta<1$) and **Maclaurin's Finite Form** ($a=0, h=x$).
- **Finite Taylor's Theorem with Cauchy's Remainder:** $R_n = \frac{h^n(1-\theta)^{n-1}}{(n-1)!}f^{(n)}(a+\theta h)$, $0<\theta<1$.
- **Alternative center form** (powers of $x-a$).
- **Worked Problems:**
  - $\ln(1+x)$ with Lagrange remainder after $(n+1)$ terms: $R_{n+1} = \frac{(-1)^n}{n+1}\left(\frac{x}{1+\theta x}\right)^{n+1}$.
  - $e^x\cos x$ (and HW: $e^{ax}\cos bx$, $e^x\sin x$) with Lagrange remainder after $n$ terms using $f^{(n)}(x)=2^{n/2}e^x\cos(x+\frac{n\pi}{4})$.
  - $\sin x$ and $\cos^2 x$ in powers of $(x-\frac{\pi}{2})$ with Lagrange remainder after $n$ terms.
  - **Finding $\theta$ explicitly (Problem 05 — Classic BUET type!):** Expand $\frac{1}{1-x}$ with Lagrange remainder after $n$ terms and solve for $\theta = \frac{1-(1-x)^{1/(n+1)}}{x}$.
  - $\cos(a+h)$ in powers of $h$ with Cauchy's remainder.
  - $\ln(1+\sin x) = x - \frac{x^2}{2!} + \frac{x^3}{2!}(1-\theta)^2\frac{\cos\theta x}{(1+\sin\theta x)^2}$ (Cauchy's remainder after 3 terms).

#### 6. `Maximun and Minimum.pdf` (24 pages; in Combined p. 57–80)
- **Monotonicity:** Strictly increasing/decreasing vs. increasing/decreasing ($f'(x)>0$ vs. $\ge 0$); sign charts on intervals (e.g., $x^2-4x+3$, $x^3-3x^2+4$, $x^3-12x+1$, $x^3$, $\sin x$).
- **Concavity & Points of Inflection:** $f''(x)>0$ concave up, $f''(x)<0$ concave down, $f''(x)=0$ with concavity change ($x^3$, $3x^3-4x^2+6$, $x^3-12x+4$).
- **Critical vs. Stationary points:** $f'(x)=0$ OR $f'(x)$ DNE.
- **First Derivative Test** — heavily tested on factored polynomials: $(x-1)^4(x+2)^3$, HW $(x-3)^4(x-2)^5$, $(2x+3)^3(3x-1)^2$.
- **Second & Higher-Order Derivative Test:** If $f''=\dots=f^{(n-1)}=0$ and $f^{(n)}\neq 0$, then even $n \implies$ max/min, odd $n \implies$ neither (inflection)!
  - Classic worked examples: $4\sin x\cos^2 x$ (max $\frac{8}{3\sqrt{3}}$ at $\tan^{-1}(1/\sqrt{2})$); $x^5-5x^4+5x^3-1$ (odd $f'''(0)=30$); $5x^6-18x^5+15x^4-10$ (even $f^{(4)}(0)=360>0 \implies$ min!).
  - Show no extremum exists: $x^3-3x^2+6x+5$ ($f'>0$ always) and $x^3-3x^2+3x+1$ ($f''(1)=0, f'''(1)=6\neq 0$).
- **Absolute Extrema on Closed Interval $[a,b]$:** $2x^3-15x^2+36x$ on $[1,5]$.
- **Applied Optimization (Word Problems):**
  - Sum of positive number and its reciprocal ($x+1/x \ge 2$).
  - Open box from $80\times 50\text{ cm}$ cardboard ($x=10, V_{\max}=18000$).
  - Closed rectangular box $3x\times x\times h$ with $V=288$: minimize surface area ($x=4, S_{\min}=288$).
  - Closed square-base box with $V=2000$ and differential material costs ($3/\text{cm}^2$ top/bottom, $1.50/\text{cm}^2$ sides): minimize cost ($x=10, h=20, C_{\min}=1800$).

#### 7. `Curvature.pdf` (14 pages; in Combined p. 81–94)
- **Definitions & Geometric Interpretation:** Curvature $\kappa = \frac{d\psi}{ds}$, Radius of Curvature $\rho = \frac{1}{\kappa} = \frac{ds}{d\psi}$, Centre of Curvature $C(\alpha,\beta)$, Circle of Curvature, Chord of Curvature.
- **All 5 Radius of Curvature Formulas (with derivations!):**
  1. Explicit $y=f(x)$: $\rho = \frac{(1+y_1^2)^{3/2}}{y_2}$ (and $x=\varphi(y)$: $\rho = \frac{(1+x_1^2)^{3/2}}{x_2}$ — essential when tangent is vertical, $y_1=\infty$!).
  2. Implicit $f(x,y)=0$: $\rho = \frac{(f_x^2+f_y^2)^{3/2}}{f_{xx}f_y^2 - 2f_{xy}f_x f_y + f_{yy}f_x^2}$.
  3. Parametric $x(t), y(t)$: $\rho = \frac{((x')^2+(y')^2)^{3/2}}{x'y''-y'x''}$.
  4. Polar $r=f(\theta)$: $\rho = \frac{(r^2+r_1^2)^{3/2}}{r^2+2r_1^2-r r_2}$.
  5. Pedal $p=f(r)$: $\rho = r\frac{dr}{dp}$ (derived from $p=r\sin\phi, \psi=\theta+\phi$).
- **Centre & Circle of Curvature:** $\alpha = x - \frac{y_1(1+y_1^2)}{y_2}$, $\beta = y + \frac{1+y_1^2}{y_2}$; $(x-\alpha)^2+(y-\beta)^2=\rho^2$.
- **Worked Examples & HW:** $y=\ln(\cos x)$ ($\rho=\sec x$); ellipse $\frac{x^2}{a^2}+\frac{y^2}{b^2}=1$ at major axis end $(a,0)$ ($\rho=b^2/a = \frac{1}{2}\text{latus rectum}$, requires $x=\varphi(y)$ form!); cycloid $x=a(\theta+\sin\theta), y=a(1-\cos\theta)$ at $\theta=0$ ($\rho=4a$); $r=a(\theta+\sin\theta)$ at $\theta=0$ ($\rho=a$); circle of curvature of $y=x^3+2x^2+x+1$ at $(0,1)$; HW: astroid $x^{2/3}+y^{2/3}=a^{2/3}$, $y=x^4-4x^3-20x^2$ at origin, parametric ellipse, $r=a\sec\theta$.

#### 8. `Partial Derivatives.pdf` (8 pages; in Combined p. 95–102)
- **Definitions (including First Principle limit definitions)** for $f_x, f_y, f_{xx}, f_{yx}$, notation, Clairaut's equality ($f_{xy}=f_{yx}$ illustrated on $2x^2y^3+4x^4y$).
- **Classic BUET PDE / Identity Proofs:**
  - $u = (x^2+y^2)^{1/2} \implies u_{xx}+u_{yy} = \frac{1}{u}$.
  - Vandermonde determinant $u = \det\begin{pmatrix}x^2&y^2&z^2\\x&y&z\\1&1&1\end{pmatrix} \implies u_x+u_y+u_z=0$.
  - Harmonic functions (Laplace equation $u_{xx}+u_{yy}=0$): $u=a\ln(x^2+y^2)+b\tan^{-1}(y/x)$; $f(x,y)=\tan^{-1}\left(\frac{2xy}{x^2-y^2}\right)$.
  - **Iconic 3-variable operator identity:** $u = \ln(x^3+y^3+z^3-3xyz)$: prove (i) $(u_x+u_y+u_z) = \frac{3}{x+y+z}$, (ii) $(\partial_x+\partial_y+\partial_z)^2 u = \frac{-9}{(x+y+z)^2}$, (iii) $(\partial_x+\partial_y+\partial_z)^3 u = \frac{54}{(x+y+z)^3}$!
  - **Cauchy–Riemann equations:** $u=\ln(x^2+y^2), v=2\tan^{-1}(y/x) \implies u_x=v_y, u_y=-v_x$.

#### 9. `Eulers Theorem.pdf` (6 pages; in Combined p. 103–108)
- **Homogeneous function of degree $n$:** $u = x^n\phi(y/x)$ or $f(tx,ty)=t^n f(x,y)$.
- **Euler's Theorem (1st order):** $x u_x + y u_y = nu$ (full proof!).
- **Euler's Theorem (2nd order):** $x^2 u_{xx} + 2xy u_{xy} + y^2 u_{yy} = n(n-1)u$ (full proof via differentiating 1st order w.r.t. $x$ and $y$!). Also operator notation $(x\partial_x+y\partial_y)^2 u = n(n-1)u$ (note: symbolic expansion, not literal composition).
- **Worked Examples:**
  - Determinants: $u = \begin{vmatrix}x^2+xy & y^2+xy\\ y^4 & x^4+x^3y\end{vmatrix}$ (degree 6); $u = \begin{vmatrix}1&1&1\\x&y&x+y\\x^2&y^2&x^2+y^2\end{vmatrix}$ (degree 3).
  - Degree-0 homogeneous: $u = \sin^{-1}(x/y)+\tan^{-1}(x/y) \implies x u_x+y u_y=0$.
  - Wave equation (1D): $u = \tan(y+ax)+(y-ax)^{1/2} \implies u_{xx} = a^2 u_{yy}$.
  - **Hyperbolic Change of Variables (Chain Rule):** $x=r\cosh\theta, y=r\sinh\theta \implies u_r^2 - \frac{1}{r^2}u_\theta^2 = u_x^2 - u_y^2$.

#### 10. `Tangent and Normal.pdf` (11 pages; in Combined p. 109–119)
- **Equations of Tangent & Normal** for explicit $y=f(x)$, implicit $f(x,y)=0$ ($(X-x)f_x+(Y-y)f_y=0$; normal $\frac{X-x}{f_x}=\frac{Y-y}{f_y}$), and parametric $x=\phi(t), y=\psi(t)$.
- **Cartesian Subtangent, Subnormal, Length of Tangent & Normal:**
  - Subtangent $= \frac{y}{y_1}$; Subnormal $= y y_1$; Length of Tangent $= \frac{y}{y_1}\sqrt{1+y_1^2}$; Length of Normal $= y\sqrt{1+y_1^2}$.
- **Worked Examples:** Circle $x^2+y^2=a^2$; superellipse $\frac{x^m}{a^m}+\frac{y^m}{b^m}=1$; normal to $(x/a)^n+(y/b)^n=2$ at $(a,b)$ is $\frac{x-a}{b}=\frac{y-b}{a}$; cycloid $x=a(t+\sin t), y=a(1-\cos t)$ subtangent/subnormal/lengths; $y(x-2)(x-3)-x+7=0$ at $x$-intercept $(7,0)$.

#### 11. `Tangent and Normal in polar form.pdf` (9 pages, scanned; in Combined p. 120–128)
- **Angle $\phi$ between radius vector and tangent:** Full geometric derivation of $\tan\phi = r\frac{d\theta}{dr}$.
- **Polar arc length differential derivation:** $\left(\frac{ds}{d\theta}\right)^2 = r^2+\left(\frac{dr}{d\theta}\right)^2$, $ds^2 = dr^2 + r^2 d\theta^2$, $\frac{ds}{dr} = \sqrt{1+\left(r\frac{d\theta}{dr}\right)^2}$.
- **Polar Subtangent, Polar Subnormal, Lengths:**
  - Polar subtangent $OT = r^2\frac{d\theta}{dr}$; Polar subnormal $ON = \frac{dr}{d\theta}$.
  - Length of polar tangent $PT = r\sqrt{1+r^2(d\theta/dr)^2}$; Length of polar normal $PN = \sqrt{r^2+(dr/d\theta)^2}$.
- **Worked & Practice Problems:**
  - Cardioid $r=a(1-\cos\theta) \implies \phi = \theta/2$; $r=a(1+\cos\theta) \implies \phi = \frac{\pi}{2}-\frac{\theta}{2}$; lemniscate $r^2=a^2\cos 2\theta \implies \phi = \frac{\pi}{2}+2\theta$; $r=a\sin^2(\theta/2) \implies \phi = \theta/2$.
  - Equiangular/logarithmic spiral $r=ae^{\theta\cot\alpha}$: polar subtangent $= r\tan\alpha$, polar subnormal $= r\cot\alpha$.

#### 12. `Pedal Equation.pdf` (4 pages, scanned; in Combined p. 129–132)
- **Cartesian explicit:** $p = \frac{|y-xy_1|}{\sqrt{1+y_1^2}}$ and $r^2=x^2+y^2$ (eliminate $x,y$).
- **Cartesian implicit:** $p^2 = \frac{(xf_x+yf_y)^2}{f_x^2+f_y^2}$ and $r^2=x^2+y^2$.
- **Polar:** $\frac{1}{p^2} = \frac{1}{r^2} + \frac{1}{r^4}\left(\frac{dr}{d\theta}\right)^2$ (or eliminate $\theta,\phi$ from $r=f(\theta)$, $\tan\phi=r\frac{d\theta}{dr}$, $p=r\sin\phi$).
- **Worked Examples:**
  - $r^m = a^m\cos m\theta \implies \frac{ds}{d\theta} = a(\sec m\theta)^{(m-1)/m}$.
  - $r = a^\theta \implies \frac{\text{polar subtangent}}{\text{polar subnormal}} = \frac{1}{(\ln a)^2} = \text{const}$.
  - **Orthogonal trajectories:** Cardioids $r=a(1+\cos\theta)$ and $r=b(1-\cos\theta)$ intersect orthogonally ($\tan\phi_1\tan\phi_2=-1$).
  - Pedal equation of Archimedean spiral $r=a\theta$: $p^2 = \frac{r^4}{r^2+a^2}$.

#### 13. `Asymptotes.pdf` (9 pages; **NOT in Combined, NOT in 2023 Outline**)
- Asymptotes parallel to $x$- and $y$-axes (equating coefficient of highest available power of $x$ or $y$ to $0$).
- Oblique asymptotes $y=mx+c$ via $\phi_n(m)=0$, $c = -\frac{\phi_{n-1}(m)}{\phi_n'(m)}$; repeated roots quadratic $\frac{c^2}{2!}\phi_n''(m)+c\phi_{n-1}'(m)+\phi_{n-2}(m)=0$ and triple roots cubic.
- Shortcut $F_n + F_{n-2} = 0 \implies$ asymptotes are $F_n = 0$ (worked: $(x^2-y^2)y - 2ay^2 + 5x - 7 = 0$ forms triangle of area $a^2$).

#### 14. `Envelope.pdf` (10 pages; **NOT in Combined, NOT in 2023 Outline**)
- 1-parameter family $F(x,y,\alpha)=0$: eliminate $\alpha$ between $F=0$ and $\partial F/\partial\alpha = 0$.
- Quadratic-in-parameter shortcut: $A\alpha^2+B\alpha+C=0 \implies$ envelope is $B^2=4AC$.
- 2-parameter family with constraint: $\frac{x}{a}+\frac{y}{b}=1$ with $ab=c^2 \implies 4xy=c^2$; $\sqrt{x/a}+\sqrt{y/b}=1$ with $a^n+b^n=c^n \implies x^{n/(2n+1)}+y^{n/(2n+1)}=c^{n/(2n+1)}$.

---

### 2.2 Audit of DC Student Notes (`Mahee A/` & `Adib Bin Iqbal C/`)
- **`Mahee A/Class Note (DC).pdf` (5 pages):** Fills the **Week 1 Continuity & Differentiability gap** missing from all 14 slide decks! Emphasizes:
  - Piecewise LHL/RHL limit existence & continuity tests; finding unknown constants ($p,q$ or $a,b$) to make piecewise functions continuous at $x=1$ or $x=2$.
  - Proof/demonstration that "every differentiable function is continuous, but the converse is false" via piecewise corner $f(x)=\{3+2x\text{ on }(-3/2,0],\; 3-2x\text{ on }(0,3/2)\}$ ($Rf'(0)=-2 \neq Lf'(0)=2$).
  - Classic oscillatory differentiability problems: $x^2\cos(1/x)$ and $x^2\sin(1/x)$ at $x=0$ (both continuous & differentiable at $0$); $|x|/x$ and $e^{1/x}$ at $x=0$ (discontinuous).
  - Three geometric failures of differentiability: corner point, vertical tangent, discontinuity.
- **`Adib Bin Iqbal C/Differentiation Proofs .pdf` (4p), `Mean Value Theorems.pdf` (6p), `Taylor Theorem.pdf` (2p):**
  - Clean exam-ready proofs of **Leibniz Theorem**, **Rolle's Theorem**, **Lagrange MVT**, **Cauchy MVT**, **Euler's Theorem**, and **Taylor's Expansion** (formal power-series method).
  - Additional classic MVT examples not in the slides: Rolle's for $\frac{\sin x}{e^x}$ on $[0,\pi]$ ($c=\pi/4$) and $(x-a)^m(x-b)^n$ on $[a,b]$ ($c=\frac{mb+na}{m+n}$); Lagrange MVT for $x(x-1)(x-2)$ on $[0,1/2]$; Cauchy MVT for $e^x, e^{-x}$ on $[a,b]$ ($c=\frac{a+b}{2}$).

---

## 3. Detailed Audit of Integral Calculus (IC) Materials

### 3.1 `141B_C_14_12_23.pdf` (Nahid Sir's IC Handout, 1 page)
- **Definite Integral as Limit of a Sum:** Left, Right, and Midpoint approximations on $[a,b]$ with $\Delta x = \frac{b-a}{n}$.
- **Worked Example 1:** Area under $y=x^2$ on $[0,1]$ using right endpoint sum ($\frac{1}{n^3}\sum_{k=1}^n k^2 \to \frac{1}{3}$).
- **Worked Example 2 (Signature BUET Sum-to-Integral):**
  $$\lim_{n\to\infty}\left[\frac{1^2}{1^3+n^3}+\frac{2^2}{2^3+n^3}+\dots+\frac{n^2}{n^3+n^3}\right] = \int_0^1 \frac{x^2}{x^3+1}\,dx = \frac{1}{3}\ln 2$$
- **Homework Problems:**
  1. $\lim_{n\to\infty}\left[\frac{1}{n}+\frac{1}{\sqrt{n^2-1}}+\dots+\frac{1}{\sqrt{n^2-(n-1)^2}}\right] = \int_0^1 \frac{dx}{\sqrt{1-x^2}} = \frac{\pi}{2}$.
  2. $\lim_{n\to\infty}\left[\left(1+\frac{1^2}{n^2}\right)\left(1+\frac{2^2}{n^2}\right)\cdots\left(1+\frac{n^2}{n^2}\right)\right]^{1/n} = e^{\int_0^1\ln(1+x^2)\,dx} = e^{\ln 2 - 2 + \pi/2}$.

### 3.2 `Integration Area Suggestion.pdf` (Panjeree MMT-102 Exercise-6, 16 Classic Problems)
1. Area bounded by $\sqrt{x}+\sqrt{y}=1$ and axes ($\frac{1}{6}$).
2. Area between parabolas $y^2=12x$ and $x^2=12y$ ($48$).
3. Whole area of astroid $x^{2/3}+y^{2/3}=a^{2/3}$ ($\frac{3}{8}\pi a^2$).
4. Area of hypocycloid $(x/2)^{2/3}+(y/4)^{2/3}=1$ ($3\pi$).
5. Area of loop of $x^4+y^4=4a^2xy$ ($\frac{\pi a^2}{2}$).
6. Area between $y^2=4ax$ and $y=x$ ($\frac{8}{3}a^2$).
7. Area of loop of $y^2=x(x-1)^2$ ($\frac{8}{15}$).
8. Perimeter of astroid $x^{2/3}+y^{2/3}=a^{2/3}$ ($6a$).
9. Arc length of cycloid $x=a(\theta+\sin\theta), y=a(1+\cos\theta)$ for $\theta\in[0,\pi]$ ($4a$).
10. Arc length of parabola $y^2=4ax$ cut off by $ay=8x$ ($a[\ln 2 + 15/16]$).
11. Length of loop of $3ay^2=x(x-a)^2$ ($\frac{4a\sqrt{3}}{3}$).
12. Volume revolving ellipse $\frac{x^2}{a^2}+\frac{y^2}{b^2}=1$ about $x$-axis ($\frac{4}{3}\pi ab^2$).
13. Volume revolving region between $y^2=9x$ and $y=3x$ about $x$-axis ($\frac{3\pi}{2}$).
14. Volume revolving loop of $y^2(a+x)=x^2(3a-x)$ about $x$-axis ($\pi a^3(4\ln 4 - 3)$).
15. Volume revolving cardioid $r=a(1+\cos\theta)$ about initial line ($\frac{8}{3}\pi a^3$).
16. Surface area revolving cycloid $x=a(\theta-\sin\theta), y=a(1-\cos\theta)$ about $x$-axis ($\frac{64}{3}\pi a^2$).

### 3.3 Comprehensive Synthesis of IC Notes (`Adib`, `Arjo`, `Farzin`, `Sudipta`, `_From Seniors`)

#### A. Reduction Formulas & Wallis's Formula
- **Trig single powers:** $\int\sin^n x\,dx$, $\int\cos^n x\,dx$, $\int\tan^n x\,dx$, $\int\cot^n x\,dx$, $\int\sec^n x\,dx$, $\int\csc^n x\,dx$.
- **Trig product:** $I_{m,n} = \int\sin^m x\cos^n x\,dx = -\frac{\sin^{m-1}x\cos^{n+1}x}{m+n} + \frac{m-1}{m+n}I_{m-2,n}$ (plus $n$-reduction).
- **Algebraic rational power (emphasized by Nahid Sir in `Sudipta B`, `Arjo`, `Farzin 1`, `int 1_merged`!):**
  $$I_n = \int\frac{dx}{(x^2+a^2)^n} \implies I_n = \frac{x}{2(n-1)a^2(x^2+a^2)^{n-1}} + \frac{2n-3}{2(n-1)a^2}I_{n-1}$$
  (Derived BOTH by integration by parts AND via $x=a\tan\theta \to \frac{1}{a^{2n-1}}\int\cos^{2n-2}\theta\,d\theta$!)
- **Non-trig / Exponential-Trig Reductions (Adib & Nahid Sir HW):**
  - $\int x^n e^{ax}\,dx$: $I_n = \frac{1}{a}x^n e^{ax} - \frac{n}{a}I_{n-1}$
  - $\int x^n \sin(mx)\,dx$ and $\int x^n \cos(mx)\,dx$ (two-step reduction to $I_{n-2}$)
  - $\int x\sin^n x\,dx$ and $\int x\cos^n x\,dx$
  - $\int e^{ax}\sin^n(bx)\,dx = \frac{e^{ax}\sin^{n-1}bx}{a^2+n^2b^2}(a\sin bx - nb\cos bx) + \frac{n(n-1)b^2}{a^2+n^2b^2}I_{n-2}$ (and $\cos^n bx$ analogue)
  - Standard helper proof (`int 1_merged`): $\int e^x[f(x)+f'(x)]\,dx = e^x f(x)+C$.
- **Wallis's Formula:** $\int_0^{\pi/2}\sin^n x\,dx = \int_0^{\pi/2}\cos^n x\,dx$ (even vs. odd cases).
  - *Exam-marking tip recorded from Nahid Sir (`Farzin 1` p. 9):* "For 10 marks, don't re-derive the $\sin^n x$ reduction formula; if $>10$ marks, derive it first."

#### B. Definite Integral Theory & Limit of Sum
- **Riemann sum-to-integral classics:** $\sum\frac{1}{n+r}=\ln 2$; $\sum\frac{n}{n^2+r^2}=\frac{\pi}{4}$; $\sum\frac{r^2}{r^3+n^3}=\frac{1}{3}\ln 2$; $\sum\frac{1}{\sqrt{n^2-r^2}}=\frac{\pi}{2}$; $\left(\frac{n!}{n^n}\right)^{1/n} \to \frac{1}{e}$; $\left[\prod_{r=1}^n (1+r^2/n^2)\right]^{1/n} \to e^{\ln 2 - 2 + \pi/2}$.
- **MVT for Integrals** ($\int_a^b f(x)\,dx = f(c)(b-a)$), **1st FTC**, and **Leibniz Integral Rule** (`int 1_merged` p. 37): $\frac{d}{dx}\int_{u(x)}^{v(x)} f(t)\,dt = f(v(x))v'(x) - f(u(x))u'(x)$.

#### C. Improper Integrals & Convergence Tests
- **Three Types:** Type 1 (infinite interval: $[a,\infty), (-\infty,b], (-\infty,\infty)$), Type 2 (infinite discontinuity at $a$, $b$, or interior $c\in(a,b)$ — must split with independent limits!), Type 3 (mixed Type 1 + Type 2, e.g., $\int_0^\infty \frac{dx}{\sqrt{x}(x+1)} = \int_0^1 + \int_1^\infty$).
- **$p$-test:** $\int_a^\infty \frac{dx}{x^p}$ converges iff $p>1$; $\int_0^a \frac{dx}{x^p}$ converges iff $p<1$.
- **Direct Comparison Test** (e.g., $\int_0^\infty e^{-x^2}dx$ via $e^{-x^2}\le xe^{-x^2}$ on $[1,\infty)$, $\int_0^\infty\frac{\cos x}{1+x^2}dx$, $\int_2^\infty\frac{dx}{\sqrt{x^2-1}}$) & **Limit Comparison / Ratio Test** (e.g., $\int_1^\infty\frac{x}{3x^4+5x^2+1}dx$).
- **$\mu$-Test (VERY heavily emphasized in BUET!):**
  - Type 1 ($\int_a^\infty f(x)\,dx$): Compute $\mu = \deg(\text{denom}) - \deg(\text{num})$, test $\lim_{x\to\infty} x^\mu f(x) = A$. Converges if $\mu>1$ ($A$ finite); diverges if $\mu\le 1$ ($A\neq 0$ or $\pm\infty$). Example: $\int_0^\infty \frac{dx}{x^{1/3}(1+x^{1/2})}$ ($\mu=5/6<1$, diverges).
  - Type 2 ($\int_a^b f(x)\,dx$, singularity at $a$): Test $\lim_{x\to a^+}(x-a)^\mu f(x) = A\neq 0$ finite. **Converges if $\mu<1$, diverges if $\mu\ge 1$!** *(Warning: student note `int 1_merged` p. 109 accidentally flipped the inequality — explicitly highlight the Type 1 vs. Type 2 reversal in the curriculum!)*
- **Abel's Test:** $\int_a^\infty f(x)\,dx$ converges + $\phi(x)$ monotonic & bounded $\implies \int_a^\infty f(x)\phi(x)\,dx$ converges (ex: $\int_a^\infty e^{-x}\frac{\sin x}{x^2}dx$, $\int_a^\infty(1-e^{-x})\frac{\cos x}{x^2}dx$).
- **Dirichlet's Test:** $f(x)$ monotonic, bounded, $\lim_{x\to\infty}f(x)=0$ + $|\int_a^X \phi(x)\,dx|$ bounded $\implies \int_a^\infty f(x)\phi(x)\,dx$ converges (ex: $\int_1^\infty\frac{x}{1+x^2}\sin x\,dx$ and **Fresnel integral** $\int_0^\infty\sin(x^2)\,dx$ via $\frac{1}{2x}\cdot 2x\sin(x^2)$).
- **Absolute vs. Conditional Convergence** (ex: $\int_1^\infty\frac{\sin x}{x^4}dx$).

#### D. Beta & Gamma Functions (Eulerian Integrals)
- **Definitions:** 1st Eulerian $B(m,n)=\int_0^1 x^{m-1}(1-x)^{n-1}dx$; 2nd Eulerian $\Gamma(n)=\int_0^\infty e^{-x}x^{n-1}dx$.
- **All Standard Properties & Equivalent Forms (with proofs):**
  - $\Gamma(1)=1$, $\Gamma(n+1)=n\Gamma(n)=n!$; negative half-integers via $\Gamma(n)=\frac{\Gamma(n+1)}{n}$ ($\Gamma(-1/2)=-2\sqrt{\pi}$, $\Gamma(-3/2)=\frac{4}{3}\sqrt{\pi}$, $\Gamma(0)=\infty$).
  - $\frac{\Gamma(n)}{z^n} = \int_0^\infty e^{-zx}x^{n-1}dx$; $\Gamma(n) = \int_0^1 (\ln(1/y))^{n-1}dy$; $\Gamma(n+1) = \int_0^\infty e^{-y^{1/n}}dy$.
  - $B(m,n)=B(n,m) = \int_0^\infty\frac{x^{m-1}}{(1+x)^{m+n}}dx = 2\int_0^{\pi/2}\sin^{2m-1}\theta\cos^{2n-1}\theta\,d\theta$.
  - Shifted Beta: $\int_a^b (x-a)^{m-1}(b-x)^{n-1}dx = (b-a)^{m+n-1}B(m,n)$.
- **Fundamental Relation:** $B(m,n) = \frac{\Gamma(m)\Gamma(n)}{\Gamma(m+n)}$ (proved via double integral + order reversal using $\Gamma(n)/z^n$).
- **$\Gamma(1/2) = \sqrt{\pi}$ (Two proofs — IMPORTANT!):**
  1. **Preferred by Nahid Sir ("Avoid the recursive proof"):** Squaring $\Gamma(1/2)=2\int_0^\infty e^{-x^2}dx$ into a double integral $\iint e^{-(x^2+y^2)}dx\,dy$ and converting to polar via **2D Jacobian** $J = \left|\frac{\partial(x,y)}{\partial(r,\theta)}\right| = r$ (explicitly derived via cross product $|\partial\vec{r}/\partial u \times \partial\vec{r}/\partial v|$ in `Adib`, `Arjo`, `Farzin 2`, `int 1_merged`!).
  2. Via $B(1/2,1/2)=\Gamma(1/2)^2/\Gamma(1)$ (also shown in `Bhagwan`, `Adib`, `Integration-Full-Merged`).
- **Trig Beta Shortcut:** $\int_0^{\pi/2}\sin^p\theta\cos^q\theta\,d\theta = \frac{\Gamma(\frac{p+1}{2})\Gamma(\frac{q+1}{2})}{2\Gamma(\frac{p+q+2}{2})}$.
- **Legendre's Duplication Formula:** $\Gamma(m)\Gamma(m+\frac{1}{2}) = \frac{\sqrt{\pi}}{2^{2m-1}}\Gamma(2m)$ (full proof via $B(m,m)$ & $\sin 2\theta$).
- **Euler's Reflection Formula:** $\Gamma(n)\Gamma(1-n) = \frac{\pi}{\sin n\pi}$ ($0<n<1$).
- **Signature Evaluation Problems:** $\int_0^1 x^m(1-x^n)^p dx$; $\int_0^{2a}x^3\sqrt{2ax-x^2}dx$; $\int_a^b\sqrt{(x-a)(b-x)}dx$; $\int_0^\infty\frac{dx}{(a^2+x^2)^4}$; $\int_0^\infty\frac{x^c}{c^x}dx$; $\int_0^\infty\frac{t^2}{1+t^4}dt$; $\int_{-1}^1(1+x)^{-1/2}(1-x)^{-1/3}dx$; $\int_0^4 x^{3/2}(16-x^2)^{1/2}dx$.

#### E. Applications of Integration (Area, Arc Length, Volume, Surface Area) + Multiple Integrals
- **Curve Tracing & Symmetry Tests:** Cartesian symmetry + asymptotes (vertical/horizontal/oblique); Polar symmetry about initial line ($f(r,-\theta)$), $\theta=\pi/2$ ($f(r,\pi-\theta)$), and pole ($f(-r,\theta)$ or $f(r,\pi+\theta)$).
- **Area:** Cartesian $y$-strips & $x$-strips, intersecting periodic curves, loops, area between curve & asymptote, polar $A=\frac{1}{2}\int_\alpha^\beta r^2 d\theta$ and $A=\frac{1}{2}\int_\alpha^\beta (r_2^2-r_1^2)d\theta$.
- **Arc Length:** Cartesian $\int\sqrt{1+(y')^2}dx$, Parametric $\int\sqrt{(x')^2+(y')^2}dt$, Polar $\int\sqrt{r^2+(dr/d\theta)^2}d\theta$. *(Senior note also covers Intrinsic Equations: $s=4a\sin(\psi/3)$ for cardioid, $s=4a\sin\psi$ for cycloid.)*
- **Volume of Solids:**
  1. **Disk & Washer methods** (about $x$-axis, $y$-axis, AND shifted lines $x=c, y=c$, e.g. $y=x^2/4$ about $y=2$; $y^2=x^3$ about $x=4$).
  2. **Cylindrical Shell method** ($V=\int 2\pi x f(x)dx$ or $\int 2\pi y f(y)dy$; e.g., $xy=4, x+y=5$ about $x$-axis).
  3. **Known Cross-Section Slicing** ($V=\int A(x)dx$: circular base $x^2+y^2=a^2$ with equilateral-triangle cross-sections $\to \frac{4\sqrt{3}}{3}a^3$; square pyramid $\to \frac{1}{3}a^2h$).
  4. **Parametric & Polar Volume:** $V=\int\pi y^2 dx$ with $x=r\cos\theta, y=r\sin\theta$ (cardioid $\to \frac{8}{3}\pi a^3$; cycloid about $x$-axis $\to 5\pi^2 a^3$, about $y$-axis $\to 6\pi^3 a^3$), plus polar Pappus/cone formula $V=\frac{2\pi}{3}\int r^3\sin\theta\,d\theta$ (AK Hazra §13.5).
- **Surface Area of Revolution:** Cartesian $\int 2\pi y\sqrt{1+(y')^2}dx$, Parametric $\int 2\pi y\sqrt{(x')^2+(y')^2}dt$, Polar $\int 2\pi r\sin\theta\sqrt{r^2+(dr/d\theta)^2}d\theta$.
- **Multiple Integrals (`Integration-Full-Merged.pdf` p. 131–153):** Double integrals over Type I/II regions (e.g., $\iint_R xy\,dA$ between $y=2-x, y=x^2$), change of variables via Jacobian, Triple integrals for solid volumes (cylinders + planes, paraboloid $z=x^2+y^2$ + plane $x+y=2$).

---

## 4. Master Catalog of Classic BUET Curves (DC & IC)

| Curve Name | Equation | Where Tested in BUET MATH 141 | Key Known Results |
|---|---|---|---|
| **Astroid (4-cusp Hypocycloid)** | $x^{2/3}+y^{2/3}=a^{2/3}$ (param: $x=a\cos^3 t, y=a\sin^3 t$); gen. $(x/a)^{2/3}+(y/b)^{2/3}=1$ | DC Curvature; IC Area, Perimeter, Surface Area | Area $=\frac{3}{8}\pi a^2$ (gen. $\frac{3}{8}\pi ab$); Perimeter $=6a$; Surface area (about $x$-axis) $=\frac{12}{5}\pi a^2$ |
| **Cycloid** | $x=a(\theta-\sin\theta), y=a(1-\cos\theta)$ (or $+\sin\theta, +\cos\theta$) | DC Tangent/Normal/Curvature; IC Area, Arc Length, Volume, Surface Area, Intrinsic Eq. | 1 arch: Area $=3\pi a^2$; Length $=8a$ (half-arch $4a$); Vol ($x$-axis) $=5\pi^2 a^3$, ($y$-axis) $=6\pi^3 a^3$; Surf. Area $=\frac{64}{3}\pi a^2$; $\rho_{\theta=0}=4a$; $s=4a\sin\psi$ |
| **Cardioid** | $r=a(1\pm\cos\theta)$ or $a(1\pm\sin\theta)$ (param: $a(2\cos\theta-\cos 2\theta), a(2\sin\theta-\sin 2\theta)$) | DC Polar Tangent & Orthogonality; IC Area, Common Area, Perimeter, Volume, Surface Area, Intrinsic Eq. | Area $=\frac{3}{2}\pi a^2$; Perimeter $=8a$; Vol (initial line) $=\frac{8}{3}\pi a^3$; Common area of $a(1\pm\cos\theta)=\frac{a^2}{2}(3\pi-8)$; $\phi=\theta/2$ or $\frac{\pi}{2}-\frac{\theta}{2}$; $s=4a\sin(\psi/3)$ |
| **Lemniscate of Bernoulli** | $r^2=a^2\cos 2\theta$ or $r^2=a^2\sin 2\theta$ | DC Polar Tangent; IC Polar Area | Total area (2 loops) $=a^2$; $\phi=\frac{\pi}{2}+2\theta$ |
| **Rose Curves** | $r=a\sin n\theta$, $r=a\cos n\theta$ ($n=2,3,4,\dots$) | IC Polar Sketching & Area | $n$ odd $\to n$ petals (total $\frac{\pi a^2}{4}$); $n$ even $\to 2n$ petals (total $\frac{\pi a^2}{2}$, 1 petal of $r=a\sin 4\theta$ is $\frac{\pi a^2}{16}$) |
| **Cissoid of Diocles** | $y^2(2a-x)=x^3$ | IC Area between curve & asymptote $x=2a$ | Area $=3\pi a^2$ (via $x=2a\sin^2\theta$) |
| **Right Strophoid** | $x(x^2+y^2)=a(x^2-y^2)$ (and loop $y^2(a+x)=x^2(3a-x)$) | IC Loop Area, Area with asymptote $x=-a$, Loop Volume | Asymptote area $=\frac{a^2}{2}(\pi+4)$; loop $y^2(a+x)=x^2(3a-x)$ vol $=\pi a^3(4\ln 4-3)$ |
| **Folium of Descartes & Higher Loops** | $x^3+y^3=3axy$; $x^4+y^4=4a^2xy$; $x^5+y^5=5ax^2y^2$ | IC Loop Area (`Integration Area Suggestion` & `Integration-Full-Merged`) | Loop of $x^3+y^3=3axy$: $\frac{3}{2}a^2$ (param $y=tx$); loop of $x^4+y^4=4a^2xy$: $\frac{\pi a^2}{2}$ |
| **Nodal / Loop Cubics & Quartics** | $y^2=x(x-1)^2$; $3ay^2=x(x-a)^2$; $y^2=x^2(x+a)$; $a^2y^2=x^2(a^2-x^2)$ | IC Loop Area & Loop Arc Length | $y^2=x(x-1)^2$ area $=\frac{8}{15}$; $3ay^2=x(x-a)^2$ length $=\frac{4a\sqrt{3}}{3}$; $y^2=x^2(x+a)$ area $=\frac{8}{15}a^{5/2}$ |
| **Spirals & Polar Power Curves** | Archimedean $r=a\theta$; Equiangular $r=ae^{\theta\cot\alpha}$; $r=a^\theta$; $r^m=a^m\cos m\theta$ | DC Polar Subtangent/Subnormal & Pedal Eq. | $r=a\theta \implies p^2=\frac{r^4}{r^2+a^2}$; $r=ae^{\theta\cot\alpha}$ has constant $\phi=\alpha$ |
| **Involute of Circle** | $x=a(\cos\theta+\theta\sin\theta), y=a(\sin\theta-\theta\cos\theta)$ | DC Successive Diff. (`Successive Differentiation.pdf`) | Find $y_2$ parametrically |
| **Parabola / Ellipse / Circle** | $y^2=4ax$, $\frac{x^2}{a^2}+\frac{y^2}{b^2}=1$, $r=a\sin\theta$ | DC Tangent/Normal/Curvature; IC Area, Arc Length, Volume, Surface Area | Ellipse $\rho_{(a,0)}=b^2/a$, Vol $=\frac{4}{3}\pi ab^2$; Parabola $y^2=4ax$ surf. area $[0,a] = \frac{8\pi a^2}{3}(2\sqrt{2}-1)$ |

*(Note: Witch of Agnesi and Catenary were checked across the slides/notes and do NOT appear prominently in these specific MATH 141 slides/notes — though catenary $y=a\cosh(x/a)$ is a good 1-line arc-length contrast example.)*

---

## 5. Textbook Table of Contents Audit

### 5.1 `DC - Motin (Bookmarked, Full).pdf` (183 pages, Bangla textbook — 15 Chapters)
1. Function (p. 1)
2. Limit (p. 19)
3. Continuity & Differentiability (p. 30)
4. Differentiation (p. 45)
5. Differentiation of Various Functions (p. 54)
6. Successive Differentiation (p. 77)
7. Leibnitz Theorem (p. 90)
8. Rolle's, MVT (p. 100)
9. Expansion of Functions (p. 106)
10. Indeterminate Forms (L'Hôpital) (p. 115)
11. Partial Differentiation (p. 125) *(includes Euler's Theorem)*
12. Maxima and Minima (p. 143)
13. Tangents and Normals (p. 150) *(Cartesian & Polar)*
14. Curvature (p. 160)
15. Asymptotes (p. 176)

### 5.2 `AK hazra integration.pdf` (416 pages, *Integral Calculus with Applications*, A. K. Hazra, Asst. Prof., Dept. of Math, BUET — Pragati Prakashan)
*Explicitly recommended by Nahid Sir (`Sudipta B/01- Intro.pdf`) for problem practice.*

- **Part I — Integration of Single Variable (Ch. 1–14)**
  - **Ch. 1:** Method of Integration and Elementary Integrals (p. 1–14) — incl. hyperbolic functions
  - **Ch. 2:** Substitution (I) (p. 15–55) — trig/hyperbolic rational forms, $\frac{ax^2\pm c}{a^2x^4+bx^2+c^2}$
  - **Ch. 3:** Partial Fractions (p. 56–68) — derivative shortcut for PF coefficients
  - **Ch. 4:** Substitution (II) (p. 69–88) — quadratic surds, irrational algebraic forms
  - **Ch. 5:** Integration by Parts (p. 89–110) — incl. $\int e^{ax}(af(x)+f'(x))dx$, eliminating surds
  - **Ch. 6:** Successive Reductions (p. 111–138) — $\sin^m\cos^n$, $\tan^n, \cot^n, \sec^n, \csc^n$, $\tanh^n, \sinh^m\cosh^n$, $\cos^m x\cos nx$, $e^{ax}\cos^n x$, $(\sin^{-1}x)^n$, $(a+b\cos x)^{-n}$, $\frac{px+q}{(ax^2+bx+c)^n}$, binomial differentials
  - **Ch. 7:** Differentiation of Indefinite Integrals (p. 134–138) — differentiation under integral sign
  - **Ch. 8:** Definite Integral and Theory of Integration (p. 139–189) — Riemann integral, MVT, FTC, properties, diff./integration under integral sign, **Summation of Series (§8.11)**, **Reduction & Wallis's Formulae (§8.12)**
  - **Ch. 9:** Improper (or Infinite) Integral (p. 191–221) — 1st, 2nd, 3rd kinds, Principal Value, Convergence tests (1st/2nd/3rd kind), diff. under integral sign
  - **Ch. 10:** Gamma and Beta Functions (p. 222–256) — all forms, convergence, $\Gamma(1/2)$, Gauss multiplication formula, $B(m,n)$ relation, Error function, incomplete Gamma/Beta, $\psi$-function
  - **Ch. 11:** Determination of Area (p. 257–297) — Cartesian, curve tracing, mean value, two curves, Polar areas, single closed curves, approximate integration
  - **Ch. 12:** Rectification and Intrinsic Equation (p. 298–319) — Arc length, Intrinsic equations, Evolute & Involute
  - **Ch. 13:** Volume and Surface Area of Revolution (p. 320–335) — Disk/Washer, non-coordinate axes, Cylinder/Shell method, Surface area, **Polar Volume & Surface Area (§13.5)**
  - **Ch. 14:** Other Applications (p. 336–353) — Moments, Centroids, Fluid Pressure, Work *(not in MATH 141)*
- **Part II — Jacobian and Multiple Integrals (Ch. 15–16)**
  - **Ch. 15:** Jacobians (p. 355–364)
  - **Ch. 16:** Multiple Integration (p. 365–422) — Iterated/Double integrals, Change of order, Change of variables, Polar double integrals, Volumes/Surface areas, Triple integrals (cylindrical/spherical)
- **Part III — Elliptic Integrals & Functions (Ch. 17, p. 425–464)** *(outside MATH 141)*
- **Part IV — Differential Equations (Ch. 18–22+, p. 471+)** *(ODE portion of MATH 141)*

---

## 6. Actionable Curriculum Recommendations (7-Day DC & 7-Day IC Plans)

1. **DC Must-Haves (beyond generic Calculus I):**
   - **Day 1:** Must include **Continuity & Differentiability** (`Mahee A` — piecewise constant-finding, corner counterexamples, $x^2\cos(1/x)$) even though there is no DC slide deck for it.
   - **Day 2:** **Successive Differentiation** with **De Moivre's theorem** for $\frac{1}{x^2+a^2}$ and $\cos^m x / \sin^m x$ + **Leibniz's Theorem** (induction proof, 2nd-order ODE recurrence pattern, AND **$(y_n)_0$ even/odd closed forms**!).
   - **Day 3:** **Rolle's, Lagrange MVT, Cauchy MVT** (all 3 proofs + MVT inequality proofs like $\sqrt{\frac{1-x}{1+x}}<\frac{\ln(1+x)}{\sin^{-1}x}<1$ + counterexample $x^{2/3}$) + **Indeterminate Forms & L'Hôpital's Rule** (all 7 forms + parameter-finding Maclaurin limit $x(a+b\cos x)-c\sin x$ over $x^5$).
   - **Day 4:** **Finite Taylor & Maclaurin Series** with BOTH **Lagrange's and Cauchy's forms of remainder**, including solving explicitly for $\theta$ (e.g., $\frac{1}{1-x}$).
   - **Day 5:** **Maxima, Minima, Higher-Order Derivative Test ($f^{(n)}\neq 0$ even/odd parity!), Concavity, Inflection, Optimization** (cardboard box, cost-minimization box, factored polynomials).
   - **Day 6:** **Partial Derivatives** (Laplace, Cauchy–Riemann, $\ln(x^3+y^3+z^3-3xyz)$ operator powers, hyperbolic change of variables) + **Euler's Theorem** (1st & 2nd order proofs + determinant/degree-0 problems).
   - **Day 7:** **Tangents & Normals (Cartesian + Polar: $\tan\phi=r\frac{d\theta}{dr}$, polar subtangent/subnormal, orthogonal cardioids)** + **Pedal Equations** + **Curvature / Radius & Circle of Curvature** (explicit $y(x)$ & $x(y)$, implicit, parametric, polar, pedal $\rho=r\frac{dr}{dp}$). *(Flag Asymptotes & Envelopes as brief optional/bonus reference.)*

2. **IC Must-Haves (beyond generic Calculus I):**
   - **Day 1:** **Reduction Formulas** (all 6 trig powers, $\sin^m\cos^n$, **$\int\frac{dx}{(x^2+a^2)^n}$**, $x^n e^{ax}$, $x^n\sin mx$, $e^{ax}\sin^n bx$) + **Wallis's Formula** (with exam-marks rule on when to derive $\sin^n x$).
   - **Day 2:** **Definite Integral Theory & Limit of a Sum** (Left/Right/Midpoint, $\sum\frac{r^2}{r^3+n^3}$, log-product sums like $(n!/n^n)^{1/n}$ and $\prod(1+r^2/n^2)^{1/n}$, MVT for integrals, FTC, **Leibniz Integral Rule**).
   - **Day 3:** **Improper Integrals (Types 1, 2, 3)** + ALL BUET convergence tests: $p$-test, Comparison, Limit Comparison, **$\mu$-test** (explicitly contrasting Type 1 $\mu>1$ vs. Type 2 $\mu<1$!), **Abel's Test**, **Dirichlet's Test** (incl. Fresnel $\int_0^\infty\sin x^2 dx$), Absolute/Conditional convergence.
   - **Day 4:** **Gamma & Beta Functions** (1st & 2nd Eulerian integrals, all alternative forms, **non-circular 2D Polar Jacobian proof of $\Gamma(1/2)=\sqrt{\pi}$**, $B(m,n)=\frac{\Gamma(m)\Gamma(n)}{\Gamma(m+n)}$ proof, **Legendre's Duplication Formula**, **Euler's Reflection Formula**, negative half-integer $\Gamma$, trig & algebraic Beta substitutions).
   - **Day 5:** **Curve Tracing, Parametric & Polar Coordinates + Plane Areas** (Cartesian loops like Folium/Strophoid/nodal cubics, Astroid, Cycloid, Cissoid & asymptote; Polar symmetry, Cardioid, Lemniscate, Rose curves, overlapping cardioids & circle-cardioid regions).
   - **Day 6:** **Arc Length (Cartesian, Parametric, Polar + brief Intrinsic Eq.) & Surface Area of Revolution** (Astroid, Cycloid, Cardioid, Parabola).
   - **Day 7:** **Volumes of Solids** (Disk, Washer, Cylindrical Shell, Non-coordinate axes $x=c, y=c$, Known Cross-Sections slicing, Parametric Cycloid & Polar Cardioid volumes) + **Multiple Integrals Primer** (Double integrals over Type I/II regions, Polar Jacobian, basic Triple-integral volumes from `Integration-Full-Merged.pdf` to satisfy Week 13 of the 2023 outline).
