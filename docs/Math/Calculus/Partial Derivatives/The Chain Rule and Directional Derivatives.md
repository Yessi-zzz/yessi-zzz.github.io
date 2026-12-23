---
date: 2026-09-09
tags:
  - math
  - calculus
---

!!! abstract "🧭 The Chain Rule and Directional Derivatives · Stewart §14.5–14.6"
    The multivariable **Chain Rule** says: differentiate along ***every route*** from the dependent variable to the independent variable and **add the products** — Case 1 ($z=f(x(t),y(t))$) gives $\frac{dz}{dt}=\frac{\partial z}{\partial x}\frac{dx}{dt}+\frac{\partial z}{\partial y}\frac{dy}{dt}$, and the general version is bookkept with a **tree diagram**. It also yields **implicit differentiation** in one stroke: $dy/dx=-F_x/F_y$. §14.6 extends partial derivatives to the **directional derivative** $D_{\mathbf u}f$ in any unit direction $\mathbf u$, computed by $D_{\mathbf u}f=\nabla f\cdot\mathbf u$. The **gradient** $\nabla f$ turns out to be the master object: it points in the direction of **maximum increase** with magnitude $|\nabla f|$, and it is **perpendicular to level curves and level surfaces** — whence tangent planes to $F(x,y,z)=k$.

    - 中文：多元链式法则的口诀——***沿依赖关系树的每条路径求导相乘，再把所有路径相加***。它顺手给出隐函数求导公式 $dy/dx=-F_x/F_y$。方向导数把"沿坐标轴的变化率"推广到任意单位方向，而**梯度**一举统治全场：点乘公式、最速上升方向、垂直于等值线/等值面、给出一般曲面的切平面。

## 1. The Chain Rule (链式法则)

### 1.1 Case 1: $z=f(x,y)$, $x=g(t)$, $y=h(t)$

#### Theorem — Chain Rule, Case 1

!!! note "📌 Theorem"
    Suppose $z=f(x,y)$ is a **differentiable** function of $x$ and $y$, where $x=g(t)$ and $y=h(t)$ are both differentiable functions of $t$. Then $z$ is a differentiable function of $t$ and

    $$\frac{dz}{dt}=\frac{\partial z}{\partial x}\frac{dx}{dt}+\frac{\partial z}{\partial y}\frac{dy}{dt}.$$

    - 中文：沿曲线 $(x(t),y(t))$ 前进时，$z$ 的变化率 $=$ 两个坐标方向贡献之和。注意假设是 $f$ **可微**（不只是偏导数存在）。

**Proof.** 给 $t$ 增量 $\Delta t$，产生 $\Delta x=g(t+\Delta t)-g(t)$，$\Delta y=h(t+\Delta t)-h(t)$，进而产生 $\Delta z$。由 $f$ 可微（[§14.4 可微性定义](Partial%20Derivatives%20and%20Tangent%20Planes.md)）：

$$\Delta z=\frac{\partial z}{\partial x}\,\Delta x+\frac{\partial z}{\partial y}\,\Delta y+\varepsilon_1\,\Delta x+\varepsilon_2\,\Delta y,$$

其中 $(\Delta x,\Delta y)\to(0,0)$ 时 $\varepsilon_1,\varepsilon_2\to0$（在 $(\Delta x,\Delta y)=(0,0)$ 处约定 $\varepsilon_i=0$，使其连续）。两边除以 $\Delta t$：

$$\frac{\Delta z}{\Delta t}=\frac{\partial z}{\partial x}\frac{\Delta x}{\Delta t}+\frac{\partial z}{\partial y}\frac{\Delta y}{\Delta t}+\varepsilon_1\frac{\Delta x}{\Delta t}+\varepsilon_2\frac{\Delta y}{\Delta t}.$$

令 $\Delta t\to0$：$g,h$ 可导故连续，于是 $\Delta x\to0,\ \Delta y\to0$，从而 $\varepsilon_1,\varepsilon_2\to0$；而 $\dfrac{\Delta x}{\Delta t}\to\dfrac{dx}{dt}$，$\dfrac{\Delta y}{\Delta t}\to\dfrac{dy}{dt}$。故

