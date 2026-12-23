---
date: 2026-09-09
tags:
  - math
  - calculus
---

!!! abstract "🔄 Green's Theorem, Curl and Divergence · Stewart §16.4–16.5"
    **Green's Theorem** relates a line integral around a **positively oriented, simple closed curve** $C$ to a **double integral** over the plane region $D$ it encloses: $\oint_C P\,dx+Q\,dy=\iint_D(Q_x-P_y)\,dA$ — an FTC in two dimensions. §16.5 introduces the two derivative operators of vector calculus: ***curl*** $\nabla\times\mathbf F$ (rotation) and ***divergence*** $\nabla\cdot\mathbf F$ (expansion). The two **vector forms** of Green's Theorem, written with $\operatorname{curl}$ and $\operatorname{div}$, are precisely the 2D shadows of **Stokes' Theorem** and the **Divergence Theorem**.

    - 中文：Green 定理 = 「边界上的环路积分 $=$ 内部的二重积分」，是一维 FTC 的二维版。curl 度量**旋转**、div 度量**发散（膨胀）**。（课程顺序：**16.5 在 16.2 之前讲**——curl/div 只是求导运算，不依赖积分，先学不影响。）

## 1. Green's Theorem — §16.4

### 1.1 Orientation convention (定向约定)

- A simple closed curve $C$ has **positive orientation (正定向)** if it is traversed ***counterclockwise*** — i.e. the region $D$ it encloses is always **on the left** as you walk along $C$; $\mathbf r(t)$ traverses $C$ once.
- Notation: $\oint_C P\,dx+Q\,dy$ or $\int_{\partial D}$，其中 ***$\partial D$*** 表示 $D$ 的**正定向边界曲线**。

#### Green's Theorem

!!! note "📌 Theorem — Green's Theorem"
    Let $C$ be a **positively oriented, piecewise-smooth, simple closed curve** in the plane and let $D$ be the region bounded by $C$. If $P$ and $Q$ have continuous partial derivatives on an open region containing $D$, then

    $$\oint_C P\,dx+Q\,dy=\iint_D\left(\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}\right)dA$$

    - 中文：与 FTC $\int_a^b F'\,dx=F(b)-F(a)$ 类比——左边是「边界数据」，右边是「导数在区域上的积分」，只是方程两边写反了方向。**用途双向**：难算的环路积分 → 二重积分；难算的二重积分 → 环路积分。

### 1.2 Proof for simple regions

We prove Green's Theorem when $D$ is a **simple region (both Type I and Type II)**, by proving the two halves separately:

$$\text{(i)}\quad\oint_C P\,dx=-\iint_D\frac{\partial P}{\partial y}\,dA\qquad\qquad\text{(ii)}\quad\oint_C Q\,dy=\iint_D\frac{\partial Q}{\partial x}\,dA$$

**Proof of (i), on a Type I region** $D=\{(x,y)\mid a\le x\le b,\ g_1(x)\le y\le g_2(x)\}$ with $g_1,g_2$ continuous.

*Right-hand side.* By the FTC applied to the inner integral,

$$\iint_D\frac{\partial P}{\partial y}\,dA=\int_a^b\!\!\int_{g_1(x)}^{g_2(x)}\frac{\partial P}{\partial y}(x,y)\,dy\,dx=\int_a^b\Bigl[P\bigl(x,g_2(x)\bigr)-P\bigl(x,g_1(x)\bigr)\Bigr]dx.$$

*Left-hand side.* Decompose $C=C_1\cup C_2\cup(-C_3)\cup(-C_4)$（下边界、右竖边、上边界、左竖边）:

- $C_1$: $y=g_1(x)$, $x$ from $a$ to $b$ ⟹ $\int_{C_1}P\,dx=\int_a^b P(x,g_1(x))\,dx$;
- $C_2,C_4$ are **vertical segments** (可能退化为点)：$x$ 为常数，$dx=0$ ⟹ 积分为 $0$;
- $-C_3$: 上边界 $y=g_2(x)$ 沿正定向是**从右往左**，故 $\int_{-C_3}P\,dx=-\int_{C_3}P\,dx=-\int_a^b P(x,g_2(x))\,dx$.

Adding: $\oint_C P\,dx=\int_a^b\bigl[P(x,g_1(x))-P(x,g_2(x))\bigr]dx=-\iint_D P_y\,dA$. ✔

