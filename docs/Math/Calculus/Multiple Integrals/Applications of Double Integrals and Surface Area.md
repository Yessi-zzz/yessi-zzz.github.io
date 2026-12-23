---
date: 2026-09-09
tags:
  - math
  - calculus
---

!!! abstract "⚖️ Applications of Double Integrals and Surface Area · Stewart §15.4–15.5"
    A thin plate (**lamina**) with variable **density** $\rho(x,y)$ has mass $m=\iint_D\rho\,dA$; its **moments** $M_x=\iint_D y\rho\,dA$ and $M_y=\iint_D x\rho\,dA$ locate the **center of mass** $(\bar x,\bar y)=(M_y/m,\;M_x/m)$, and the **moments of inertia** $I_x,I_y,I_0$ measure resistance to rotation. §15.5 then derives the **surface area** formula $A(S)=\iint_D\sqrt{1+f_x^2+f_y^2}\,dA$ from a tangent-plane parallelogram argument — the two-variable analogue of arc length.

    - 中文：本篇是二重积分的两大应用：**物理**（质量、矩、质心、转动惯量——一切都从"切小块 $\to$ 点质量 $\to$ 求和取极限"来）与**几何**（曲面面积——用切平面小平行四边形逼近，公式与单变量弧长 $\int\sqrt{1+(f')^2}\,dx$ 完全平行）。

## 1. Density and Mass (§15.4)

### 1.1 Mass of a lamina

Consider a **lamina (薄板)** occupying a region $D$ with **density (面密度)** $\rho(x,y)$ (mass per unit area), assumed continuous.

!!! note "📌 Definition — mass"
    Partition $D$ into small pieces $R_{ij}$; each piece is approximately a **point mass** $\rho(x_{ij}^*,y_{ij}^*)\,\Delta A$. Summing and refining,

    $$m=\lim_{m,n\to\infty}\sum_i\sum_j\rho(x_{ij}^*,y_{ij}^*)\,\Delta A=\iint_D\rho(x,y)\,dA.$$

    - 中文：**质量 $=$ 密度的二重积分**。套路是本章所有物理量的模板：***小块 $\approx$ 点质量 → 黎曼和 → 二重积分***。

- Same formula with other densities: **charge** $Q=\iint_D\sigma(x,y)\,dA$（电荷密度 $\sigma$）——被积函数换成什么密度，积出来就是什么总量。
- 常见密度语言：*"density proportional to the distance from the $x$-axis"* $\Rightarrow\rho=k|y|$；*"…from the origin"* $\Rightarrow\rho=k\sqrt{x^2+y^2}$（常配极坐标）。

!!! example "✏️ Mass with radial density"
    Disk $x^2+y^2\le a^2$, density proportional to distance from the origin, $\rho=k\sqrt{x^2+y^2}$:

    $$m=\iint_D k\sqrt{x^2+y^2}\,dA=\int_0^{2\pi}\!\!\int_0^a k\,r\cdot r\,dr\,d\theta=2\pi k\,\frac{a^3}{3}.$$

    - 中文：密度含 $\sqrt{x^2+y^2}$ → 必换极坐标（$\sqrt{x^2+y^2}=r$，再乘 Jacobian 的 $r$）。本章物理量计算一半的功夫在**选对坐标系**，见 [§15.3](Double%20Integrals.md)。

### 1.2 Moments and center of mass

For a **point mass** $m$ at $(x,y)$, its moment about the $x$-axis is $my$ and about the $y$-axis is $mx$ — the moment about an axis weights the mass by the **distance to that axis**（杠杆原理：力臂 $\times$ 质量）.

**Derivation from the point-mass limit.** Partition $D$ into pieces $R_{ij}$; each piece acts like a point mass $\rho(x_{ij}^*,y_{ij}^*)\Delta A$ located at its sample point, so its moment about the $x$-axis is approximately $y_{ij}^*\cdot\rho(x_{ij}^*,y_{ij}^*)\Delta A$. Summing over all pieces and refining the partition,

$$M_x=\lim_{m,n\to\infty}\sum_i\sum_j y_{ij}^*\,\rho(x_{ij}^*,y_{ij}^*)\,\Delta A=\iint_D y\,\rho(x,y)\,dA,$$

and symmetrically for $M_y$ with weight $x$. 每个物理量都是同一句话：***离散点质量公式 → 黎曼和 → 积分***。

!!! note "📌 Definition — moments of a lamina"
    $$M_x=\iint_D y\,\rho(x,y)\,dA\qquad\qquad M_y=\iint_D x\,\rho(x,y)\,dA$$

    $M_x$ is the **moment about the $x$-axis (对 $x$ 轴的矩)**, $M_y$ the moment about the $y$-axis.

    - 中文：***下标是"绕哪根轴"，权重是"到那根轴的距离"***：绕 $x$ 轴的力臂是 $y$，所以 $M_x$ 里乘的是 $y$——这正是最容易记反的地方。

**Derivation of the center of mass.** The **center of mass (质心)** $(\bar x,\bar y)$ is the point where a single point mass $m$ would have the *same moments* as the lamina: $m\bar x=M_y$ and $m\bar y=M_x$（一个点质量 $m$ 放在 $(\bar x,\bar y)$，它绕 $y$ 轴的矩是 $m\bar x$，令其等于薄板的 $M_y$）. Solving:

!!! tip "🔑 Center of mass"
    $$\bar x=\frac{M_y}{m}=\frac{\iint_D x\,\rho\,dA}{\iint_D\rho\,dA}\qquad\qquad \bar y=\frac{M_x}{m}=\frac{\iint_D y\,\rho\,dA}{\iint_D\rho\,dA}$$

    - 中文：**$\bar x$ 配 $M_y$，$\bar y$ 配 $M_x$——交叉配对**。直觉：$\bar x$ 是横坐标的**密度加权平均值**，分子里自然乘 $x$，而"乘 $x$"的那个矩恰好叫 $M_y$。物理上薄板可在 $(\bar x,\bar y)$ 处**水平平衡**（支点）。

- **Symmetry principle (对称原理)**：若区域与密度都关于某直线对称，则质心落在该直线上（可省一半计算）。$\rho\equiv$ 常数时质心只依赖形状，称为**形心 (centroid)**，此时 $\bar x=\frac1{A(D)}\iint_D x\,dA$。

##### Common centroids（常密度速查，可自行用公式验证）

| Region | Centroid |
|---|---|
| Triangle with vertices $A,B,C$ | $\dfrac{A+B+C}{3}$（三条中线交点） |
| Semicircular region of radius $a$（直径在 $x$ 轴上） | $\bigl(0,\ \dfrac{4a}{3\pi}\bigr)$ |
| Quarter disk of radius $a$（第一象限） | $\bigl(\dfrac{4a}{3\pi},\ \dfrac{4a}{3\pi}\bigr)$ |

- 中文：这些结果既是练习答案的**校验器**，也常在综合题里当已知量直接引用；注意半圆形心 $\dfrac{4a}{3\pi}\approx0.42a$，**低于**半径中点——质量更多堆在宽的底部。

!!! example "✏️ Worked example — center of mass（Stewart §15.4 例 2）"
    Triangular lamina with vertices $(0,0),(1,0),(0,2)$ and density $\rho(x,y)=1+3x+y$. The hypotenuse is $y=2-2x$, so $D$ is Type I: $0\le x\le1,\ 0\le y\le2-2x$.

    $$m=\int_0^1\!\!\int_0^{2-2x}(1+3x+y)\,dy\,dx=\int_0^1\bigl(4-4x^2\bigr)dx=\frac{8}{3}$$

    $$M_y=\iint_D x\,\rho\,dA=\int_0^1 x\bigl(4-4x^2\bigr)dx=1,\qquad M_x=\iint_D y\,\rho\,dA=\int_0^1\!\!\int_0^{2-2x}\bigl(y+3xy+y^2\bigr)dy\,dx=\frac{11}{6}.$$

    $$\bar x=\frac{M_y}{m}=\frac{1}{8/3}=\frac{3}{8},\qquad \bar y=\frac{M_x}{m}=\frac{11/6}{8/3}=\frac{11}{16}.$$

    - 中文：检验合理性——质心 $(3/8,\,11/16)$ 落在三角形**内部**，且因为密度随 $x,y$ 增大，质心比形心 $(1/3,\,2/3)$ 略偏向密度大的方向。***算完必做 sanity check：质心必须落在区域凸包内。***

### 1.3 Moments of inertia (转动惯量)

!!! note "📌 Definition — second moments"
    $$I_x=\iint_D y^2\,\rho\,dA\qquad I_y=\iint_D x^2\,\rho\,dA\qquad I_0=\iint_D(x^2+y^2)\,\rho\,dA=I_x+I_y$$

    $I_x,I_y$ are the **moments of inertia** about the $x$- and $y$-axes; $I_0$ is the **polar moment of inertia (极转动惯量)** about the origin.

    - 中文：把矩里的距离换成**距离的平方**（故又称 second moments 二阶矩）。

- **Physical meaning**: $I$ plays the role of **mass in rotational motion** — kinetic energy of a wheel is $\frac12 I\omega^2$（对比平动 $\frac12 mv^2$）：$I$ 越大，越难使其**开始或停止转动**。$I_0$ 对应绕过原点的竖直轴旋转。
- $I_0=I_x+I_y$ 因为 $x^2+y^2$ 恰是到原点（$z$ 轴）距离的平方——被积函数直接相加。

!!! example "✏️ Uniform disk（Stewart §15.4 例 4 型）"
    Disk $x^2+y^2\le a^2$ with constant density $\rho$: by polar coordinates,

    $$I_0=\iint_D(x^2+y^2)\,\rho\,dA=\rho\int_0^{2\pi}\!\!\int_0^a r^2\cdot r\,dr\,d\theta=2\pi\rho\,\frac{a^4}{4}=\frac{\pi\rho a^4}{2}=\frac12 m a^2\quad(m=\rho\pi a^2).$$

    - 中文：$I_0=\frac12ma^2$ 说明转动惯量**不只看总质量，还看质量离轴多远**——同样的 $m$，半径翻倍则 $I_0$ 翻四倍。这就是飞轮 (flywheel) 做得又大又沿边缘配重的原因。
    - **Radius of gyration (回转半径)** $\bar{\bar y}$: defined by $m\bar{\bar y}^2=I_x$，即把整块质量集中到距轴 $\bar{\bar y}$ 处而转动惯量不变（与质心"集中一点保矩"完全平行）。

- §15.4 还把同一套黎曼和思想用于**概率**（联合密度 $\iint f(x,y)\,dA=1$、期望值），课程不作要求，供延伸阅读。

## 2. Surface Area (§15.5)

Let $S$ be the surface $z=f(x,y)$, $(x,y)\in D$, where $f$ has **continuous partial derivatives**. We approximate $S$ by tangent-plane patches, exactly as arc length approximates a curve by tangent segments.

!!! note "📌 Definition — surface area"
    $$A(S)=\lim_{m,n\to\infty}\sum_{i=1}^m\sum_{j=1}^n \Delta T_{ij}$$

    where $\Delta T_{ij}$ is the area of the piece of the **tangent plane** at $P_{ij}$ that lies above the subrectangle $R_{ij}$（用切平面小片的总面积逼近曲面面积，再取极限）.

    - 中文：注意逼近用的是**切平面片**而不是割线片——与弧长用切线段逼近同理；公式只适用于能写成 ***$z=f(x,y)$ 图像***的曲面（更一般的参数曲面见第 16 章）。

### 2.1 The tangent-plane parallelogram derivation

Partition $D$ into subrectangles $R_{ij}$ with corner $(x_i,y_j)$, and let $P_{ij}=(x_i,y_j,f(x_i,y_j))$ be the point of $S$ above it. The piece of the **tangent plane** at $P_{ij}$ lying over $R_{ij}$ is a **parallelogram (平行四边形小片)** with sides

$$\mathbf a=\Delta x\,\mathbf i+f_x(x_i,y_j)\,\Delta x\,\mathbf k\qquad\qquad \mathbf b=\Delta y\,\mathbf j+f_y(x_i,y_j)\,\Delta y\,\mathbf k$$

（沿 $x$ 方向走 $\Delta x$，切平面升高 $f_x\Delta x$；沿 $y$ 方向同理）. Its area is $|\mathbf a\times\mathbf b|$:

$$\mathbf a\times\mathbf b=\begin{vmatrix}\mathbf i&\mathbf j&\mathbf k\\ \Delta x&0&f_x\,\Delta x\\ 0&\Delta y&f_y\,\Delta y\end{vmatrix}=\bigl(-f_x\,\mathbf i-f_y\,\mathbf j+\mathbf k\bigr)\,\Delta x\,\Delta y,$$

$$|\mathbf a\times\mathbf b|=\sqrt{f_x^2+f_y^2+1}\;\Delta A.$$

Summing over all patches and taking the limit gives the definition/formula:

!!! tip "🔑 Surface area formula"
    $$A(S)=\iint_D\sqrt{1+\bigl[f_x(x,y)\bigr]^2+\bigl[f_y(x,y)\bigr]^2}\;dA$$

    - 中文：**曲面越"陡"（偏导越大），同一块底面积上方的曲面片越大**，放大因子正是 $\sqrt{1+f_x^2+f_y^2}$；水平面（$f_x=f_y=0$）时因子 $=1$，面积不放大。$\blacksquare$

### 2.2 Analogy with arc length

Compare with the single-variable **arc length formula** from [4. Arc Length](../Integrals/Arc%20Length.md):

$$L=\int_a^b\sqrt{1+\bigl[f'(x)\bigr]^2}\,dx\qquad\longleftrightarrow\qquad A(S)=\iint_D\sqrt{1+f_x^2+f_y^2}\,dA.$$

- 一维：切线小段长 $\sqrt{1+(f')^2}\,\Delta x$ 逼近曲线；二维：切平面小平行四边形面积 $\sqrt{1+f_x^2+f_y^2}\,\Delta A$ 逼近曲面。***每多一个自变量，根号下多一项偏导平方***。
- *Example*（Stewart §15.5 例 2 型）：$z=x^2+y^2$ 在 $x^2+y^2\le 9$ 上方的面积：$f_x=2x,\ f_y=2y$，

$$A(S)=\iint_D\sqrt{1+4x^2+4y^2}\,dA=\int_0^{2\pi}\!\!\int_0^3\sqrt{1+4r^2}\;r\,dr\,d\theta=\frac{\pi}{6}\bigl(37\sqrt{37}-1\bigr).$$

被积函数含 $x^2+y^2$ → 换极坐标（见 [§15.3](Double%20Integrals.md)），且多出的 $r$ 恰好配成可积形式——两节知识在此汇合。

!!! example "✏️ Hemisphere check"
    Upper hemisphere $z=f(x,y)=\sqrt{a^2-x^2-y^2}$ over $D:\ x^2+y^2\le a^2$: $f_x=\dfrac{-x}{\sqrt{a^2-x^2-y^2}},\ f_y=\dfrac{-y}{\sqrt{a^2-x^2-y^2}}$, so $\sqrt{1+f_x^2+f_y^2}=\dfrac{a}{\sqrt{a^2-x^2-y^2}}$ and

    $$A(S)=\int_0^{2\pi}\!\!\int_0^a\frac{a}{\sqrt{a^2-r^2}}\;r\,dr\,d\theta=2\pi a\Bigl[-\sqrt{a^2-r^2}\Bigr]_0^a=2\pi a^2.$$

    全球面 $4\pi a^2$ ✓——与几何公式吻合。

    - 中文：边界 $r=a$ 处被积函数发散（半球面在赤道处**竖直**，$f_x,f_y\to\infty$），严格说这是**反常积分**，但收敛且给出正确值。

!!! tip "💡 先算偏导、再看坐标系"
    求曲面面积的固定流程：① 写出 $f_x,f_y$；② 化简 $\sqrt{1+f_x^2+f_y^2}$；③ 看根号内与区域 $D$ 是否有圆对称——多数教材题都设计成**必须换极坐标**才积得出。

### 2.3 Sanity checks

- **Flat plane check**：$z=c$（水平面）时 $f_x=f_y=0$，$A(S)=\iint_D 1\,dA=A(D)$ ✓——放大因子退化为 $1$。
- **Tilted plane check**：平面 $z=ax+by$ 上方于 $D$ 的一片面积为 $\sqrt{1+a^2+b^2}\,A(D)$——**倾斜平面把面积均匀放大一个常数倍**，与投影几何 $A(D)=A(S)\cos\gamma$（$\gamma$ 为法向量与 $\mathbf k$ 的夹角）一致。
- **量纲检查**：$f_x,f_y$ 无量纲化后根号无量纲，$dA$ 是面积——结果确为面积；若忘了 $1$ 而写 $\sqrt{f_x^2+f_y^2}$，水平面积会得 $0$，立刻暴露错误。

## 常见易错点 / FAQ

!!! warning "⚠️ 易错点"

    - **$M_x$ 与 $M_y$ 记反**：$M_x=\iint_D y\,\rho\,dA$（权重是 $y$！）。***下标是"绕哪根轴"取矩，被积函数乘的是"到那根轴的距离"***：绕 $x$ 轴的力臂是 $y$。
    - **质心配对搞反**：$\bar x=M_y/m$、$\bar y=M_x/m$——是***交叉***配对，不是 $\bar x=M_x/m$。
    - **转动惯量忘平方**：$I_x=\iint y^2\rho\,dA$，是**距离平方**加权；写成 $y$ 就退化成 $M_x$ 了。
    - **曲面面积根号下丢 $1$**：是 $\sqrt{1+f_x^2+f_y^2}$，不是 $\sqrt{f_x^2+f_y^2}$——那个 $1$ 来自 $\mathbf k$ 分量，丢了它平面的面积会算成 $0$。
    - **面积公式换极坐标后忘 $r$**：$\sqrt{1+4r^2}$ 后面还要乘面积元里的 $r$。
    - **密度题不画对称轴**：区域与密度同时对称时先用对称性断定 $\bar x$ 或 $\bar y$，避免白算一个积分。

!!! question "❓ 常见问题"

    - *为什么 $\bar x$ 用的是 $M_y$？* $\bar x$ 是 $x$ 坐标的加权平均，分子必须乘 $x$；而定义里"乘 $x$"的矩是**绕 $y$ 轴**的 $M_y$（力臂 $=$ 到 $y$ 轴的距离 $=x$）。名字跟着轴走，用途跟着坐标走。
    - *质心与形心有何区别？* **centroid（形心）** 是 $\rho\equiv$ 常数时的质心，只由几何形状决定；密度不均匀时质心会偏向密度大的一侧。
    - *常密度时 $\rho$ 会约掉吗？* 会：$\bar x=\dfrac{\rho\iint x\,dA}{\rho\iint dA}=\dfrac1{A(D)}\iint_D x\,dA$——所以**形心题可以直接令 $\rho=1$**；但转动惯量 $I$ 中 $\rho$ 不约（$I$ 本身依赖质量多少）。
    - *$I_0$ 为什么等于 $I_x+I_y$？* 到原点距离平方 $x^2+y^2$ 拆成两项分别积分即可；物理上它是绕 $z$ 轴（垂直于薄板过原点）的转动惯量。
    - *这一套与单变量 [5. Applications to Physics and Engineering](../Integrals/Applications%20to%20Physics%20and%20Engineering.md) 的质心公式什么关系？* §8.3 的 $\bar x=\frac1A\int x\,[f(x)-g(x)]\,dx$ 正是把本篇的 $\iint_D x\,dA$ 先对 $y$ 积掉后的特例——二重积分版本更一般，还能处理变密度。
    - *曲面面积和体积会不会搞混？* 被积函数不同：体积积 $f$ 本身（$\iint_D f\,dA$），面积积**放大因子** $\sqrt{1+f_x^2+f_y^2}$（与 $f$ 的值无关，只与斜率有关）——把曲面整体抬高不改变面积，但改变下方体积。

## 推荐练习 (Recommended Exercises)

!!! info "✏️ Stewart *Calculus* 9e — §15.4 / §15.5"
    课程未布置本节作业，以下为课堂例题级自选。

    **基础 (Fundamentals)** — 质量与基本面积

    - §15.4 **1–7 odd**（电荷 / 质量与质心的直接计算，练"密度语言 → 被积函数"的翻译）
    - §15.5 **1–5 odd**（平面片 / 简单曲面的面积，练熟 $\sqrt{1+f_x^2+f_y^2}$）

    **综合 (Consolidation)** — 质心与需要换极坐标的面积

    - §15.4 **9–13 odd**（变密度薄板的质心：先用对称性，再交叉配对 $\bar x=M_y/m$）
    - §15.5 **7–11 odd**（抛物面 / 球面片等——多数要转极坐标）

    **挑战 (Challenge)**

    - §15.4 **15**（转动惯量 $I_x,I_y,I_0$ 综合，体会"二阶矩"与一阶矩的差别）

**关联**：[Double Integrals](Double%20Integrals.md)（§15.1–15.3，计算工具全在前篇）· [Triple Integrals](Triple%20Integrals.md)（§15.6–15.8，质量与质心的三维版本）· [4. Arc Length](../Integrals/Arc%20Length.md)（单变量弧长公式的类比）· [5. Applications to Physics and Engineering](../Integrals/Applications%20to%20Physics%20and%20Engineering.md)（单变量的质心与功）。
