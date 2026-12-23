---
date: 2026-06-29
tags:
  - math
  - calculus
---

!!! abstract "Areas and Lengths in Polar Coordinates (极坐标下的面积与弧长) · Stewart §10.4"
    The Cartesian formulas do **not** carry over directly. In polar the natural "slice" is a thin **circular sector**, which changes the area formula; arc length comes from parametrizing by $\theta$.

## Area of a polar region (面积)

!!! note "Area swept by $r=f(\theta)$"
    The region bounded by $r=f(\theta)$ and the rays $\theta=a,\ \theta=b$ has area

    $$A=\int_{a}^{b}\frac12\,[f(\theta)]^{2}\,d\theta=\int_{a}^{b}\frac12\,r^{2}\,d\theta.$$

- 来源：一片薄扇形的面积是 $\frac12 r^{2}\,\Delta\theta$（**扇形**而非矩形）——这就是 $\frac12$ 和 $r^{2}$ 的由来。

## Area between two polar curves (两曲线之间)

$$A=\int_{a}^{b}\frac12\Big(r_{\text{outer}}^{2}-r_{\text{inner}}^{2}\Big)\,d\theta.$$

!!! warning "先找交点定限"
    积分限 $a,b$ 要由**曲线交点**（令 $r_1=r_2$，并检查过极点的情形）确定；对花瓣/内环要看清哪段是外、哪段是内。

## Arc length in polar (弧长)

!!! note "Polar arc length"
    For $r=f(\theta)$, $a\le\theta\le b$,

    $$L=\int_{a}^{b}\sqrt{\,r^{2}+\Big(\frac{dr}{d\theta}\Big)^{2}}\,\;d\theta.$$

- 推导：把 $x=r\cos\theta,\ y=r\sin\theta$ 当作以 $\theta$ 为参数的曲线，代入 $\sqrt{(dx/d\theta)^2+(dy/d\theta)^2}$ 化简即得 $r^{2}+(r')^{2}$。见 [§10.2](Calculus%20with%20Parametric%20Curves.md) 的弧长公式。

## Example — area of one petal of $r=\cos 2\theta$

One petal is swept as $\theta$ goes from $-\tfrac{\pi}{4}$ to $\tfrac{\pi}{4}$ (where $r\ge0$):

$$A=\int_{-\pi/4}^{\pi/4}\frac12\cos^{2}2\theta\,d\theta=\frac12\int_{-\pi/4}^{\pi/4}\frac{1+\cos4\theta}{2}\,d\theta=\frac{\pi}{8}.$$

## Strategy & Tips (技巧)

!!! tip "要点"

    - 面积一定带 $\frac12$，被积是 $r^{2}$（别按直角坐标习惯写成 $\int r\,d\theta$）。
    - 弧长里 $r^{2}+(r')^{2}$ 整个在**根号内**。
    - **先画图 + 找交点/过极点的 $\theta$** 再定积分限，尤其是花瓣、内外环、对称图形（可用 [§10.3](Polar%20Coordinates.md) 的对称性减半计算再乘倍）。
