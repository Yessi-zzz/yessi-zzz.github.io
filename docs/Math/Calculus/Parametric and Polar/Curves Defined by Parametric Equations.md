---
date: 2026-06-29
tags:
  - math
  - calculus
---

!!! abstract "Curves Defined by Parametric Equations (参数方程曲线) · Stewart §10.1"
    Instead of $y=f(x)$, describe a curve by a **parameter** $t$:

    $$x=f(t),\qquad y=g(t).$$

    As $t$ increases, the point $(x,y)$ traces the curve with a definite **orientation**. Parametric form can describe curves that are *not* graphs of a function — loops, vertical pieces, self-intersections.

## Definition & orientation

!!! note "Definition"
    A **parametric curve** is the set of points $(x,y)=(f(t),g(t))$ as the **parameter** $t$ ranges over an interval $I$ (often thought of as *time*). The **orientation** is the direction in which the point moves as $t$ **increases**.

## Eliminating the parameter (消参)

- Solve one equation for $t$, or use an identity, to recover a Cartesian equation.
- Example: $x=\cos t,\ y=\sin t,\ 0\le t<2\pi$. Since $x^2+y^2=\cos^2t+\sin^2t=1$, the curve is the **unit circle**, traced **counterclockwise** once.

!!! warning "消参会丢信息"
    Eliminating $t$ keeps the **shape (trace)** but loses the **orientation**, the **speed/timing**, the **parameter interval**, and any **retracing**. 口试概念题常考这一点。

## Examples

- **Ellipse**: $x=a\cos t,\ y=b\sin t\ \Rightarrow\ \dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}=1$.
- **Cycloid**: $x=r(t-\sin t),\ y=r(1-\cos t)$ — the path traced by a point on a circle of radius $r$ rolling along the $x$-axis.
- **Same curve, many parametrizations**: $x=t,y=t^2$ and $x=t^3,y=t^6$ both give $y=x^2$ but at different speeds — *reparametrization*.

## Why parametric

- Natural for **motion / trajectories** (position as a function of time).
- Handles curves with **vertical tangents, loops, or multiple $y$ per $x$**, which $y=f(x)$ cannot.
- Sets up the calculus of the next section, [Calculus with Parametric Curves](Calculus%20with%20Parametric%20Curves.md).
