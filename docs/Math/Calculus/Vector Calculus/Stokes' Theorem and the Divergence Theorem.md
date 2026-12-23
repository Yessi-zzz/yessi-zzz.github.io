---
date: 2026-09-09
tags:
  - math
  - calculus
---

!!! abstract "🧭 Stokes' Theorem and the Divergence Theorem · Stewart §16.8–16.9"
    **Stokes' Theorem** lifts the tangential form of Green's Theorem into space: the flux of $\operatorname{curl}\mathbf F$ through a surface equals the circulation of $\mathbf F$ around its boundary curve, $\iint_S\operatorname{curl}\mathbf F\cdot d\mathbf S=\oint_{\partial S}\mathbf F\cdot d\mathbf r$. The **Divergence Theorem** lifts the normal form: the flux of $\mathbf F$ out of a **closed** surface equals the triple integral of $\operatorname{div}\mathbf F$ over the enclosed solid. Together with FTC, FTLI and Green's Theorem they form one master pattern: ***the integral of a derivative over a region equals the original data on the boundary***.

    - 中文：Stokes 定理 = Green 切向形式的三维版（曲面 ↔ 边界曲线）；散度定理 = Green 法向形式的三维版（立体 ↔ 边界闭曲面）。本篇最后的统一表是整门课的**压轴结论**。

## 1. Stokes' Theorem — §16.8

### 1.1 Compatible orientation (定向的配合约定)

Let $S$ be an oriented surface with unit normal $\mathbf n$, whose boundary is a simple closed curve $\partial S=C$.

- **Positive orientation of $C$ (induced by $\mathbf n$)**：沿 $C$ 行走、头指向 $\mathbf n$ 方向时，***曲面 $S$ 始终在你的左手边***。
- **Right-hand rule (右手定则)** 等价说法：右手四指沿 $C$ 的方向弯曲，拇指指向 $\mathbf n$。
- 中文：定向配合是 Stokes 定理成立的前提——**换 $\mathbf n$ 的朝向，$C$ 的正方向随之反转**，等式两边同时变号，定理仍成立；只翻一边则差一个负号。

#### Stokes' Theorem

!!! note "📌 Theorem — Stokes' Theorem"
    Let $S$ be an oriented piecewise-smooth surface bounded by a simple, closed, piecewise-smooth boundary curve $C$ with positive (compatible) orientation. Let $\mathbf F$ be a vector field whose components have continuous partial derivatives on an open region of $\mathbb R^3$ containing $S$. Then

    $$\oint_C\mathbf F\cdot d\mathbf r=\iint_S\operatorname{curl}\mathbf F\cdot d\mathbf S$$

    - 中文：**边界上的环量 $=$ 旋度穿过曲面的通量**。「导数 ($\operatorname{curl}$) 在区域 ($S$) 上的积分 $=$ 原数据 ($\mathbf F$) 在边界 ($C$) 上的积分」。

### 1.2 Proof for the graph case $z=g(x,y)$

**Setup.** Suppose $S$ is the graph $z=g(x,y)$, $(x,y)\in D$, with **upward** orientation, where $g$ has continuous second-order partials and $D$ is a simple plane region whose boundary $C_1=\partial D$ corresponds to $C=\partial S$（即 $C$ 是 $C_1$ 沿曲面「抬起来」的像，正定向相互对应）。Let $\mathbf F=\langle P,Q,R\rangle$ with continuous partials.

**Step 1 — reduce the line integral to the plane.** Parametrize $C_1$ by $x=x(t),y=y(t)$, $a\le t\le b$; then $C$ is $x(t),y(t),z(t)=g(x(t),y(t))$. By the Chain Rule $\dfrac{dz}{dt}=g_x\dfrac{dx}{dt}+g_y\dfrac{dy}{dt}$, so

$$\oint_C\mathbf F\cdot d\mathbf r=\int_a^b\Bigl(P\frac{dx}{dt}+Q\frac{dy}{dt}+R\Bigl(g_x\frac{dx}{dt}+g_y\frac{dy}{dt}\Bigr)\Bigr)dt=\oint_{C_1}\bigl(P+R\,g_x\bigr)\,dx+\bigl(Q+R\,g_y\bigr)\,dy,$$

where $P,Q,R$ are evaluated at $(x,y,g(x,y))$ — a **plane** line integral.

**Step 2 — apply Green's Theorem** on $D$:

$$\oint_C\mathbf F\cdot d\mathbf r=\iint_D\Bigl[\frac{\partial}{\partial x}\bigl(Q+R\,g_y\bigr)-\frac{\partial}{\partial y}\bigl(P+R\,g_x\bigr)\Bigr]dA.$$

