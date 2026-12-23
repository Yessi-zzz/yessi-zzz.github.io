---
date: 2026-09-09
tags:
  - math
  - calculus
---

!!! abstract "🧭 Vectors, the Dot Product, and the Cross Product · Stewart §12.1–12.4"
    Three-dimensional space $\mathbb R^3$ is coordinatized by three mutually perpendicular axes; the **distance formula** and the **equation of a sphere** follow from the Pythagorean Theorem. A **vector** encodes magnitude and direction, and two products operate on vectors: the **dot product** $\mathbf a\cdot\mathbf b=|\mathbf a||\mathbf b|\cos\theta$ is a *scalar* that measures alignment (orthogonality, angles, projections, work), while the **cross product** $\mathbf a\times\mathbf b$ is a *vector* orthogonal to both factors with $|\mathbf a\times\mathbf b|=|\mathbf a||\mathbf b|\sin\theta$ (areas, normals, volumes, torque).

    - 中文：本篇覆盖 §12.1–12.4，逻辑上**先于** [1. Lines, Planes, and Quadric Surfaces](Lines%2C%20Planes%2C%20and%20Quadric%20Surfaces.md)（§12.5–12.6）——文件编号是按写作时间排的，不代表逻辑顺序。核心对比：***点积测「平行程度」（$\cos$，输出标量），叉积测「垂直程度」（$\sin$，输出向量）***。

## 1. Three-Dimensional Coordinate Systems (三维坐标系)

Three mutually perpendicular **coordinate axes** through the origin $O$, oriented by the **right-hand rule (右手定则)**: curl the right hand's fingers from the positive $x$-axis to the positive $y$-axis, and the thumb points along the positive $z$-axis. The axes determine three **coordinate planes (坐标平面)** — the $xy$-, $yz$-, $xz$-planes — which divide space into eight **octants (卦限)**; the **first octant** is where all three coordinates are positive.

- A point $P(a,b,c)$ 的**投影 (projections)**：落到 $xy$ 平面得 $(a,b,0)$，落到 $yz$ 平面得 $(0,b,c)$，落到 $xz$ 平面得 $(a,0,c)$。
- The Cartesian product $\mathbb R^3=\{(x,y,z)\mid x,y,z\in\mathbb R\}$ 与空间中的点一一对应。

### 1.1 Distance formula

#### Theorem — distance formula in three dimensions

!!! note "📌 Theorem"
    The distance $|P_1P_2|$ between $P_1(x_1,y_1,z_1)$ and $P_2(x_2,y_2,z_2)$ is

    $$|P_1P_2|=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2+(z_2-z_1)^2}$$

**Proof.** Construct the rectangular box with $P_1,P_2$ as opposite corners and faces parallel to the coordinate planes. Let $A(x_2,y_1,z_1)$ and $B(x_2,y_2,z_1)$ be the two intermediate corners. Then $P_1A$, $AB$, $BP_2$ are mutually perpendicular edge segments with $|P_1A|=|x_2-x_1|$, $|AB|=|y_2-y_1|$, $|BP_2|=|z_2-z_1|$. Triangle $P_1BP_2$ has a right angle at $B$, and triangle $P_1AB$ has a right angle at $A$, so two applications of the Pythagorean Theorem give

$$|P_1P_2|^2=|P_1B|^2+|BP_2|^2=\bigl(|P_1A|^2+|AB|^2\bigr)+|BP_2|^2=(x_2-x_1)^2+(y_2-y_1)^2+(z_2-z_1)^2.\ \blacksquare$$

- 中文：证明就是**两次勾股定理**——先在水平面内量对角线 $|P_1B|$，再竖直方向补上第三条直角边。

### 1.2 Equation of a sphere

!!! note "📌 Definition — equation of a sphere"
    The sphere with center $C(h,k,l)$ and radius $r$ is the set of points at distance $r$ from $C$:

    $$(x-h)^2+(y-k)^2+(z-l)^2=r^2$$

    In particular the sphere centered at the origin is $x^2+y^2+z^2=r^2$.

*Example*（配方法 completing the square）：Show $x^2+y^2+z^2+4x-6y+2z+6=0$ is a sphere.

$$(x^2+4x+4)+(y^2-6y+9)+(z^2+2z+1)=-6+4+9+1\ \Longrightarrow\ (x+2)^2+(y-3)^2+(z+1)^2=8,$$

