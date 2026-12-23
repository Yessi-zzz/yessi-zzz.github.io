---
date: 2026-08-08
tags:
  - math
  - calculus
---

!!! abstract "🧭 Vector Functions and Their Calculus · Stewart §13.1–13.2"
    A **vector function** $\mathbf r(t)=\langle f(t),g(t),h(t)\rangle$ takes a real number and returns a **vector**. Its tip traces a **space curve** as $t$ varies. The central theme of this note: ***everything reduces to the components*** — limits, continuity, derivatives, and integrals of $\mathbf r$ are all computed **componentwise**, so the entire single-variable calculus toolkit carries over.

    - 中文：向量函数把实数映为向量，其终点随 $t$ 变化扫出**空间曲线**。核心思想是***逐分量化归***——极限、连续、导数、积分全都按分量逐个计算，因此单变量微积分的全部工具可以直接搬过来。
    - 补充（2026-09-23，2026-10-13 按第 9 版更正编号）：§3.2 增加教材例 7（抛物面与平面的交线，投影到 $xz$ 平面）、§13.1 习题 52（取坐标为参数的交线参数化），以及计算机绘制的空间曲线（图 8 环面螺线、图 9 三叶结、例 8 三次扭曲线）。

## 1. Vector-Valued Functions (向量值函数)

!!! note "📌 Definition"
    A **vector-valued function** (or **vector function**) is a function whose **domain is a set of real numbers** and whose **range is a set of vectors**. Writing

    $$\mathbf r(t)=\langle f(t),\,g(t),\,h(t)\rangle=f(t)\,\mathbf i+g(t)\,\mathbf j+h(t)\,\mathbf k,$$

    the real-valued functions $f,g,h$ are the **component functions (分量函数)** of $\mathbf r$.

    - 中文：定义域是**实数集**、值域是**向量集**的函数。习惯用 $t$ 作自变量，因为在多数应用中它代表**时间**。

- **Domain convention (定义域约定)**：$\mathbf r$ 的定义域是使**所有分量都有定义**的 $t$ 的集合——即各分量定义域的**交集**。
    - *Example*：$\mathbf r(t)=\langle t^3,\ \ln(3-t),\ \sqrt t\,\rangle$ 需要 $3-t>0$ 且 $t\ge0$，故定义域为 $[0,3)$。

## 2. Limits and Continuity (极限与连续)

!!! note "📌 Definition — limit of a vector function"
    If $\mathbf r(t)=\langle f(t),g(t),h(t)\rangle$, then

    $$\lim_{t\to a}\mathbf r(t)=\Bigl\langle \lim_{t\to a}f(t),\ \lim_{t\to a}g(t),\ \lim_{t\to a}h(t)\Bigr\rangle$$

    provided the limits of the component functions exist.

    - 中文：向量函数的极限**按分量取极限**。几何上等价于说：$\mathbf r(t)$ 的**长度和方向**都趋于极限向量 $\mathbf L$ 的长度和方向。

!!! note "📌 Definition — continuity"
    $\mathbf r$ is **continuous at $a$** if $\displaystyle\lim_{t\to a}\mathbf r(t)=\mathbf r(a)$.

    - 由上面的定义立得：***$\mathbf r$ 在 $a$ 连续 $\iff$ 三个分量函数都在 $a$ 连续。***

- Limits of vector functions obey the **same laws** as limits of real-valued functions (sum, scalar multiple, dot/cross product), since each law reduces to the componentwise statement.

## 3. Space Curves (空间曲线)

!!! note "📌 Definition"
    If $f,g,h$ are continuous on an interval $I$, the set $C$ of all points $(x,y,z)$ with

    $$x=f(t),\qquad y=g(t),\qquad z=h(t),\qquad t\in I$$

    is a **space curve (空间曲线)**; these are its **parametric equations** and $t$ is the **parameter**.

    - 中文：可以把 $C$ 想成一个**运动质点的轨迹**——时刻 $t$ 的位置是 $(f(t),g(t),h(t))$。此时 $\mathbf r(t)$ 就是该点的**位置向量 (position vector)**，曲线由 $\mathbf r(t)$ 的**终点扫出**。