$$\frac{dz}{dt}=\frac{\partial z}{\partial x}\frac{dx}{dt}+\frac{\partial z}{\partial y}\frac{dy}{dt}+0\cdot\frac{dx}{dt}+0\cdot\frac{dy}{dt}=\frac{\partial z}{\partial x}\frac{dx}{dt}+\frac{\partial z}{\partial y}\frac{dy}{dt}.\qquad\blacksquare$$

- *Example*（Stewart 例 1）：$z=x^2y+3xy^4$，$x=\sin2t$，$y=\cos t$。则

$$\frac{dz}{dt}=(2xy+3y^4)(2\cos2t)+(x^2+12xy^3)(-\sin t),$$

    在 $t=0$（$x=0,y=1$）处 $\dfrac{dz}{dt}=3\cdot2+0=6$。***不必***把 $z$ 显式写成 $t$ 的函数再求导——链式法则的意义正在于此。

- 向量写法：沿曲线 $\mathbf r(t)=\langle x(t),y(t)\rangle$，$\dfrac{dz}{dt}=\nabla f\cdot\mathbf r'(t)$——§2 的一切都从这条式子生长出来。

### 1.2 Case 2 and the general version

#### Theorem — Chain Rule, Case 2

!!! note "📌 Theorem"
    Suppose $z=f(x,y)$ is differentiable, where $x=g(s,t)$ and $y=h(s,t)$ have first partials. Then

    $$\frac{\partial z}{\partial s}=\frac{\partial z}{\partial x}\frac{\partial x}{\partial s}+\frac{\partial z}{\partial y}\frac{\partial y}{\partial s},\qquad \frac{\partial z}{\partial t}=\frac{\partial z}{\partial x}\frac{\partial x}{\partial t}+\frac{\partial z}{\partial y}\frac{\partial y}{\partial t}.$$

    - 中文：对 $s$ 求偏导时 $t$ 被固定，于是 Case 2 就是 Case 1 逐个变量地使用。

**General version**：$u=f(x_1,\dots,x_n)$ differentiable，每个 $x_j=x_j(t_1,\dots,t_m)$，则对每个 $i=1,\dots,m$：

$$\frac{\partial u}{\partial t_i}=\sum_{j=1}^{n}\frac{\partial u}{\partial x_j}\frac{\partial x_j}{\partial t_i}.$$

!!! tip "💡 Tree diagram (树图记账法)"
    画依赖关系树：顶层 $z$ → 中间层 $x,y$ → 底层 $s,t$，每条边标上对应的（偏）导数。求 $\partial z/\partial s$：找出从 $z$ 到 $s$ 的**所有路径**（$z\to x\to s$ 与 $z\to y\to s$），***每条路径上的导数相乘，路径之间相加***。

    - 检验：$\partial z/\partial s$ 的项数 $=$ 从 $z$ 到 $s$ 的路径数（中间变量个数）。

### 1.3 Implicit differentiation (隐函数求导)

#### Implicit Function Theorem & the formula

!!! note "📌 Theorem — Implicit Function Theorem (statement)"
    Suppose $F(x,y)$ is defined on a disk containing $(a,b)$, with $F(a,b)=0$, $F_y(a,b)\neq0$, and $F_x,F_y$ continuous on the disk. Then near $(a,b)$ the equation $F(x,y)=0$ **defines $y$ as a differentiable function of $x$**（即 $y=f(x)$，$b=f(a)$）。

    - 中文：隐函数定理给出"方程确实定义了函数"的**存在性保证**——关键条件是 $F_y\neq0$。证明属于高等微积分，此处只引用；证明略，详见高等分析教材。

**Derivation of the formula.** 设 $F(x,y)=0$ 且 $y=f(x)$ 可导。方程两边对 $x$ 用 Chain Rule Case 1（视 $x=x,\ y=f(x)$ 为 $t=x$ 的函数）：