a sphere with center $(-2,3,-1)$ and radius $\sqrt8=2\sqrt2$.

- **判别**：形如 $x^2+y^2+z^2+Gx+Hy+Iz+J=0$ 的方程，配方后右边 $>0$ 才是球面；$=0$ 退化为一点，$<0$ 无图形。

### 1.3 Regions in $\mathbb R^3$ (方程与不等式表示的区域)

!!! tip "🔑 One equation ⇒ a surface"
    In $\mathbb R^2$ one equation usually represents a **curve**; in $\mathbb R^3$ one equation represents a ***surface (曲面)***. ***A missing variable means the object extends freely along that axis***: e.g. $y=5$ 在 $\mathbb R^3$ 中是垂直于 $y$ 轴的**平面**，$x^2+y^2=1$ 是沿 $z$ 轴无限延伸的**圆柱面**（见 [§12.6 Cylinders](Lines%2C%20Planes%2C%20and%20Quadric%20Surfaces.md)）。

    - **Inequalities** describe **solid regions**：如 $1\le x^2+y^2+z^2\le4,\ z\le0$ 是两同心球面之间的**下半球壳**。

## 2. Vectors (向量) — §12.2

!!! note "📌 Definition — vector"
    A **vector** is a quantity with both **magnitude (大小)** and **direction (方向)**, drawn as a directed line segment (arrow). Vectors $\mathbf u,\mathbf v$ are **equivalent (等价)** — written $\mathbf u=\mathbf v$ — if they have the same length and direction, *regardless of position*. The **zero vector** $\mathbf 0$ has length $0$ and no specific direction.

    - 中文：向量**可以自由平移**——起点不重要，长度和方向才是它的全部身份。

- **Addition 加法**：**Triangle Law (三角形法则)** — place the initial point of $\mathbf v$ at the terminal point of $\mathbf u$; then $\mathbf u+\mathbf v$ runs from the initial point of $\mathbf u$ to the terminal point of $\mathbf v$. **Parallelogram Law (平行四边形法则)** — same initial point, $\mathbf u+\mathbf v$ is the diagonal. 两法则给出同一个和。
- **Scalar multiplication 数乘**：$c\mathbf v$ has length $|c|$ times that of $\mathbf v$, same direction if $c>0$, opposite if $c<0$；$c=0$ 或 $\mathbf v=\mathbf 0$ 时为 $\mathbf 0$。**Difference**：$\mathbf u-\mathbf v=\mathbf u+(-\mathbf v)$。Two nonzero vectors are ***parallel (平行)*** if they are scalar multiples of each other.

### 2.1 Components (分量)

!!! note "📌 Definition — components & position vector"
    Placing the initial point of $\mathbf a$ at the origin, its terminal point $(a_1,a_2,a_3)$ gives the **components**: $\mathbf a=\langle a_1,a_2,a_3\rangle$. This representation $\overrightarrow{OP}$ is the **position vector (位置向量)** of the point $P(a_1,a_2,a_3)$.<br>
    Given points $A(a_1,a_2,a_3)$ and $B(b_1,b_2,b_3)$:

    $$\overrightarrow{AB}=\langle b_1-a_1,\ b_2-a_2,\ b_3-a_3\rangle\qquad\text{（终点减起点）}$$

- **Magnitude (模)**：由距离公式，$|\mathbf a|=\sqrt{a_1^2+a_2^2+a_3^2}$。
- **Operations by components**：$\mathbf a+\mathbf b=\langle a_1+b_1,a_2+b_2,a_3+b_3\rangle$，$c\mathbf a=\langle ca_1,ca_2,ca_3\rangle$——***几何定义与分量运算完全一致***。

#### Properties of vector algebra (八条运算律)

For vectors $\mathbf a,\mathbf b,\mathbf c$ in $V_3$ and scalars $c,d$:

$$\begin{array}{llll} 1.\ \mathbf a+\mathbf b=\mathbf b+\mathbf a & 2.\ \mathbf a+(\mathbf b+\mathbf c)=(\mathbf a+\mathbf b)+\mathbf c & 3.\ \mathbf a+\mathbf 0=\mathbf a & 4.\ \mathbf a+(-\mathbf a)=\mathbf 0 \\ 5.\ c(\mathbf a+\mathbf b)=c\mathbf a+c\mathbf b & 6.\ (c+d)\mathbf a=c\mathbf a+d\mathbf a & 7.\ (cd)\mathbf a=c(d\mathbf a) & 8.\ 1\,\mathbf a=\mathbf a \end{array}$$

