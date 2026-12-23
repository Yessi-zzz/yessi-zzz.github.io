---
date: 2026-08-08
tags:
  - math
  - calculus
---

!!! abstract "📐 Lines, Planes, and Quadric Surfaces · Stewart §12.5–12.6"
    A **line** in space is determined by a point and a **direction vector** $\mathbf v$; a **plane** is determined by a point and a **normal vector** $\mathbf n$. This duality (parallel vs. perpendicular) drives every formula in §12.5. §12.6 then classifies the two basic families of surfaces — **cylinders** and **quadric surfaces** — using **traces**.

    - 中文：空间直线由「一点 $+$ 方向向量」确定，平面由「一点 $+$ 法向量」确定——***一个用平行，一个用垂直***，这是本节所有公式的来源。曲面部分则用**截痕 (traces)** 来识别柱面与二次曲面。
    - 补充（2026-09-21）：§1.5 点到直线与异面直线的距离公式、§1.6 直线为何需要两个方程、§2.1 线面角与平面参数式、§4 开头的**圆锥曲线回顾**（Stewart §10.5，为读截痕服务）。

## 1. Lines in Space (空间直线)

### 1.1 Vector and parametric equations

Let $L$ be the line through $P_0(x_0,y_0,z_0)$ parallel to $\mathbf v=\langle a,b,c\rangle$. If $\mathbf r_0=\overrightarrow{OP_0}$ and $\mathbf r=\overrightarrow{OP}$ are position vectors, the Triangle Law gives $\mathbf r=\mathbf r_0+\mathbf a$, and since $\mathbf a\parallel\mathbf v$ there is a scalar $t$ with $\mathbf a=t\mathbf v$:

!!! note "📌 Definition — vector equation of a line"
    $$\mathbf r=\mathbf r_0+t\,\mathbf v,\qquad t\in\mathbb R$$

    - 中文：**直线的向量方程**。参数 $t$ 每取一个值，就给出直线上一个点的位置向量；$t$ 变化时，向量 $\mathbf r$ 的**终点扫出整条直线**。$t>0$ 与 $t<0$ 分别对应 $P_0$ 两侧。

Writing $\mathbf r=\langle x,y,z\rangle$, $\mathbf r_0=\langle x_0,y_0,z_0\rangle$ and equating components:

$$x=x_0+at,\qquad y=y_0+bt,\qquad z=z_0+ct$$

- These are the **parametric equations (参数方程)** of $L$. The numbers $a,b,c$ are called **direction numbers (方向数)** of $L$.
- ***Not unique***：换一个基点、换一个平行向量、或换参数，方程就变；任何与 $\langle a,b,c\rangle$ **成比例**的三元数组都是一组合法方向数。

### 1.2 Symmetric equations

If none of $a,b,c$ is $0$, solve each parametric equation for $t$ and equate:

$$\frac{x-x_0}{a}=\frac{y-y_0}{b}=\frac{z-z_0}{c}$$

- 中文：**对称式方程**。分母恰是方向数。若某个分母为 $0$（例如 $a=0$），则该式写成 $x=x_0,\ \dfrac{y-y_0}{b}=\dfrac{z-z_0}{c}$，意为***直线落在竖直平面 $x=x_0$ 内***。
- Through two points $P_0,P_1$: direction numbers are $x_1-x_0,\ y_1-y_0,\ z_1-z_0$.
- The two equals signs are **two** equations: a line in $\mathbb R^3$ can never be a single linear equation, see §1.6.

### 1.3 Line segments (线段)

!!! note "📌 Definition"
    The line segment from $\mathbf r_0$ to $\mathbf r_1$ is

    $$\mathbf r(t)=(1-t)\,\mathbf r_0+t\,\mathbf r_1,\qquad 0\le t\le1.$$

**Derivation.** Take $\mathbf v=\mathbf r_1-\mathbf r_0$ in $\mathbf r=\mathbf r_0+t\mathbf v$; then $\mathbf r=\mathbf r_0+t(\mathbf r_1-\mathbf r_0)=(1-t)\mathbf r_0+t\mathbf r_1$. At $t=0$ we get $\mathbf r_0$, at $t=1$ we get $\mathbf r_1$. $\blacksquare$

### 1.4 Skew lines (异面直线)

!!! note "📌 Definition"
    Two lines are **skew** if they **do not intersect and are not parallel** — hence they do not lie in a common plane.

    - 中文：既不相交也不平行的两条直线称为**异面直线**（只可能出现在 $\mathbb R^3$ 及以上）。

**判定流程 (procedure)**：

1. **Parallel?** Compare direction vectors — proportional components $\Rightarrow$ parallel.
2. **Intersect?** Set the two parametrizations equal, solve **two** of the three scalar equations for $t,s$, then **check the third**. If it fails, they do not intersect.
3. Not parallel $+$ not intersecting $\Rightarrow$ **skew**.

