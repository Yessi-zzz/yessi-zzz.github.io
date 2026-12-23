---
date: 2026-09-09
tags:
  - math
  - calculus
---

!!! abstract "🌐 Surface Integrals · Stewart §16.6–16.7"
    A **parametric surface** $\mathbf r(u,v)$ is the 2-parameter analogue of a parametric curve; its **normal vector** $\mathbf r_u\times\mathbf r_v$ gives tangent planes and the area element $dS=|\mathbf r_u\times\mathbf r_v|\,dA$. A **surface integral** $\iint_S f\,dS$ integrates a scalar over a surface (mass of a sheet), and a **flux integral** $\iint_S\mathbf F\cdot d\mathbf S$ integrates the normal component of a vector field over an **oriented** surface (fluid crossing a membrane). These are the surface analogues of $\int_C f\,ds$ and $\int_C\mathbf F\cdot d\mathbf r$.

    - 中文：曲线积分的「曲面版」：$ds=|\mathbf r'|\,dt$ 升级为 $dS=|\mathbf r_u\times\mathbf r_v|\,dA$，切向量 $\mathbf T$ 升级为法向量 $\mathbf n$。课程大纲只列了 §16.7，但 §16.6 的**参数化机器**是它的先决条件，故一并整理于此。

## 1. Parametric Surfaces (参数曲面) — §16.6

!!! note "📌 Definition — parametric surface"
    Let $\mathbf r(u,v)=x(u,v)\,\mathbf i+y(u,v)\,\mathbf j+z(u,v)\,\mathbf k$ be a vector-valued function defined on a region $D$ in the *$uv$*-plane. The set of all points $(x,y,z)$ with

    $$x=x(u,v),\quad y=y(u,v),\quad z=z(u,v),\qquad (u,v)\in D$$

    is a **parametric surface** *$S$*; the equations are its **parametric equations**.

    - 中文：曲线用**一个**参数 $t$ 扫出一维对象；曲面用**两个**参数 $(u,v)$ 扫出二维对象——$\mathbf r$ 把平面区域 $D$「贴」成空间中的曲面。

- **Grid curves (网格曲线)**：固定 $u=u_0$ 得曲线 $\mathbf r(u_0,v)$，固定 $v=v_0$ 得 $\mathbf r(u,v_0)$——两族网格曲线织出曲面（绘图软件画的就是它们）。
- **常用参数化**：
    - **Graph (函数图像)** $z=f(x,y)$：$\mathbf r(x,y)=\langle x,\,y,\,f(x,y)\rangle$，$(x,y)\in D$——***$x,y$ 自己当参数***。
    - **Sphere (球面)** $x^2+y^2+z^2=a^2$：借球坐标

        $$\mathbf r(\phi,\theta)=\langle a\sin\phi\cos\theta,\ a\sin\phi\sin\theta,\ a\cos\phi\rangle,\quad 0\le\phi\le\pi,\ 0\le\theta\le2\pi.$$

    - **Cylinder (柱面)** $x^2+y^2=a^2$：$\mathbf r(\theta,z)=\langle a\cos\theta,\ a\sin\theta,\ z\rangle$。
    - **Surface of revolution (旋转曲面)**：$y=f(x)\ge0$ 绕 $x$ 轴旋转：$\mathbf r(x,\theta)=\langle x,\ f(x)\cos\theta,\ f(x)\sin\theta\rangle$。
    - **Plane** through $\mathbf r_0$ containing vectors $\mathbf a,\mathbf b$：$\mathbf r(u,v)=\mathbf r_0+u\,\mathbf a+v\,\mathbf b$。

### 1.1 Tangent planes (切平面)

Fix $(u_0,v_0)$. The two grid curves through the point have tangent vectors

$$\mathbf r_u=\frac{\partial x}{\partial u}\,\mathbf i+\frac{\partial y}{\partial u}\,\mathbf j+\frac{\partial z}{\partial u}\,\mathbf k,\qquad \mathbf r_v=\frac{\partial x}{\partial v}\,\mathbf i+\frac{\partial y}{\partial v}\,\mathbf j+\frac{\partial z}{\partial v}\,\mathbf k$$