- 中文：每条都可**按分量逐坐标验证**（归结为实数的运算律）。这八条正是线性代数中**向量空间公理**的原型（更一般的 $\mathbb R^n$ 视角见 [Linear Algebra](../../Linear%20Algebra/Vectors%20and%20Matrices.md)）。

### 2.2 Standard basis vectors & unit vectors

!!! note "📌 Definition — standard basis vectors (标准基向量)"
    $$\mathbf i=\langle1,0,0\rangle,\qquad \mathbf j=\langle0,1,0\rangle,\qquad \mathbf k=\langle0,0,1\rangle$$

    Every vector decomposes uniquely: $\mathbf a=\langle a_1,a_2,a_3\rangle=a_1\mathbf i+a_2\mathbf j+a_3\mathbf k$.<br>
    A **unit vector (单位向量)** is a vector of length $1$; the unit vector **in the same direction as** $\mathbf a\ne\mathbf 0$ is

    $$\mathbf u=\frac{\mathbf a}{|\mathbf a|}.$$

**Proof that $\mathbf u$ is a unit vector.** Since $|c\mathbf a|=|c||\mathbf a|$ and $\dfrac{1}{|\mathbf a|}>0$,

$$|\mathbf u|=\left|\frac{1}{|\mathbf a|}\mathbf a\right|=\frac{1}{|\mathbf a|}\,|\mathbf a|=1,$$

and $\mathbf u$ is a *positive* scalar multiple of $\mathbf a$, hence has the same direction. $\blacksquare$

- **Application 力的平衡/合成**：把每个力写成 $|\mathbf F|\langle\cos\theta,\sin\theta\rangle$ 型分量再相加（Stewart 例 7 吊灯张力问题即此法）。

## 3. The Dot Product (点积) — §12.3

!!! note "📌 Definition — dot product"
    $$\mathbf a\cdot\mathbf b=a_1b_1+a_2b_2+a_3b_3$$

    The result is a ***scalar*** (hence the name **scalar product 数量积**), not a vector.

**Properties** (proofs by components): for vectors $\mathbf a,\mathbf b,\mathbf c$ and scalar $c$,

1. $\mathbf a\cdot\mathbf a=|\mathbf a|^2$ — since $a_1^2+a_2^2+a_3^2=|\mathbf a|^2$;
2. $\mathbf a\cdot\mathbf b=\mathbf b\cdot\mathbf a$ — since $a_ib_i=b_ia_i$;
3. $\mathbf a\cdot(\mathbf b+\mathbf c)=\mathbf a\cdot\mathbf b+\mathbf a\cdot\mathbf c$ — since $a_i(b_i+c_i)=a_ib_i+a_ic_i$, summed over $i$;
4. $(c\mathbf a)\cdot\mathbf b=c(\mathbf a\cdot\mathbf b)=\mathbf a\cdot(c\mathbf b)$;
5. $\mathbf 0\cdot\mathbf a=0$. $\blacksquare$

#### Theorem — geometric meaning of the dot product

!!! note "📌 Theorem"
    If $\theta\in[0,\pi]$ is the angle between $\mathbf a$ and $\mathbf b$ (drawn from a common initial point), then

    $$\mathbf a\cdot\mathbf b=|\mathbf a|\,|\mathbf b|\cos\theta$$

**Proof.** Apply the **Law of Cosines (余弦定理)** to the triangle with sides $\mathbf a$, $\mathbf b$, and $\mathbf a-\mathbf b$:

$$|\mathbf a-\mathbf b|^2=|\mathbf a|^2+|\mathbf b|^2-2|\mathbf a||\mathbf b|\cos\theta.$$

（若 $\mathbf a\parallel\mathbf b$，即 $\theta=0$ 或 $\pi$，$\cos\theta=\pm1$，公式退化后仍成立。）On the other hand, by Properties 1–3,

$$|\mathbf a-\mathbf b|^2=(\mathbf a-\mathbf b)\cdot(\mathbf a-\mathbf b)=\mathbf a\cdot\mathbf a-2\,\mathbf a\cdot\mathbf b+\mathbf b\cdot\mathbf b=|\mathbf a|^2-2\,\mathbf a\cdot\mathbf b+|\mathbf b|^2.$$