!!! warning "⚠️ 用不同的参数名"
    两条直线必须用***不同***的参数（$t$ 与 $s$）。用同一个 $t$ 求交点，求的是"同一时刻相撞"，而不是"轨迹相交"——这是两个不同的问题（见 [§13.1](Vector%20Functions%20and%20Their%20Calculus.md) 的 intersection vs. collision）。

### 1.5 Distance from a point to a line (点到直线的距离)

Let $L$ pass through the point $Q$ with direction vector $\mathbf v\neq\mathbf 0$, let $P$ be any point, and write $\mathbf b=\overrightarrow{QP}$.

#### Theorem: distance from a point to a line

!!! note "📌 Theorem"
    The distance from $P$ to $L$ is

    $$d=\frac{|\mathbf b\times\mathbf v|}{|\mathbf v|},\qquad \mathbf b=\overrightarrow{QP}.$$

**Proof.** Let $\theta\in[0,\pi]$ be the angle between $\mathbf b$ and $\mathbf v$. Drop the perpendicular from $P$ to $L$; in the right triangle with hypotenuse $|\mathbf b|$ the leg perpendicular to $L$ has length $|\mathbf b|\sin\theta$ (if $\theta$ is obtuse the foot lies on the backward extension of $\mathbf v$, and the leg is $|\mathbf b|\sin(\pi-\theta)=|\mathbf b|\sin\theta$, so the formula is unchanged). By the magnitude formula for the cross product ([§12.4](Vectors%2C%20the%20Dot%20Product%2C%20and%20the%20Cross%20Product.md)), $|\mathbf b\times\mathbf v|=|\mathbf b||\mathbf v|\sin\theta$, hence $d=|\mathbf b|\sin\theta=|\mathbf b\times\mathbf v|/|\mathbf v|$. $\blacksquare$

- 中文：分子是 $\mathbf b,\mathbf v$ 张成的平行四边形面积，除以底边 $|\mathbf v|$ 就是高，高即点到直线的距离。
- Alternative without the cross product: by Pythagoras $d^2=|\mathbf b|^2-(\operatorname{comp}_{\mathbf v}\mathbf b)^2$. Both give the same number; the projection form is the one that survives in $\mathbb R^n$, where there is no cross product.
- Sanity check: if $P\in L$ then $\mathbf b\parallel\mathbf v$, so $\mathbf b\times\mathbf v=\mathbf 0$ and $d=0$.

#### Theorem: distance between skew lines

!!! note "📌 Theorem"
    Let $L_1:\ \mathbf r=\mathbf r_1+t\mathbf v_1$ and $L_2:\ \mathbf r=\mathbf r_2+s\mathbf v_2$ be non-parallel lines and put $\mathbf n=\mathbf v_1\times\mathbf v_2\neq\mathbf 0$. Then the distance between them is

    $$d=\frac{|(\mathbf r_2-\mathbf r_1)\cdot(\mathbf v_1\times\mathbf v_2)|}{|\mathbf v_1\times\mathbf v_2|}.$$

**Proof.** Take any $A=\mathbf r_1+t\mathbf v_1\in L_1$ and $B=\mathbf r_2+s\mathbf v_2\in L_2$, so $\overrightarrow{AB}=(\mathbf r_2-\mathbf r_1)+s\mathbf v_2-t\mathbf v_1$. Since $\mathbf n\perp\mathbf v_1$ and $\mathbf n\perp\mathbf v_2$, dotting with $\mathbf n$ kills the parameters: $\overrightarrow{AB}\cdot\mathbf n=(\mathbf r_2-\mathbf r_1)\cdot\mathbf n$. A vector is at least as long as its scalar projection onto any direction, so

$$|AB|\ \ge\ \frac{|\overrightarrow{AB}\cdot\mathbf n|}{|\mathbf n|}=\frac{|(\mathbf r_2-\mathbf r_1)\cdot\mathbf n|}{|\mathbf n|}\quad\text{for every choice of }A,B.$$

The bound is attained: $\mathbf v_1,\mathbf v_2,\mathbf n$ are linearly independent (two non-parallel vectors plus a nonzero vector orthogonal to both), hence a basis of $\mathbb R^3$, so we can write $\mathbf r_2-\mathbf r_1=t_0\mathbf v_1-s_0\mathbf v_2+\lambda\mathbf n$. For $A=\mathbf r_1+t_0\mathbf v_1$, $B=\mathbf r_2+s_0\mathbf v_2$ this gives $\overrightarrow{AB}=\lambda\mathbf n$, and dotting with $\mathbf n$ shows $\lambda|\mathbf n|^2=(\mathbf r_2-\mathbf r_1)\cdot\mathbf n$, so $|AB|=|\lambda||\mathbf n|=|(\mathbf r_2-\mathbf r_1)\cdot\mathbf n|/|\mathbf n|$. $\blacksquare$