!!! note "📌 Definition — smooth surface & normal vector"
    $S$ is **smooth (光滑)** if $\mathbf r_u\times\mathbf r_v\neq\mathbf 0$ on the interior of $D$ (no corners or creases). Then $\mathbf r_u\times\mathbf r_v$ is a **normal vector (法向量)** to $S$, and the **tangent plane** at $\mathbf r(u_0,v_0)$ is the plane through that point with normal $\mathbf r_u\times\mathbf r_v$.

    - 中文：$\mathbf r_u,\mathbf r_v$ 是两条网格曲线的切向量，都躺在切平面里；它们的**叉积**同时垂直于两者，故为法向量——写切平面方程即回到 [1. Lines, Planes, and Quadric Surfaces](../Vectors%20and%20Vector%20Functions/Lines%2C%20Planes%2C%20and%20Quadric%20Surfaces.md) 的「一点 $+$ 法向量」。

### 1.2 Surface area (曲面面积)

**Justification (推导)**：把 $D$ 切成小矩形 $R_{ij}$（边长 $\Delta u,\Delta v$），其像是曲面上的小「补丁」$S_{ij}$。补丁由角点出发的两条边近似为向量 $\mathbf r_u\,\Delta u$ 与 $\mathbf r_v\,\Delta v$（线性近似），故补丁面积近似为这**平行四边形**的面积：

$$\Delta S_{ij}\approx\bigl|(\mathbf r_u\,\Delta u)\times(\mathbf r_v\,\Delta v)\bigr|=|\mathbf r_u\times\mathbf r_v|\,\Delta u\,\Delta v.$$

Summing and taking limits gives the double integral definition:

!!! note "📌 Definition — surface area"
    If a smooth surface $S$ is given by $\mathbf r(u,v)$, $(u,v)\in D$, covered just once, then

    $$A(S)=\iint_D|\mathbf r_u\times\mathbf r_v|\,dA$$

    - 中文：与弧长 $L=\int_a^b|\mathbf r'(t)|\,dt$ 完全平行——**切向量长度 → 法向量长度，单参数 → 双参数**。

**Graph case (图像情形).** For $z=f(x,y)$, take $\mathbf r(x,y)=\langle x,y,f(x,y)\rangle$. Then $\mathbf r_x=\langle 1,0,f_x\rangle$, $\mathbf r_y=\langle 0,1,f_y\rangle$, and

$$\mathbf r_x\times\mathbf r_y=\begin{vmatrix}\mathbf i&\mathbf j&\mathbf k\\1&0&f_x\\0&1&f_y\end{vmatrix}=-f_x\,\mathbf i-f_y\,\mathbf j+\mathbf k,\qquad |\mathbf r_x\times\mathbf r_y|=\sqrt{1+f_x^2+f_y^2}.$$

Hence

$$A(S)=\iint_D\sqrt{1+\Bigl(\frac{\partial z}{\partial x}\Bigr)^2+\Bigl(\frac{\partial z}{\partial y}\Bigr)^2}\,dA\qquad\blacksquare$$