$$\frac{\partial F}{\partial x}\frac{dx}{dx}+\frac{\partial F}{\partial y}\frac{dy}{dx}=0\ \Longrightarrow\ F_x+F_y\,\frac{dy}{dx}=0,$$

故当 $F_y\neq0$ 时

$$\frac{dy}{dx}=-\frac{F_x}{F_y}.\qquad\blacksquare$$

- 三元版本：$F(x,y,z)=0$ 隐式定义 $z=f(x,y)$（需 $F_z\neq0$），对 $x$ 求偏导（$y$ 固定）得 $F_x+F_z\dfrac{\partial z}{\partial x}=0$：

$$\frac{\partial z}{\partial x}=-\frac{F_x}{F_z},\qquad \frac{\partial z}{\partial y}=-\frac{F_y}{F_z}.$$

- ⚠️ **负号不能丢**——这是最高频的抄写事故。

## 2. Directional Derivatives and the Gradient (方向导数与梯度)

### 2.1 Directional derivatives

!!! note "📌 Definition — directional derivative"
    The **directional derivative** of $f$ at $(x_0,y_0)$ in the direction of a **unit vector** $\mathbf u=\langle a,b\rangle$ is

    $$D_{\mathbf u}f(x_0,y_0)=\lim_{h\to0}\frac{f(x_0+ha,\,y_0+hb)-f(x_0,y_0)}{h}$$

    if this limit exists.

    - 中文：沿方向 $\mathbf u$ 的瞬时变化率。$\mathbf u$ ***必须是单位向量***，否则"每走一单位长度"的标尺就错了。特例：$\mathbf u=\mathbf i$ 给 $f_x$，$\mathbf u=\mathbf j$ 给 $f_y$——偏导数只是方向导数在坐标方向的特款。

#### Theorem — $D_{\mathbf u}f=\nabla f\cdot\mathbf u$

!!! note "📌 Theorem"
    If $f$ is a **differentiable** function of $x$ and $y$, then $f$ has a directional derivative in the direction of every unit vector $\mathbf u=\langle a,b\rangle$, and

    $$D_{\mathbf u}f(x,y)=f_x(x,y)\,a+f_y(x,y)\,b=\nabla f\cdot\mathbf u,$$

    where the **gradient (梯度)** is $\nabla f=\langle f_x,f_y\rangle=\dfrac{\partial f}{\partial x}\mathbf i+\dfrac{\partial f}{\partial y}\mathbf j$.

**Proof.** 固定 $(x_0,y_0)$ 与 $\mathbf u=\langle a,b\rangle$，定义一元函数

$$g(h)=f(x_0+ha,\ y_0+hb).$$

一方面，由导数定义

$$g'(0)=\lim_{h\to0}\frac{g(h)-g(0)}{h}=\lim_{h\to0}\frac{f(x_0+ha,y_0+hb)-f(x_0,y_0)}{h}=D_{\mathbf u}f(x_0,y_0).$$

另一方面，$g(h)=f(x,y)$，其中 $x=x_0+ha,\ y=y_0+hb$ 关于 $h$ 可导且 $f$ 可微，由 Chain Rule Case 1：

$$g'(h)=\frac{\partial f}{\partial x}\frac{dx}{dh}+\frac{\partial f}{\partial y}\frac{dy}{dh}=f_x(x,y)\,a+f_y(x,y)\,b,$$

取 $h=0$（此时 $x=x_0,y=y_0$）得 $g'(0)=f_x(x_0,y_0)\,a+f_y(x_0,y_0)\,b=\nabla f(x_0,y_0)\cdot\mathbf u$。两式相等即得结论。$\blacksquare$