**Proof of (ii)** is the mirror argument on the Type II description $D=\{h_1(y)\le x\le h_2(y),\ c\le y\le d\}$（左右边界曲线、上下水平段 $dy=0$），giving $\oint_C Q\,dy=\iint_D Q_x\,dA$ ***without*** the minus sign（正定向沿右边界向上、左边界向下，符号恰好为正）。

**Combine.** Since $D$ is both types, add (i) and (ii) to obtain Green's Theorem. $\blacksquare$

- **General regions**：一般区域的证明——切割成有限个 simple regions 后拼接——***证明略，详见 Stewart §16.4***。拼接的原理见下面 §1.4。

### 1.3 Area formulas (面积公式)

Choosing $P,Q$ with $Q_x-P_y=1$ makes the double integral equal the **area** $A=\iint_D 1\,dA$:

- $P=0,\ Q=x$ ⟹ $A=\oint_C x\,dy$；
- $P=-y,\ Q=0$ ⟹ $A=-\oint_C y\,dx$；
- 两式相加除以 $2$：

$$A=\oint_C x\,dy=-\oint_C y\,dx=\frac12\oint_C x\,dy-y\,dx$$

!!! example "✏️ Area of the ellipse $\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}=1$"
    Parametrize $x=a\cos t,\ y=b\sin t,\ 0\le t\le2\pi$（逆时针）。

    $$A=\frac12\oint_C x\,dy-y\,dx=\frac12\int_0^{2\pi}\bigl[(a\cos t)(b\cos t)-(b\sin t)(-a\sin t)\bigr]dt=\frac{ab}2\int_0^{2\pi}dt=\pi ab.$$

    - 中文：***用一维积分算二维面积***——planimeter（求积仪）的数学原理。

### 1.4 Extended versions (推广)

- **Finite unions (有限并)**：若 $D=D_1\cup D_2$ 沿公共边界拼接，对每块用 Green 后相加——**公共边界被沿相反方向走两次，积分抵消**，只剩外边界。由此 Green 定理对一切能切成 simple regions 的区域成立。
- **Regions with holes (带洞区域)**：设 $D$ 的边界由外圈 $C_1$（逆时针）与内圈 $C_2$（**顺时针**）组成——约定始终让 ***$D$ 在行走方向的左侧***。沿连接两圈的割线把 $D$ 切成两个无洞区域，各自用 Green 再相加（割线走两次抵消）：

$$\iint_D\Bigl(\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}\Bigr)dA=\oint_{C_1}P\,dx+Q\,dy+\oint_{C_2}P\,dx+Q\,dy.$$

!!! tip "💡 涡旋场的解释 & 保守判据的补证"
    对 $\mathbf F=\langle -y,x\rangle/(x^2+y^2)$（$P_y=Q_x$ 处处成立、原点除外）：任取包围原点的简单闭曲线 $C$，取小圆 $C'$ 于其内。在两曲线之间的**环形区域**上 $Q_x-P_y=0$，带洞版 Green 给出 $\oint_C\mathbf F\cdot d\mathbf r=\oint_{C'}\mathbf F\cdot d\mathbf r=2\pi$（小圆上直接算）。这解释了它为何不保守——**洞是罪魁**。反之，若定义域单连通且 $P_y=Q_x$，对任意闭路 Green 给 $\oint=0$ ⟹ 与路径无关 ⟹ 保守——这正是 [§16.3](Vector%20Fields%20and%20Line%20Integrals.md) 中充分性定理的证明。

## 2. Curl and Divergence — §16.5

Define the **del operator (nabla, 向量微分算子)** $\nabla=\mathbf i\,\dfrac{\partial}{\partial x}+\mathbf j\,\dfrac{\partial}{\partial y}+\mathbf k\,\dfrac{\partial}{\partial z}$. 它作用于标量得梯度 $\nabla f$；与向量场做「叉积/点积」得 curl 与 div。

### 2.1 Curl (旋度)

!!! note "📌 Definition — curl"
    For $\mathbf F=P\,\mathbf i+Q\,\mathbf j+R\,\mathbf k$ with all partials existing:

    $$\operatorname{curl}\mathbf F=\nabla\times\mathbf F=\begin{vmatrix}\mathbf i&\mathbf j&\mathbf k\\[2pt]\dfrac{\partial}{\partial x}&\dfrac{\partial}{\partial y}&\dfrac{\partial}{\partial z}\\[4pt]P&Q&R\end{vmatrix}=\Bigl(\frac{\partial R}{\partial y}-\frac{\partial Q}{\partial z}\Bigr)\mathbf i+\Bigl(\frac{\partial P}{\partial z}-\frac{\partial R}{\partial x}\Bigr)\mathbf j+\Bigl(\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}\Bigr)\mathbf k$$

    - 中文：**旋度**——用行列式记忆（同叉积，见 [Cross Product](../Vectors%20and%20Vector%20Functions/Vectors%2C%20the%20Dot%20Product%2C%20and%20the%20Cross%20Product.md)）。curl 是***向量场 → 向量场***。