**Step 3 — expand with the Chain Rule** (each of $P,Q,R$ depends on $x,y$ both directly and through $z=g(x,y)$):

$$\frac{\partial}{\partial x}\bigl(Q+R\,g_y\bigr)=Q_x+Q_z g_x+\bigl(R_x+R_z g_x\bigr)g_y+R\,g_{yx},$$

$$\frac{\partial}{\partial y}\bigl(P+R\,g_x\bigr)=P_y+P_z g_y+\bigl(R_y+R_z g_y\bigr)g_x+R\,g_{xy}.$$

Subtracting, the terms $R\,g_{yx}-R\,g_{xy}$ cancel by **Clairaut's Theorem**, and the terms $R_zg_xg_y$ cancel outright, leaving

$$\oint_C\mathbf F\cdot d\mathbf r=\iint_D\Bigl[-\bigl(R_y-Q_z\bigr)g_x-\bigl(P_z-R_x\bigr)g_y+\bigl(Q_x-P_y\bigr)\Bigr]dA.$$

**Step 4 — recognize the flux integral.** Since $\operatorname{curl}\mathbf F=\langle R_y-Q_z,\ P_z-R_x,\ Q_x-P_y\rangle$ and the upward flux formula for a graph (see [3. Surface Integrals](Surface%20Integrals.md)) reads $\iint_S\mathbf G\cdot d\mathbf S=\iint_D\bigl(-G_1g_x-G_2g_y+G_3\bigr)dA$, the right-hand side is exactly $\iint_S\operatorname{curl}\mathbf F\cdot d\mathbf S$. $\blacksquare$

- **General case**（分片曲面、非图像曲面）：切割拼接，公共边界曲线走两次抵消——***证明略，详见 Stewart §16.8 及高等教材***。

##### Green's Theorem as a special case

- 取 $S=D\subset xy$-平面、$\mathbf n=\mathbf k$：$\operatorname{curl}\mathbf F\cdot\mathbf k=Q_x-P_y$，$d\mathbf S=\mathbf k\,dA$，Stokes 化为 $\oint_C\mathbf F\cdot d\mathbf r=\iint_D(Q_x-P_y)\,dA$——**Green 定理是 Stokes 定理的平面特例**。

### 1.3 Using Stokes in both directions (双向使用)

!!! example "✏️ Direction 1 — 用曲面算难缠的环路积分"
    Evaluate $\oint_C\mathbf F\cdot d\mathbf r$, $\mathbf F=\langle -y^2,\,x,\,z^2\rangle$, $C$ = 平面 $y+z=2$ 与柱面 $x^2+y^2=1$ 的交线（从上往下看逆时针）。

    - 直接参数化 $C$ 是椭圆、被积式含 $y^2$——麻烦。改用 Stokes：$\operatorname{curl}\mathbf F=\langle0,0,1+2y\rangle$。
    - **选最方便的曲面**：以 $C$ 为边界的平面片 $S:z=2-y$（在柱面内的部分），向上定向。用 graph 通量公式（$g_x=0,g_y=-1$）：

    $$\oint_C\mathbf F\cdot d\mathbf r=\iint_S\operatorname{curl}\mathbf F\cdot d\mathbf S=\iint_{x^2+y^2\le1}(1+2y)\,dA=\pi+0=\pi$$

    （$\iint 2y\,dA=0$ 由对称性）。

    - 中文：***曲面可以随便挑***——同边界的两张曲面给出相同的 $\iint\operatorname{curl}\mathbf F\cdot d\mathbf S$（差的部分构成闭曲面，用散度定理与 $\operatorname{div}\operatorname{curl}=0$ 可证）。

!!! example "✏️ Direction 2 — 用边界曲线算旋度通量"
    Evaluate $\iint_S\operatorname{curl}\mathbf F\cdot d\mathbf S$, $\mathbf F=\langle xz,\,yz,\,xy\rangle$, $S$ = 球面 $x^2+y^2+z^2=4$ 在柱面 $x^2+y^2=1$ 内、$xy$ 平面上方的部分。

    - $S$ 本身参数化后算 $\operatorname{curl}$ 通量繁琐。其边界 $C$：$x^2+y^2=1$ 与球面之交 ⟹ $z=\sqrt3$，即 $\mathbf r(t)=\langle\cos t,\sin t,\sqrt3\rangle$, $0\le t\le2\pi$。
    - 于是 $\mathbf r'(t)=\langle-\sin t,\cos t,0\rangle$，$\mathbf F(\mathbf r(t))=\langle\sqrt3\cos t,\ \sqrt3\sin t,\ \cos t\sin t\rangle$，

    $$\iint_S\operatorname{curl}\mathbf F\cdot d\mathbf S=\oint_C\mathbf F\cdot d\mathbf r=\int_0^{2\pi}\bigl(-\sqrt3\cos t\sin t+\sqrt3\sin t\cos t+0\bigr)\,dt=0.$$

    - 中文：帽状曲面 ↔ 它的**边界圆**随意替换；也可以反向把曲线换成**更容易的补面**（capping surface，如平面圆盘）。