- 中文：这是 §2.2 "两张平行平面" 做法的一步到位版本。分子是以 $\mathbf r_2-\mathbf r_1,\ \mathbf v_1,\ \mathbf v_2$ 为棱的平行六面体体积（混合积），分母是底面积，商就是高。
- 顺带得到一个**相交 / 异面判据**：两条不平行的直线相交 $\iff$ $(\mathbf r_2-\mathbf r_1)\cdot(\mathbf v_1\times\mathbf v_2)=0$（三个向量共面）。比解方程组验证第三个方程更快，但解方程组能顺便求出交点。

### 1.6 Why a line in space has no single linear equation (为什么空间直线没有单个线性方程)

!!! tip "🔑 Dimension counting (维数计数)"
    A point of $\mathbb R^3$ has $3$ free coordinates, and each independent equation imposed on it removes exactly one degree of freedom. A line is $1$-dimensional, so it needs $3-1=2$ constraints; a plane is $2$-dimensional and needs $3-2=1$. ***One linear equation in $x,y,z$ is always a plane, never a line.***

    - 中文：每加一个独立方程就去掉一个自由度。直线是一维的，需要 $2$ 个约束；平面是二维的，只需 $1$ 个。所以单个线性方程永远表示平面。

| Object 对象 | dimension 自由度 | equations needed 所需方程数 (codimension 余维) |
|---|---|---|
| plane 平面 | $2$ | $3-2=1$ |
| line 直线 | $1$ | $3-1=2$ |
| point 点 | $0$ | $3-0=3$ |

- **The symmetric form is two equations.** $\dfrac{x-x_0}{a}=\dfrac{y-y_0}{b}=\dfrac{z-z_0}{c}$ contains two equals signs, hence two linear equations: it is the line written as the intersection of two planes (the tip in §2.1).
- **Why $\mathbb R^2$ is different.** There a line has codimension $2-1=1$, so the single equation $ax+by=c$ suffices. Move the same equation to $\mathbb R^3$ and it acquires a free $z$, becoming a plane (the "missing variable" rule of §3 in its linear case).
- **The parametric form is the direct description.** $\mathbf r=\mathbf r_0+t\,\mathbf v$ is one vector equation; instead of *constraining* the point it *generates* it from one free parameter, matching the one degree of freedom. Eliminating $t$ from the three scalar equations leaves $3-1=2$ relations among $x,y,z$, which is the symmetric form again.
- **A single scalar equation does exist, but it is not linear.** $|(\mathbf r-\mathbf r_0)\times\mathbf v|^2=0$, or $(a_1x+b_1y+c_1z+d_1)^2+(a_2x+b_2y+c_2z+d_2)^2=0$ for two planes through the line, has exactly the line as its zero set, because a sum of squares vanishes only when both terms vanish. It is a degree-$2$ equation that hides the two linear constraints and shows nothing at a glance, which is why nobody uses it.
- 中文：对称式本质上是两个方程；参数式用一个参数"生成"点，是最直接的写法；硬写成一个标量方程只能是二次的（平方和为零），没有实用价值。

!!! tip "💡 Implicit vs. parametric (隐式 vs 参数式)"
    Every geometric object can be described by **constraints** ($F=0$, implicit) or by **generators** ($\mathbf r(t)$ or $\mathbf r(u,v)$, parametric). Space curves in [Chapter 13](Vector%20Functions%20and%20Their%20Calculus.md) are parametric because they are $1$-dimensional; surfaces appear both ways, as level surfaces $F(x,y,z)=k$ in [§14.6](../Partial%20Derivatives/The%20Chain%20Rule%20and%20Directional%20Derivatives.md) and as $\mathbf r(u,v)$ in [§16.6](../Vector%20Calculus/Surface%20Integrals.md). The general statement is linear algebra: the solution set of $A\mathbf x=\mathbf b$ in $\mathbb R^n$ has dimension $n-\operatorname{rank}A$, so a line in $\mathbb R^3$ is a rank-$2$ system, a plane is rank $1$, and in $\mathbb R^n$ a line needs $n-1$ equations while a hyperplane always needs exactly one (see [Linear Algebra](../../Linear%20Algebra/Vectors%20and%20Matrices.md)).

    - 中文：约束式与生成式是贯穿全课程的两种描述方式；线性代数给出统一公式：解集维数 $=n-\operatorname{rank}A$。

## 2. Planes (平面)

A single vector parallel to a plane cannot pin down its direction, but a vector **perpendicular** to it does.

!!! note "📌 Definition — normal vector & equations of a plane"
    A plane is determined by a point $P_0(x_0,y_0,z_0)$ and a **normal vector (法向量)** $\mathbf n$ orthogonal to the plane. Since $\mathbf n\perp(\mathbf r-\mathbf r_0)$:

    $$\mathbf n\cdot(\mathbf r-\mathbf r_0)=0\qquad\text{or}\qquad \mathbf n\cdot\mathbf r=\mathbf n\cdot\mathbf r_0 \tag{vector equation}$$

    With $\mathbf n=\langle a,b,c\rangle$ this becomes the **scalar equation**

    $$a(x-x_0)+b(y-y_0)+c(z-z_0)=0$$

    and collecting constants, the **linear equation**

    $$ax+by+cz+d=0,\qquad d=-(ax_0+by_0+cz_0).$$