- **Physical interpretation (物理解释)**：流体速度场中，$\operatorname{curl}\mathbf F(x,y,z)$ 指向该点**旋转轴**方向（右手定则），长度 $=$ 旋转快慢的度量——想象放入一只**小桨轮 (paddle wheel)**，它绕 $\operatorname{curl}\mathbf F$ 方向的轴转得最快。$\operatorname{curl}\mathbf F=\mathbf 0$ 的场称 **irrotational (无旋)**。精确版本（环量密度）由 Stokes 定理给出，见 [4. Stokes' Theorem and the Divergence Theorem](Stokes%27%20Theorem%20and%20the%20Divergence%20Theorem.md)。

#### Theorem — $\operatorname{curl}(\nabla f)=\mathbf 0$

!!! note "📌 Theorem"
    If $f$ has continuous second-order partial derivatives, then $\operatorname{curl}(\nabla f)=\mathbf 0$. Hence ***a conservative field is irrotational***: $\mathbf F=\nabla f\Rightarrow\operatorname{curl}\mathbf F=\mathbf 0$.

**Proof.** By direct computation with $\nabla f=\langle f_x,f_y,f_z\rangle$:

$$\operatorname{curl}(\nabla f)=\bigl\langle f_{zy}-f_{yz},\ f_{xz}-f_{zx},\ f_{yx}-f_{xy}\bigr\rangle=\langle0,0,0\rangle=\mathbf 0,$$

each component vanishing by **Clairaut's Theorem** (continuous second partials ⟹ mixed partials equal). $\blacksquare$

- **逆否命题（实用判据）**：$\operatorname{curl}\mathbf F\neq\mathbf 0$ ⟹ $\mathbf F$ ***不保守***。

##### Converse on simply-connected domains

!!! note "📌 Theorem"
    If $\mathbf F$ is defined on **all of $\mathbb R^3$** (more generally, an open **simply-connected** domain), its components have continuous partials, and $\operatorname{curl}\mathbf F=\mathbf 0$, then $\mathbf F$ is conservative.

    - 中文：三维版保守判据，是二维 $P_y=Q_x$ 判据的推广（二维情形恰是 $\operatorname{curl}\mathbf F$ 的 $\mathbf k$ 分量）。证明需 Stokes 定理：闭路积分 $=\iint\operatorname{curl}\mathbf F\cdot d\mathbf S=0$ ⟹ 路径无关 ⟹ 保守。***证明略，详见 Stewart §16.8***。

### 2.2 Divergence (散度)

!!! note "📌 Definition — divergence"
    $$\operatorname{div}\mathbf F=\nabla\cdot\mathbf F=\frac{\partial P}{\partial x}+\frac{\partial Q}{\partial y}+\frac{\partial R}{\partial z}$$

    - 中文：**散度**是***向量场 → 标量场***（对比：curl 得向量）。

- **Physical interpretation**：速度场中 $\operatorname{div}\mathbf F(x_0,y_0,z_0)$ 度量该点附近流体**单位体积的净流出率**——$\operatorname{div}>0$：源 (source)，流体在膨胀流出；$\operatorname{div}<0$：汇 (sink)。$\operatorname{div}\mathbf F=0$ 的场称 **incompressible (不可压缩)**。精确版本（通量密度）由散度定理给出。

#### Theorem — $\operatorname{div}(\operatorname{curl}\mathbf F)=0$

!!! note "📌 Theorem"
    If $\mathbf F=P\,\mathbf i+Q\,\mathbf j+R\,\mathbf k$ has continuous second-order partials, then $\operatorname{div}(\operatorname{curl}\mathbf F)=0$.

**Proof.**

$$\operatorname{div}(\operatorname{curl}\mathbf F)=\frac{\partial}{\partial x}\Bigl(\frac{\partial R}{\partial y}-\frac{\partial Q}{\partial z}\Bigr)+\frac{\partial}{\partial y}\Bigl(\frac{\partial P}{\partial z}-\frac{\partial R}{\partial x}\Bigr)+\frac{\partial}{\partial z}\Bigl(\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}\Bigr)$$