***任何连续的向量函数都定义一条空间曲线，反之亦然*** —— 这是向量函数与空间曲线之间的基本对应。

### 3.1 The helix (螺旋线)

$$\mathbf r(t)=\cos t\,\mathbf i+\sin t\,\mathbf j+t\,\mathbf k$$

Since $x^2+y^2=\cos^2t+\sin^2t=1$, the curve lies on the **circular cylinder** $x^2+y^2=1$. The projection onto the $xy$-plane goes counterclockwise around the unit circle, while $z=t$ increases steadily — so the curve **spirals upward** around the cylinder.

- 中文：**螺旋线**。投影在 $xy$ 平面上转圈，同时 $z$ 匀速上升。弹簧、DNA 双螺旋（Watson–Crick, 1953）都是这个形状。

### 3.2 Standard parametrization techniques

| 目标 | 方法 |
|---|---|
| **Line segment** 从 $\mathbf r_0$ 到 $\mathbf r_1$ | $\mathbf r(t)=(1-t)\mathbf r_0+t\mathbf r_1,\ 0\le t\le1$（见 [§12.5](Lines%2C%20Planes%2C%20and%20Quadric%20Surfaces.md)） |
| **Curve of intersection** 两曲面交线 | 先找**投影曲线**并参数化，再由另一曲面方程解出剩余坐标 |

!!! example "🧪 Curve of intersection（Stewart 例 6）"
    求柱面 $x^2+y^2=1$ 与平面 $y+z=2$ 的交线。

    - 投影到 $xy$ 平面是圆 $x^2+y^2=1$，故取 $x=\cos t,\ y=\sin t,\ 0\le t\le2\pi$；
    - 由平面方程 $z=2-y=2-\sin t$。
    - 故 $\mathbf r(t)=\cos t\,\mathbf i+\sin t\,\mathbf j+(2-\sin t)\mathbf k$，是一个**椭圆**。

!!! example "🧪 Curve of intersection, projecting onto another plane（Stewart 例 7）"
    Find parametric equations for the curve of intersection of the paraboloid $4y=x^{2}+z^{2}$ and the plane $y=x$.

    - Substituting $y=x$ gives $4x=x^{2}+z^{2}$; completing the square, $(x-2)^{2}+z^{2}=4$. So the projection of $C$ onto the $xz$-plane is the circle with center $(2,0,0)$ and radius $2$.
    - Hence $x=2+2\cos t$, $z=2\sin t$, and since $y=x$, $y=2+2\cos t$, $0\le t\le2\pi$.
    - 中文：例 6 往 $xy$ 平面投影，这里往 $xz$ 平面投影；**投影到哪个坐标平面，取决于哪个变量最容易消去**。

!!! example "🧪 Curve of intersection, a coordinate as the parameter（§13.1 习题 52）"
    求抛物面 $z=4x^{2}+y^{2}$ 与抛物柱面 $y=x^{2}$ 的交线。

    - 两个方程里 $y$ 与 $z$ 都能用 $x$ 表示，于是**直接取 $x$ 为参数**：$x=t$，$y=t^{2}$，$z=4t^{2}+t^{4}$。
    - $\mathbf r(t)=\langle t,\ t^{2},\ 4t^{2}+t^{4}\rangle$，$t\in\mathbb R$。
    - 中文：例 6、例 7 的投影是圆，所以用三角函数参数化；这里投影是抛物线 $y=x^{2}$，用 $x=t$ 最省事。***先看交线在某个坐标平面上的投影长什么样，再决定参数***。

- **Curves drawn by computer (Stewart Figures 8 and 9, p. 931 to 932)**：the **toroidal spiral** $\mathbf r(t)=\langle(4+\sin20t)\cos t,\ (4+\sin20t)\sin t,\ \cos20t\rangle$ winds around a torus, and the **trefoil knot** $\mathbf r(t)=\langle(2+\cos1.5t)\cos t,\ (2+\cos1.5t)\sin t,\ \sin1.5t\rangle$ is a closed knotted curve. Sketching such curves by hand is hopeless, which is exactly why the **projections onto the three coordinate planes** are the tool for understanding a space curve. Example 8 itself is the **twisted cubic** $\mathbf r(t)=\langle t,t^{2},t^{3}\rangle$, which is easiest to see as the intersection of the cylinders $y=x^{2}$ and $z=x^{3}$ (Figure 12).<br>
    中文：复杂的空间曲线靠**三个坐标平面上的投影**来理解，这也是例 6 与例 7 方法的来源。

