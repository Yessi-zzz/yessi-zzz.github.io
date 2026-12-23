---
date: 2026-06-29
tags:
  - math
  - calculus
---

!!! abstract "The Mean Value Theorem family (中值定理家族)"
    The mean value theorems link the **global** behavior of a function (values at the endpoints) to its **local** behavior (the derivative at some interior point).

    - ***Rolle's Theorem*** — equal endpoints $\Rightarrow$ a horizontal tangent inside.
    - ***Lagrange MVT*** (the MVT) — a tangent parallel to the secant inside.
    - ***Cauchy MVT*** (generalized) — the parametric / ratio version.
    - ***MVT for Integrals*** — the average value is attained.

    **Logical chain:** $\text{Rolle}\ \subset\ \text{Lagrange}\ \subset\ \text{Cauchy}\ \subset\ \text{Taylor (with Lagrange remainder)}$.

## Geometric & physical meaning

- **Geometric:** there is at least one interior point $c$ where the **tangent line is parallel to the secant line** joining $(a,f(a))$ and $(b,f(b))$. Rolle is the special case where the secant is **horizontal**.
- **Physical:** over a trip, the **instantaneous velocity** equals the **average velocity** at some moment $c$.

## A foundational lemma

!!! note "Fermat's Lemma (interior extremum)"
    If $f$ has a **local extremum** at an interior point $c$ and $f'(c)$ **exists**, then $f'(c)=0$.

**Proof.** Suppose $f$ has a local max at $c$. For small $h>0$, $\dfrac{f(c+h)-f(c)}{h}\le 0$, so the right derivative is $\le 0$. For small $h<0$, $\dfrac{f(c+h)-f(c)}{h}\ge 0$, so the left derivative is $\ge 0$. Since $f'(c)$ exists, both one-sided limits equal $f'(c)$, forcing $f'(c)=0$. The local-min case is symmetric. $\blacksquare$

!!! warning ""Interior" and "differentiable" are both essential"
    Fermat fails at endpoints (e.g. $f(x)=x$ on $[0,1]$) and at non-differentiable points (e.g. $f(x)=|x|$ at $x=0$, a minimum with no derivative).

## Type 1 — Rolle's Theorem

#### Rolle's Theorem

If $f$ is **continuous on** $[a,b]$, **differentiable on** $(a,b)$, and $f(a)=f(b)$, then there exists $c\in(a,b)$ such that

$$f'(c)=0.$$

**Proof.** By the **Extreme Value Theorem**, $f$ attains a maximum $M$ and a minimum $m$ on $[a,b]$.

- **Case 1: $M=m$.** Then $f$ is constant on $[a,b]$, so $f'(x)=0$ for every $x\in(a,b)$.
- **Case 2: $M>m$.** Since $f(a)=f(b)$, the endpoints cannot account for **both** $M$ and $m$, so at least one of them is attained at an **interior** point $c\in(a,b)$. By **Fermat's Lemma**, $f'(c)=0$. $\blacksquare$

## Type 2 — Lagrange Mean Value Theorem

#### The Mean Value Theorem (Lagrange)

If $f$ is **continuous on** $[a,b]$ and **differentiable on** $(a,b)$, then there exists $c\in(a,b)$ such that

$$f'(c)=\frac{f(b)-f(a)}{b-a}.$$

**Proof (auxiliary function — reduce to Rolle).** Subtract the secant line. Define

$$h(x)=f(x)-\left[f(a)+\frac{f(b)-f(a)}{b-a}(x-a)\right].$$

 Then $h$ is continuous on $[a,b]$, differentiable on $(a,b)$, and

$$h(a)=0,\qquad h(b)=f(b)-f(a)-\frac{f(b)-f(a)}{b-a}(b-a)=0.$$

 So $h(a)=h(b)$. By **Rolle's Theorem**, there is $c\in(a,b)$ with $h'(c)=0$, i.e.

$$f'(c)-\frac{f(b)-f(a)}{b-a}=0.\qquad\blacksquare$$

!!! tip "Equivalent "increment" forms"
    Writing $b=a+h$ and $c=a+\theta h$ with $\theta\in(0,1)$:

    $$f(a+h)=f(a)+f'(a+\theta h)\,h,\qquad 0<\theta<1.$$