- ***Converse***：若 $a,b,c$ 不全为零，则线性方程 $ax+by+cz+d=0$ **必表示一个平面**，其法向量为 $\langle a,b,c\rangle$。
- **三点定平面**：给定 $P,Q,R$，取 $\mathbf a=\overrightarrow{PQ},\ \mathbf b=\overrightarrow{PR}$，则 $\mathbf n=\mathbf a\times\mathbf b$（叉积与两向量都垂直，故垂直于平面）。

### 2.1 Angles, parallelism, intersection

- **Parallel planes (平行平面)**：法向量平行，$\mathbf n_2=k\mathbf n_1$。
- **Angle between planes**：定义为法向量之间的**锐角** $\theta$：

    $$\cos\theta=\frac{\mathbf n_1\cdot\mathbf n_2}{|\mathbf n_1||\mathbf n_2|}.$$

- **Line of intersection (交线)**：交线同时落在两平面内，故***同时垂直于两个法向量***，方向向量可取

    $$\mathbf v=\mathbf n_1\times\mathbf n_2.$$

    再找交线上任一点（例如令 $z=0$ 解两方程）即可写出参数式/对称式。

- **Angle between a line and a plane (线面角)**：with direction $\mathbf v$ and normal $\mathbf n$, the angle $\phi\in[0,\pi/2]$ between the line and the plane satisfies

    $$\sin\phi=\frac{|\mathbf v\cdot\mathbf n|}{|\mathbf v||\mathbf n|},$$

    because $\phi$ is the complement of the acute angle between $\mathbf v$ and $\mathbf n$. 中文：线面角与"方向向量和法向量的夹角"**互余**，所以点积公式在这里给出的是 $\sin$ 而不是 $\cos$。

- **Parametric form of a plane (平面的参数式)**：if $\mathbf a,\mathbf b$ are non-parallel vectors lying in the plane, then

    $$\mathbf r(s,t)=\mathbf r_0+s\,\mathbf a+t\,\mathbf b,\qquad s,t\in\mathbb R,$$

    and $\mathbf n=\mathbf a\times\mathbf b$ converts it back to the scalar equation. 中文：直线一个参数，平面两个参数；这是 [§16.6](../Vector%20Calculus/Surface%20Integrals.md) 参数曲面 $\mathbf r(u,v)$ 的最简单情形。

!!! tip "💡 A line = intersection of two planes"
    对称式 $\dfrac{x-x_0}{a}=\dfrac{y-y_0}{b}=\dfrac{z-z_0}{c}$ 本身就是**两个线性方程**，因此可视为两张平面的交线。反过来，一对线性方程也就代表一条直线。

### 2.2 Distance from a point to a plane

!!! note "📌 Theorem — distance formula"
    The distance $D$ from $P_1(x_1,y_1,z_1)$ to the plane $ax+by+cz+d=0$ is

    $$D=\frac{|ax_1+by_1+cz_1+d|}{\sqrt{a^2+b^2+c^2}}$$

**Proof.** Let $P_0(x_0,y_0,z_0)$ be any point of the plane and $\mathbf b=\overrightarrow{P_0P_1}=\langle x_1-x_0,\,y_1-y_0,\,z_1-z_0\rangle$. The distance $D$ equals the absolute value of the **scalar projection** of $\mathbf b$ onto the normal $\mathbf n=\langle a,b,c\rangle$:

$$D=\bigl|\operatorname{comp}_{\mathbf n}\mathbf b\bigr|=\frac{|\mathbf n\cdot\mathbf b|}{|\mathbf n|}=\frac{|a(x_1-x_0)+b(y_1-y_0)+c(z_1-z_0)|}{\sqrt{a^2+b^2+c^2}}=\frac{|(ax_1+by_1+cz_1)-(ax_0+by_0+cz_0)|}{\sqrt{a^2+b^2+c^2}}.$$

Since $P_0$ lies in the plane, $ax_0+by_0+cz_0+d=0$, i.e. $-(ax_0+by_0+cz_0)=d$. Substituting gives the formula. $\blacksquare$

**Two consequences (两个推论)**：

- **Distance between parallel planes**：在其中一张平面上任取一点，再用上式求它到另一张平面的距离。
- **Distance between skew lines**：两条异面直线可视为落在**两张平行平面**上。取公共法向量 $\mathbf n=\mathbf v_1\times\mathbf v_2$，由其中一条直线上一点写出平面方程，再求另一条直线上一点到该平面的距离。一步到位的公式与证明见 §1.5。

## 3. Cylinders (柱面)

!!! note "📌 Definition"
    A **cylinder** is a surface consisting of all lines (called **rulings 母线**) that are parallel to a given line and pass through a given plane curve.<br>
    **Traces (截痕)**：曲面与平行于坐标平面的平面的交线，是识别曲面的主要工具。

