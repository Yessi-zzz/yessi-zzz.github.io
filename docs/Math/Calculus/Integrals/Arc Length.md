---
date: 2026-07-16
tags:
  - math
  - calculus
---

!!! abstract "Arc Length (弧长) · Stewart §8.1"
    To measure the length of a curve, approximate it by a **polygonal path** of chords, sum the chord lengths, and take the limit. Each tiny chord is the hypotenuse of a right triangle with legs $dx,dy$, giving $ds=\sqrt{dx^{2}+dy^{2}}$ and

    $$L=\int ds.$$

## The formula (公式)

!!! note "Arc length"
    If $y=f(x)$ has a continuous derivative on $[a,b]$,

    $$L=\int_{a}^{b}\sqrt{1+\Big(\frac{dy}{dx}\Big)^{2}}\,dx.$$

     If instead $x=g(y)$ on $[c,d]$,

    $$L=\int_{c}^{d}\sqrt{1+\Big(\frac{dx}{dy}\Big)^{2}}\,dy.$$

- **Where it comes from**: a chord over $[x_i,x_{i+1}]$ has length $\sqrt{\Delta x^{2}+\Delta y^{2}}=\sqrt{1+(\Delta y/\Delta x)^{2}}\,\Delta x$. By the MVT $\Delta y/\Delta x=f'(x_i^{*})$; summing and letting the mesh $\to0$ gives the integral.

## The arc length element (弧长微元)

$$ds=\sqrt{1+\Big(\frac{dy}{dx}\Big)^{2}}\,dx=\sqrt{1+\Big(\frac{dx}{dy}\Big)^{2}}\,dy,\qquad (ds)^{2}=(dx)^{2}+(dy)^{2}.$$

- The **arc length function** $\displaystyle s(x)=\int_{a}^{x}\sqrt{1+[f'(u)]^{2}}\,du$ satisfies $\dfrac{ds}{dx}=\sqrt{1+(dy/dx)^{2}}$.
- 这个 $ds$ 正是旋转曲面 [Area of a Surface of Revolution](Area%20of%20a%20Surface%20of%20Revolution.md) 里用的"斜宽"。

## Example — $y=\tfrac13(x^{2}+2)^{3/2}$

$$\frac{dy}{dx}=x\sqrt{x^{2}+2}\ \Rightarrow\ 1+\Big(\frac{dy}{dx}\Big)^{2}=1+x^{2}(x^{2}+2)=(x^{2}+1)^{2}.$$

$$L=\int_{0}^{1}\sqrt{(x^{2}+1)^{2}}\,dx=\int_{0}^{1}(x^{2}+1)\,dx=\frac13+1=\frac{4}{3}.$$

- 典型套路：教材题都被设计成 $1+(y')^{2}$ 恰好是**完全平方**，根号才能去掉。

## Strategy & Tips (技巧)

!!! tip "要点"

    - $ds$ 来自**勾股** $(ds)^2=(dx)^2+(dy)^2$；提出 $dx$ 即得 $\sqrt{1+(y')^2}$。
    - **选变量**：$y=f(x)$ 与 $x=g(y)$ 两种都可，挑让 $1+(\text{导数})^2$ 好积的那个。
    - 多数弧长积分**没有初等原函数**（如 $y=x^2$ 给 $\sqrt{1+4x^2}$，要三角换元甚至只能数值积分，见 [Techniques of Integration](Techniques%20of%20Integration.md)）。
    - 参数式弧长 $\int\sqrt{(dx/dt)^2+(dy/dt)^2}\,dt$（[§10.2](../Parametric%20and%20Polar/Calculus%20with%20Parametric%20Curves.md)）；极坐标 $\int\sqrt{r^2+(r')^2}\,d\theta$（[§10.4](../Parametric%20and%20Polar/Areas%20and%20Lengths%20in%20Polar%20Coordinates.md)）。