!!! warning "⚠️ Intersection vs. Collision（相交 $\neq$ 相撞）"
    两条轨迹 $\mathbf r_1(t),\mathbf r_2(t)$：

    - **Collision (相撞)**：存在**同一个** $t$ 使 $\mathbf r_1(t)=\mathbf r_2(t)$；
    - **Intersection (轨迹相交)**：存在**可以不同**的 $t$ 与 $s$ 使 $\mathbf r_1(t)=\mathbf r_2(s)$。<br>
    ***相撞一定相交，相交未必相撞。*** 求交点时务必换参数名。

## 4. Derivatives (导数)

!!! note "📌 Definition"
    $$\frac{d\mathbf r}{dt}=\mathbf r'(t)=\lim_{h\to0}\frac{\mathbf r(t+h)-\mathbf r(t)}{h}$$

    if this limit exists.

**Geometric meaning (几何意义)**：$\mathbf r(t+h)-\mathbf r(t)$ 是**割向量 (secant vector)**；除以 $h$ 后方向不变（$h>0$ 时）而长度被拉伸，当 $h\to0$ 时趋于**切线方向**。因此 $\mathbf r'(t)$ 称为曲线在该点的**切向量 (tangent vector)**（前提 $\mathbf r'(t)\neq\mathbf 0$），过 $P$ 且平行于 $\mathbf r'(t)$ 的直线就是**切线 (tangent line)**。

!!! note "📌 Definition — unit tangent vector"
    $$\mathbf T(t)=\frac{\mathbf r'(t)}{|\mathbf r'(t)|}$$

    - 中文：**单位切向量**，只保留方向信息，是 [§13.3](Arc%20Length%2C%20Curvature%2C%20and%20Motion%20in%20Space.md) 定义曲率的出发点。

#### Theorem — differentiate componentwise

If $\mathbf r(t)=\langle f(t),g(t),h(t)\rangle$ where $f,g,h$ are differentiable, then

$$\mathbf r'(t)=\langle f'(t),\,g'(t),\,h'(t)\rangle.$$

**Proof.**

$$
\mathbf r'(t)=\lim_{\Delta t\to0}\frac{1}{\Delta t}\bigl[\mathbf r(t+\Delta t)-\mathbf r(t)\bigr]
=\lim_{\Delta t\to0}\Bigl\langle \frac{f(t+\Delta t)-f(t)}{\Delta t},\ \frac{g(t+\Delta t)-g(t)}{\Delta t},\ \frac{h(t+\Delta t)-h(t)}{\Delta t}\Bigr\rangle
$$

By the definition of the limit of a vector function (§2), this equals

$$\Bigl\langle \lim_{\Delta t\to0}\frac{f(t+\Delta t)-f(t)}{\Delta t},\ \lim_{\Delta t\to0}\frac{g(t+\Delta t)-g(t)}{\Delta t},\ \lim_{\Delta t\to0}\frac{h(t+\Delta t)-h(t)}{\Delta t}\Bigr\rangle=\langle f'(t),g'(t),h'(t)\rangle.\qquad\blacksquare$$