!!! tip "🔑 识别柱面的判据"
    ***If one of the variables $x,y,z$ is missing from the equation of a surface, then the surface is a cylinder***, with rulings parallel to the axis of the missing variable.

    - 中文：**方程中缺哪个变量，母线就平行于哪根轴**。例：$z=x^2$ 缺 $y$ → 抛物柱面，母线平行 $y$ 轴；$x^2+y^2=1$ 缺 $z$ → 圆柱面，母线竖直。

!!! warning "⚠️ $x^2+y^2=1$ 在 $\mathbb R^3$ 中是**柱面**不是圆"
    在 $\mathbb R^2$ 里它是圆；在 $\mathbb R^3$ 里它是**无限长的圆柱面**。那个圆只是它在 $xy$ 平面上的截痕 $x^2+y^2=1,\ z=0$。***同一个方程在不同维数里代表不同对象***。

## 4. Quadric Surfaces (二次曲面)

!!! note "📌 Definition"
    A **quadric surface** is the graph of a second-degree equation in three variables:

    $$Ax^2+By^2+Cz^2+Dxy+Eyz+Fxz+Gx+Hy+Iz+J=0.$$

    By translation and rotation it can always be reduced to one of the two standard forms

    $$Ax^2+By^2+Cz^2+J=0\qquad\text{or}\qquad Ax^2+By^2+Iz=0.$$

    - 中文：二次曲面是平面上**圆锥曲线 (conic sections)** 在三维中的对应物。

### Conic sections review (圆锥曲线回顾 · Stewart §10.5)

Every trace of a quadric surface is a **conic section (圆锥曲线)** or a degenerate one, so the six standard types below are recognized by reading conics off the traces. Stewart §10.5 is not covered elsewhere in this vault; its essentials are collected here: **definition, standard equation, the focus relation, and identification**.

- 中文：二次曲面的截痕全是圆锥曲线（或其退化形式）。看下面那张表之前，先要能一眼认出椭圆、双曲线、抛物线的方程；本小节就是为此准备的。

#### Parabola (抛物线)

!!! note "📌 Definition · parabola"
    A **parabola** is the set of points in a plane that are equidistant from a fixed point $F$ (the **focus 焦点**) and a fixed line (the **directrix 准线**). The point halfway between the focus and the directrix is the **vertex 顶点**; the line through the focus perpendicular to the directrix is the **axis 对称轴**.

With focus $(0,p)$ and directrix $y=-p$ the standard equation is

$$x^2=4py.$$

**Proof.** For $P(x,y)$, $|PF|=\sqrt{x^2+(y-p)^2}$ and the distance to the directrix is $|y+p|$. Both are non-negative, so equating them is equivalent to equating their squares: $x^2+y^2-2py+p^2=y^2+2py+p^2$, i.e. $x^2=4py$. $\blacksquare$

- Opens upward if $p>0$, downward if $p<0$. Interchanging the roles of $x$ and $y$: $y^2=4px$ has focus $(p,0)$, directrix $x=-p$, and opens to the right ($p>0$) or left ($p<0$).
- 中文：**哪个变量是一次项，抛物线就沿哪根轴开口**。系数要先写成 $4p$ 再读 $p$：焦点到顶点的距离是 $|p|$，不是 $|4p|$。
- Reflection property: rays parallel to the axis reflect through the focus (parabolic mirrors, satellite dishes). 证明见 Stewart Problems Plus after Chapter 2, #18.

#### Ellipse (椭圆)

!!! note "📌 Definition · ellipse"
    An **ellipse** is the set of points in a plane the sum of whose distances from two fixed points $F_1,F_2$ (the **foci 焦点**) is a constant $2a$.

With foci $(\pm c,0)$ and $a\ge b>0$ the standard equation is

$$\frac{x^2}{a^2}+\frac{y^2}{b^2}=1,\qquad c^2=a^2-b^2.$$

Its **vertices 顶点** are $(\pm a,0)$, the **major axis 长轴** has length $2a$, the **minor axis 短轴** has endpoints $(0,\pm b)$, and the foci are $(\pm c,0)$.

**Proof.** The condition $|PF_1|+|PF_2|=2a$ reads $\sqrt{(x+c)^2+y^2}=2a-\sqrt{(x-c)^2+y^2}$. Squaring and cancelling $x^2+y^2+c^2$ from both sides leaves $4cx=4a^2-4a\sqrt{(x-c)^2+y^2}$, i.e.

$$a\sqrt{(x-c)^2+y^2}=a^2-cx.$$

Squaring again: $a^2x^2-2a^2cx+a^2c^2+a^2y^2=a^4-2a^2cx+c^2x^2$, which rearranges to $(a^2-c^2)x^2+a^2y^2=a^2(a^2-c^2)$. By the triangle inequality in $\triangle PF_1F_2$ we have $2c=|F_1F_2|<2a$, so $a^2-c^2>0$; naming it $b^2$ and dividing by $a^2b^2$ gives the standard form. Conversely, on the curve one has $|x|\le a$, so $a^2-cx>0$, and a direct computation gives $|PF_2|=a-\tfrac{c}{a}x\le a+c<2a$; thus both quantities that were squared are non-negative and both steps are reversible. $\blacksquare$

