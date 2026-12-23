---
date: 2026-06-29
tags:
  - math
  - calculus
---

!!! abstract "Area of a Surface of Revolution (旋转曲面的面积) · Stewart §8.2"
    Rotating a curve about an axis sweeps out a **surface of revolution**. Cut it into thin **bands**, each approximately the lateral surface of a **frustum of a cone**, of area $\approx(\text{circumference})\times(\text{slant width})=2\pi(\text{radius})\,ds$. Summing the bands and taking the limit gives

    $$\boxed{\,S=\int 2\pi\,(\text{radius})\,ds\,}.$$

## The band idea (为什么是这条公式)

- The lateral area of a **frustum** with radii $r_1,r_2$ and slant height $\ell$ is

    $$A=\pi(r_1+r_2)\ell=2\pi\cdot\frac{r_1+r_2}{2}\cdot\ell.$$

- For a thin band $r_1\approx r_2\approx r$ (the **radius** = distance from the curve to the axis) and $\ell\approx ds$ (the **slant width** = arc-length element), so one band contributes $2\pi r\,ds$.
- ***Radius = distance to the axis; $ds$ = slant, not $dx$.*** 这两点决定整条公式。

## The formula (四种写法，同一个式子)

!!! note "Definition / Formula"
    $$S=\int 2\pi\,(\text{radius})\,ds,\qquad \text{radius}=\text{distance from the curve to the axis.}$$

    - About the **$x$-axis** (need $y\ge0$), radius $=y$:

        $$S=\int_a^b 2\pi y\,\sqrt{1+\Big(\tfrac{dy}{dx}\Big)^2}\,dx.$$

    - About the **$y$-axis** (need $x\ge0$), radius $=x$:

        $$S=\int_c^d 2\pi x\,\sqrt{1+\Big(\tfrac{dx}{dy}\Big)^2}\,dy.$$

    - **Parametric** $x=x(t),\,y=y(t)$: use $ds=\sqrt{\big(\tfrac{dx}{dt}\big)^2+\big(\tfrac{dy}{dt}\big)^2}\,dt$ and the appropriate radius.

### $ds$ forms（弧长微元，来自 [§8.1](Arc%20Length.md)）

- $y=f(x)$: $ds=\sqrt{1+(dy/dx)^2}\,dx$
- $x=g(y)$: $ds=\sqrt{1+(dx/dy)^2}\,dy$
- parametric: $ds=\sqrt{(dx/dt)^2+(dy/dt)^2}\,dt$

!!! tip "选哪个变量"
    半径用离**旋转轴**最近的坐标（绕 $x$ 轴 → 半径 $=y$；绕 $y$ 轴 → 半径 $=x$）。变量 $x$ 还是 $y$ 则挑让 $\sqrt{1+(\cdot)^2}$ 和积分更好算的那个。

## Example — 球面面积 $4\pi r^2$

Rotate the semicircle $y=\sqrt{r^2-x^2}$, $-r\le x\le r$, about the $x$-axis.

$$\frac{dy}{dx}=\frac{-x}{\sqrt{r^2-x^2}},\qquad 1+\Big(\frac{dy}{dx}\Big)^2=\frac{r^2}{r^2-x^2},\qquad ds=\frac{r}{\sqrt{r^2-x^2}}\,dx.$$

$$S=\int_{-r}^{r}2\pi y\,ds=\int_{-r}^{r}2\pi\sqrt{r^2-x^2}\cdot\frac{r}{\sqrt{r^2-x^2}}\,dx=\int_{-r}^{r}2\pi r\,dx=2\pi r\,(2r)=4\pi r^{2}.\qquad\blacksquare$$

- 注意 $\sqrt{r^2-x^2}$ 恰好约掉，被积函数变常数——这正是绕 $x$ 轴时 $2\pi y\cdot ds$ 的巧合。

## Strategy & Tips (技巧总结)

!!! tip "解题流程"

    1. **画图定轴** — 绕哪条轴？由此定 **radius**（到轴的距离，$y$ 或 $x$）。
    2. **写 $ds$** — 按 $y=f(x)$ / $x=g(y)$ / 参数式选对应弧长微元（含 $\sqrt{1+(\cdot)^2}$）。
    3. **组装** $S=\int 2\pi(\text{radius})\,ds$，定好上下限。
    4. **化简再积** — 常出现根号约分（如球面例）；否则可能要三角换元 / 分部，见 [Techniques of Integration](Techniques%20of%20Integration.md)。

!!! warning "易错点"

    - **别把 $ds$ 写成 $dx$**：漏掉 $\sqrt{1+(y')^2}$ 就错了（这是与旋转**体积** disk/shell 用 $dx$ 的最大区别——面积用**斜边** $ds$）。
    - 半径必须**非负**：绕 $x$ 轴要 $y\ge0$，绕 $y$ 轴要 $x\ge0$；否则分段或取绝对值。
    - 半径认错轴：绕 $x$ 轴用 $y$、绕 $y$ 轴用 $x$，别搞反。

!!! tip "Pappus 定理（对称曲线的捷径）"
    若长度为 $L$ 的曲线绕一条**不与它相交**的轴旋转，则曲面面积

    $$S=2\pi\bar{d}\,L,$$

    其中 $\bar d$ 是曲线**形心 (centroid)** 到轴的距离。对已知形心/对称的曲线可直接秒算。

## Relation (关联)

- **弧长 §8.1**：$ds$ 是同一个微元；旋转曲面 $=$ 弧长按 $2\pi\cdot$半径 加权。
- **旋转体积**：体积用 $dx$（圆盘）或壳法，曲面用 $ds$（斜边）——记号一字之差，结果天壤之别。
- **矩与形心 §8.3**：Pappus 定理里的形心与 §8.3 的质心计算同源。