- **Second derivative**：$\mathbf r''=(\mathbf r')'$，同样逐分量求导。

## 5. Differentiation Rules (求导法则)

!!! note "📌 Theorem"
    Let $\mathbf u,\mathbf v$ be differentiable vector functions, $c$ a scalar, $f$ a real-valued function. Then

    1. $\dfrac{d}{dt}[\mathbf u(t)+\mathbf v(t)]=\mathbf u'(t)+\mathbf v'(t)$
    2. $\dfrac{d}{dt}[c\,\mathbf u(t)]=c\,\mathbf u'(t)$
    3. $\dfrac{d}{dt}[f(t)\,\mathbf u(t)]=f'(t)\,\mathbf u(t)+f(t)\,\mathbf u'(t)$
    4. $\dfrac{d}{dt}[\mathbf u(t)\cdot\mathbf v(t)]=\mathbf u'(t)\cdot\mathbf v(t)+\mathbf u(t)\cdot\mathbf v'(t)$
    5. $\dfrac{d}{dt}[\mathbf u(t)\times\mathbf v(t)]=\mathbf u'(t)\times\mathbf v(t)+\mathbf u(t)\times\mathbf v'(t)$
    6. $\dfrac{d}{dt}\bigl[\mathbf u(f(t))\bigr]=f'(t)\,\mathbf u'(f(t))$ &nbsp;&nbsp;(**Chain Rule**)

**Proof of Rule 4.** Write $\mathbf u=\langle f_1,f_2,f_3\rangle$, $\mathbf v=\langle g_1,g_2,g_3\rangle$, so $\mathbf u\cdot\mathbf v=\sum_{i=1}^{3}f_i(t)g_i(t)$. By the ordinary Product Rule,

$$\frac{d}{dt}[\mathbf u\cdot\mathbf v]=\sum_{i=1}^{3}\frac{d}{dt}\bigl[f_i g_i\bigr]=\sum_{i=1}^{3}\bigl[f_i'g_i+f_ig_i'\bigr]=\sum_{i=1}^{3}f_i'g_i+\sum_{i=1}^{3}f_ig_i'=\mathbf u'\cdot\mathbf v+\mathbf u\cdot\mathbf v'.\qquad\blacksquare$$

!!! warning "⚠️ 叉积法则**不能交换次序**"
    Rule 5 中 $\mathbf u'\times\mathbf v$ 与 $\mathbf v\times\mathbf u'$ **相差一个负号**（叉积反交换）。写乘积法则时必须**保持原有左右顺序**，这一点与点积（可交换）不同。

#### Theorem — constant length $\Rightarrow$ orthogonal derivative

If $|\mathbf r(t)|=c$ (a constant), then $\mathbf r'(t)$ is **orthogonal** to $\mathbf r(t)$ for all $t$.

**Proof.** Since $\mathbf r(t)\cdot\mathbf r(t)=|\mathbf r(t)|^2=c^2$ is constant, differentiating with Rule 4 gives

$$0=\frac{d}{dt}\bigl[\mathbf r(t)\cdot\mathbf r(t)\bigr]=\mathbf r'(t)\cdot\mathbf r(t)+\mathbf r(t)\cdot\mathbf r'(t)=2\,\mathbf r'(t)\cdot\mathbf r(t).$$

Hence $\mathbf r'(t)\cdot\mathbf r(t)=0$, i.e. $\mathbf r'\perp\mathbf r$. $\blacksquare$

- **Geometric reading**：若曲线落在以原点为中心的**球面**上（$|\mathbf r|$ 恒定），则切向量恒**垂直于位置向量**。
- ***这条定理用途极广***：它同样说明 $|\mathbf T|=1\Rightarrow\mathbf T'\perp\mathbf T$，这正是 [§13.3](Arc%20Length%2C%20Curvature%2C%20and%20Motion%20in%20Space.md) 中定义**单位法向量 $\mathbf N$** 的依据。

## 6. Integrals (积分)

!!! note "📌 Definition"
    The definite integral of a continuous vector function is defined via Riemann sums and evaluates **componentwise**:

    $$\int_a^b\mathbf r(t)\,dt=\Bigl(\int_a^b f(t)\,dt\Bigr)\mathbf i+\Bigl(\int_a^b g(t)\,dt\Bigr)\mathbf j+\Bigl(\int_a^b h(t)\,dt\Bigr)\mathbf k$$

**Fundamental Theorem of Calculus (extended)**：

$$\int_a^b\mathbf r(t)\,dt=\mathbf R(t)\Big]_a^b=\mathbf R(b)-\mathbf R(a),\qquad\text{where }\mathbf R'(t)=\mathbf r(t).$$

