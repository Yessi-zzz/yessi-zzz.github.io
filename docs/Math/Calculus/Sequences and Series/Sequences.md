---
date: 2026-07-16
tags:
  - math
  - calculus
---

!!! abstract "Sequences (数列) · Stewart §11.1"
    A **sequence** is an ordered list $a_1,a_2,a_3,\dots$ — a function $a\colon\mathbb{N}\to\mathbb{R}$, $n\mapsto a_n$. The central question is the **limit**: do the terms settle toward a single number $L$? This note gives the precise definition, the **limit laws**, the **Squeeze** and **Monotonic Sequence** theorems (with proofs), and the standard limits. Harder existence techniques ($1^\infty$, 递推, Stolz, 拉链) are in [Existence of Sequence Limits](Existence%20of%20Sequence%20Limits.md).

## 1. Definition & notation

!!! note "Definition"
    A **sequence** $\{a_n\}$ is a function from $\mathbb{N}$ to $\mathbb{R}$; $a_n$ is the **$n$-th term**. Notations: $\{a_n\},\ \{a_n\}_{n=1}^{\infty},\ (a_n)$. A sequence may be given by a **formula** ($a_n=\frac{n}{n+1}$), a **recursion** ($a_1=1,\ a_{n+1}=\tfrac12(a_n+\tfrac2{a_n})$), or a **list**.

## 2. Limit of a sequence

!!! note "Definition (precise $\varepsilon$–$N$)"
    $\displaystyle\lim_{n\to\infty}a_n=L$ means: **for every $\varepsilon>0$ there is an integer $N$ such that $|a_n-L|<\varepsilon$ for all $n>N$.** If such $L$ exists the sequence **converges**; otherwise it **diverges**.<br>
    **Divergence to infinity**: $\lim a_n=\infty$ means for every $M>0$ there is $N$ with $a_n>M$ for all $n>N$.