- Foci on the $y$-axis: $\dfrac{x^2}{b^2}+\dfrac{y^2}{a^2}=1$ with foci $(0,\pm c)$. ***The larger denominator sits under the major-axis variable.***
- 中文：$a$ 永远是**大**的那个半轴；$c^2=a^2-b^2$ 是**减**（对比双曲线的加）；$c=0$ 即 $a=b$ 时退化为圆。
- **Eccentricity 离心率** $e=c/a\in[0,1)$ measures how elongated the ellipse is. Kepler's first law: each planet moves on an ellipse with the sun at one focus (§10.5 #51, #62 use exactly this).

#### Hyperbola (双曲线)

!!! note "📌 Definition · hyperbola"
    A **hyperbola** is the set of all points in a plane the difference of whose distances from two fixed points $F_1,F_2$ (the **foci**) is a constant: $|PF_1|-|PF_2|=\pm2a$.

With foci $(\pm c,0)$ the standard equation is

$$\frac{x^2}{a^2}-\frac{y^2}{b^2}=1,\qquad c^2=a^2+b^2.$$

Its vertices are $(\pm a,0)$, the foci are $(\pm c,0)$, and the **asymptotes 渐近线** are $y=\pm\dfrac{b}{a}x$. There are no $y$-intercepts; the two **branches 支** lie in $x\ge a$ and $x\le-a$.

- The derivation is the ellipse computation with $|PF_1|-|PF_2|=\pm2a$: the same two squarings produce $(c^2-a^2)x^2-a^2y^2=a^2(c^2-a^2)$, and now the triangle inequality gives $c>a$, so $c^2-a^2>0$ is named $b^2$. This is exactly §10.5 #54; 完整推导留作该题。

##### Asymptotes (渐近线)

**Claim.** On the first-quadrant part of the right branch, $y=\dfrac{b}{a}\sqrt{x^2-a^2}$ and $\dfrac{b}{a}x-y\to0$ as $x\to\infty$.

**Proof.** Rationalizing,

$$\frac ba x-\frac ba\sqrt{x^2-a^2}=\frac ba\cdot\frac{x^2-(x^2-a^2)}{x+\sqrt{x^2-a^2}}=\frac{ab}{x+\sqrt{x^2-a^2}}\xrightarrow[x\to\infty]{}0.$$

The curve is symmetric in both axes, so the same holds on the other three quarter-branches with $y=\pm\frac ba x$. $\blacksquare$

- 中文：渐近线的记法：把标准方程右边的 $1$ 换成 $0$，$\dfrac{x^2}{a^2}-\dfrac{y^2}{b^2}=0$ 因式分解就是两条渐近线。画图时先画 $2a\times2b$ 的矩形，两条对角线就是渐近线，双曲线从顶点出发贴着对角线向外走。
- Vertical form: $\dfrac{y^2}{a^2}-\dfrac{x^2}{b^2}=1$ has foci $(0,\pm c)$ and asymptotes $y=\pm\dfrac{a}{b}x$. ***The positive term tells you which axis the branches open along***; unlike the ellipse, here $a$ need not be larger than $b$.

#### Shifted conics and identification (平移与识别)

Replacing $x$ by $x-h$ and $y$ by $y-k$ translates the conic so that its center (or vertex) is $(h,k)$; nothing else changes. Hence any second-degree equation without an $xy$ term,

$$Ax^2+Cy^2+Dx+Ey+F=0,$$

is classified by **completing the square** and reading signs:

| Condition | Conic | Degenerate cases (配方后右边为 $0$ 或负数) |
|---|---|---|
| exactly one of $A,C$ is $0$ | **parabola** | two parallel lines, one line, or empty |
| $AC>0$ | **ellipse** (circle if $A=C$) | a single point, or empty |
| $AC<0$ | **hyperbola** | two intersecting lines |

- 中文：**缺一个平方项 ⇒ 抛物线；两平方项同号 ⇒ 椭圆；异号 ⇒ 双曲线**。这和下面二次曲面的识别口诀是同一套"数符号"的逻辑，只是少一个变量。
- Unified focus-directrix description (Stewart §10.6): for a fixed focus $F$, directrix $l$ and $e>0$, the locus $\{P:\ |PF|=e\cdot\operatorname{dist}(P,l)\}$ is an ellipse if $e<1$, a parabola if $e=1$, a hyperbola if $e>1$. In polar coordinates with $F$ at the pole this is $r=\dfrac{ed}{1\pm e\cos\theta}$, see [Polar Coordinates](../Parametric%20and%20Polar/Polar%20Coordinates.md). 证明略，详见 Stewart §10.6 Theorem 1.