Equating the two expressions and cancelling $|\mathbf a|^2+|\mathbf b|^2$ gives $-2\,\mathbf a\cdot\mathbf b=-2|\mathbf a||\mathbf b|\cos\theta$. $\blacksquare$

##### Corollary — angle & orthogonality

- $\cos\theta=\dfrac{\mathbf a\cdot\mathbf b}{|\mathbf a||\mathbf b|}$（求两向量夹角的标准公式）。
- **Orthogonality criterion**: two vectors $\mathbf a,\mathbf b$ are **orthogonal (正交/垂直)**, $\mathbf a\perp\mathbf b$, if and only if $\mathbf a\cdot\mathbf b=0$（约定 $\mathbf 0$ 与一切向量垂直）。
- **符号看方向**：$\mathbf a\cdot\mathbf b>0\Leftrightarrow\theta$ 为锐角；$<0\Leftrightarrow$ 钝角。

### 3.1 Direction angles and direction cosines (方向角与方向余弦)

The **direction angles** $\alpha,\beta,\gamma\in[0,\pi]$ of $\mathbf a\ne\mathbf 0$ are the angles it makes with the positive $x$-, $y$-, $z$-axes. Taking the dot product with $\mathbf i,\mathbf j,\mathbf k$:

$$\cos\alpha=\frac{a_1}{|\mathbf a|},\qquad\cos\beta=\frac{a_2}{|\mathbf a|},\qquad\cos\gamma=\frac{a_3}{|\mathbf a|},\qquad\cos^2\alpha+\cos^2\beta+\cos^2\gamma=1.$$

- 中文：三个方向余弦拼起来正是**单位方向向量** $\dfrac{\mathbf a}{|\mathbf a|}=\langle\cos\alpha,\cos\beta,\cos\gamma\rangle$，平方和恒为 $1$。

### 3.2 Projections (投影)

!!! note "📌 Definition — scalar & vector projection"
    Let $\mathbf a\ne\mathbf 0$. The **scalar projection** of $\mathbf b$ onto $\mathbf a$ (the **component** of $\mathbf b$ along $\mathbf a$) and the **vector projection** are

    $$\operatorname{comp}_{\mathbf a}\mathbf b=\frac{\mathbf a\cdot\mathbf b}{|\mathbf a|}\,(=|\mathbf b|\cos\theta),\qquad \operatorname{proj}_{\mathbf a}\mathbf b=\left(\frac{\mathbf a\cdot\mathbf b}{|\mathbf a|}\right)\frac{\mathbf a}{|\mathbf a|}=\frac{\mathbf a\cdot\mathbf b}{|\mathbf a|^2}\,\mathbf a.$$

    - 中文：把光垂直照向 $\mathbf a$ 所在直线，$\mathbf b$ 的**影子**就是 $\operatorname{proj}_{\mathbf a}\mathbf b$（向量），影子的**带符号长度**是 $\operatorname{comp}_{\mathbf a}\mathbf b$（标量，钝角时为负）。**记忆**：$\operatorname{proj}=\operatorname{comp}\times$ 单位向量，故分母分别是 $|\mathbf a|$ 与 $|\mathbf a|^2$。

#### Orthogonal decomposition (正交分解)

Every $\mathbf b$ splits relative to $\mathbf a$ into a parallel and a perpendicular part:

$$\mathbf b=\underbrace{\operatorname{proj}_{\mathbf a}\mathbf b}_{\parallel\,\mathbf a}+\underbrace{\bigl(\mathbf b-\operatorname{proj}_{\mathbf a}\mathbf b\bigr)}_{\perp\,\mathbf a}.$$

**Proof of orthogonality.** $\bigl(\mathbf b-\operatorname{proj}_{\mathbf a}\mathbf b\bigr)\cdot\mathbf a=\mathbf b\cdot\mathbf a-\dfrac{\mathbf a\cdot\mathbf b}{|\mathbf a|^2}\,(\mathbf a\cdot\mathbf a)=\mathbf a\cdot\mathbf b-\dfrac{\mathbf a\cdot\mathbf b}{|\mathbf a|^2}\,|\mathbf a|^2=0.$ $\blacksquare$

- **Application — Work (功)**：a constant force $\mathbf F$ moving an object along displacement $\mathbf D$ does work

    $$W=\mathbf F\cdot\mathbf D=|\mathbf F||\mathbf D|\cos\theta,$$

    i.e. (component of force along $\mathbf D$) $\times$ (distance)——只有**沿位移方向的分量**做功。

