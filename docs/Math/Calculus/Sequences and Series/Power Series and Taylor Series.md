---
date: 2026-07-16
tags:
  - math
  - calculus
---

!!! abstract "Power Series, Taylor & Maclaurin Series (幂级数与泰勒级数) · Stewart §11.8–11.11"
    A **power series** $\sum c_n(x-a)^n$ converges on an interval controlled by a **radius $R$**; inside it defines a function that can be differentiated/integrated **term by term**. **Taylor series** is the power series whose coefficients are $c_n=\frac{f^{(n)}(a)}{n!}$; it equals $f$ exactly when the **remainder $R_n\to0$**. Convergence tests are in [Infinite Series and Convergence Tests](Infinite%20Series%20and%20Convergence%20Tests.md).

## 1. Power Series & Radius of Convergence (§11.8)

!!! note "Definition"
    A **power series centered at $a$** is $\displaystyle\sum_{n=0}^{\infty}c_n(x-a)^n$. At $x=a$ every term with $n\ge1$ vanishes, so it **always converges at its center** (to $c_0$).

#### Abel's Lemma (the key estimate)

If $\sum c_n(x_1-a)^n$ **converges** at some $x_1\neq a$, then $\sum c_n(x-a)^n$ **converges absolutely** for every $x$ with $|x-a|<|x_1-a|$.

**Proof.** Convergence at $x_1$ forces $c_n(x_1-a)^n\to0$, so the terms are bounded: $|c_n(x_1-a)^n|\le M$ for some $M$. For $|x-a|<|x_1-a|$ set $t=\left|\dfrac{x-a}{x_1-a}\right|<1$. Then

$$|c_n(x-a)^n|=|c_n(x_1-a)^n|\cdot t^{n}\le M\,t^{n},$$

and $\sum M t^{n}$ is a convergent geometric series, so $\sum|c_n(x-a)^n|$ converges by comparison. $\blacksquare$

#### Convergence Theorem (three cases)

For a power series $\sum c_n(x-a)^n$ exactly one holds:

1. it converges only at $x=a$ ($R=0$);
2. it converges for all $x$ ($R=\infty$);
3. there is $R>0$ (the **radius of convergence**) with convergence for $|x-a|<R$ and divergence for $|x-a|>R$.

**Proof (sketch from the lemma).** Let $S=\{x:\text{the series converges}\}$; it contains $a$. If $S=\{a\}$ we are in case 1; if $S=\mathbb{R}$, case 2. Otherwise let $R=\sup\{|x-a|:x\in S\}$. By Abel's lemma any convergence point at distance $d$ forces convergence for all smaller distances, so the series converges for $|x-a|<R$; and it must diverge for $|x-a|>R$ (else $R$ would not be the sup). $\blacksquare$

!!! tip "求 $R$ 与收敛区间"
    Apply the **Ratio (or Root) Test** to $\sum c_n(x-a)^n$: from $\lim\left|\frac{c_{n+1}(x-a)^{n+1}}{c_n(x-a)^n}\right|<1$ solve for $|x-a|<R$. **端点 $x=a\pm R$ 必须单独代入**用其它判别法检验——收敛区间可为 $(a-R,a+R)$、$[\,,]$、$[\,)$、$(\,]$ 四种之一。

## 2. Term-by-term Differentiation & Integration (§11.9)

#### Theorem

If $f(x)=\displaystyle\sum_{n=0}^{\infty}c_n(x-a)^n$ has radius $R>0$, then $f$ is differentiable (hence continuous) on $(a-R,a+R)$ and, on that open interval,

$$f'(x)=\sum_{n=1}^{\infty}n\,c_n(x-a)^{n-1},\qquad \int f(x)\,dx=C+\sum_{n=0}^{\infty}\frac{c_n}{n+1}(x-a)^{n+1},$$

each with the **same radius $R$**.

!!! note "关于严格性"
    The radius is unchanged because $\sqrt[n]{n}\to1$ leaves $\limsup\sqrt[n]{|c_n|}$ untouched. The *validity of differentiating term by term* rests on **uniform convergence on every closed subinterval $[a-\rho,a+\rho]$, $\rho<R$** — a theorem proved in real analysis. 在 Calc 2 层面我们**引用**该结论；完整证明见分析课（一致收敛 + 一致收敛下可逐项求导/积分）。**端点处**的收敛性求导后可能丢失、积分后可能新增。

!!! example "几何级数引擎（推别的级数）"
    From $\displaystyle\frac{1}{1-x}=\sum_{n=0}^{\infty}x^{n}\ (|x|<1)$:

    - differentiate: $\displaystyle\frac{1}{(1-x)^{2}}=\sum_{n=1}^{\infty}n x^{n-1}$;
    - replace $x\to-x^{2}$ then integrate: $\displaystyle\arctan x=\sum_{n=0}^{\infty}\frac{(-1)^{n}}{2n+1}x^{2n+1}$;
    - replace $x\to-x$ then integrate: $\displaystyle\ln(1+x)=\sum_{n=1}^{\infty}\frac{(-1)^{n-1}}{n}x^{n}$.

## 3. Taylor & Maclaurin Series (§11.10)

#### Coefficients are forced