!!! info "🔎 Why "conic"? (为什么叫圆锥曲线)"
    Slice the double cone $z^2=x^2+y^2$ (the cone of the table below with $a=b=c=1$) by the plane $z=mx+k$, $k\neq0$. Substituting gives

    $$(1-m^2)x^2+y^2-2mkx-k^2=0,$$

    the equation of the curve's projection onto the $xy$-plane; projecting a non-vertical plane onto the $xy$-plane is an invertible linear map, which preserves the type of a conic. By the table: $|m|<1$ (plane flatter than the generators) gives an **ellipse** ($m=0$: a circle), $|m|=1$ (parallel to a generator) gives a **parabola**, $|m|>1$ gives a **hyperbola**. Planes through the vertex ($k=0$) give the degenerate cases: a point, one line, or two lines.

    - 中文：三种曲线是**同一个锥面**被不同倾角的平面切出来的，这也是它们能用同一个离心率 $e$ 统一描述的原因。

!!! tip "💡 用圆锥曲线读截痕"
    Fix one variable ($x=k$, $y=k$ or $z=k$) and classify the remaining two-variable equation with the table above; do this in the three coordinate directions and the surface is identified. Also watch how the trace changes with $k$: for the hyperboloid of two sheets the horizontal trace is empty for $|k|<c$, a single point at $|k|=c$, and an ellipse for $|k|>c$; for the cone the vertical trace $y=k$ is a hyperbola for $k\neq0$ but degenerates to two lines at $k=0$, exactly the $AC<0$ degenerate row of the table.

### The six standard types

| Surface | Standard equation | Traces 特征 |
|---|---|---|
| **Ellipsoid** 椭球面 | $\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}+\dfrac{z^2}{c^2}=1$ | 所有截痕都是**椭圆**；$a=b=c$ 时为球面 |
| **Elliptic Paraboloid** 椭圆抛物面 | $\dfrac{z}{c}=\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}$ | 水平截痕**椭圆**，竖直截痕**抛物线**；**一次幂的变量指示对称轴** |
| **Hyperbolic Paraboloid** 双曲抛物面 | $\dfrac{z}{c}=\dfrac{x^2}{a^2}-\dfrac{y^2}{b^2}$ | 水平截痕**双曲线**，竖直截痕**抛物线**；***马鞍面 (saddle)*** |
| **Cone** 锥面 | $\dfrac{z^2}{c^2}=\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}$ | 水平截痕椭圆；$k\neq0$ 时竖直截痕双曲线，$k=0$ 时退化为**一对直线** |
| **Hyperboloid of One Sheet** 单叶双曲面 | $\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}-\dfrac{z^2}{c^2}=1$ | 水平截痕椭圆，竖直截痕双曲线；**对称轴 = 系数为负的那个变量** |
| **Hyperboloid of Two Sheets** 双叶双曲面 | $-\dfrac{x^2}{a^2}-\dfrac{y^2}{b^2}+\dfrac{z^2}{c^2}=1$ | **两个负号 ⇒ 两叶**；$\lvert k\rvert>c$ 时水平截痕才是椭圆 |

!!! tip "💡 识别口诀"

    - **看等号右边与符号个数**：$=1$ 且三个正号 → 椭球；一个负号 → **单叶**；两个负号 → **双叶**；$=0$ → **锥面**。
    - **有一个变量是一次幂** → **抛物面**：另两项同号 → 椭圆抛物面；异号 → 双曲抛物面（马鞍）。
    - **缺一个变量** → **柱面**（见 §3）。

### Classifying a general equation (配方法)

**Procedure**：**complete the square 配方** → 移项化为标准形 → 对照上表。平移只改变顶点/中心位置，不改变曲面类型。

*Example*（Stewart 例 8）：$x^2+2z^2-6x-y+10=0$。配方得 $y-1=(x-3)^2+2z^2$，故为**椭圆抛物面**，轴平行于 $y$ 轴，顶点 $(3,1,0)$。

## 常见易错点 / FAQ

!!! warning "⚠️ 易错点"

    - **直线用方向向量，平面用法向量**——两者是***平行 vs 垂直***的关系，最容易张冠李戴。
    - **对称式中分母为 $0$ 不能直接写**，要单独把该坐标写成常数（直线落在一张坐标平面的平行面内）。
    - **求两直线是否相交必须验证第三个方程**：只解前两个方程得到的 $(t,s)$ 未必满足第三个。
    - **平面间夹角取锐角**：$\cos\theta$ 取绝对值，否则可能得到钝角。
    - **缺变量 $=$ 柱面**：$z=x^2$ 在 $\mathbb R^3$ 中不是抛物线而是抛物柱面。
    - **两平面夹角 $\neq$ 法向量夹角的补角**——直接用法向量夹角（取锐角）即可。
    - **椭圆 $c^2=a^2-b^2$，双曲线 $c^2=a^2+b^2$**：一减一加最常混；焦点永远落在长轴 / 开口轴上。
    - **抛物线 $x^2=4py$ 的焦点是 $(0,p)$，不是 $(0,4p)$**：先把一次项系数写成 $4p$ 再读 $p$。
    - **双曲线的 $a$ 不一定比 $b$ 大**：正项决定开口方向，不看分母大小；椭圆才看分母大小。
    - **点到直线用叉积 $|\mathbf b\times\mathbf v|/|\mathbf v|$，点到平面用点积 $|\mathbf b\cdot\mathbf n|/|\mathbf n|$**：前者要的是垂直分量（$\sin$），后者要的是法向分量（$\cos$）。