### 1.4 Circulation density — the meaning of curl (旋度的环量解释)

For a velocity field $\mathbf v$, $\oint_C\mathbf v\cdot d\mathbf r$ is the **circulation (环量)** around $C$ — the tendency to rotate along $C$. Apply Stokes to a tiny disk $S_a$ of radius $a$ centered at $P_0$ with normal $\mathbf n$; since $\operatorname{curl}\mathbf v$ is approximately constant on $S_a$:

$$\oint_{C_a}\mathbf v\cdot d\mathbf r=\iint_{S_a}\operatorname{curl}\mathbf v\cdot d\mathbf S\approx\operatorname{curl}\mathbf v(P_0)\cdot\mathbf n\,(\pi a^2),$$

$$\operatorname{curl}\mathbf v(P_0)\cdot\mathbf n=\lim_{a\to0^+}\frac{1}{\pi a^2}\oint_{C_a}\mathbf v\cdot d\mathbf r$$

- 中文：$\operatorname{curl}\mathbf v\cdot\mathbf n$ 是绕 $\mathbf n$ 轴的***环量密度***——桨轮绕 $\mathbf n$ 转的快慢；取 $\mathbf n\parallel\operatorname{curl}\mathbf v$ 时最大，这就严格化了 [§16.5](Green%27s%20Theorem%2C%20Curl%20and%20Divergence.md) 的桨轮直觉。

## 2. The Divergence Theorem — §16.9

#### The Divergence Theorem (Gauss's Theorem)

!!! note "📌 Theorem — Divergence Theorem"
    Let $E$ be a **simple solid region** (simultaneously Type 1, 2, 3 — e.g. balls, boxes, ellipsoids) and let $S=\partial E$ be its boundary surface with **positive (outward) orientation**. Let $\mathbf F$ have continuous component partials on an open region containing $E$. Then

    $$\iint_S\mathbf F\cdot d\mathbf S=\iiint_E\operatorname{div}\mathbf F\,dV$$

    - 中文：**流出闭曲面的通量 $=$ 散度的三重积分**——Green 法向形式 $\oint\mathbf F\cdot\mathbf n\,ds=\iint\operatorname{div}\mathbf F\,dA$ 的三维版。

### 2.1 Proof for simple solid regions

With $\mathbf F=\langle P,Q,R\rangle$, $\operatorname{div}\mathbf F=P_x+Q_y+R_z$ and $\iint_S\mathbf F\cdot d\mathbf S=\iint_S(P\,\mathbf i+Q\,\mathbf j+R\,\mathbf k)\cdot\mathbf n\,dS$, it suffices to prove three component identities; we prove the third:

$$\iint_S R\,\mathbf k\cdot\mathbf n\,dS=\iiint_E\frac{\partial R}{\partial z}\,dV$$

**Proof (on a Type 1 region).** Write $E=\{(x,y,z)\mid(x,y)\in D,\ u_1(x,y)\le z\le u_2(x,y)\}$.

*Right-hand side.* By the FTC on the inner $z$-integral,

$$\iiint_E\frac{\partial R}{\partial z}\,dV=\iint_D\Bigl[R\bigl(x,y,u_2(x,y)\bigr)-R\bigl(x,y,u_1(x,y)\bigr)\Bigr]dA.$$

*Left-hand side.* $\partial E=S_1\cup S_2\cup S_3$：底面 $S_1:z=u_1$、顶面 $S_2:z=u_2$、侧面 $S_3$（可能退化，如球面情形）。

- On $S_3$ the outward normal is **horizontal**, so $\mathbf k\cdot\mathbf n=0$ and the integral over $S_3$ vanishes.
- On $S_2$ (graph of $u_2$, outward = **upward**), the graph flux formula with the field $\langle0,0,R\rangle$ gives $\iint_{S_2}R\,\mathbf k\cdot\mathbf n\,dS=\iint_D\bigl(-0\cdot(u_2)_x-0\cdot(u_2)_y+R\bigr)dA=\iint_D R(x,y,u_2(x,y))\,dA$.
- On $S_1$ (graph of $u_1$, outward = **downward**, so the sign flips): $\iint_{S_1}R\,\mathbf k\cdot\mathbf n\,dS=-\iint_D R(x,y,u_1(x,y))\,dA$.