## 4. The Cross Product (叉积) — §12.4

!!! note "📌 Definition — cross product（仅对 $\mathbb R^3$ 有定义）"
    $$\mathbf a\times\mathbf b=\begin{vmatrix}\mathbf i&\mathbf j&\mathbf k\\ a_1&a_2&a_3\\ b_1&b_2&b_3\end{vmatrix}=\begin{vmatrix}a_2&a_3\\ b_2&b_3\end{vmatrix}\mathbf i-\begin{vmatrix}a_1&a_3\\ b_1&b_3\end{vmatrix}\mathbf j+\begin{vmatrix}a_1&a_2\\ b_1&b_2\end{vmatrix}\mathbf k$$

    $$=\langle a_2b_3-a_3b_2,\ a_3b_1-a_1b_3,\ a_1b_2-a_2b_1\rangle$$

    The result is a ***vector*** (hence **vector product 向量积**). 首行是符号向量，第一行按余子式展开只是**助记记号**，注意 $\mathbf j$ 前的**负号**。

#### Theorem — $\mathbf a\times\mathbf b$ is orthogonal to both $\mathbf a$ and $\mathbf b$

**Proof.** Direct computation:

$$\mathbf a\cdot(\mathbf a\times\mathbf b)=a_1(a_2b_3-a_3b_2)+a_2(a_3b_1-a_1b_3)+a_3(a_1b_2-a_2b_1)=a_1a_2b_3-a_1a_3b_2+a_2a_3b_1-a_1a_2b_3+a_1a_3b_2-a_2a_3b_1=0,$$

so $\mathbf a\times\mathbf b\perp\mathbf a$; the computation of $\mathbf b\cdot(\mathbf a\times\mathbf b)=0$ is identical with the roles of $a_i,b_i$ exchanged. $\blacksquare$

- **Right-hand rule (右手定则)**：右手四指从 $\mathbf a$ 转向 $\mathbf b$（转角 $\theta<\pi$），拇指指向 $\mathbf a\times\mathbf b$。这确定了法向的**哪一侧**。

#### Theorem — magnitude of the cross product

!!! note "📌 Theorem"
    If $\theta\in[0,\pi]$ is the angle between $\mathbf a$ and $\mathbf b$, then

    $$|\mathbf a\times\mathbf b|=|\mathbf a||\mathbf b|\sin\theta$$

**Proof.** First verify **Lagrange's identity** $|\mathbf a\times\mathbf b|^2=|\mathbf a|^2|\mathbf b|^2-(\mathbf a\cdot\mathbf b)^2$ by expanding both sides:

$$|\mathbf a\times\mathbf b|^2=(a_2b_3-a_3b_2)^2+(a_3b_1-a_1b_3)^2+(a_1b_2-a_2b_1)^2,$$

$$|\mathbf a|^2|\mathbf b|^2-(\mathbf a\cdot\mathbf b)^2=(a_1^2+a_2^2+a_3^2)(b_1^2+b_2^2+b_3^2)-(a_1b_1+a_2b_2+a_3b_3)^2;$$

both expand to $\sum_{i<j}(a_ib_j-a_jb_i)^2$ — the squared terms $a_i^2b_i^2$ cancel and the cross terms $-2a_ib_ia_jb_j$ match（逐项展开核对即可）. Then by $\mathbf a\cdot\mathbf b=|\mathbf a||\mathbf b|\cos\theta$,

$$|\mathbf a\times\mathbf b|^2=|\mathbf a|^2|\mathbf b|^2-|\mathbf a|^2|\mathbf b|^2\cos^2\theta=|\mathbf a|^2|\mathbf b|^2\sin^2\theta,$$

and since $0\le\theta\le\pi$ we have $\sin\theta\ge0$, so taking square roots loses nothing. $\blacksquare$

##### Corollaries — parallelism & area

- **Parallel criterion**：$\mathbf a\parallel\mathbf b\iff\mathbf a\times\mathbf b=\mathbf 0$（$\sin\theta=0$）。特别地 $\mathbf a\times\mathbf a=\mathbf 0$。
- **Area of the parallelogram** determined by $\mathbf a,\mathbf b$：底 $|\mathbf a|$ 乘高 $|\mathbf b|\sin\theta$，即

    $$A=|\mathbf a\times\mathbf b|;\qquad\text{triangle 三角形面积}=\tfrac12|\mathbf a\times\mathbf b|.$$

