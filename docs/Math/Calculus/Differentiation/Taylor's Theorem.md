---
date: 2026-06-29
tags:
  - math
  - calculus
---

!!! abstract "Taylor's Theorem (泰勒定理)"
    The higher-order generalization of the [Mean Value Theorem](The%20Mean%20Value%20Theorem.md): a smooth function equals its **Taylor polynomial** plus a **remainder** that is controlled by a higher derivative at one interior point. Taking $n=0$ recovers the **Lagrange MVT**.

## Statement

#### Taylor's Theorem with Lagrange remainder

Let $f$ be such that $f,f',\dots,f^{(n)}$ are continuous on $[a,x]$ and $f^{(n+1)}$ exists on $(a,x)$. Then there exists $\xi$ strictly between $a$ and $x$ such that

$$f(x)=\underbrace{\sum_{k=0}^{n}\frac{f^{(k)}(a)}{k!}(x-a)^k}_{T_n(x)\ \text{(Taylor polynomial)}}+\underbrace{\frac{f^{(n+1)}(\xi)}{(n+1)!}(x-a)^{n+1}}_{R_n(x)\ \text{(Lagrange remainder)}}.$$

- The case $n=0$ reads $f(x)=f(a)+f'(\xi)(x-a)$ — exactly the **Lagrange MVT**.

## Proof (via the Cauchy MVT)

Fix $x$ and $a$. Treat the **base point as the variable** $t$ and define

$$F(t)=f(x)-\sum_{k=0}^{n}\frac{f^{(k)}(t)}{k!}(x-t)^k.$$

 Differentiating, the sum **telescopes** (each term's derivative cancels the next), leaving

$$F'(t)=-\frac{f^{(n+1)}(t)}{n!}(x-t)^n.$$

Also set $G(t)=(x-t)^{n+1}$, so $G'(t)=-(n+1)(x-t)^n$.

Note $F(x)=0$, $G(x)=0$, and $G(a)=(x-a)^{n+1}$. Apply the **Cauchy MVT** to $F,G$ on the interval with endpoints $a,x$: there is $\xi$ between them with

$$\frac{F(a)-F(x)}{G(a)-G(x)}=\frac{F'(\xi)}{G'(\xi)}=\frac{-\frac{f^{(n+1)}(\xi)}{n!}(x-\xi)^n}{-(n+1)(x-\xi)^n}=\frac{f^{(n+1)}(\xi)}{(n+1)!}.$$

 Since $F(x)=G(x)=0$, the left side is $\dfrac{F(a)}{(x-a)^{n+1}}$. But $F(a)=f(x)-T_n(x)=R_n(x)$, so

$$R_n(x)=\frac{f^{(n+1)}(\xi)}{(n+1)!}(x-a)^{n+1}.\qquad\blacksquare$$

## Other forms of the remainder

!!! note "Common remainder forms"

    - **Lagrange** (above): $R_n=\dfrac{f^{(n+1)}(\xi)}{(n+1)!}(x-a)^{n+1}$.
    - **Cauchy:** $R_n=\dfrac{f^{(n+1)}(\xi)}{n!}(x-\xi)^n(x-a)$.
    - **Integral:** $R_n=\dfrac{1}{n!}\displaystyle\int_a^x f^{(n+1)}(t)(x-t)^n\,dt$ (assumes $f^{(n+1)}$ continuous).
    - **Peano (qualitative):** $R_n=o\big((x-a)^n\big)$ as $x\to a$ — only needs $f^{(n)}(a)$ to exist.

## Why it matters

- **Polynomial approximation with error control:** $T_n$ approximates $f$, and the Lagrange remainder gives a **concrete error bound** $|R_n|\le\dfrac{M}{(n+1)!}|x-a|^{n+1}$ when $|f^{(n+1)}|\le M$.
- **Convergence of Taylor / Maclaurin series:** the series converges to $f$ on an interval **iff** $R_n\to 0$ there.
- **Local extrema (higher-order test):** if $f'(a)=\dots=f^{(n-1)}(a)=0$ and $f^{(n)}(a)\neq0$, the sign and parity of $n$ classify the point.

!!! tip "Relationship"
    $\text{Rolle}\subset\text{Lagrange MVT}\subset\text{Cauchy MVT}\subset\text{Taylor}$. The proof above shows the last inclusion explicitly: Taylor is "Cauchy MVT applied to a telescoping auxiliary function." See [The Mean Value Theorem](The%20Mean%20Value%20Theorem.md).