Adding the three pieces reproduces the right-hand side. ✔ The identities $\iint_S P\,\mathbf i\cdot\mathbf n\,dS=\iiint_E P_x\,dV$ and $\iint_S Q\,\mathbf j\cdot\mathbf n\,dS=\iiint_E Q_y\,dV$ follow by the mirror arguments on the Type 2 / Type 3 descriptions of $E$; since $E$ is all three types, summing the three identities proves the theorem. $\blacksquare$

- **General regions**（有限个 simple solid regions 的并，如两球面之间的区域——内球面法向指向**球心**）：切割拼接，公共界面通量抵消——***证明略，详见 Stewart §16.9***。

### 2.2 Using the theorem (典型用法)

!!! example "✏️ Hard flux → easy triple integral"
    Find the flux of $\mathbf F=\langle z,\,y,\,x\rangle$ over the unit sphere $x^2+y^2+z^2=1$ (outward).

    - 直接算要参数化球面并点乘叉积；改用散度定理：$\operatorname{div}\mathbf F=0+1+0=1$，

    $$\iint_S\mathbf F\cdot d\mathbf S=\iiint_E 1\,dV=V(E)=\frac{4\pi}3.$$

    - 一般流程：**闭曲面 + 复杂的 $\mathbf F$** ⟹ 先算 $\operatorname{div}\mathbf F$（常大幅化简，指数、三角项经常求导后消失）⟹ 三重积分（选球/柱坐标，见 [3. Triple Integrals](../Multiple%20Integrals/Triple%20Integrals.md)）。
    - 中文：反向使用同样常见——难算的三重积分偶尔可化成边界通量；以及对**非闭**曲面：补一片盖子 $S'$ 使 $S\cup S'$ 封闭，用定理算总通量再**减去** $S'$ 上的通量。

### 2.3 Divergence as flux density (散度的通量解释)

Apply the theorem to a small ball $B_a$ centered at $P_0$: $\iint_{S_a}\mathbf F\cdot d\mathbf S=\iiint_{B_a}\operatorname{div}\mathbf F\,dV\approx\operatorname{div}\mathbf F(P_0)\,V(B_a)$, hence

$$\operatorname{div}\mathbf F(P_0)=\lim_{a\to0^+}\frac{1}{V(B_a)}\iint_{S_a}\mathbf F\cdot d\mathbf S$$

- 中文：散度 $=$ ***单位体积的净流出通量***。$\operatorname{div}\mathbf F(P_0)>0$：$P_0$ 是**源 (source)**；$<0$：**汇 (sink)**——严格化 §16.5 的膨胀直觉。这也是 Gauss 定律（电通量 $=$ 所围电荷$/\varepsilon_0$）背后的数学。

## 3. The Unified View (统一图景)

!!! tip "🔑 One theorem, five costumes — 全课程的压轴"
    Each fundamental theorem says: ***the integral of a "derivative" over a region equals the original function's data on the boundary of the region.***

    | Theorem | Region (积分区域) | Boundary (边界) | Statement |
    |---|---|---|---|
    | **FTC** | interval $[a,b]$ | two points $a,b$ | $\displaystyle\int_a^b F'(x)\,dx=F(b)-F(a)$ |
    | **FTLI** | curve $C$ | endpoints $\mathbf r(a),\mathbf r(b)$ | $\displaystyle\int_C\nabla f\cdot d\mathbf r=f(\mathbf r(b))-f(\mathbf r(a))$ |
    | **Green** | plane region $D$ | closed curve $\partial D$ | $\displaystyle\iint_D\Bigl(\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}\Bigr)dA=\oint_{\partial D}P\,dx+Q\,dy$ |
    | **Stokes** | surface $S$ | closed curve $\partial S$ | $\displaystyle\iint_S\operatorname{curl}\mathbf F\cdot d\mathbf S=\oint_{\partial S}\mathbf F\cdot d\mathbf r$ |
    | **Divergence** | solid $E$ | closed surface $\partial E$ | $\displaystyle\iiint_E\operatorname{div}\mathbf F\,dV=\iint_{\partial E}\mathbf F\cdot d\mathbf S$ |

    - 中文：区域升一维、导数换算子（$\dfrac{d}{dx}\to\nabla\to\operatorname{curl}\to\operatorname{div}$），骨架不变：**内部的导数积分 $=$ 边界上的原始数据**。高等数学中它们统一为一条定理（广义 Stokes 定理 $\int_M d\omega=\int_{\partial M}\omega$）。

