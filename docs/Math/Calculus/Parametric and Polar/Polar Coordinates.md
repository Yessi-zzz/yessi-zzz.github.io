---
date: 2026-06-29
tags:
  - math
  - calculus
---

!!! abstract "Polar Coordinates (极坐标) · Stewart §10.3"
    Locate a point by its distance $r$ from the **pole** (origin) and the angle $\theta$ from the **polar axis** (positive $x$-axis). Curves $r=f(\theta)$ describe circles, cardioids, roses, and spirals that are awkward in $x,y$.

## Definition & conversion (定义与换算)

!!! note "Polar ↔ Cartesian"
    $$x=r\cos\theta,\qquad y=r\sin\theta,$$

    $$r^{2}=x^{2}+y^{2},\qquad \tan\theta=\frac{y}{x}.$$

## Multiple representations (一点多表示)

- Adding full turns: $(r,\theta)=(r,\theta+2\pi k)$.
- **Negative radius**: $(-r,\theta)=(r,\theta+\pi)$ — point in the opposite direction.
- The **pole** is $(0,\theta)$ for **any** $\theta$.

!!! warning "不唯一"
    与直角坐标不同，极坐标表示**不唯一**——解方程/找交点时要考虑所有表示（尤其过极点的情形）。

## Common polar curves (常见曲线)

- **Circle** centered at pole: $r=a$.　**Line through pole**: $\theta=\theta_0$.
- **Circle** through pole: $r=2a\cos\theta$ (center on $x$-axis), $r=2a\sin\theta$ (center on $y$-axis).
- **Cardioid**: $r=1+\cos\theta$ (心形).　**Limaçon**: $r=1+2\cos\theta$ (带内环).
- **Rose**: $r=\cos(n\theta)$ — $n$ petals if $n$ is **odd**, $2n$ petals if $n$ is **even**.
- **Spiral**: $r=\theta$.

## Symmetry tests (对称判定)

!!! tip "三条对称判据"

    - $r=f(\theta)$ unchanged under $\theta\to-\theta$ → symmetric about the **polar axis ($x$-axis)**.
    - unchanged under $\theta\to\pi-\theta$ → symmetric about the **line $\theta=\tfrac{\pi}{2}$ ($y$-axis)**.
    - unchanged under $r\to-r$ (equivalently $\theta\to\theta+\pi$) → symmetric about the **pole (origin)**.

## Tangents to polar curves (切线)

With $x=r\cos\theta,\ y=r\sin\theta$ and $r=f(\theta)$, treat $\theta$ as the parameter:

$$\frac{dy}{dx}=\frac{\dfrac{dr}{d\theta}\sin\theta+r\cos\theta}{\dfrac{dr}{d\theta}\cos\theta-r\sin\theta}.$$

- Tangent **at the pole** ($r=0$): the line is $\theta=\theta_0$ where $f(\theta_0)=0$.

!!! tip "关联"
    极坐标就是参数 $\theta$ 的参数曲线（[§10.2](Calculus%20with%20Parametric%20Curves.md)）；面积与弧长见 [§10.4](Areas%20and%20Lengths%20in%20Polar%20Coordinates.md)。