If $f(x)=\sum c_n(x-a)^n$ on $|x-a|<R$, then differentiating $k$ times and setting $x=a$ kills all terms but one, giving $f^{(k)}(a)=k!\,c_k$, i.e.

$$c_n=\frac{f^{(n)}(a)}{n!}.$$

!!! note "Definition"
    The **Taylor series** of $f$ at $a$ is $\displaystyle\sum_{n=0}^{\infty}\frac{f^{(n)}(a)}{n!}(x-a)^n$; the **Maclaurin series** is the case $a=0$.

#### When does $f$ equal its Taylor series?

Write $f(x)=T_n(x)+R_n(x)$ with $T_n$ the degree-$n$ Taylor polynomial and $R_n$ the remainder. Then **$f(x)$ equals its Taylor series on $|x-a|<R$ iff $\displaystyle\lim_{n\to\infty}R_n(x)=0$ there.** The remainder has the Lagrange form $R_n(x)=\dfrac{f^{(n+1)}(\xi)}{(n+1)!}(x-a)^{n+1}$ — proved in [Taylor's Theorem](../Differentiation/Taylor%27s%20Theorem.md). Hence **Taylor's Inequality**: if $|f^{(n+1)}|\le M$ on the interval,

$$|R_n(x)|\le\frac{M}{(n+1)!}\,|x-a|^{n+1}.$$

!!! example "证明 $e^{x}=\sum x^n/n!$ 对一切 $x$"
    On $[-d,d]$, $|f^{(n+1)}(x)|=e^{x}\le e^{d}=:M$. So $|R_n(x)|\le\dfrac{e^{d}\,d^{\,n+1}}{(n+1)!}\to0$ (since $\frac{d^{n+1}}{(n+1)!}\to0$). As $d$ was arbitrary, the series equals $e^x$ everywhere. $\blacksquare$

!!! success "必背 Maclaurin 级数"

    - $\displaystyle e^{x}=\sum_{n=0}^{\infty}\frac{x^{n}}{n!}$, all $x$
    - $\displaystyle \sin x=\sum_{n=0}^{\infty}\frac{(-1)^{n}}{(2n+1)!}x^{2n+1}$, $\displaystyle \cos x=\sum_{n=0}^{\infty}\frac{(-1)^{n}}{(2n)!}x^{2n}$, all $x$
    - $\displaystyle \frac{1}{1-x}=\sum_{n=0}^{\infty}x^{n}$, $|x|<1$
    - $\displaystyle \ln(1+x)=\sum_{n=1}^{\infty}\frac{(-1)^{n-1}}{n}x^{n}$, $-1<x\le1$
    - $\displaystyle \arctan x=\sum_{n=0}^{\infty}\frac{(-1)^{n}}{2n+1}x^{2n+1}$, $|x|\le1$
    - $\displaystyle (1+x)^{k}=\sum_{n=0}^{\infty}\binom{k}{n}x^{n}$, $|x|<1$ (binomial series)

## 4. Applications of Taylor Polynomials (§11.11)

- **Approximation with guaranteed error** via Taylor's Inequality (choose $n$ so the bound is below tolerance).
- **Non-elementary integrals**: expand and integrate term by term, e.g. $\displaystyle\int_0^1 e^{-x^2}\,dx=\sum_{n=0}^{\infty}\frac{(-1)^n}{n!(2n+1)}$.
- **Limits**: e.g. $\displaystyle\lim_{x\to0}\frac{\sin x-x}{x^3}=\lim_{x\to0}\frac{-x^3/6+\cdots}{x^3}=-\frac16$ (cleaner than repeated L'Hôpital).
- **Euler's formula**: substituting $i\theta$ into the $e^x$ series and splitting real/imaginary parts gives $e^{i\theta}=\cos\theta+i\sin\theta$.

## 常见易错点 / FAQ

!!! warning "易错点"

    - **半径 vs 区间**：$R$ 只给开区间；**端点必须逐一检验**，结论四种可能。
    - **有 Taylor 级数 $\neq$ 等于 $f$**：需 $R_n\to0$。反例 $f(x)=e^{-1/x^{2}}$（$f(0)=0$）光滑但所有 $f^{(n)}(0)=0$，Maclaurin 级数恒为 $0\neq f$。
    - **逐项求导/积分只在开区间内部**合法；端点另判。
    - **Maclaurin 就是 $a=0$ 的 Taylor**，别当两种东西。

!!! question "常见问题"

    - *怎么快速求 $R$?* 对系数用 Ratio Test：$R=\lim\left|\frac{c_n}{c_{n+1}}\right|$（存在时）。
    - *为什么能用几何级数"造"别的级数?* 因为在收敛区间内幂级数可逐项微积分，$\frac{1}{1-x}$ 一变形/积分就得到 $\ln,\arctan$ 等。
    - *求 $\int e^{-x^2}$ 为什么要用级数?* 它无初等原函数，只能展开逐项积分（见 [Improper Integrals](../Integrals/Improper%20Integrals.md) 里的同款思路）。

**关联**：[Convergence Tests](Infinite%20Series%20and%20Convergence%20Tests.md)（判敛，求 $R$ 用 Ratio/Root）· [Taylor's Theorem](../Differentiation/Taylor%27s%20Theorem.md)（余项 $R_n$ 的完整证明）· [Existence of Sequence Limits](Existence%20of%20Sequence%20Limits.md)。