!!! warning "⚠️ 积分常数是**向量**"
    不定积分 $\displaystyle\int\mathbf r(t)\,dt=\mathbf R(t)+\mathbf C$ 中的 $\mathbf C$ 是一个**常向量 (vector constant)**，不是标量。三个分量各有一个待定常数，需由初始条件逐一确定——这在 [§13.4](Arc%20Length%2C%20Curvature%2C%20and%20Motion%20in%20Space.md) 由加速度反求速度、位置时是关键步骤。

## 常见易错点 / FAQ

!!! warning "⚠️ 易错点"

    - **定义域取交集**：三个分量的定义域要同时满足，漏掉一个就错。
    - **相交 vs 相撞**：求轨迹交点必须用**两个不同参数**。
    - **叉积求导保持顺序**（Rule 5），点积可交换而叉积不可。
    - **$\mathbf r'(t)\neq\mathbf 0$ 才谈得上切线**：若 $\mathbf r'(t_0)=\mathbf 0$，该点可能是**尖点 (cusp)**，切向量无定义。
    - **积分常数是向量 $\mathbf C$**，别写成标量 $C$。
    - **$|\mathbf r|$ 为常数 $\neq$ $\mathbf r$ 为常向量**：前者只说明长度不变（在球面上运动），方向仍可变化。

!!! question "❓ 常见问题"

    - *为什么求切线要用 $\mathbf r'(t)$？* 因为 $\mathbf r'(t)$ 是割向量的极限，方向即切线方向；再配上切点即可用 [§12.5](Lines%2C%20Planes%2C%20and%20Quadric%20Surfaces.md) 的直线参数式写出切线。
    - *如何求两曲面交线的参数式？* 先求**投影曲线**（消去一个变量，通常投影到 $xy$ 平面）并参数化，再把结果代回任一曲面方程解出第三个坐标。
    - *$\mathbf T(t)$ 与 $\mathbf r'(t)$ 有何不同？* 方向相同，但 $\mathbf T$ 已**单位化**，只含方向信息、不含速率信息。曲率的定义必须用 $\mathbf T$，否则会依赖参数化方式。
    - *向量函数的极限为什么能逐分量算？* 因为向量收敛 $\iff$ 各分量收敛（有限维空间中范数收敛与逐坐标收敛等价）。

## 推荐练习 (Recommended Exercises)

!!! info "✏️ Stewart *Calculus* 9e — §13.1 / §13.2"
    **基础 (Fundamentals)** — 定义域、极限、曲线形状、求导

    - §13.1 **1–2**（定义域，注意取交集）、**3–6**（极限，逐分量）
    - §13.1 **7–16**（画曲线并标出方向，***建立几何直觉的关键***）
    - §13.2 **9–16**（向量函数求导）、**17–20**（求单位切向量 $\mathbf T(t)$）
    - §13.2 **37–42**（向量函数积分，注意向量常数）

    **综合 (Consolidation)** — 参数化与切线

    - §13.1 **17–20**（曲线在坐标平面上的投影，训练空间想象）
    - §13.1 **21–24**（线段的向量方程与参数方程）
    - §13.1 **25–30**（参数方程与图形配对，很能检验理解）
    - §13.1 **50–54**（**求两曲面交线的向量函数**，本节最重要题型）
    - §13.2 **21–22**（给定点处的 $\mathbf T$）、**25–28**（**切线的参数方程**，高频考点）

    **挑战 (Challenge)**

    - §13.1 **31–34**（求包含给定曲线的平面）
    - §13.1 **57–58**（Intersection and Collision，直接考察"相交 vs 相撞"的区别）
    - §13.2 证明题：推导法则 1–3、5、6（正文只证了法则 4，其余同法可证）

**关联**：[Lines, Planes, and Quadric Surfaces](Lines%2C%20Planes%2C%20and%20Quadric%20Surfaces.md)（§12.5–12.6）· [Arc Length, Curvature, and Motion in Space](Arc%20Length%2C%20Curvature%2C%20and%20Motion%20in%20Space.md)（§13.3–13.4）· 平面参数曲线的微积分见 [§10.2](../Parametric%20and%20Polar/Calculus%20with%20Parametric%20Curves.md)。