## Type 3 — Cauchy Mean Value Theorem

#### Cauchy's Mean Value Theorem (Generalized MVT)

If $f,g$ are **continuous on** $[a,b]$ and **differentiable on** $(a,b)$, then there exists $c\in(a,b)$ such that

$$\big[f(b)-f(a)\big]\,g'(c)=\big[g(b)-g(a)\big]\,f'(c).$$

 If moreover $g'(x)\neq 0$ for all $x\in(a,b)$, then $g(b)\neq g(a)$ and

$$\frac{f'(c)}{g'(c)}=\frac{f(b)-f(a)}{g(b)-g(a)}.$$

**Proof.** Define

$$h(x)=\big[f(b)-f(a)\big]\,g(x)-\big[g(b)-g(a)\big]\,f(x).$$

 A direct computation gives

$$h(a)=f(b)g(a)-g(b)f(a)=h(b),$$

 so $h(a)=h(b)$. By **Rolle's Theorem**, there is $c\in(a,b)$ with $h'(c)=0$, which is exactly

$$\big[f(b)-f(a)\big]g'(c)-\big[g(b)-g(a)\big]f'(c)=0.\qquad\blacksquare$$

!!! warning "The single $c$ is shared — do **not** apply Lagrange twice"
    A common wrong "proof" applies Lagrange separately to $f$ and $g$:

    $$\frac{f(b)-f(a)}{g(b)-g(a)}=\frac{f'(c_1)(b-a)}{g'(c_2)(b-a)}.$$

    This is **invalid** because $c_1\neq c_2$ in general. Cauchy's theorem asserts **one** point $c$ works for both — that is the whole content.

    - Taking $g(x)=x$ recovers the **Lagrange MVT**.

## Type 4 — Mean Value Theorem for Integrals

#### First MVT for Integrals

If $f$ is **continuous on** $[a,b]$, then there exists $c\in[a,b]$ such that

$$\int_a^b f(x)\,dx=f(c)\,(b-a),\qquad\text{i.e.}\qquad f(c)=\frac{1}{b-a}\int_a^b f(x)\,dx.$$

The value $f(c)$ is the **average value** of $f$ on $[a,b]$.

**Proof.** By the **Extreme Value Theorem**, $m\le f(x)\le M$ on $[a,b]$. Integrating,

$$m(b-a)\le\int_a^b f(x)\,dx\le M(b-a)\;\Longrightarrow\; m\le\frac{1}{b-a}\int_a^b f(x)\,dx\le M.$$

Since $f$ is continuous, the **Intermediate Value Theorem** gives a $c$ with $f(c)$ equal to that average. $\blacksquare$

!!! note "Weighted (generalized) version"
    If $f$ is continuous and $g\ge 0$ is integrable on $[a,b]$, then there is $c\in[a,b]$ with

    $$\int_a^b f(x)g(x)\,dx=f(c)\int_a^b g(x)\,dx.$$

    Taking $g\equiv 1$ recovers the first MVT for integrals.

## Applications

!!! success "The big four corollaries of the MVT"

    1. $f'\equiv 0$ on an interval $\Rightarrow$ $f$ is **constant**.
    2. $f'=g'$ on an interval $\Rightarrow$ $f-g$ is **constant** (the "$+C$" of antiderivatives).
    3. **Monotonicity test:** sign of $f'$ controls increasing/decreasing.
    4. **Inequalities & error bounds** (including the Lipschitz bound).

^mvt-corollaries

### Application 1 — zero derivative means constant

#### Corollary (constant functions)

If $f'(x)=0$ for all $x$ in an interval $I$, then $f$ is constant on $I$.

**Proof.** Take any $x_1<x_2$ in $I$. By the MVT on $[x_1,x_2]$,

$$f(x_2)-f(x_1)=f'(c)(x_2-x_1)=0,$$

so $f(x_2)=f(x_1)$. As they were arbitrary, $f$ is constant. $\blacksquare$

#### Corollary (equal derivatives)