- Intuition: the terms eventually stay inside **every** band $(L-\varepsilon,L+\varepsilon)$ around $L$.
- Connection to functions: if $\lim_{x\to\infty}f(x)=L$ and $a_n=f(n)$, then $\lim_{n\to\infty}a_n=L$ (so L'Hôpital may be used on the continuous version).

## 3. Limit Laws

!!! note "Limit Laws"
    If $\lim a_n=L$ and $\lim b_n=M$ (both finite), then

    - $\lim(a_n\pm b_n)=L\pm M$; $\ \lim(c\,a_n)=cL$;
    - $\lim(a_nb_n)=LM$; $\ \lim\dfrac{a_n}{b_n}=\dfrac{L}{M}$ (if $M\neq0$);
    - $\lim a_n^{p}=L^{p}$ (for $p>0$, $a_n>0$).

These are the sequence versions of the ordinary limit laws (proved the same way from the $\varepsilon$–$N$ definition).

## 4. Two key theorems

#### Squeeze Theorem for sequences

If $a_n\le b_n\le c_n$ for all $n\ge n_0$ and $\lim a_n=\lim c_n=L$, then $\lim b_n=L$.

**Proof.** Let $\varepsilon>0$. Since $a_n\to L$, there is $N_1$ with $L-\varepsilon<a_n$ for $n>N_1$; since $c_n\to L$, there is $N_2$ with $c_n<L+\varepsilon$ for $n>N_2$. For $n>\max(N_1,N_2,n_0)$,

$$L-\varepsilon<a_n\le b_n\le c_n<L+\varepsilon,$$

so $|b_n-L|<\varepsilon$. Hence $b_n\to L$. $\blacksquare$

!!! success "推论"
    $\lim|a_n|=0\ \Rightarrow\ \lim a_n=0$ (squeeze $-|a_n|\le a_n\le|a_n|$). Also, if $a_n\to L$ and $f$ is **continuous at $L$**, then $f(a_n)\to f(L)$ (**Continuous Function Theorem**).

#### Monotonic Sequence Theorem

!!! note "Definitions"
    $\{a_n\}$ is **increasing** if $a_n\le a_{n+1}$ for all $n$ (**decreasing** if $\ge$); **monotonic** if it is one of these. It is **bounded above** if $a_n\le M$ for all $n$, **bounded below** if $a_n\ge m$, and **bounded** if both.

**Theorem.** Every **bounded, monotonic** sequence converges.

**Proof (increasing case).** Suppose $\{a_n\}$ is increasing and bounded above. By the **Completeness Axiom** the set $\{a_n:n\ge1\}$ has a least upper bound $L=\sup_n a_n$. Let $\varepsilon>0$. Since $L-\varepsilon$ is **not** an upper bound, there is an index $N$ with $a_N>L-\varepsilon$. Because the sequence is increasing, for all $n\ge N$,

$$L-\varepsilon<a_N\le a_n\le L<L+\varepsilon,$$

so $|a_n-L|<\varepsilon$. Hence $a_n\to L$. The decreasing case is symmetric (use $\inf$). $\blacksquare$

- 注意：**有界是必要的**——单调但无界（如 $a_n=n$）发散；**单调也是必要的**——有界但不单调（如 $a_n=(-1)^n$）发散。深入的存在性判定见 [Existence of Sequence Limits](Existence%20of%20Sequence%20Limits.md)。

## 5. Standard limits (标准极限，要会用)

!!! success "常用结论"

    - $\displaystyle\lim_{n\to\infty}r^{n}=\begin{cases}0,&|r|<1\\[2pt]1,&r=1\\[2pt]\text{diverges},&r\le-1\text{ or }r>1\end{cases}$
    - $\displaystyle\lim_{n\to\infty}\frac{1}{n^{p}}=0\ (p>0)$; $\quad\lim_{n\to\infty}\sqrt[n]{n}=1$; $\quad\lim_{n\to\infty}\sqrt[n]{c}=1\ (c>0)$
    - $\displaystyle\lim_{n\to\infty}\Big(1+\frac{x}{n}\Big)^{n}=e^{x}$; $\quad\lim_{n\to\infty}\frac{x^{n}}{n!}=0\ (\text{任意 }x)$; $\quad\lim_{n\to\infty}\frac{\ln n}{n}=0$

**Proof that $r^{n}\to0$ for $|r|<1$.** If $r=0$ trivial. Else $|r|^{n}=e^{n\ln|r|}$ with $\ln|r|<0$, so $n\ln|r|\to-\infty$ and $|r|^{n}\to0$; by the corollary above, $r^{n}\to0$. $\blacksquare$

## 常见易错点 / FAQ

!!! warning "易错点"

    - **数列 vs 级数**：这里讨论 $\{a_n\}$ 是否收敛；级数 $\sum a_n$ 是它部分和数列的收敛，见 [Convergence Tests](Infinite%20Series%20and%20Convergence%20Tests.md)。
    - **单调有界定理需要两者**：缺一个都可能发散（$n$ 无界；$(-1)^n$ 不单调）。
    - **有界不代表收敛**——还要单调（或用夹逼/子列）。
    - **$\lim a_n=0$ 只是数列结论**，别与"级数收敛"混（那是必要非充分）。

!!! question "常见问题"

    - *怎么求 $\lim a_n$?* 先试极限法则；含 $\frac\infty\infty,\frac00$ 型可转成连续变量用 L'Hôpital；夹不动的用**夹逼**；递推/单调的用**单调有界**（详见 [Existence of Sequence Limits](Existence%20of%20Sequence%20Limits.md)）。
    - *$\sqrt[n]{n}\to1$ 怎么看?* $\sqrt[n]{n}=e^{(\ln n)/n}$，而 $\frac{\ln n}{n}\to0$。
    - *为什么 $\frac{x^n}{n!}\to0$?* 阶乘增长快于任何指数；也可由 $\sum\frac{x^n}{n!}=e^x$ 收敛 ⇒ 通项 $\to0$。

**关联**：[Existence of Sequence Limits](Existence%20of%20Sequence%20Limits.md)（存在性技巧：$1^\infty$、递推、Stolz、拉链）· [Infinite Series and Convergence Tests](Infinite%20Series%20and%20Convergence%20Tests.md)（级数）· [Power Series and Taylor Series](Power%20Series%20and%20Taylor%20Series.md)。