- **几何总结**：$\mathbf a\times\mathbf b$ 的**方向**由右手定则给出、垂直于两者；**长度**等于平行四边形面积。

### 4.1 Properties (运算性质)

For vectors $\mathbf a,\mathbf b,\mathbf c$ and scalar $c$:

1. $\mathbf a\times\mathbf b=-\,\mathbf b\times\mathbf a$ — ***anticommutative 反交换***（行交换使行列式变号）;
2. $(c\mathbf a)\times\mathbf b=c(\mathbf a\times\mathbf b)=\mathbf a\times(c\mathbf b)$;
3. $\mathbf a\times(\mathbf b+\mathbf c)=\mathbf a\times\mathbf b+\mathbf a\times\mathbf c$，$(\mathbf a+\mathbf b)\times\mathbf c=\mathbf a\times\mathbf c+\mathbf b\times\mathbf c$;
4. $\mathbf a\cdot(\mathbf b\times\mathbf c)=(\mathbf a\times\mathbf b)\cdot\mathbf c$;
5. $\mathbf a\times(\mathbf b\times\mathbf c)=(\mathbf a\cdot\mathbf c)\mathbf b-(\mathbf a\cdot\mathbf b)\mathbf c$（**BAC−CAB 公式**）。

!!! warning "⚠️ Not associative, not commutative"
    $$\mathbf i\times(\mathbf i\times\mathbf j)=\mathbf i\times\mathbf k=-\mathbf j,\qquad(\mathbf i\times\mathbf i)\times\mathbf j=\mathbf 0\times\mathbf j=\mathbf 0.$$

    括号位置不同结果不同，所以 $\mathbf a\times\mathbf b\times\mathbf c$ **不加括号没有意义**。基向量循环：$\mathbf i\times\mathbf j=\mathbf k,\ \mathbf j\times\mathbf k=\mathbf i,\ \mathbf k\times\mathbf i=\mathbf j$；逆序取负。

### 4.2 Scalar triple product (标量三重积)

!!! note "📌 Definition"
    $$\mathbf a\cdot(\mathbf b\times\mathbf c)=\begin{vmatrix}a_1&a_2&a_3\\ b_1&b_2&b_3\\ c_1&c_2&c_3\end{vmatrix}$$

- **Volume of the parallelepiped (平行六面体体积)** determined by $\mathbf a,\mathbf b,\mathbf c$：底面积 $|\mathbf b\times\mathbf c|$ 乘高 $|\mathbf a||\cos\varphi|$（$\varphi$ 为 $\mathbf a$ 与 $\mathbf b\times\mathbf c$ 的夹角），故

    $$V=\bigl|\mathbf a\cdot(\mathbf b\times\mathbf c)\bigr|.$$

- **Coplanarity criterion (共面判据)**：$V=0\iff\mathbf a\cdot(\mathbf b\times\mathbf c)=0\iff$ 三向量**共面**（四点共面判定即用此式）。
- **Application — Torque (力矩)**：force $\mathbf F$ applied at position $\mathbf r$ from a pivot produces torque $\boldsymbol\tau=\mathbf r\times\mathbf F$，$|\boldsymbol\tau|=|\mathbf r||\mathbf F|\sin\theta$——只有**垂直于扳手的力分量**产生转动效果，方向沿转轴（右手定则）。

## 常见易错点 / FAQ

!!! warning "⚠️ 易错点"

    - **点积是标量，叉积是向量**——写出 $\mathbf a\cdot\mathbf b$ 后再取叉积、或给 $\mathbf a\times\mathbf b$ 取余弦夹角，都是类型错误。
    - **$\operatorname{comp}_{\mathbf a}\mathbf b$ 与 $\operatorname{proj}_{\mathbf a}\mathbf b$ 不对称**：下标 $\mathbf a$ 是「被投上去的方向」，$\operatorname{proj}_{\mathbf a}\mathbf b\ne\operatorname{proj}_{\mathbf b}\mathbf a$；分母一个是 $|\mathbf a|$、一个是 $|\mathbf a|^2$。
    - **叉积只在 $\mathbb R^3$ 中定义**：二维向量要先补零 $\langle a_1,a_2,0\rangle$ 才能叉乘。
    - **由 $\mathbf a\cdot\mathbf b=0$ 推垂直，须两向量都非零**：$\mathbf 0$ 与任何向量点积为零，但谈不上夹角。
    - **$\sin$ vs $\cos$**：$|\mathbf a\times\mathbf b|=|\mathbf a||\mathbf b|\sin\theta$（面积、垂直程度），$\mathbf a\cdot\mathbf b=|\mathbf a||\mathbf b|\cos\theta$（投影、平行程度）——面积题误用点积是高频错误。
    - **叉积不满足交换律与结合律**：$\mathbf b\times\mathbf a=-\mathbf a\times\mathbf b$；$\mathbf a\times(\mathbf b\times\mathbf c)\ne(\mathbf a\times\mathbf b)\times\mathbf c$（见 §4.1 反例）。
    - **展开行列式时 $\mathbf j$ 分量带负号**，漏掉负号会导致法向量方向、面积全错。