$$=\bigl(R_{yx}-R_{xy}\bigr)+\bigl(P_{zy}-P_{yz}\bigr)+\bigl(Q_{xz}-Q_{zx}\bigr)=0$$

by Clairaut's Theorem applied to each pair. $\blacksquare$

- **用途**：若 $\operatorname{div}\mathbf G\neq0$，则 $\mathbf G$ ***不可能***写成某个场的旋度 $\mathbf G=\operatorname{curl}\mathbf F$。
- 类比记忆：$\operatorname{curl}\circ\nabla=\mathbf 0$ 与 $\operatorname{div}\circ\operatorname{curl}=0$，如同 $\nabla\times(\nabla f)=\mathbf 0$（平行向量叉积为零）与 $\nabla\cdot(\nabla\times\mathbf F)=0$（混合积含重复向量）——形式类比，帮助记忆但**不构成证明**。

### 2.3 Laplace operator (拉普拉斯算子)

$$\operatorname{div}(\nabla f)=\nabla\cdot\nabla f=\nabla^2 f=\frac{\partial^2f}{\partial x^2}+\frac{\partial^2f}{\partial y^2}+\frac{\partial^2f}{\partial z^2}$$

- ***Laplace operator*** $\nabla^2$；方程 $\nabla^2f=0$ 为 **Laplace's equation (拉普拉斯方程)**，其解称调和函数。对向量场按分量作用：$\nabla^2\mathbf F=\nabla^2P\,\mathbf i+\nabla^2Q\,\mathbf j+\nabla^2R\,\mathbf k$。

### 2.4 Vector forms of Green's Theorem (Green 定理的两种向量形式)

Regard a plane field $\mathbf F=\langle P,Q\rangle$ as $\mathbf F=P\,\mathbf i+Q\,\mathbf j+0\,\mathbf k$. Then $\operatorname{curl}\mathbf F=(Q_x-P_y)\,\mathbf k$, so $(\operatorname{curl}\mathbf F)\cdot\mathbf k=Q_x-P_y$ and Green's Theorem reads

$$\oint_C\mathbf F\cdot d\mathbf r=\iint_D(\operatorname{curl}\mathbf F)\cdot\mathbf k\,dA\qquad\text{(tangential form, 环量形式)}$$

- 中文：左边是 $\mathbf F$ 沿边界的**环量 (circulation)** $\oint\mathbf F\cdot\mathbf T\,ds$——这是 **Stokes 定理**的平面特例。

**Normal form (法向形式) — derivation.** Let $\mathbf r(t)=\langle x(t),y(t)\rangle$, $a\le t\le b$, positively oriented. The unit tangent is $\mathbf T=\langle x',y'\rangle/|\mathbf r'|$; rotating it $90^\circ$ **clockwise** gives the **outward unit normal (单位外法向量)**