- 中文：与单变量弧长公式 $\int\sqrt{1+(f')^2}\,dx$ 神似——***这个 $\langle -f_x,-f_y,1\rangle$ 会在通量公式里再次出场***，务必记住。

!!! example "✏️ Area of a sphere of radius $a$"
    用球面参数化 $\mathbf r(\phi,\theta)$（见 §1）。直接计算叉积：

    $$\mathbf r_\phi\times\mathbf r_\theta=\bigl\langle a^2\sin^2\phi\cos\theta,\ a^2\sin^2\phi\sin\theta,\ a^2\sin\phi\cos\phi\bigr\rangle,\qquad\bigl|\mathbf r_\phi\times\mathbf r_\theta\bigr|=a^2\sin\phi$$

    （$\phi\in[0,\pi]$ 时 $\sin\phi\ge0$，开根号无需绝对值）。故

    $$A(S)=\int_0^{2\pi}\!\!\int_0^\pi a^2\sin\phi\,d\phi\,d\theta=a^2\cdot2\pi\cdot\bigl[-\cos\phi\bigr]_0^\pi=4\pi a^2.$$

    - 中文：$|\mathbf r_\phi\times\mathbf r_\theta|=a^2\sin\phi$ 是本章**最常用的模长**，后面标量面积分与通量都会反复用到。

## 2. Surface Integrals of Scalar Functions (第一类曲面积分) — §16.7

!!! note "📌 Definition — surface integral"
    Divide $S$ into patches $S_{ij}$ with areas $\Delta S_{ij}$ and sample points $P_{ij}^*$. The **surface integral of $f$ over $S$** is

    $$\iint_S f(x,y,z)\,dS=\lim\sum_{i,j}f(P_{ij}^*)\,\Delta S_{ij}=\iint_D f\bigl(\mathbf r(u,v)\bigr)\,\bigl|\mathbf r_u\times\mathbf r_v\bigr|\,dA$$

    - 中文：面积微元 $dS=|\mathbf r_u\times\mathbf r_v|\,dA$。计算流程：***参数化 → 代入 $f$ → 乘 $|\mathbf r_u\times\mathbf r_v|$ → 化为 $D$ 上二重积分***。$f\equiv1$ 时退化为面积 $A(S)$。

- **Graph formula**：对 $z=g(x,y)$，

    $$\iint_S f\,dS=\iint_D f\bigl(x,y,g(x,y)\bigr)\sqrt{1+g_x^2+g_y^2}\,dA.$$

- **Physical meaning**：$\rho(x,y,z)$ 为薄板面密度时，质量 $m=\iint_S\rho\,dS$，质心 $\bar x=\frac1m\iint_S x\rho\,dS$ 等。
- **Piecewise surfaces**：$S=S_1\cup\cdots\cup S_n$（如立方体六个面）时各片分别算再相加。

!!! example "✏️ Sphere parametrization — compute $\iint_S x^2\,dS$, $S:x^2+y^2+z^2=1$"
    用球面参数化 $\mathbf r(\phi,\theta)$（$a=1$）。计算叉积得

    $$\mathbf r_\phi\times\mathbf r_\theta=\bigl\langle \sin^2\phi\cos\theta,\ \sin^2\phi\sin\theta,\ \sin\phi\cos\phi\bigr\rangle,\qquad|\mathbf r_\phi\times\mathbf r_\theta|=\sin\phi$$

    （一般球面 $a^2\sin\phi$——***背下来***，出场率极高）。于是

    $$\iint_S x^2\,dS=\int_0^{2\pi}\!\!\int_0^\pi(\sin\phi\cos\theta)^2\sin\phi\,d\phi\,d\theta=\int_0^{2\pi}\cos^2\theta\,d\theta\int_0^\pi\sin^3\phi\,d\phi=\pi\cdot\frac43=\frac{4\pi}3.$$

    - 中文：被积函数可分离时拆成两个单变量积分相乘，省时。

## 3. Oriented Surfaces (定向曲面)

!!! note "📌 Definition — orientation"
    A surface $S$ is **orientable (可定向)** if it has two sides, i.e. one can choose a **unit normal vector** $\mathbf n$ varying continuously over $S$. The choice of $\mathbf n$ is an **orientation**; every orientable surface has exactly **two** orientations ($\mathbf n$ and $-\mathbf n$).

    - For a parametric surface, the induced orientation is $\mathbf n=\dfrac{\mathbf r_u\times\mathbf r_v}{|\mathbf r_u\times\mathbf r_v|}$; for a graph $z=g(x,y)$ this is the **upward** orientation（$\mathbf k$ 分量为 $+1>0$）。
    - For a **closed surface (闭曲面)** — the boundary of a solid region — the convention is that **positive orientation = outward normal (正定向 $=$ 外法向)**。

!!! warning "⚠️ Möbius strip (莫比乌斯带) — a non-orientable surface"
    把纸条扭半圈再粘起来：只有**一个面**。沿中线把 $\mathbf n$ 连续搬运一圈，回到出发点时 $\mathbf n$ 变成了 $-\mathbf n$——矛盾，故***无法定向***，通量积分对它无意义。本章一切通量结论都默认曲面可定向。

## 4. Flux Integrals (通量积分 / 第二类曲面积分)

**Motivation**：流体密度 $\rho$、速度场 $\mathbf v$ 穿过曲面 $S$：小补丁上单位时间流过的质量 $\approx\rho\,\mathbf v\cdot\mathbf n\,\Delta S$（只有**法向分量**穿过曲面），求和取极限得 $\iint_S\rho\mathbf v\cdot\mathbf n\,dS$。

!!! note "📌 Definition — surface integral of a vector field (flux)"
    If $\mathbf F$ is a continuous vector field on an oriented surface $S$ with unit normal $\mathbf n$, the **flux of $\mathbf F$ across $S$** is

    $$\iint_S\mathbf F\cdot d\mathbf S=\iint_S\mathbf F\cdot\mathbf n\,dS$$

    - 中文：与 $\int_C\mathbf F\cdot d\mathbf r=\int_C\mathbf F\cdot\mathbf T\,ds$ 对照：曲线积分取**切向**分量、曲面积分取**法向**分量。

**Computation formula.** With $\mathbf n=\dfrac{\mathbf r_u\times\mathbf r_v}{|\mathbf r_u\times\mathbf r_v|}$ and $dS=|\mathbf r_u\times\mathbf r_v|\,dA$, ***the magnitudes cancel***:

$$\iint_S\mathbf F\cdot d\mathbf S=\iint_D\mathbf F\bigl(\mathbf r(u,v)\bigr)\cdot\bigl(\mathbf r_u\times\mathbf r_v\bigr)\,dA$$

!!! tip "🔑 不需要再除以 $|\mathbf r_u\times\mathbf r_v|$"
    单位化的 $1/|\mathbf r_u\times\mathbf r_v|$ 与 $dS$ 里的 $|\mathbf r_u\times\mathbf r_v|$ **恰好抵消**——直接用***未单位化***的法向量 $\mathbf r_u\times\mathbf r_v$ 点乘即可。多除一次是最常见的计算错误。

**Graph case — derivation.** For $z=g(x,y)$ with **upward** orientation and $\mathbf F=\langle P,Q,R\rangle$: using $\mathbf r_x\times\mathbf r_y=\langle -g_x,-g_y,1\rangle$ from §1.2,

$$\iint_S\mathbf F\cdot d\mathbf S=\iint_D\langle P,Q,R\rangle\cdot\langle -g_x,-g_y,1\rangle\,dA=\iint_D\Bigl(-P\,\frac{\partial g}{\partial x}-Q\,\frac{\partial g}{\partial y}+R\Bigr)dA\qquad\blacksquare$$

（向下定向则整体变号。）

- **Physical meanings**：
    - **Fluid flux**：$\iint_S\rho\mathbf v\cdot d\mathbf S=$ 单位时间穿过 $S$ 的质量（流量）。
    - **Electric flux & Gauss's Law (高斯定律)**：电场 $\mathbf E$ 穿过闭曲面的通量 $\iint_S\mathbf E\cdot d\mathbf S=Q/\varepsilon_0$，$Q$ 为曲面所围净电荷——静电学的基本定律之一，也是散度定理最著名的应用场景。
    - **Heat flow**：热流场 $\mathbf F=-K\nabla u$（$u$ 为温度），$\iint_S\mathbf F\cdot d\mathbf S=$ 单位时间流过 $S$ 的热量。

!!! example "✏️ Graph-case flux — $\mathbf F=\langle y,\,x,\,z\rangle$ across $S:z=1-x^2-y^2$, $z\ge0$, upward"
    Here $g(x,y)=1-x^2-y^2$, so $g_x=-2x$, $g_y=-2y$, and $D$ is the unit disk $x^2+y^2\le1$. By the graph formula,

    $$\iint_S\mathbf F\cdot d\mathbf S=\iint_D\bigl(-y(-2x)-x(-2y)+z\bigr)dA=\iint_D\bigl(4xy+1-x^2-y^2\bigr)dA.$$

    Switch to polar coordinates（$\iint 4xy\,dA=0$ 由对称性，或积 $\sin\theta\cos\theta$ 得 $0$）:

    $$=\int_0^{2\pi}\!\!\int_0^1\bigl(1-r^2\bigr)\,r\,dr\,d\theta=2\pi\Bigl(\frac12-\frac14\Bigr)=\frac{\pi}2.$$

    - 中文：流程三步——**求 $g_x,g_y$ → 套 $\iint_D(-Pg_x-Qg_y+R)\,dA$ → 极坐标算二重积分**。若题目要"向下"定向，答案取负。

!!! tip "💡 闭曲面分片算通量"
    立方体、圆柱（侧面 $+$ 上下底）等分片曲面：每片单独参数化、单独检查法向是否**指向外**（不对就变号），最后相加。平面片的法向量往往可以直接看出（如上底 $\mathbf n=\mathbf k$、下底 $\mathbf n=-\mathbf k$），不必套叉积公式。

## 常见易错点 / FAQ

!!! warning "⚠️ 易错点"

    - **通量的符号取决于所选法向**：换定向整体变号。题目说 "upward / outward" 时，务必检查你算出的 $\mathbf r_u\times\mathbf r_v$ 的 $\mathbf k$ 分量（或径向分量）符号，不符就加负号。
    - **通量公式不要重复除模长**：$\iint_D\mathbf F\cdot(\mathbf r_u\times\mathbf r_v)\,dA$ 已经完整——$\mathbf n$ 的单位化因子与 $dS$ 的伸缩因子抵消，***不需要额外的 $|\mathbf r_u\times\mathbf r_v|$***。
    - **标量面积分别忘乘 $|\mathbf r_u\times\mathbf r_v|$**：$dS\neq dA$！（与 $ds\neq dt$ 同源的错误。）
    - **参数区域 $D$ 要写对**：球面是 $0\le\phi\le\pi$（不是 $2\pi$）；半球、被柱面截出的部分等都要重新确定 $D$。
    - **曲面只能被参数化覆盖一次**：$\theta$ 跑 $0$ 到 $4\pi$ 会把面积算成两倍。
    - **闭曲面正定向 $=$ 外法向**：对下底、内壁等片，"向上/径向朝里"可能恰恰是**朝内**，需逐片判断。

!!! question "❓ 常见问题"

    - *$\iint_S f\,dS$ 与 $\iint_S\mathbf F\cdot d\mathbf S$ 什么关系？* 后者 $=\iint_S(\mathbf F\cdot\mathbf n)\,dS$，即把标量函数取为法向分量 $\mathbf F\cdot\mathbf n$ 的第一类积分；前者无关定向，后者依赖定向。
    - *graph 情形的 $\sqrt{1+g_x^2+g_y^2}$ 从哪来？* 就是 $|\mathbf r_x\times\mathbf r_y|=|\langle-g_x,-g_y,1\rangle|$——「斜着的补丁比投影大」的伸缩因子，类比弧长的 $\sqrt{1+(f')^2}$。
    - *为什么球面的 $dS=a^2\sin\phi\,d\phi\,d\theta$？* 直接计算 $|\mathbf r_\phi\times\mathbf r_\theta|=a^2\sin\phi$；几何上纬线圈半径 $a\sin\phi$ 越靠极点越小。这也解释了球坐标体积元 $\rho^2\sin\phi$ 的由来（见 [3. Triple Integrals](../Multiple%20Integrals/Triple%20Integrals.md)）。
    - *定向曲面为什么重要？* 通量问「往哪边流了多少」，没有"哪边"（如 Möbius 带）问题本身就不成立；Stokes/散度定理的等式两边也都靠定向约定配对。

## 推荐练习 (Recommended Exercises)

!!! info "✏️ Stewart *Calculus* 9e — §16.6 / §16.7"
    **基础 (Fundamentals)** — 参数化与标量面积分

    - §16.6 **1–5**（识别参数曲面、找网格曲线；***课程未布置，自选***）
    - §16.6 **19–25 奇数题**（给曲面找参数表示：本章一切计算的入口；课程未布置，自选）
    - §16.7 **9–12**（标量面积分：练 $dS=|\mathbf r_u\times\mathbf r_v|\,dA$ 的完整流程）

    **综合 (Consolidation)** — 通量积分

    - §16.6 **33**（参数曲面的切平面；课程未布置，自选）
    - §16.7 **23–24**、**26**、**28**（各类曲面上的 $\iint_S\mathbf F\cdot d\mathbf S$：graph、球面、分片闭曲面）

    **挑战 (Challenge)**

    - §16.6 **39**（用 $A(S)=\iint_D|\mathbf r_u\times\mathbf r_v|\,dA$ 求面积；课程未布置，自选）
    - §16.7 **29**、**31–32**（更复杂的通量与物理应用）
    - §16.7 **37**（质量/质心型综合题）

**关联**：[1. Vector Fields and Line Integrals](Vector%20Fields%20and%20Line%20Integrals.md)（$ds\to dS$、$\mathbf T\to\mathbf n$ 的平行结构）· [4. Stokes' Theorem and the Divergence Theorem](Stokes%27%20Theorem%20and%20the%20Divergence%20Theorem.md)（通量积分在两大定理中登场）· [2. Green's Theorem, Curl and Divergence](Green%27s%20Theorem%2C%20Curl%20and%20Divergence.md) · [1. Lines, Planes, and Quadric Surfaces](../Vectors%20and%20Vector%20Functions/Lines%2C%20Planes%2C%20and%20Quadric%20Surfaces.md)（法向量与切平面）· [Dot/Cross Products](../Vectors%20and%20Vector%20Functions/Vectors%2C%20the%20Dot%20Product%2C%20and%20the%20Cross%20Product.md)（叉积面积 $=$ 平行四边形）· [1. Double Integrals](../Multiple%20Integrals/Double%20Integrals.md)（一切面积分最终化为 $D$ 上的二重积分）。