!!! question "❓ 常见问题"

    - *行列式记号为什么「碰巧」算出叉积？* 第一行放 $\mathbf i,\mathbf j,\mathbf k$ 的「行列式」本身不合法（元素不是数），它只是**助记符**：按第一行余子式展开，恰好复现叉积的分量定义；行交换变号则解释了反交换律。
    - *什么时候用点积、什么时候用叉积？* 要**角度/投影/判断垂直/做功** → 点积（输出标量）；要**法向量/面积/判断平行/力矩/体积** → 叉积（输出向量；体积再点乘一次）。
    - *proj 公式的分母怎么记？* 先记 $\operatorname{comp}_{\mathbf a}\mathbf b=\dfrac{\mathbf a\cdot\mathbf b}{|\mathbf a|}$（影子长度），再乘单位向量 $\dfrac{\mathbf a}{|\mathbf a|}$，两个 $|\mathbf a|$ 相乘自然得到 $|\mathbf a|^2$。
    - *为什么 $\theta$ 限定在 $[0,\pi]$？* 两向量间的夹角取不超过平角的那一个；这保证 $\sin\theta\ge0$，使 $|\mathbf a\times\mathbf b|$ 是长度（非负）而 $\cos\theta$ 的符号忠实反映锐角/钝角。

## 推荐练习 (Recommended Exercises)

!!! info "✏️ Stewart *Calculus* 9e — §12.1–12.4"
    **基础 (Fundamentals)** — 坐标、分量与两种乘积的直接计算

    - §12.1 **1–11 odd**（描点、卦限、距离公式）、**13–17 odd**（球面方程与配方法）
    - §12.2 **5–13 odd**（几何加减与分量表示）、**15–23 odd**（$\overrightarrow{AB}$、模、线性组合）
    - §12.3 **1–15 odd**（点积计算与夹角公式，必练）
    - §12.4 **1–13 odd**（叉积计算、验证正交、右手定则判方向）

    **综合 (Consolidation)** — 区域、投影、面积体积

    - §12.1 **23–37 odd**（方程/不等式描述的 $\mathbb R^3$ 区域，训练"一个方程 $=$ 一张曲面"）
    - §12.2 **25–33 odd**（单位向量与方向）、**35–37 odd, 39**（力的合成与张力应用）
    - §12.3 **17–29 odd**（判垂直、方向角方向余弦）、**39–43 odd, 47, 49**（comp/proj 与做功）
    - §12.4 **17–27 odd**（平行四边形/三角形面积、标量三重积与体积）

    **挑战 (Challenge)** — 证明与几何推理

    - §12.1 **39–45 odd**（用距离/球面语言刻画几何轨迹）
    - §12.2 **45, 47**（用向量法证几何命题）
    - §12.3 **51, 53**（正交分解与几何应用）、**61, 62, 64**（Cauchy–Schwarz 与三角不等式的向量证明）
    - §12.4 **29–33 odd**（力矩与共面判定）、**43, 47**（叉积恒等式的证明）

**关联**：[Lines, Planes, and Quadric Surfaces](Lines%2C%20Planes%2C%20and%20Quadric%20Surfaces.md)（§12.5–12.6，直线/平面方程处处依赖 $\mathbf v$、$\mathbf n=\mathbf a\times\mathbf b$ 与投影距离公式）· [Vector Functions](Vector%20Functions%20and%20Their%20Calculus.md)（§13.1–13.2，把向量换成向量值函数）· [Linear Algebra: Vectors and Matrices](../../Linear%20Algebra/Vectors%20and%20Matrices.md)（更一般的 $\mathbb R^n$ 视角：点积推广为内积，八条运算律即向量空间公理）。
