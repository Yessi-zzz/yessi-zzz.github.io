---
date: 2026-06-29
tags:
  - math
  - calculus
---

!!! abstract "Improper Integrals (反常积分 / 广义积分)"
    An integral is **improper** when either the **interval is infinite** (Type 1) or the **integrand has an infinite discontinuity** (Type 2). Each is defined by replacing the trouble spot with a **limit**: the integral **converges** if that limit is a finite number, and **diverges** otherwise. The Fundamental Theorem of Calculus does **not** apply directly — you must take the limit.

## Type 1 — Infinite Intervals (无穷区间)

!!! note "Definition"
    If $\displaystyle\int_a^t f(x)\,dx$ exists for every $t\ge a$, define

    $$\int_a^{\infty}f(x)\,dx=\lim_{t\to\infty}\int_a^t f(x)\,dx.$$

    - Left-infinite: $\displaystyle\int_{-\infty}^b f\,dx=\lim_{t\to-\infty}\int_t^b f\,dx$.
    - Doubly-infinite: $\displaystyle\int_{-\infty}^{\infty}f\,dx=\int_{-\infty}^a f\,dx+\int_a^{\infty}f\,dx$, which converges **only if both pieces converge separately**.<br>
    **Convergent** if the limit is finite; **divergent** otherwise.

### Example

$$\int_1^{\infty}\frac{dx}{x^{2}}=\lim_{t\to\infty}\Big[-\frac1x\Big]_1^t=\lim_{t\to\infty}\Big(1-\frac1t\Big)=1\quad(\text{converges})$$

$$\int_1^{\infty}\frac{dx}{x}=\lim_{t\to\infty}\big[\ln x\big]_1^t=\lim_{t\to\infty}\ln t=\infty\quad(\text{diverges})$$

- 几何意义：无界区域的面积**可以有限**（$1/x^2$）也可以无限（$1/x$）。

## Type 2 — Discontinuous Integrands (无穷间断)

!!! note "Definition"

    - If $f$ is continuous on $[a,b)$ and blows up at $b$:

        $$\int_a^b f\,dx=\lim_{t\to b^-}\int_a^t f\,dx.$$

    - If $f$ blows up at $a$: $\displaystyle\int_a^b f\,dx=\lim_{t\to a^+}\int_t^b f\,dx$.
    - Discontinuity at an **interior** point $c\in(a,b)$: split $\displaystyle\int_a^b=\int_a^c+\int_c^b$; converges **only if both** converge.

### Example

$$\int_0^1\frac{dx}{\sqrt x}=\lim_{t\to0^+}\big[2\sqrt x\big]_t^1=\lim_{t\to0^+}\big(2-2\sqrt t\big)=2\quad(\text{converges})$$

$$\int_0^1\frac{dx}{x}=\lim_{t\to0^+}\big[\ln x\big]_t^1=\lim_{t\to0^+}(-\ln t)=\infty\quad(\text{diverges})$$

!!! warning "最常见的陷阱 —— 藏在区间内部的间断点"
    An integral can *look* proper but hide a discontinuity **inside** the interval. For $\displaystyle\int_0^3\frac{dx}{x-1}$ the integrand blows up at $x=1\in(0,3)$. Blindly applying the FTC gives a bogus $\ln 2$; correctly it is **improper** and **diverges**. ***做题前先扫一遍区间内有没有间断点。***

## The p-Integral Benchmarks (p-积分基准)

!!! success "关键结论（背下来）"

    - At infinity: $\displaystyle\int_1^{\infty}\frac{dx}{x^{p}}$ converges $\iff p>1$.
    - Near zero: $\displaystyle\int_0^1\frac{dx}{x^{p}}$ converges $\iff p<1$.

    直觉：在 $\infty$ 处要**衰减够快**（$p>1$）；在 $0$ 处要**发散够温和**（$p<1$）。$p=1$（$\ln$）两处都发散。

^p-integral

## Comparison Test (比较判别法)

#### Comparison Test for improper integrals

Suppose $f(x)\ge g(x)\ge 0$ for all $x\ge a$. Then

- if $\displaystyle\int_a^{\infty}f\,dx$ **converges**, so does $\displaystyle\int_a^{\infty}g\,dx$ (smaller than a convergent one);
- if $\displaystyle\int_a^{\infty}g\,dx$ **diverges**, so does $\displaystyle\int_a^{\infty}f\,dx$ (bigger than a divergent one).

**用途**：当被积函数**没有初等原函数**时，用一个已知收敛/发散的基准函数把它夹住。

### Example

$\displaystyle\int_1^{\infty}e^{-x^{2}}\,dx$ has no elementary antiderivative. For $x\ge1$ we have $x^{2}\ge x$, so $e^{-x^{2}}\le e^{-x}$; since $\displaystyle\int_1^{\infty}e^{-x}\,dx=e^{-1}$ converges, so does $\displaystyle\int_1^{\infty}e^{-x^{2}}\,dx$ by comparison.

- **Limit Comparison (极限比较)**：if $\displaystyle\lim_{x\to\infty}\frac{f(x)}{g(x)}=L$ with $0<L<\infty$, then $\int f$ and $\int g$ **share the same fate**. 常挑一个 $x^{-p}$ 当 $g$，用 p-积分基准 判定。

## Strategy & Tips (技巧总结)

!!! tip "解题流程 (checklist)"

    1. **改写成极限** — 永远别把 $\infty$ 或坏点直接代进 FTC。
    2. **分类 + 扫描** — 是 Type 1（无穷区间）还是 Type 2（无穷间断）？**特别检查区间内部**有没有藏着的间断点。
    3. **该拆就拆** — 两端无穷 / 内部间断都要拆开；**每段都收敛**整体才收敛，任一段发散则整体发散。
    4. **先试原函数** — 能积就积，取极限看有限还是无穷。
    5. **无初等原函数 → 比较判别法** — 找 $x^{-p}$、$e^{-x}$ 等基准上下夹。积分技巧见 [Techniques of Integration](Techniques%20of%20Integration.md)。
    6. **记住 p-基准** — 见 p-积分基准。

!!! warning "易错点"

    - $\displaystyle\int_{-\infty}^{\infty}$ **不能**用对称性草率说等于 $0$：若两侧发散则整体**发散**（这与 *Cauchy principal value* 主值不同）。
    - 拆分点必须选在**间断点**上，别漏。
    - "收敛"只保证极限存在，不代表能写出初等表达式。

## Why it matters / 关联

- **Probability（概率）**：连续分布的归一化 $\displaystyle\int_{-\infty}^{\infty}f(x)\,dx=1$、期望 $\displaystyle\int_{-\infty}^{\infty}x\,f(x)\,dx$ 都是反常积分。
- **Series ↔ Integral（级数）**：*Integral Test* 把级数 $\sum a_n$ 与反常积分 $\int_1^{\infty}f\,dx$ 对照；这里的 **p-积分基准**正是 **p-级数**判别法的孪生（$\int_1^\infty x^{-p}$ 与 $\sum n^{-p}$ 同为 $p>1$ 收敛）。
- **Comparison** 与级数的比较判别法完全平行。