!!! question "❓ 常见问题"

    - *为什么三点能定一个平面？* 三点确定两个不共线向量，其**叉积**给出法向量，再配一个点即可。前提是三点**不共线**。
    - *怎么快速判断线与面平行/垂直？* 设直线方向 $\mathbf v$、平面法向 $\mathbf n$：$\mathbf v\cdot\mathbf n=0\Rightarrow$ 直线**平行于**平面（或在其中）；$\mathbf v\parallel\mathbf n\Rightarrow$ 直线**垂直于**平面。
    - *求线面交点怎么做？* 把直线的参数式 $x(t),y(t),z(t)$ **代入平面方程**解出 $t$，再回代求点。无解 → 平行；恒成立 → 直线在平面内。
    - *为什么二次曲面只有六种？* 一般二次方程经**平移与旋转**（消去交叉项）总能化为两种标准形之一，再按系数符号分类，恰好得到这六类（外加退化情形：柱面、平面对等）。
    - *截痕怎么和二次曲面对上？* 固定一个变量后剩下的二元二次方程用 §4 开头的识别表判断类型；三个方向各看一次就能定型，再看截痕随 $k$ 怎么变（空集 / 一点 / 椭圆）区分单叶与双叶。
    - *线面角为什么用 $\sin$？* 线面角是方向向量与法向量夹角的余角，$\cos(\tfrac{\pi}{2}-\phi)=\sin\phi$。
    - *为什么空间直线没有单个方程，而平面有？* 维数计数：一个线性方程去掉一个自由度，直线是一维的要两个约束，平面是二维的只要一个；对称式的两个等号就是那两个方程，详见 §1.6。

## 推荐练习 (Recommended Exercises)

!!! info "✏️ Stewart *Calculus* 9e — §12.5 / §12.6"
    **基础 (Fundamentals)** — 建立方程、掌握两套语言

    - §12.5 **1**（True/False 概念大扫除，强烈建议先做）
    - §12.5 **2–5**（向量方程与参数方程）、**6–12**（参数式 $+$ 对称式）
    - §12.5 **23–40**（求平面方程：含点$+$法向、三点、含直线等各型）
    - §12.6 **3–8**（识别并画柱面）、**13–22**（用截痕识别二次曲面）

    **综合 (Consolidation)** — 位置关系与距离

    - §12.5 **19–22**（判定平行 / 异面 / 相交，必练）
    - §12.5 **45–47**（线面交点）、**51–56**（两平面的位置关系）
    - §12.5 **59–60**（两平面交线的对称式）
    - §12.5 **71–72**（点到平面距离）、**73–74**（平行平面间距离）
    - §12.6 **23–30**（方程与图形配对，训练"看方程想形状"）、**33–40**（配方法化标准形）

    **挑战 (Challenge)**

    - §12.5 **69–70**（点到直线的距离，需用叉积公式）
    - §12.5 **83**（证明线性方程 $ax+by+cz+d=0$ 必表示平面）
    - §12.6 **31–32**（由描述反推可能的二次曲面方程）

    **拓展 (Conic sections · §10.5，课程未布置，自选)** 为 §12.6 读截痕打基础

    - §10.5 **1-8**（抛物线：顶点 / 焦点 / 准线）、**11-16**（椭圆：顶点 / 焦点）、**19-24**（双曲线：顶点 / 焦点 / 渐近线）
    - §10.5 **27-32**（配方后识别类型，与 §12.6 的 33-40 是同一套动作）
    - §10.5 **54**（用定义推导双曲线方程，补全本篇省略的推导）、**57**（含参数 $k$ 的曲线族，按 $k$ 的范围判断类型）
    - §12.5 **69-70** 现在可以直接套 §1.5 的公式，再用投影法验算一次

**关联**：[Vectors, Dot and Cross Products](Vectors%2C%20the%20Dot%20Product%2C%20and%20the%20Cross%20Product.md)（§12.1–12.4，本篇的前置：方向向量、法向量与 $\mathbf a\times\mathbf b$ 的来源）· [Vector Functions and Their Calculus](Vector%20Functions%20and%20Their%20Calculus.md)（§13.1–13.2，用参数式描述空间曲线）· [Arc Length, Curvature, and Motion](Arc%20Length%2C%20Curvature%2C%20and%20Motion%20in%20Space.md)（§13.3–13.4）· 平面参数曲线见 [§10.1](../Parametric%20and%20Polar/Curves%20Defined%20by%20Parametric%20Equations.md) · [Polar Coordinates](../Parametric%20and%20Polar/Polar%20Coordinates.md)（§10.6 圆锥曲线的极坐标统一方程）· [Surface Integrals](../Vector%20Calculus/Surface%20Integrals.md)（§16.6 平面参数式的推广）。