If $f'(x)=g'(x)$ on an interval $I$, then $f(x)=g(x)+C$ for some constant $C$. *(Apply the previous corollary to $f-g$. This is exactly why indefinite integrals carry a* $+C$*.)*

### Application 2 — monotonicity test

If $f$ is continuous on $[a,b]$, differentiable on $(a,b)$, and:

- $f'(x)>0$ on $(a,b)$ $\Rightarrow$ $f$ is **strictly increasing** on $[a,b]$;
- $f'(x)<0$ on $(a,b)$ $\Rightarrow$ $f$ is **strictly decreasing**;
- $f'(x)\ge 0$ (resp. $\le 0$) $\Rightarrow$ $f$ is **nondecreasing** (resp. nonincreasing).

**Proof.** For $x_1<x_2$, the MVT gives $f(x_2)-f(x_1)=f'(c)(x_2-x_1)$; the sign of the right-hand side follows the sign of $f'(c)$. $\blacksquare$

### Application 3 — proving inequalities

!!! example "$|\sin x-\sin y|\le|x-y|$"
    Apply the MVT to $f(t)=\sin t$ on the interval with endpoints $x,y$:

    $$\sin x-\sin y=\cos c\,(x-y)\;\Rightarrow\;|\sin x-\sin y|=|\cos c|\,|x-y|\le|x-y|.$$

!!! example "$\dfrac{x}{1+x}<\ln(1+x)<x$ for $x>0$"
    Apply the MVT to $f(t)=\ln(1+t)$ on $[0,x]$: there is $c\in(0,x)$ with

    $$\ln(1+x)=\frac{1}{1+c}\,x.$$

    Since $0<c<x$, we have $\dfrac{1}{1+x}<\dfrac{1}{1+c}<1$, and multiplying by $x>0$ gives the bound.

### Application 4 — Lipschitz / error estimates

#### Corollary (Lipschitz bound)

If $|f'(x)|\le M$ on an interval, then for all $x,y$ in it

$$|f(x)-f(y)|\le M\,|x-y|.$$

Such an $f$ is **Lipschitz continuous** with constant $M$; this underlies many error estimates and convergence proofs (e.g. fixed-point iteration).

### Application 5 — counting and locating roots (via Rolle)

!!! tip "Rolle for root-counting"
    Between any two roots of $f$ lies at least one root of $f'$. Contrapositive (very useful): **if $f'$ has at most $k$ roots in an interval, then $f$ has at most $k+1$ roots there.** Combined with the IVT (existence) this nails down the **exact number of roots**.

### Application 6 — engines built on the MVT