- 三元同理：$\nabla f=\langle f_x,f_y,f_z\rangle$，$D_{\mathbf u}f=\nabla f\cdot\mathbf u$（$\mathbf u\in\mathbb R^3$ 单位向量）。
- 若给的是**角度** $\theta$：$\mathbf u=\langle\cos\theta,\sin\theta\rangle$；若给的是**非单位向量** $\mathbf v$：先取 $\mathbf u=\mathbf v/|\mathbf v|$。
- *Example*（Stewart 例 4 型）：$f(x,y)=x^2y^3-4y$ 在 $(2,-1)$ 沿 $\mathbf v=\langle2,5\rangle$：$\nabla f=\langle2xy^3,\,3x^2y^2-4\rangle$，$\nabla f(2,-1)=\langle-4,8\rangle$；$\mathbf u=\tfrac1{\sqrt{29}}\langle2,5\rangle$，故

$$D_{\mathbf u}f(2,-1)=\langle-4,8\rangle\cdot\tfrac{1}{\sqrt{29}}\langle2,5\rangle=\frac{-8+40}{\sqrt{29}}=\frac{32}{\sqrt{29}}.$$

### 2.2 Maximizing the directional derivative (最速上升方向)

#### Theorem — direction of maximum increase

!!! note "📌 Theorem"
    Suppose $f$ is differentiable. The maximum value of $D_{\mathbf u}f(\mathbf x)$ over all unit vectors $\mathbf u$ is $|\nabla f(\mathbf x)|$, and it occurs when $\mathbf u$ has **the same direction as** $\nabla f(\mathbf x)$（假设 $\nabla f(\mathbf x)\neq\mathbf 0$）。

**Proof.** 设 $\theta$ 为 $\nabla f$ 与 $\mathbf u$ 的夹角。由点积的几何公式（[Dot/Cross Products](../Vectors%20and%20Vector%20Functions/Vectors%2C%20the%20Dot%20Product%2C%20and%20the%20Cross%20Product.md)）与 $|\mathbf u|=1$：

$$D_{\mathbf u}f=\nabla f\cdot\mathbf u=|\nabla f|\,|\mathbf u|\cos\theta=|\nabla f|\cos\theta.$$

$\cos\theta$ 的最大值 $1$ 在 $\theta=0$（$\mathbf u$ 与 $\nabla f$ 同向）取得，此时 $D_{\mathbf u}f=|\nabla f|$。$\blacksquare$

**三句话读全表**：

- **最速上升**：方向 $\nabla f/|\nabla f|$，速率 $|\nabla f|$；**最速下降**：方向 $-\nabla f$，速率 $-|\nabla f|$（$\theta=\pi$）。
- **变化率为零**的方向：$\theta=\pi/2$，即 $\mathbf u\perp\nabla f$——正是**沿等值线走**的方向。
- 等高线图直觉：$\nabla f$ 垂直穿过等值线、指向高值一侧；等值线越密 $|\nabla f|$ 越大。

### 2.3 $\nabla f$ is perpendicular to level curves/surfaces

#### Theorem — gradient $\perp$ level set

!!! note "📌 Theorem"
    Let $F$ be differentiable and $S$ the level surface $F(x,y,z)=k$. If $P(x_0,y_0,z_0)\in S$ and $\nabla F(x_0,y_0,z_0)\neq\mathbf 0$, then $\nabla F(x_0,y_0,z_0)$ is **orthogonal to every curve on $S$ through $P$** — hence normal to $S$ at $P$. (同理，二元时 $\nabla f(x_0,y_0)$ 垂直于过该点的等值线 $f(x,y)=k$。)

**Proof.** 设 $C$ 是 $S$ 上过 $P$ 的任一光滑曲线，参数化为 $\mathbf r(t)=\langle x(t),y(t),z(t)\rangle$，$\mathbf r(t_0)=\langle x_0,y_0,z_0\rangle$。因 $C\subseteq S$，恒有

$$F(x(t),\,y(t),\,z(t))=k.$$

两边对 $t$ 求导，左边用 Chain Rule（Case 1 的三元版，$F$ 可微、$x,y,z$ 可导）：

$$\frac{\partial F}{\partial x}\frac{dx}{dt}+\frac{\partial F}{\partial y}\frac{dy}{dt}+\frac{\partial F}{\partial z}\frac{dz}{dt}=0,\qquad\text{i.e.}\qquad \nabla F\cdot\mathbf r'(t)=0.$$

