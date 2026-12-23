---
date: 2026-06-29
tags:
  - math
  - calculus
---

!!! abstract "Calculus with Parametric Curves (参数曲线的微积分) · Stewart §10.2"
    Do calculus — **tangents, area, arc length, surface area** — directly in terms of the parameter $t$, using the chain rule. Everything reduces to derivatives $\dfrac{dx}{dt},\dfrac{dy}{dt}$ and integrals in $t$.

## Tangents (切线)

!!! note "Slope of a parametric curve"
    $$\frac{dy}{dx}=\frac{dy/dt}{dx/dt},\qquad \frac{dx}{dt}\neq0.$$

- **Horizontal tangent**: $\dfrac{dy}{dt}=0$ and $\dfrac{dx}{dt}\neq0$.
- **Vertical tangent**: $\dfrac{dx}{dt}=0$ and $\dfrac{dy}{dt}\neq0$.
- If both are $0$, inspect further (possible cusp).

## Second derivative (凹凸)

$$\frac{d^{2}y}{dx^{2}}=\frac{\dfrac{d}{dt}\!\left(\dfrac{dy}{dx}\right)}{\dfrac{dx}{dt}}.$$

!!! warning "分母是 $dx/dt$"
    二阶导 **不是** 对 $t$ 再求一次导，而是把 $\dfrac{dy}{dx}$ 对 $t$ 求导后**再除以** $\dfrac{dx}{dt}$。

## Area under a parametric curve (面积)

$$A=\int y\,dx=\int_{\alpha}^{\beta} g(t)\,f'(t)\,dt,$$

where $t$ runs from $\alpha$ to $\beta$ as $x$ goes across the region (mind the orientation / sign).

## Arc length (弧长)

!!! note "Arc length"
    $$L=\int_{\alpha}^{\beta}\sqrt{\Big(\frac{dx}{dt}\Big)^{2}+\Big(\frac{dy}{dt}\Big)^{2}}\,dt,$$

    provided the curve is traversed **exactly once** on $[\alpha,\beta]$.

!!! warning "只算走一次"
    若参数区间让曲线**重复经过**，积分会把长度重复计入。例：$x=\sin 2t,\,y=\cos 2t,\,0\le t\le2\pi$ 把单位圆走了**两圈**，得 $4\pi=2\times2\pi$。

## Surface of revolution (旋转曲面)

$$S=\int 2\pi(\text{radius})\,ds,\qquad ds=\sqrt{\Big(\frac{dx}{dt}\Big)^{2}+\Big(\frac{dy}{dt}\Big)^{2}}\,dt.$$

半径 = 到旋转轴的距离（绕 $x$ 轴用 $y$，绕 $y$ 轴用 $x$）。详见 [Area of a Surface of Revolution](../Integrals/Area%20of%20a%20Surface%20of%20Revolution.md)（§8.2）。

## Example — tangent to the cycloid

For $x=r(t-\sin t),\ y=r(1-\cos t)$: $\dfrac{dx}{dt}=r(1-\cos t)$, $\dfrac{dy}{dt}=r\sin t$, so

$$\frac{dy}{dx}=\frac{\sin t}{1-\cos t}.$$

Horizontal tangents where $\sin t=0$ with $1-\cos t\neq0$ (i.e. $t=(2k+1)\pi$, the tops of the arches); cusps where $t=2k\pi$ (both derivatives $0$).

!!! tip "关联"
    切线公式承接 [§10.1](Curves%20Defined%20by%20Parametric%20Equations.md)；极坐标 [§10.3](Polar%20Coordinates.md) 只是取 $x=r\cos\theta,\,y=r\sin\theta$ 的特例。