- **L'Hôpital's Rule** is proved using the **Cauchy MVT**.
- **[Taylor's Theorem](Taylor%27s%20Theorem.md) with Lagrange remainder** is the higher-order generalization:

    $$f(b)=\sum_{k=0}^{n}\frac{f^{(k)}(a)}{k!}(b-a)^k+\frac{f^{(n+1)}(\xi)}{(n+1)!}(b-a)^{n+1},\quad \xi\in(a,b).$$

    The case $n=0$ is exactly the Lagrange MVT (full proof in [Taylor's Theorem](Taylor%27s%20Theorem.md)).

- **Fundamental Theorem of Calculus / antiderivative uniqueness** relies on Corollary 2 above.

## Cautions & common pitfalls (注意事项)

!!! warning "Hypotheses are not optional"
    The MVT needs **continuity on the closed** $[a,b]$ **and** **differentiability on the open** $(a,b)$. Drop either one and the conclusion can fail.

    - **Non-differentiable interior point:** $f(x)=|x|$ on $[-1,1]$. Here $f(-1)=f(1)$ but $f'(x)\in\{-1,+1\}$ is **never** $0$ — Rolle fails because $f$ is not differentiable at $0$.
    - **Discontinuity at an endpoint:** $f(x)=x$ on $[0,1)$ with $f(1):=0$. Differentiable on $(0,1)$ but not continuous at $1$; no interior $c$ gives the secant slope.

!!! warning "What the theorem does and does **not** promise"

    - $c$ is **existential, not constructive**: the theorem guarantees a point but does not tell you which one.
    - $c$ need **not be unique** — there may be several.
    - $c$ lies in the **open** interval $(a,b)$; it is **never** an endpoint.
    - You do **not** need differentiability **at** the endpoints. Example: $f(x)=\sqrt{1-x^2}$ on $[-1,1]$ has vertical tangents at $\pm1$ yet is differentiable on $(-1,1)$, so the MVT still applies (here $c=0$).

!!! danger "Where the MVT genuinely breaks"

    - **Vector- / complex-valued functions:** for $\mathbf{r}(t)=(\cos t,\sin t)$ on $[0,2\pi]$, $\mathbf{r}(2\pi)-\mathbf{r}(0)=\mathbf{0}$ but $|\mathbf{r}'(t)|=1\neq 0$, so **no** $c$ satisfies $\mathbf{r}'(c)=\mathbf{0}$. The equality MVT is special to **real-valued** functions of a real variable (only an inequality $|\mathbf{r}(b)-\mathbf{r}(a)|\le \sup|\mathbf{r}'|\,(b-a)$ survives).
    - **Disconnected domain:** "$f'\equiv 0\Rightarrow f$ constant" needs an **interval**. On $(0,1)\cup(2,3)$ a function can be one constant on each piece.

!!! warning "Cauchy MVT specifics"
    The conclusion in **ratio form** requires $g'(x)\neq 0$ on $(a,b)$ (which guarantees $g(b)\neq g(a)$). Without it, only the **cross-multiplied** form $[f(b)-f(a)]g'(c)=[g(b)-g(a)]f'(c)$ is valid.

## Summary

!!! abstract "One-line takeaways"

    - **Rolle**: equal endpoints $\Rightarrow$ $f'(c)=0$.
    - **Lagrange**: $f'(c)=\dfrac{f(b)-f(a)}{b-a}$ — tangent $\parallel$ secant.
    - **Cauchy**: $\dfrac{f'(c)}{g'(c)}=\dfrac{f(b)-f(a)}{g(b)-g(a)}$ — one shared $c$; engine of L'Hôpital.
    - **Integrals**: the average value $\dfrac{1}{b-a}\int_a^b f$ is attained at some $c$.
    - **Proof pattern:** build an auxiliary function with equal endpoint values, then invoke **Rolle** (which itself rests on **EVT** + **Fermat's Lemma**).
    - **Always check the hypotheses**, and remember $c$ is interior, existential, and not unique.

## 拓展 Extensions

### ① Darboux's Theorem — derivatives have the intermediate value property

#### Darboux's Theorem

If $f$ is differentiable on $[a,b]$ and $\lambda$ lies strictly between $f'(a)$ and $f'(b)$, then there exists $c\in(a,b)$ with $f'(c)=\lambda$ — **even if $f'$ is not continuous**.

**Proof.** Assume WLOG $f'(a)<\lambda<f'(b)$ and set $g(x)=f(x)-\lambda x$, so $g'(a)<0<g'(b)$. By the **Extreme Value Theorem** $g$ attains a minimum on $[a,b]$. Since $g'(a)<0$, $g$ strictly decreases just right of $a$, so the min is **not** at $a$; since $g'(b)>0$, $g$ strictly decreases just left of $b$, so the min is **not** at $b$. Hence the minimum is at an interior $c$, and **Fermat's Lemma** gives $g'(c)=0$, i.e. $f'(c)=\lambda$. $\blacksquare$

!!! tip "Consequence: derivatives have no jump discontinuities"
    A function $f'$ that is a derivative **cannot** have a removable or jump discontinuity — its only possible discontinuities are **essential/oscillatory**. Classic example:

    $$f(x)=\begin{cases}x^2\sin\frac1x,& x\neq0\\[2pt]0,& x=0\end{cases}\quad\Rightarrow\quad f'(0)=0,\ \text{but }f'(x)\text{ oscillates near }0.$$

    This is why "$f'$ exists everywhere" is strictly weaker than "$f'$ is continuous" ($f\in C^1$).

### ② L'Hôpital's Rule — the headline application of the Cauchy MVT

#### L'Hôpital's Rule ($\tfrac{0}{0}$ form)

Suppose $f,g$ are differentiable near $a$ with $g'(x)\neq0$, and $\displaystyle\lim_{x\to a}f(x)=\lim_{x\to a}g(x)=0$. If $\displaystyle\lim_{x\to a}\frac{f'(x)}{g'(x)}=L$, then

$$\lim_{x\to a}\frac{f(x)}{g(x)}=L.$$

**Proof (right-hand limit).** Define (or redefine) $f(a)=g(a)=0$, making $f,g$ continuous at $a$. Because $g'\neq0$ near $a$ and $g(a)=0$, **Rolle** forbids another zero, so $g(x)\neq0$ for $x>a$ near $a$. For such $x$, apply the **Cauchy MVT** on $[a,x]$: there is $c_x\in(a,x)$ with

$$\frac{f(x)}{g(x)}=\frac{f(x)-f(a)}{g(x)-g(a)}=\frac{f'(c_x)}{g'(c_x)}.$$

As $x\to a^+$, the squeeze $a<c_x<x$ forces $c_x\to a^+$, hence $\dfrac{f'(c_x)}{g'(c_x)}\to L$, so $\dfrac{f(x)}{g(x)}\to L$. The left-hand limit is symmetric. $\blacksquare$

!!! note "Other indeterminate forms"
    The $\frac{\infty}{\infty}$ form and the limits $x\to\pm\infty$ require a slightly more careful argument but rest on the **same** Cauchy-MVT identity. Forms like $0\cdot\infty,\ \infty-\infty,\ 0^0,\ 1^\infty,\ \infty^0$ are first **algebraically rewritten** into $\frac00$ or $\frac\infty\infty$.

### ③ Taylor's Theorem (separate note)

The higher-order generalization — $f$ equals its Taylor polynomial plus a remainder controlled by one higher derivative — is written up in its own note, with the full proof via the Cauchy MVT:

➡️ **[Taylor's Theorem](Taylor%27s%20Theorem.md)**　($n=0$ there is exactly the Lagrange MVT proved above).

### ④ Practice problems

!!! question "Try these first (answers folded below)"

    1. Show that $x^3-3x+b=0$ has **at most one** root in $[-1,1]$, for every constant $b$.
    2. Prove $e^x\ge 1+x$ for all $x\in\mathbb{R}$, with equality **iff** $x=0$.
    3. For $0<a<b$, prove there is $c\in(a,b)$ with $\dfrac{\sin b-\sin a}{\cos b-\cos a}=-\cot c$.
    4. Show that $x^4-4x+c=0$ has **at most two** distinct real roots, for every constant $c$.

??? success "Answers"
    **1.** Let $f(x)=x^3-3x+b$, so $f'(x)=3(x^2-1)<0$ on $(-1,1)$. If $f$ had two roots in $[-1,1]$, **Rolle** would give an interior zero of $f'$ — impossible. Hence at most one root. $\blacksquare$

    **2.** Apply the **MVT** to $f(t)=e^t$ on the interval with endpoints $0,x$: $e^x-1=e^c x$ for some $c$ between $0$ and $x$.

    - If $x>0$: $c>0\Rightarrow e^c>1\Rightarrow e^x-1>x$.
    - If $x<0$: $c<0\Rightarrow e^c<1$, and multiplying by $x<0$ flips the sign $\Rightarrow e^x-1>x$.
    - If $x=0$: equality. So $e^x\ge1+x$ with equality iff $x=0$. $\blacksquare$

    **3.** Apply the **Cauchy MVT** with $f(t)=\sin t,\ g(t)=\cos t$ on $[a,b]$ (here $g'(t)=-\sin t\neq0$ on $(0,\pi)$):

    $$\frac{\sin b-\sin a}{\cos b-\cos a}=\frac{f'(c)}{g'(c)}=\frac{\cos c}{-\sin c}=-\cot c,\qquad c\in(a,b).\ \blacksquare$$

    **4.** Let $f(x)=x^4-4x+c$, so $f'(x)=4(x^3-1)$ has the **single** real root $x=1$. By the **Rolle root-count** ([Application 5](#application-5-counting-and-locating-roots-via-rolle)), $f$ has at most $1+1=2$ distinct real roots. $\blacksquare$