取 $t=t_0$：$\nabla F(x_0,y_0,z_0)\cdot\mathbf r'(t_0)=0$，即 $\nabla F$ 垂直于 $C$ 在 $P$ 处的切向量。$C$ 任意，故 $\nabla F$ 垂直于 $S$ 上过 $P$ 的一切曲线的切向量。$\blacksquare$

### 2.4 Tangent planes to level surfaces (等值面的切平面)

- 由 §2.3，取 $\mathbf n=\nabla F(x_0,y_0,z_0)$ 为法向量（[§12.5](../Vectors%20and%20Vector%20Functions/Lines%2C%20Planes%2C%20and%20Quadric%20Surfaces.md) 的点法式）：

$$F_x(x_0,y_0,z_0)(x-x_0)+F_y(x_0,y_0,z_0)(y-y_0)+F_z(x_0,y_0,z_0)(z-z_0)=0,$$

    **normal line (法线)** 方向即 $\nabla F$：$\dfrac{x-x_0}{F_x}=\dfrac{y-y_0}{F_y}=\dfrac{z-z_0}{F_z}$。

- ***Generalization check***：曲面 $z=f(x,y)$ 可写成等值面 $F(x,y,z)=f(x,y)-z=0$，此时 $F_x=f_x,\ F_y=f_y,\ F_z=-1$，代入上式：

$$f_x(x_0,y_0)(x-x_0)+f_y(x_0,y_0)(y-y_0)-(z-z_0)=0,$$

    正是 [§14.4 的切平面公式](Partial%20Derivatives%20and%20Tangent%20Planes.md)——旧公式是新公式的特例，法向量 $\langle f_x,f_y,-1\rangle$ 的来历也水落石出。

- *Example*：椭球面 $\dfrac{x^2}4+y^2+\dfrac{z^2}9=3$ 在 $(-2,1,-3)$ 处：$\nabla F=\langle\tfrac x2,2y,\tfrac{2z}9\rangle=\langle-1,2,-\tfrac23\rangle$，切平面 $-(x+2)+2(y-1)-\tfrac23(z+3)=0$，化简 $3x-6y+2z+18=0$。

## 常见易错点 / FAQ

!!! warning "⚠️ 易错点"

    - **方向向量忘记单位化**：$D_{\mathbf u}f=\nabla f\cdot\mathbf u$ 只对 $|\mathbf u|=1$ 成立；给 $\mathbf v=\langle2,5\rangle$ 必须先除以 $\sqrt{29}$，否则答案差一个倍数。
    - **树图记账丢路径**：$\partial z/\partial s$ 的项数必须等于中间变量个数；混用 $\dfrac{dz}{dt}$ 与 $\dfrac{\partial z}{\partial t}$（只有一个终端自变量才用 $d$）。
    - **符号混层**：Case 2 中 $\partial z/\partial x$（对中间变量）与 $\partial z/\partial s$（对终端变量）意义不同；建议算完后检查每一项"分子分母相消"的形式一致性。
    - **$dy/dx=-F_x/F_y$ 的负号**与分子分母顺序（$x$ 在上！）最易写反。
    - **梯度垂直的是等值线/等值面，不是图像曲面**：$\nabla f(x_0,y_0)$ 是 $\mathbb R^2$ 中的向量，垂直于等值线；要得到图像 $z=f(x,y)$ 的法向量需换用 $\nabla F=\langle f_x,f_y,-1\rangle$（$F=f-z$）。两者维数都不同。
    - **链式法则的前提是 $f$ 可微**：偏导数存在但不可微时结论可以失效（[§14.4 反例](Partial%20Derivatives%20and%20Tangent%20Planes.md)沿对角线方向导数与点积公式不符）。
    - **"变化率最大"答"方向"还是"数值"要看题**：方向是 $\nabla f/|\nabla f|$，最大速率是 $|\nabla f|$，别答串。

