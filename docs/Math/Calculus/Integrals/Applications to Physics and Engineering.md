---
date: 2026-07-16
tags:
  - math
  - calculus
---

!!! abstract "Applications to Physics and Engineering (物理与工程应用) · Stewart §8.3"
    Two integral applications: **hydrostatic pressure & force** on a submerged surface, and **moments & centers of mass** of a plate. Both work by slicing into thin strips, writing the physical quantity for one strip, and integrating.

## Part A — Hydrostatic Pressure & Force (静水压强与压力)

!!! note "Pressure at depth"
    At depth $d$ in a fluid of (weight) density $\delta=\rho g$, the pressure is

    $$P=\rho g\,d=\delta d,$$

    and by **Pascal's principle** it acts **equally in all directions** at that depth.

- **Force on a submerged vertical plate**: slice into horizontal strips at depth $x$ with width $w(x)$ and thickness $dx$. The strip is at (essentially) constant depth, so

    $$dF=P\cdot(\text{area})=\rho g\,x\,w(x)\,dx,\qquad F=\int_{a}^{b}\rho g\,x\,w(x)\,dx.$$

- 关键：**水平切条**，让整条处于同一深度，压强才近似为常数。

## Part B — Moments & Centers of Mass (矩与质心)

!!! note "Point masses"
    On a line, the **moment about the origin** is $M=\sum m_i x_i$ and the **center of mass** is $\bar{x}=\dfrac{M}{m}=\dfrac{\sum m_i x_i}{\sum m_i}$.<br>
    In the plane:

    $$M_y=\sum m_i x_i,\qquad M_x=\sum m_i y_i,\qquad (\bar x,\bar y)=\Big(\frac{M_y}{m},\frac{M_x}{m}\Big).$$

!!! tip "力矩用"到轴的距离""
    **Moment about the $y$-axis uses the $x$-coordinate** (the perpendicular distance to that axis), and $M_x$ uses $y$. 这是最常见的混淆点。

#### Centroid of a lamina (匀质薄片的形心)

For the region under $y=f(x)\ge0$ on $[a,b]$ with constant density $\rho$, let $A=\displaystyle\int_a^b f(x)\,dx$:

$$m=\rho A,\qquad M_y=\rho\int_a^b x\,f(x)\,dx,\qquad M_x=\rho\int_a^b \tfrac12[f(x)]^{2}\,dx.$$

$$\boxed{\ \bar x=\frac1A\int_a^b x\,f(x)\,dx,\qquad \bar y=\frac1A\int_a^b \tfrac12[f(x)]^{2}\,dx\ }$$

- The **$\tfrac12$ in $M_x$**: each vertical strip's own center of mass sits at **half its height**, $y=\tfrac{f(x)}{2}$.
- **Density $\rho$ cancels** → the centroid is a purely **geometric** quantity.
- Between two curves $f\ge g$: $\ \bar x=\dfrac1A\displaystyle\int_a^b x[f-g]\,dx,\ \ \bar y=\dfrac1A\displaystyle\int_a^b\tfrac12[f^{2}-g^{2}]\,dx$.

!!! tip "对称性原理"
    The centroid lies on **any axis of symmetry** — use it to read off one coordinate for free.

#### Theorem of Pappus (帕普斯定理)

!!! success "旋转体积"
    If a plane region of area $A$ is rotated about a line that does not cross it, the solid's **volume** is

    $$V=2\pi\bar{d}\,A,$$

    where $\bar d$ is the distance from the region's **centroid** to the axis. （对应的曲面版见 [§8.2](Area%20of%20a%20Surface%20of%20Revolution.md)。）

## Strategy & Tips (技巧)

!!! tip "要点"

    - 切条方向要让"物理量在一条上近似为常数"：静水压力用**水平条**（同深度）。
    - 力矩用**到该轴的垂直距离**（$M_y\!\to x$，$M_x\!\to y$），别搞反。
    - $M_x$ 里的 $\tfrac12$ 来自竖条质心在半高。
    - 求形心时密度必约掉——**形心只与形状有关**；有对称轴就直接定一个坐标。
    - Pappus 把"旋转体积/表面积"与"形心"打通，是很多题的秒杀捷径。