## 常见易错点 / FAQ

!!! warning "⚠️ 易错点"

    - **Stokes 的定向配合**：$\mathbf n$ 与 $C$ 的方向必须满足**右手定则**（行走时曲面在左手边）。只翻转其一，答案差个负号——考试最高频扣分点。
    - **散度定理要求闭曲面**：抛物面帽、半球面等**开曲面不能直接用**——先补盖子（如平面圆盘）封闭，算完再减去盖子的通量；盖子的法向也要与「外侧」一致。
    - **散度定理要求外法向**：若题目问「向内的通量」，结果取负。内外边界都有时（球壳），内曲面的"外法向"指向**洞的方向**。
    - **$\mathbf F$ 须在整个 $E$ 上 $C^1$**：$\mathbf F=\mathbf r/|\mathbf r|^3$ 在含原点的球上不能用散度定理（原点奇异，虽然 $\operatorname{div}\mathbf F=0$ 但通量 $=4\pi\neq0$）——用两曲面之间的区域绕开奇点。
    - **Stokes 中曲面可换、curl 通量不变**，但**普通通量 $\iint_S\mathbf F\cdot d\mathbf S$ 不能换曲面**——只有 $\operatorname{curl}$ 场（满足 $\operatorname{div}=0$）才有这种自由。
    - **列 Stokes 两边时别混淆场**：左边积 $\mathbf F$、右边积 $\operatorname{curl}\mathbf F$——不要在环路积分里误用 $\operatorname{curl}\mathbf F$。

!!! question "❓ 常见问题"

    - *什么时候选 Stokes、什么时候选散度定理？* 看边界类型：**曲线边界**（开曲面/环路）→ Stokes；**闭曲面**（围出立体）→ 散度定理。闭曲面上 $\operatorname{curl}$ 场的通量恒为 $0$（$\partial S=\varnothing$，或由 $\operatorname{div}\operatorname{curl}=0$）。
    - *Stokes 里曲面怎么挑最省事？* 同边界下挑**最平**的：平面边界曲线首选平面圆盘/椭圆盘；graph 情形直接套 $\iint_D(-P g_x-Qg_y+R)\,dA$。
    - *保守场三定理链怎么串起来？* 单连通域上：$\operatorname{curl}\mathbf F=\mathbf 0$ $\xRightarrow{\text{Stokes}}$ 一切 $\oint=0$ $\iff$ 路径无关 $\iff$ 保守 $\Rightarrow\operatorname{curl}\mathbf F=\mathbf 0$——闭环。
    - *五大定理表怎么用来检查公式？* 任何一条都应「**左边比右边高一阶导数、低一维边界**」；写错方向（如把 Green 写成 $\oint=\iint P_y-Q_x$）用小例子（$\mathbf F=\langle -y,x\rangle$ 绕单位圆应得 $+2\pi$）验证符号。

## 推荐练习 (Recommended Exercises)

!!! info "✏️ Stewart *Calculus* 9e — §16.8 / §16.9（课程指定题目）"
    **基础 (Fundamentals)** — 验证定理、建立两边对应

    - §16.8 **15a**、**16a**（分别计算 Stokes 两边并验证相等：最能暴露定向错误，必做）
    - §16.9 **1–4**（分别计算散度定理两边并验证：熟悉外法向）

    **综合 (Consolidation)** — 双向转化

    - §16.8 **17–19**（用 Stokes 计算环路积分或旋度通量：练"挑曲面/换边界"）
    - §16.9 **5**、**7–9**（用散度定理算闭曲面通量：div 化简 + 柱/球坐标三重积分）

    **挑战 (Challenge)**

    - §16.8 **21**（Stokes 与功的综合物理题）
    - §16.9 **10–12**（复杂场/复杂区域的通量：含需要补盖子或对称性化简的情形）

**关联**：[2. Green's Theorem, Curl and Divergence](Green%27s%20Theorem%2C%20Curl%20and%20Divergence.md)（两种向量形式 = 本篇两定理的平面影子）· [3. Surface Integrals](Surface%20Integrals.md)（通量积分与 graph 公式是证明的引擎）· [1. Vector Fields and Line Integrals](Vector%20Fields%20and%20Line%20Integrals.md)（FTLI 加入统一表；保守场判据在此闭环）· [3. Triple Integrals](../Multiple%20Integrals/Triple%20Integrals.md)（$\iiint_E\operatorname{div}\mathbf F\,dV$ 的计算）· [1. Double Integrals](../Multiple%20Integrals/Double%20Integrals.md)（Green/graph 情形的落脚点）。
