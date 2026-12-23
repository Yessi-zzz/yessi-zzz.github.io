---
tags:
  - math
  - calculus
  - tools
date: 2026-06-29
---

!!! info "How to use this sheet (使用说明)"

    - Every formula is a **general rule**: replace $x$ with any differentiable $u=g(x)$ and multiply by $u'$ (derivatives) or substitute $u$ (integrals) via the ***Chain Rule*** / ***Substitution***.
    - In all integrals an arbitrary constant $+C$ is implied.
    - For *which* technique to apply to a given integral, see [1. Techniques of Integration](../Integrals/Techniques%20of%20Integration.md#strategy-for-integration).

!!! warning "Common pitfalls (易错点)"

    - $\int\dfrac{1}{x}\,dx=\ln|x|+C$ — **keep the absolute value** (定义域含负数).
    - $\sec^{-1}x$ needs $|x|\geq1$; its derivative carries $|x|$: $\dfrac{1}{|x|\sqrt{x^{2}-1}}$.
    - Watch the signs: $\int\tan x\,dx=\ln|\sec x|+C$, $\int\csc x\,dx=\ln|\csc x-\cot x|+C$.
    - Inverse-trig vs inverse-hyperbolic integrals differ only by the sign in the root: $\sqrt{a^{2}-x^{2}}\to\sin^{-1}$, but $\sqrt{x^{2}+a^{2}}\to\sinh^{-1}$.
    - Don't drop the $\ln a$: $\dfrac{d}{dx}a^{x}=a^{x}\ln a$ and $\int a^{x}\,dx=\dfrac{a^{x}}{\ln a}+C$.

## Differentiation Formulas (求导公式)

### Basic Rules (基本法则)

- Constant (常数): $\frac{d}{dx}(c)=0$
- Constant multiple (数乘): $\frac{d}{dx}\big(c\,f(x)\big)=c\,f'(x)$
- Power Rule (幂法则): $\frac{d}{dx}(x^{n})=n\,x^{n-1}$
- Sum / Difference (和差): $\big(f\pm g\big)'=f'\pm g'$
- Product Rule (乘积): $\big(fg\big)'=f'g+fg'$
- Quotient Rule (商): $\left(\dfrac{f}{g}\right)'=\dfrac{f'g-fg'}{g^{2}}$
- Chain Rule (链式): $\dfrac{d}{dx}f\big(g(x)\big)=f'\big(g(x)\big)\,g'(x)$

### Exponential and Logarithmic (指数与对数)

- $\frac{d}{dx}(e^{x})=e^{x}$
- $\frac{d}{dx}(a^{x})=a^{x}\ln a$
- $\frac{d}{dx}(\ln|x|)=\dfrac{1}{x}$
- $\frac{d}{dx}(\log_{a}x)=\dfrac{1}{x\ln a}$

### Trigonometric (三角函数)

- $\frac{d}{dx}(\sin x)=\cos x$
- $\frac{d}{dx}(\cos x)=-\sin x$
- $\frac{d}{dx}(\tan x)=\sec^{2}x$
- $\frac{d}{dx}(\cot x)=-\csc^{2}x$
- $\frac{d}{dx}(\sec x)=\sec x\tan x$
- $\frac{d}{dx}(\csc x)=-\csc x\cot x$

### Inverse Trigonometric (反三角函数)

- $\frac{d}{dx}(\sin^{-1}x)=\dfrac{1}{\sqrt{1-x^{2}}}\quad(|x|<1)$
- $\frac{d}{dx}(\cos^{-1}x)=-\dfrac{1}{\sqrt{1-x^{2}}}\quad(|x|<1)$
- $\frac{d}{dx}(\tan^{-1}x)=\dfrac{1}{1+x^{2}}$
- $\frac{d}{dx}(\cot^{-1}x)=-\dfrac{1}{1+x^{2}}$
- $\frac{d}{dx}(\sec^{-1}x)=\dfrac{1}{|x|\sqrt{x^{2}-1}}\quad(|x|>1)$
- $\frac{d}{dx}(\csc^{-1}x)=-\dfrac{1}{|x|\sqrt{x^{2}-1}}\quad(|x|>1)$

### Hyperbolic (双曲函数)

- $\frac{d}{dx}(\sinh x)=\cosh x$
- $\frac{d}{dx}(\cosh x)=\sinh x$
- $\frac{d}{dx}(\tanh x)=\operatorname{sech}^{2}x$
- $\frac{d}{dx}(\coth x)=-\operatorname{csch}^{2}x$
- $\frac{d}{dx}(\operatorname{sech}x)=-\operatorname{sech}x\tanh x$
- $\frac{d}{dx}(\operatorname{csch}x)=-\operatorname{csch}x\coth x$

### Inverse Hyperbolic (反双曲函数)

- $\frac{d}{dx}(\sinh^{-1}x)=\dfrac{1}{\sqrt{x^{2}+1}}$
- $\frac{d}{dx}(\cosh^{-1}x)=\dfrac{1}{\sqrt{x^{2}-1}}\quad(x>1)$
- $\frac{d}{dx}(\tanh^{-1}x)=\dfrac{1}{1-x^{2}}\quad(|x|<1)$
- $\frac{d}{dx}(\coth^{-1}x)=\dfrac{1}{1-x^{2}}\quad(|x|>1)$
- $\frac{d}{dx}(\operatorname{sech}^{-1}x)=-\dfrac{1}{x\sqrt{1-x^{2}}}\quad(0<x<1)$
- $\frac{d}{dx}(\operatorname{csch}^{-1}x)=-\dfrac{1}{|x|\sqrt{x^{2}+1}}\quad(x\neq0)$

## Integration Formulas (积分公式)

!!! note "Definition"
    An **antiderivative** of $f$ is a function $F$ with $F'=f$; the **indefinite integral** is $\int f(x)\,dx=F(x)+C$. Every formula below is just a differentiation formula read backwards (constant $a>0$ where it appears).

### Basic Forms (基本形式)

- $\int x^{n}\,dx=\dfrac{x^{n+1}}{n+1}+C\quad(n\neq-1)$
- $\int \dfrac{1}{x}\,dx=\ln|x|+C$
- $\int e^{x}\,dx=e^{x}+C$
- $\int a^{x}\,dx=\dfrac{a^{x}}{\ln a}+C$
- $\int \ln x\,dx=x\ln x-x+C$

### Trigonometric (三角函数)

- $\int \sin x\,dx=-\cos x+C$
- $\int \cos x\,dx=\sin x+C$
- $\int \sec^{2}x\,dx=\tan x+C$
- $\int \csc^{2}x\,dx=-\cot x+C$
- $\int \sec x\tan x\,dx=\sec x+C$
- $\int \csc x\cot x\,dx=-\csc x+C$
- $\int \tan x\,dx=\ln|\sec x|+C$
- $\int \cot x\,dx=\ln|\sin x|+C$
- $\int \sec x\,dx=\ln|\sec x+\tan x|+C$
- $\int \csc x\,dx=\ln|\csc x-\cot x|+C$

### Forms Giving Inverse Trigonometric Functions (结果为反三角函数)

- $\int \dfrac{dx}{\sqrt{a^{2}-x^{2}}}=\sin^{-1}\!\left(\dfrac{x}{a}\right)+C$
- $\int \dfrac{dx}{a^{2}+x^{2}}=\dfrac{1}{a}\tan^{-1}\!\left(\dfrac{x}{a}\right)+C$
- $\int \dfrac{dx}{x\sqrt{x^{2}-a^{2}}}=\dfrac{1}{a}\sec^{-1}\!\left(\dfrac{x}{a}\right)+C\quad(x>a>0)$

### Hyperbolic (双曲函数)

- $\int \sinh x\,dx=\cosh x+C$
- $\int \cosh x\,dx=\sinh x+C$
- $\int \operatorname{sech}^{2}x\,dx=\tanh x+C$
- $\int \operatorname{csch}^{2}x\,dx=-\coth x+C$
- $\int \operatorname{sech}x\tanh x\,dx=-\operatorname{sech}x+C$
- $\int \operatorname{csch}x\coth x\,dx=-\operatorname{csch}x+C$
- $\int \tanh x\,dx=\ln\cosh x+C$
- $\int \coth x\,dx=\ln|\sinh x|+C$

### Forms Giving Inverse Hyperbolic Functions (结果为反双曲函数)

- $\int \dfrac{dx}{\sqrt{x^{2}+a^{2}}}=\sinh^{-1}\!\left(\dfrac{x}{a}\right)+C=\ln\!\big(x+\sqrt{x^{2}+a^{2}}\big)+C$
- $\int \dfrac{dx}{\sqrt{x^{2}-a^{2}}}=\cosh^{-1}\!\left(\dfrac{x}{a}\right)+C=\ln\big|x+\sqrt{x^{2}-a^{2}}\big|+C\quad(x>a>0)$
- $\int \dfrac{dx}{a^{2}-x^{2}}=\dfrac{1}{a}\tanh^{-1}\!\left(\dfrac{x}{a}\right)+C=\dfrac{1}{2a}\ln\left|\dfrac{a+x}{a-x}\right|+C\quad(|x|\neq a)$

!!! tip "Connection (与三角换元的联系)"
    The two families above are exactly why ***Trigonometric Substitution*** works: $\sqrt{a^{2}-x^{2}}\to a\sin\theta$, $\sqrt{a^{2}+x^{2}}\to a\tan\theta$, $\sqrt{x^{2}-a^{2}}\to a\sec\theta$. See [1. Techniques of Integration](../Integrals/Techniques%20of%20Integration.md#trigonometric-substitution).

## Reduction Formulas (递推公式)

- $\int \sin^{n}x\,dx=-\dfrac{1}{n}\sin^{n-1}x\cos x+\dfrac{n-1}{n}\int \sin^{n-2}x\,dx$
- $\int \cos^{n}x\,dx=\dfrac{1}{n}\cos^{n-1}x\sin x+\dfrac{n-1}{n}\int \cos^{n-2}x\,dx$
- $\int \sec^{n}x\,dx=\dfrac{\sec^{n-2}x\tan x}{n-1}+\dfrac{n-2}{n-1}\int \sec^{n-2}x\,dx\quad(n\neq1)$
- $\int \tan^{n}x\,dx=\dfrac{\tan^{n-1}x}{n-1}-\int \tan^{n-2}x\,dx\quad(n\neq1)$
- $\int x^{n}e^{x}\,dx=x^{n}e^{x}-n\int x^{n-1}e^{x}\,dx$
- $\int (\ln x)^{n}\,dx=x(\ln x)^{n}-n\int (\ln x)^{n-1}\,dx$

## Useful Identities (常用恒等式)

### Trigonometric (三角)

- Pythagorean (勾股恒等式): $\sin^{2}x+\cos^{2}x=1$,$\;1+\tan^{2}x=\sec^{2}x$,$\;1+\cot^{2}x=\csc^{2}x$
- Power-reducing (降幂): $\sin^{2}x=\dfrac{1-\cos 2x}{2}$,$\;\cos^{2}x=\dfrac{1+\cos 2x}{2}$
- Double-angle (倍角): $\sin 2x=2\sin x\cos x$,$\;\cos 2x=2\cos^{2}x-1=1-2\sin^{2}x$
- Product-to-sum (积化和差): $\sin A\cos B=\dfrac{1}{2}\big[\sin(A+B)+\sin(A-B)\big]$，等

### Hyperbolic (双曲)

- Definitions (定义): $\sinh x=\dfrac{e^{x}-e^{-x}}{2}$,$\;\cosh x=\dfrac{e^{x}+e^{-x}}{2}$
- Identities (恒等式): $\cosh^{2}x-\sinh^{2}x=1$,$\;1-\tanh^{2}x=\operatorname{sech}^{2}x$,$\;\coth^{2}x-1=\operatorname{csch}^{2}x$
- Double-angle (倍角): $\sinh 2x=2\sinh x\cosh x$,$\;\cosh 2x=\cosh^{2}x+\sinh^{2}x$