$$\mathbf n(t)=\frac{1}{|\mathbf r'(t)|}\bigl\langle y'(t),\,-x'(t)\bigr\rangle$$

（逆时针行走时 $D$ 在左侧，$\mathbf n$ 指向右侧即外侧）。Then

$$\oint_C\mathbf F\cdot\mathbf n\,ds=\int_a^b\frac{P\,y'(t)-Q\,x'(t)}{|\mathbf r'(t)|}\,|\mathbf r'(t)|\,dt=\int_a^b\bigl(P\,y'-Q\,x'\bigr)dt=\oint_C P\,dy-Q\,dx.$$

Apply Green's Theorem to the 1-form $-Q\,dx+P\,dy$（即把 Green 中的 "$P$" 换成 $-Q$、"$Q$" 换成 $P$）:

$$\oint_C P\,dy-Q\,dx=\iint_D\Bigl(\frac{\partial P}{\partial x}-\frac{\partial(-Q)}{\partial y}\Bigr)dA=\iint_D\Bigl(\frac{\partial P}{\partial x}+\frac{\partial Q}{\partial y}\Bigr)dA.$$

Hence

$$\oint_C\mathbf F\cdot\mathbf n\,ds=\iint_D\operatorname{div}\mathbf F\,dA\qquad\text{(normal form, 通量形式)}\qquad\blacksquare$$

!!! tip "🔑 两种形式 = 两大定理的预告"

    - **切向形式**（环量 $=$ curl 的积分）→ 升维成 ***Stokes' Theorem***；
    - **法向形式**（边界通量 $=$ div 的积分）→ 升维成 ***Divergence Theorem***。
    - 中文：记住这张对照表，第 16 章后半章就只是「把 $D$ 换成曲面/立体」而已。

## 常见易错点 / FAQ

!!! warning "⚠️ 易错点"

    - **定向**：Green 定理默认 $C$ ***逆时针（正定向）***。题目若给顺时针曲线，结果**变号**。带洞区域内圈要顺时针（区域始终在左手边）。
    - **曲线必须封闭**：$C$ 不闭合时不能直接用 Green——可**补一段线段**使其闭合，用 Green 算整体，再减去补线段上的积分。
    - **$P,Q$ 必须在整个 $D$ 上 $C^1$**：只在曲线上有定义不够！涡旋场 $\langle -y,x\rangle/(x^2+y^2)$ 沿单位圆不能用 Green（原点是奇点，在 $D$ 内），$\oint=2\pi\neq\iint 0\,dA$。
    - **curl/div 结果的类型**：curl 是**向量**、div 是**标量**——写出 $\operatorname{div}\mathbf F=\langle\cdots\rangle$ 即刻返工。
    - **行列式展开 $\mathbf j$ 分量的负号**：$\operatorname{curl}$ 的 $\mathbf j$ 分量是 $P_z-R_x$（注意顺序），最常抄错。
    - **$\operatorname{curl}\mathbf F=\mathbf 0$ ⟹ 保守**需要定义域单连通（如全空间 $\mathbb R^3$）；带「洞轴」的区域（如去掉 $z$ 轴）不行。

!!! question "❓ 常见问题"

    - *Green 定理和 FTC 到底哪里像？* 都是「**导数在区域内部的积分 $=$ 原函数在边界上的数据**」：FTC 的边界是两个端点，Green 的边界是一条闭曲线。
    - *什么时候该用 Green 换方向算？* 环路积分被积式复杂但 $Q_x-P_y$ 简单（常见：抵消成常数）→ 用 Green 化为二重积分；反之二重积分难、边界参数化容易 → 反向使用（如面积公式）。
    - *无旋 (irrotational) 与不可压缩 (incompressible) 是一回事吗？* 不是：无旋指 $\operatorname{curl}\mathbf F=\mathbf 0$（不打转），不可压缩指 $\operatorname{div}\mathbf F=0$（不膨胀）。二者独立，可各自成立或都不成立。
    - *为什么 $\operatorname{div}(\operatorname{curl}\mathbf F)=0$ 有用？* 它是「$\mathbf G$ 能否写成 curl」的**必要条件**，如同 $P_y=Q_x$ 是「能否写成梯度」的必要条件——两条平行的障碍定理。

## 推荐练习 (Recommended Exercises)

!!! info "✏️ Stewart *Calculus* 9e — §16.4 / §16.5（课程指定题目）"
    **基础 (Fundamentals)** — 两边都会算，公式用正确

    - §16.4 **1–4**（同一积分分别直接算与用 Green 算，***验证定理***，必做）
    - §16.4 **5–10**（用 Green 计算环路积分：标准正向用法）
    - §16.5 **1–8**（求 curl 与 div：行列式展开的手感）

    **综合 (Consolidation)** — 定理的双向使用与保守判据

    - §16.4 **11–14**（用 Green 处理更复杂的场与区域）
    - §16.5 **9–12**（由向量场图形判断 div/curl 的正负零）
    - §16.5 **13–18**（用 $\operatorname{curl}\mathbf F=\mathbf 0$ 判保守并求势函数，衔接 §16.3）
    - §16.5 **19**（能否写成 $\operatorname{curl}\mathbf G$：用 $\operatorname{div}$ 障碍）

    **挑战 (Challenge)**

    - §16.4 **17**（用 Green 求变力沿闭路做的功）、**21**（面积公式的应用）
    - §16.5 **22**、**25–27**（∇ 运算恒等式的证明：乘积法则族，练符号功夫）

**关联**：[1. Vector Fields and Line Integrals](Vector%20Fields%20and%20Line%20Integrals.md)（保守判据在此补上充分性证明）· [4. Stokes' Theorem and the Divergence Theorem](Stokes%27%20Theorem%20and%20the%20Divergence%20Theorem.md)（两种向量形式的三维升级）· [3. Surface Integrals](Surface%20Integrals.md) · [1. Double Integrals](../Multiple%20Integrals/Double%20Integrals.md)（$\iint_D dA$ 的计算，Type I/II 区域）· [Dot/Cross Products](../Vectors%20and%20Vector%20Functions/Vectors%2C%20the%20Dot%20Product%2C%20and%20the%20Cross%20Product.md)（curl 的行列式记忆法）。