!!! question "❓ 常见问题"

    - *方向导数存在与可微什么关系？* 可微 $\Rightarrow$ 一切方向的方向导数存在且 $=\nabla f\cdot\mathbf u$；反之不然——$f(x,y)=\dfrac{xy^2}{x^2+y^4}$（原点补 $0$）在原点沿一切方向的方向导数都存在，但 $f$ 在原点不连续（见 [§14.2](Functions%20of%20Several%20Variables%2C%20Limits%20and%20Continuity.md)），更不可微。
    - *为什么梯度指向最速上升方向而不是别的？* 因为 $D_{\mathbf u}f=|\nabla f|\cos\theta$——一旦有了点积公式，方向导数关于 $\mathbf u$ 的一切极值行为都由 $\cos\theta$ 决定，这是纯几何。
    - *隐函数求导用老办法（逐项求导解出 $y'$）还是公式？* 公式 $-F_x/F_y$ 更快更不易错，且推广到 $\partial z/\partial x=-F_x/F_z$ 后优势更明显；老办法用于检验。
    - *沿曲线的变化率和方向导数是什么关系？* 沿 $\mathbf r(t)$ 有 $\dfrac{dz}{dt}=\nabla f\cdot\mathbf r'(t)$（Case 1 的向量写法）；当 $|\mathbf r'|=1$（弧长参数，见 [§13.3](../Vectors%20and%20Vector%20Functions/Arc%20Length%2C%20Curvature%2C%20and%20Motion%20in%20Space.md)）时它就是切方向上的方向导数。

## 推荐练习 (Recommended Exercises)

!!! info "✏️ Stewart *Calculus* 9e — §14.5 / §14.6"
    **基础 (Fundamentals)** — 链式法则与梯度的机械功

    - §14.5 **1–13 odd**（Case 1 与 Case 2 直接计算）
    - §14.5 **17–25 odd**（一般版本：画树图、写出链式表达式）
    - §14.6 **3–9 odd**（方向导数：定义与 $\nabla f\cdot\mathbf u$ 公式，含角度给法）
    - §14.6 **11–17 odd**（求梯度并沿指定向量求方向导数——记得单位化）

    **综合 (Consolidation)** — 隐函数、最速方向与切平面

    - §14.5 **27–33 odd**（$dy/dx=-F_x/F_y$ 与 $\partial z/\partial x=-F_x/F_z$）
    - §14.5 **35, 39**（相关变化率应用：温度/生产函数沿路径的变化）
    - §14.6 **21–27 odd**（最大变化率及其方向）、**34, 37**（等高线图/物理语境中的梯度解读）
    - §14.6 **43b**（方向导数的反问题）、**47–51 odd**（等值面的切平面与法线）

    **挑战 (Challenge)**

    - §14.5 **42**（二阶链式法则：对 $\partial^2z/\partial s^2$ 再次施用乘积法则 $+$ 链式法则）
    - §14.6 **57**（切平面族的公共性质证明）、**61**（曲面在何处法向量满足给定条件）

**关联**：[§14.3–14.4](Partial%20Derivatives%20and%20Tangent%20Planes.md)（可微性定义是本篇两大证明的地基；$z=f(x,y)$ 切平面被 §2.4 收编为特例）· [§14.7–14.8](Maxima%2C%20Minima%2C%20and%20Lagrange%20Multipliers.md)（$\nabla f=\lambda\nabla g$ 的几何正来自"梯度 $\perp$ 等值线"）· [§14.1–14.2](Functions%20of%20Several%20Variables%2C%20Limits%20and%20Continuity.md)（等值线/等值面）· [Dot/Cross Products](../Vectors%20and%20Vector%20Functions/Vectors%2C%20the%20Dot%20Product%2C%20and%20the%20Cross%20Product.md)（$\mathbf a\cdot\mathbf b=|\mathbf a||\mathbf b|\cos\theta$）· [3. Arc Length, Curvature, and Motion in Space](../Vectors%20and%20Vector%20Functions/Arc%20Length%2C%20Curvature%2C%20and%20Motion%20in%20Space.md)（沿曲线求导与弧长参数）。
