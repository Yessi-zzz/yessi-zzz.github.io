---
tags:
  - math
  - calculus
  - tools
---

!!! info "Formula reference (公式速查)"
    Standard derivative / integral forms — including inverse-trig, hyperbolic, inverse-hyperbolic, and reduction formulas — are collected in [Derivative and Integral Formulas](../Reference/Derivative%20and%20Integral%20Formulas.md).

## Integration by parts

### Indefinite Integrals

The **Product Rule** states that if f and t are differentiable functions, then

$$\frac{d}{dx}[f(x)g(x)]=f(x)g^{'}(x)+f^{'}(x)g(x)$$

In the notation for indefinite integrals this equation becomes

$$\int[f(x)g^{'}(x)+f^{'}(x)g(x)]dx=f(x)g(x)$$

or

$$\int f(x)g^{'}(x)dx=f(x)g(x)-\int g(x)f'(x)dx$$

so, by the Substitution Rule, the formula for integra- tion"by parts becomes

$$\int u\,dv=uv-\int v\,du$$

### Definite Integrals

$$\int_{a}^{b} f(x)g^{'}(x)dx=f(x)g(x)]_{a}^{b}-\int_{a}^{b} g(x)f'(x)dx$$

### Tabular Method (表格法分部积分)

When integration by parts must be applied **repeatedly**, the *tabular method* (also called the **DI method** or **"tic-tac-toe" method**) organizes the bookkeeping into two columns. （当需要**反复**使用分部积分时，表格法把计算排成两列，免去一次次套用 $\int u\,dv=uv-\int v\,du$ 时的繁琐与符号错误。）

!!! note "✏️ Definition — the procedure (步骤)"
    Pick $u$ to **D**ifferentiate and $dv=v'\,dx$ to **I**ntegrate, then build a table:

    - **D column (求导列):** $u,\,u',\,u'',\dots$ — differentiate repeatedly until you reach $0$ (**terminating / 终止**) or a row that cycles back (**cyclic / 循环**).
    - **I column (积分列):** $v',\,v,\,\dots$ — integrate down one row at a time.
    - **Diagonals (对角相乘):** multiply each D-entry by the I-entry **one row below it**, attaching alternating signs $+,-,+,-,\dots$ starting with $+$; then sum.

Formally, differentiating $f$ and integrating $g$ (write $G_k$ for the $k$-th antiderivative of $g$):

$$\int f\,g\,dx=\sum_{i=0}^{n-1}(-1)^{i}\,f^{(i)}\,G_{i+1}\;+\;(-1)^{n}\int f^{(n)}\,G_{n}\,dx.$$

The trailing integral lets you **stop early**; when $f$ is a polynomial it eventually differentiates to $0$ and that term vanishes. （末项积分允许提前停手；$f$ 为多项式时迟早求导到 $0$，该项消失。）

#### Example 1 — terminating (终止型)：$\int x^{3}\sin x\,dx$

| sign 符号 |  D (求导)  |  I (积分)  |
| :-------: | :--------: | :---------: |
|   $+$   | $x^{3}$ | $\sin x$ |
|   $-$   | $3x^{2}$ | $-\cos x$ |
|   $+$   |   $6x$   | $-\sin x$ |
|   $-$   |   $6$   | $\cos x$ |
|          |   $0$   | $\sin x$ |

Multiplying along the signed diagonals:

$$\int x^{3}\sin x\,dx=-x^{3}\cos x+3x^{2}\sin x+6x\cos x-6\sin x+C.$$

#### Example 2 — cyclic (循环型)：$\int e^{x}\cos x\,dx$

Here $\cos x$ never differentiates to $0$, so stop after two rows and use the remainder term ($f=\cos x,\ g=e^{x}$):

| sign 符号 |  D (求导)  | I (积分) |
| :-------: | :---------: | :-------: |
|   $+$   | $\cos x$ | $e^{x}$ |
|   $-$   | $-\sin x$ | $e^{x}$ |
|          | $-\cos x$ | $e^{x}$ |

$$\int e^{x}\cos x\,dx=e^{x}\cos x+e^{x}\sin x-\int e^{x}\cos x\,dx.$$

Moving the integral to the left, $2\displaystyle\int e^{x}\cos x\,dx=e^{x}(\cos x+\sin x)$, hence

$$\int e^{x}\cos x\,dx=\tfrac{1}{2}e^{x}(\cos x+\sin x)+C.$$

!!! success "How good is it? (效果如何)"

    - **Best at** $\int(\text{polynomial})\times(e^{ax},\,\sin ax,\,\cos ax)$ — fast, tidy, and far fewer sign slips than writing out each $\int u\,dv$. Ideal under exam time pressure. （对"多项式 × 指数/三角"几乎是最快、最不易出错的方法。）
    - **Also handles** the cyclic case ($e^{ax}\sin bx$, etc.) via the remainder-term trick above.
    - **Its true nature / 本质:** it is **not new theory** — just repeated integration by parts laid out in a table, so it has **exactly the same power as IBP**. It only pays off when one factor differentiates to $0$ or cycles; for non-elementary integrands like $\int e^{x^{2}}\,dx$ or $\int\frac{\sin x}{x}\,dx$ it cannot help. （只是分部积分的记账技巧，适用范围与分部积分完全相同——本来积不出的依旧积不出。）

!!! tip "💡 More powerful / more general methods (更强的方法 — 按你的要求记下，备查)"
    When tabular/IBP stalls or you want something that scales better, these go further. Tell me and I'll write a dedicated note for any of them:

    - **Complex exponentials / Euler (复指数·欧拉公式):** $\int e^{ax}\cos bx\,dx=\operatorname{Re}\!\int e^{(a+ib)x}\,dx$ — collapses the whole cyclic case into a one-line integral (often faster than the table).
    - **Feynman's trick — differentiation under the integral sign (参变量求导 / Leibniz 法则):** $\dfrac{d}{dt}\displaystyle\int f(x,t)\,dx=\int\dfrac{\partial f}{\partial t}\,dx$ — cracks many integrals IBP can't touch.
    - **Reduction formulas (递推公式):** systematic for families like $\int\sin^{n}x\,dx,\ \int x^{n}e^{x}\,dx$ — see [Derivative and Integral Formulas](../Reference/Derivative%20and%20Integral%20Formulas.md).
    - **Laplace Transforms (拉普拉斯变换):** you'll meet these in **MATH 15 (ODE)**; they evaluate many polynomial×exp and $\int_{0}^{\infty}$ integrals almost mechanically.
    - **The Risch algorithm (里施算法):** the decision procedure behind computer algebra systems (Mathematica / SymPy) — it determines whether an elementary antiderivative *exists* and finds it. The ultimate general method; connects to [1. Techniques of Integration](Techniques%20of%20Integration.md#can-we-integrate-all-continuous-functions).

## Trigonometric Integrals

### Integrals of Powers of Sine and Cosine

![sine cosine powers](../../../images/math/sine-cosine-powers.png)

### Integrals of Powers of Secant and Tangent

![trig secant tangent](../../../images/math/trig-secant-tangent.png)

!!! tip "Tip"
    For other cases, the guidelines are not as clear-cut. We may need to use **identities**, **integration by parts**, and occasionally a little ingenuity. We will sometimes need to be able to integrate $tan\, x$ by using the formula following,

    $$\int tan\,x\,dx=ln|sec\,x|+C$$

    $$\int sec\,x\,dx=ln|sec\,x+tan\,x|+C$$

### Using Product Identities (积化和差)

## Trigonometric Substitution

![trig substitution](../../../images/math/trig-substitution.png)

本质换元

## Integration of Rational Functions by Partial Fractions  (用部分分式法积分有理函数)

### The Method of Partial Fractions

- **A rational function:**

    $$f(x)=\frac{P(x)}{Q(x)}$$

    where P and Q are polynomials. It’s possible to express f as a sum of simpler fractions provided that ***the degree of P is less than the degree of Q.*** Such a rational function is called proper. Recall that if

    $$P(x)=a_{n}x^{n}+a_{n-1}x^{n-1}+...+a_{1}x+a_{0}$$

    where $a_{n}  \neq 0$, then the degree of P is n and we write $deg(P) = n$.

- If f is **improper**, that is, $deg(P) > deg(Q),$ then we must take the preliminary step of dividing Q into P (by long division) until a remainder $R(x)$ is obtained such that $deg(R)\lt deg(Q)$. The result is

    $$f(x)=\frac{P(x)}{Q(x)}=S(x)+\frac{R(x)}{Q(x)}$$

    where S and R are also polynomials.

#### 1. The denominator $Q(x)$ is a product of **distinct linear factors(不同的线性因子).**

- This means

    $$Q(x)=(a_{1}x+b_{1})(a_{2}x+b_{2})...(a_{i}+b_{i})$$

    where no factor is repeated (and no factor is a constant multiple of another). In this case the partial fraction theorem states that there exist constants $A_{1}, A_{2}, . . . , A_{k}$ such that

    $$\frac{R(x)}{Q(x)}=\frac{A_{1}}{a_{1}x+b_{1}}+\frac{A_{2}}{a_{2}x+b_{2}}+...\frac{A_{i}}{a_{i}x+b_{i}}$$

    ![partial fraction](../../../images/math/partial-fraction.png)

- 待定系数得A, B, C

!!! note "Note"
    If we put $x = 0$ in Equation 4, then the second and third terms on the right side vanish and the equation then becomes $-2A=-1$, or $A=\frac{1}{2}$. Likewise, $x =\frac{1}{2}$ gives $\frac{5B}{4}=\frac{1}{4}$ and $x=-2$ gives $10C=-1$, so $B=\frac{1}{5}$ and $C=-\frac{1}{10}$. (Object that Equation 3 is not valid for $x = 0, \frac{1}{2}, or\,22$, so why should Equation"4 be valid for those values? In fact, Equation 4 is true for all values of x)

#### 2. $Q(x)$ is a product of linear factors, **some of which are repeated.**

$$\frac{A_{1}}{a_{1}x+b_{1}}+\frac{A_{2}}{(a_{1}x+b_{1})^{2}}+...\frac{A_{r}}{(a_{1}x+b_{1})^{r}}$$

***Example:***

$$\frac{x^{3}-x+1}{x^{2}(x-1)^{3}}=\frac{A}{x}+\frac{B}{x^{2}}+\frac{C}{x-1}+\frac{D}{(x-1)^{2}}+\frac{E}{(x-1)^{3}}$$

#### 3. $Q(x)$ contains irreducible quadratic factors, none of which is repeated. (包含不重复的不可约二次因子)

$$\frac{Ax+B}{ax^{2}+bx+c}$$

***Example:***

$$\frac{x}{(x-2)(x^{2}+1)(x^{2}+4)}=\frac{A}{x-2}+\frac{Bx+C}{x^{2}+1}+\frac{Dx+E}{x^{2}+4}$$

!!! tip "Tip"
    Then use

    $$\int\frac{dx}{x^{2}+a^{2}}=\frac{1}{a}tan^{-1}(\frac{x}{a})+C$$

#### 4. $Q(x)$ contains a repeated irreducible quadratic factor.

$$\frac{A_{1}x+B_{1}}{ax^{2}+bx+c}+\frac{A_{2}x+B_{2}}{(ax^{2}+bx+c)^{2}}+...+\frac{A_{r}x+B_{r}}{(ax^{2}+bx+c)^{r}}$$

***Example:***

$$\frac{x^{3}+x^{2}+1}{x(x-1)(x^{2}+x+1)(x^{2}+1)^{3}}=\frac{A}{x}+\frac{B}{x-1}+\frac{Cx+D}{x^{2}+x+1}+\frac{Ex+F}{x^{2}+1}+\frac{Gx+H}{(x^{2}+1)^{2}}+\frac{Ix+J}{(x^{2}+1)^{3}}$$

### Rationalizing Substitutions

- Some non-rational functions can be changed into rational functions by means of appropriate substitutions. In particular, when an integrand contains an expression of the form $\sqrt[n]{g(x)}$, then the substitution $u=\sqrt[n]{g(x)}$ may be effective.

## Strategy for Integration

![integration strategy](../../../images/math/integration-strategy.png)

### Guidelines for Integration

#### 1. **Simplify the Integrand If Possible.**

#### 2. **Look for an Obvious Substitution.**

#### 3. **Classify the Integrand According to Its Form.**

- ***Trigonometric functions.*** If $f(x)$ is a product of powers of sin x and cos x, of tan x and sec x, or of cot x and csc x, then we use the substitutions. (see [1. Techniques of Integration](Techniques%20of%20Integration.md))
- ***Rational functions.*** (see [1. Techniques of Integration](Techniques%20of%20Integration.md))
- ***Integration by parts.*** If $f(x)$ is a product of a power of x (or a polynomial) and a transcendental function (such as a trigonometric, exponential, or logarithmic function), then we try integration by parts.
- ***Radicals.*** Particular kinds of substitutions are recommended when certain radicals appear.

    - If $\sqrt{x^{2}+a^{2}},\sqrt{x^{2}-a^{2}},or\,\sqrt{a^{2}-x^{2}}$ occurs, use a ***trigonometric substitution***.
    - If $\sqrt[n]{ax+b}$ occurs, use the ***rationalizing substitution*** $u=\sqrt[n]{ax+b}$. More generally, this sometimes works for $\sqrt[n]{g(x)}$.

#### 4. **Try again**

If the first three steps have not produced the answer, remember that there are basically only two methods of integration: substitution and parts.

- ***Try substitution.*** Even if no substitution is obvious (Step 2), some inspiration or ingenuity (or even desperation) may suggest an appropriate substitution.
- ***Try parts.*** Although integration by parts is used most of the time on products of the form described in Step 3, it is sometimes effective on *single functions*. It works on $tan^{-1}x, sin^{-1}x, and\; ln \,x$, and these are all *inverse functions.*
- ***Manipulate the integrand.*** Algebraic manipulations (perhaps rationalizing the denominator or using trigonometric identities) may be useful in transforming the integral into an easier form. These manipulations may be more substantial than in Step 1 and may involve some ingenuity. Here is an example:

    $$\int\frac{dx}{1-cos\,x}=\int\frac{dx}{1-cos\,x}·\frac{1+cos\,x}{1+cos\,x}=\int\frac{1+cos\,x}{sin^{2}x}=\int(csc^{2}x+\frac{cos\,x}{sin^{2}x})dx$$

- ***Relate the problem to previous problems.***
- ***Use several methods.*** Sometimes two or three methods are required to evaluate an integral. The evaluation could involve several successive substitutions of different types, or it might combine integration by parts with one or more substitutions.

### Can We Integrate All Continuous Functions?

The answer is NO, at least not in terms of the functions that we are familiar with.

The functions that we have been dealing with in this book are called *elementary functions*. These are the polynomials, rational functions, power functions, exponential functions, logarithmic functions, trigonometric and inverse trigonometric functions, hyperbolic and inverse hyperbolic functions, and all functions that can be obtained from these by the !ve operations of addition, subtraction, multiplication, division, and composition.
