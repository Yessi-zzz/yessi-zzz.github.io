---
date: 2026-09-09
tags:
  - math
  - calculus
---

!!! abstract "🧲 Vector Fields and Line Integrals · Stewart §16.1–16.3"
    A **vector field** assigns a vector to each point of a region — the model for wind, fluid flow, and force. A **line integral** integrates along a *curve* instead of an interval: with respect to arc length it generalizes $\int_a^b f\,dx$, and for a vector field $\int_C\mathbf F\cdot d\mathbf r$ measures **work**. The **Fundamental Theorem for Line Integrals** shows that ***gradient fields*** obey an FTC-type law: $\int_C\nabla f\cdot d\mathbf r=f(\text{end})-f(\text{start})$, so their integrals are **path independent** — the key concept of ***conservative fields***.

    - 中文：向量场 = 给区域中每个点配一个向量；曲线积分 = 把积分区间换成一条曲线。核心主线：**梯度场（保守场）的曲线积分只看起点终点、不看路径**——这是一维微积分基本定理在曲线上的推广，也是整章五大定理的第一块拼图。
    - 补充（2026-12-03）：§3.1 线积分的本质（切分、相乘、求和；两类线积分对照；与参数化无关的定理及证明；FTLI 作为小变化相加；微分形式视角）。

## 1. Vector Fields (向量场) — §16.1

!!! note "📌 Definition — vector field"
    Let $D\subseteq\mathbb R^2$. A **vector field on $\mathbb R^2$** is a function $\mathbf F$ that assigns to each point $(x,y)\in D$ a two-dimensional vector $\mathbf F(x,y)$. In component form, with **component functions (分量函数)** *$P$* and *$Q$*:

    $$\mathbf F(x,y)=P(x,y)\,\mathbf i+Q(x,y)\,\mathbf j=\langle P(x,y),\,Q(x,y)\rangle$$

    Likewise a vector field on $E\subseteq\mathbb R^3$ is $\mathbf F(x,y,z)=P\,\mathbf i+Q\,\mathbf j+R\,\mathbf k$. $\mathbf F$ is **continuous** $\iff$ its component functions are continuous.

    - 中文：向量场是「点 $\mapsto$ 向量」的函数；标量函数（如 $f(x,y)$）则叫 **scalar field (标量场)** 与之对照。

- **Sketching (画法)**：在若干代表点 $(x,y)$ 处，画出以该点为***起点***的箭头 $\mathbf F(x,y)$。例：$\mathbf F(x,y)=\langle -y,x\rangle$ 处处与位置向量垂直（$\mathbf F\cdot\mathbf r=-yx+xy=0$），长度 $|\mathbf F|=|\mathbf r|$，故为**绕原点逆时针旋转**的场。
- **Physical examples (物理例子)**：
    - **Velocity field (速度场)** $\mathbf V(x,y,z)$：海流、风场中每点的流速。
    - **Gravitational field (引力场)**：由 Newton 万有引力定律，位于原点质量 $M$ 对位于 $\mathbf x=\langle x,y,z\rangle$ 处质量 $m$ 的引力为

        $$\mathbf F(\mathbf x)=-\frac{mMG}{|\mathbf x|^3}\,\mathbf x$$

        （指向原点，大小 $mMG/|\mathbf x|^2$）。

    - **Electric field (电场)**：Coulomb 定律给出同型公式 $\mathbf F(\mathbf x)=\dfrac{\varepsilon qQ}{|\mathbf x|^3}\mathbf x$。

### 1.1 Gradient fields and conservative fields

If $f$ is a scalar function of two variables, its gradient $\nabla f=\langle f_x,f_y\rangle$ is a vector field, called a ***gradient field (梯度场)***（三元同理，$\nabla f=\langle f_x,f_y,f_z\rangle$）。

!!! note "📌 Definition — conservative field & potential function"
    A vector field $\mathbf F$ is called **conservative (保守场)** if it is the gradient of some scalar function: $\mathbf F=\nabla f$. Such an $f$ is called a **potential function (势函数)** for $\mathbf F$.

    - 中文：「保守」的名字来自 §4.4 的能量守恒；势函数不唯一——相差常数的 $f+K$ 都是势函数。

- 例：引力场是保守场，势函数 $f(x,y,z)=\dfrac{mMG}{\sqrt{x^2+y^2+z^2}}$（直接求偏导可验证 $\nabla f=\mathbf F$）。
- **几何**：梯度场的箭头***垂直于 $f$ 的等值线***，指向 $f$ 增大的方向，在等值线密处更长（见 §14.6 梯度性质）。
- ❓***哪些场是保守的？怎么找 $f$？***——这是 §16.3 与 §16.5 的中心问题。

## 2. Line Integrals of Scalar Functions (对弧长的曲线积分) — §16.2

### 2.1 Definition with respect to arc length

Let $C$ be a **smooth plane curve** $\mathbf r(t)=\langle x(t),y(t)\rangle$, $a\le t\le b$（smooth：$\mathbf r'$ 连续且 $\mathbf r'(t)\neq\mathbf 0$）。Divide $[a,b]$ into subintervals; this divides $C$ into arcs of length $\Delta s_i$ with sample points $(x_i^*,y_i^*)$.

!!! note "📌 Definition — line integral with respect to arc length"
    $$\int_C f(x,y)\,ds=\lim_{n\to\infty}\sum_{i=1}^n f(x_i^*,y_i^*)\,\Delta s_i$$

    By the arc-length formula $s(t)=\int_a^t|\mathbf r'(u)|\,du$, we have $\dfrac{ds}{dt}=|\mathbf r'(t)|$, so

    $$\int_C f(x,y)\,ds=\int_a^b f\bigl(\mathbf r(t)\bigr)\,\bigl|\mathbf r'(t)\bigr|\,dt=\int_a^b f\bigl(x(t),y(t)\bigr)\sqrt{\Bigl(\tfrac{dx}{dt}\Bigr)^2+\Bigl(\tfrac{dy}{dt}\Bigr)^2}\,dt$$

    - 中文：**弧长微元 $ds=|\mathbf r'(t)|\,dt$**——正是 [3. Arc Length, Curvature, and Motion in Space](../Vectors%20and%20Vector%20Functions/Arc%20Length%2C%20Curvature%2C%20and%20Motion%20in%20Space.md) 中弧长函数的导数。计算流程：***参数化 → 代入 $f$ → 乘 $|\mathbf r'|$ → 对 $t$ 积分***。

- The value is **independent of the parametrization**（只要方向遍历一次），因为它本质上只依赖曲线本身与 $f$。
- 取 $f\equiv 1$ 时 $\int_C ds=L$，退化为**弧长**。
- **Piecewise-smooth curves (分段光滑曲线)**：$C=C_1\cup C_2\cup\cdots\cup C_n$ 首尾相接时，$\int_C f\,ds=\sum_i\int_{C_i}f\,ds$。
- **Physical meaning (物理意义)**：若 $\rho(x,y)$ 是细丝的线密度，则质量 $m=\int_C\rho\,ds$，质心 $\bar x=\frac1m\int_C x\rho\,ds$, $\bar y=\frac1m\int_C y\rho\,ds$。几何上 $\int_C f\,ds$（$f\ge0$）是以 $C$ 为底、高为 $f$ 的「**幕墙**」面积。

### 2.2 Line integrals with respect to $x$ and $y$

Replacing $\Delta s_i$ by $\Delta x_i=x_i-x_{i-1}$ or $\Delta y_i$ gives the **line integrals with respect to $x$ and $y$ (对坐标的曲线积分)**:

$$\int_C f(x,y)\,dx=\int_a^b f\bigl(x(t),y(t)\bigr)\,x'(t)\,dt,\qquad \int_C f(x,y)\,dy=\int_a^b f\bigl(x(t),y(t)\bigr)\,y'(t)\,dt$$

- They usually appear together, abbreviated

    $$\int_C P\,dx+Q\,dy=\int_C P(x,y)\,dx+\int_C Q(x,y)\,dy.$$

- **常用参数化**：线段 from $\mathbf r_0$ to $\mathbf r_1$ 用 $\mathbf r(t)=(1-t)\mathbf r_0+t\,\mathbf r_1,\ 0\le t\le1$（见 [1. Lines, Planes, and Quadric Surfaces](../Vectors%20and%20Vector%20Functions/Lines%2C%20Planes%2C%20and%20Quadric%20Surfaces.md)）。

!!! warning "⚠️ Orientation (方向) 的影响"
    Let $-C$ denote the same curve traversed in the **opposite direction**. Then

    $$\int_{-C}f\,ds=\int_C f\,ds\quad\text{but}\quad\int_{-C}f\,dx=-\int_C f\,dx,\qquad\int_{-C}f\,dy=-\int_C f\,dy$$

    - 中文：**弧长积分不看方向**（$\Delta s_i>0$ 恒正）；**对 $x,y$ 的积分反向要变号**（$\Delta x_i$ 换符号）。因此对坐标/对向量场的曲线积分必须先指明***定向***。

### 2.3 Line integrals in space

For a smooth space curve $\mathbf r(t)=\langle x(t),y(t),z(t)\rangle$, $a\le t\le b$:

$$\int_C f(x,y,z)\,ds=\int_a^b f\bigl(\mathbf r(t)\bigr)\,|\mathbf r'(t)|\,dt,\qquad \int_C P\,dx+Q\,dy+R\,dz\ \text{defined analogously.}$$

- 记忆：统一写成紧凑形式 $\int_a^b f(\mathbf r(t))\,|\mathbf r'(t)|\,dt$——平面与空间**同一公式**。

## 3. Line Integrals of Vector Fields (向量场的曲线积分)

**Motivation — work (功)**：常力沿直线做功 $W=\mathbf F\cdot\mathbf D$（§12.3）。对变力 $\mathbf F$ 沿曲线 $C$：把 $C$ 切成小弧，在每小弧上力近似为常量 $\mathbf F(x_i^*,y_i^*,z_i^*)$、位移近似为 $\Delta s_i\,\mathbf T(x_i^*,y_i^*,z_i^*)$（*$\mathbf T$* 为单位切向量），故 $W\approx\sum\mathbf F\cdot\mathbf T\,\Delta s_i\to\int_C\mathbf F\cdot\mathbf T\,ds$。

!!! note "📌 Definition — line integral of a vector field"
    Let $\mathbf F$ be a continuous vector field on a smooth curve $C$: $\mathbf r(t)$, $a\le t\le b$. The **line integral of $\mathbf F$ along $C$** is

    $$\int_C\mathbf F\cdot d\mathbf r=\int_a^b\mathbf F\bigl(\mathbf r(t)\bigr)\cdot\mathbf r'(t)\,dt=\int_C\mathbf F\cdot\mathbf T\,ds$$

    - 中文：三种写法等价——$\mathbf F\cdot\mathbf T\,ds=\mathbf F\cdot\dfrac{\mathbf r'}{|\mathbf r'|}\,|\mathbf r'|\,dt=\mathbf F\cdot\mathbf r'\,dt=\mathbf F\cdot d\mathbf r$。物理意义：***力场沿曲线做的功***，只有**切向分量**做功。

!!! tip "🔑 Three equivalent notations (三位一体)"
    With $\mathbf F=\langle P,Q,R\rangle$:

    $$\int_C\mathbf F\cdot d\mathbf r=\int_C\mathbf F\cdot\mathbf T\,ds=\int_C P\,dx+Q\,dy+R\,dz$$

    - 中文：**向量形式、切向分量形式、对坐标形式是同一个积分**。看到 $\int_C P\,dx+Q\,dy+R\,dz$ 就应立刻想到向量场 $\langle P,Q,R\rangle$，反之亦然。由 §2.2，***反向则变号***：$\int_{-C}\mathbf F\cdot d\mathbf r=-\int_C\mathbf F\cdot d\mathbf r$。

### 3.1 What a line integral really is (线积分的本质)

!!! abstract "🧭 The whole idea in one paragraph"
    Every integral follows the same recipe: **chop** the domain into small pieces, **multiply** a local quantity by the size of each piece, **add**, and take the limit. A line integral runs this recipe along a curve. The two kinds differ only in what "the size of a piece" means: its **length** $\Delta s$ (a number) for $\int_Cf\,ds$, or its **displacement** $\Delta\mathbf r$ (a vector, combined with $\mathbf F$ by a dot product) for $\int_C\mathbf F\cdot d\mathbf r$.

    - 中文：所有积分都是"**切分、相乘、求和、取极限**"。线积分把这个配方从区间搬到曲线上。两类线积分唯一的区别是每一小段的"大小"用什么量：用**长度** $\Delta s$（一个数），还是用**位移** $\Delta\mathbf r$（一个向量，与 $\mathbf F$ 做点积）。理解了这一点，所有公式都只是在计算"这一小段贡献多少"。

#### The two kinds side by side (两类线积分对照)

| | $\int_Cf\,ds$ | $\int_C\mathbf F\cdot d\mathbf r$ |
|---|---|---|
| 每一小段的"大小" | 长度 $\Delta s_i>0$ | 位移 $\Delta\mathbf r_i\approx\mathbf T\,\Delta s_i$ |
| 每一小段的贡献 | $f\times$长度 | $\mathbf F$ 沿路径方向的分量 $\times$ 长度 |
| 几何意义（$f\ge0$） | 以 $C$ 为底、高为 $f$ 的"幕墙"面积 | 沿路径累积的"顺着走的程度" |
| 物理意义 | 线密度为 $f$ 的细丝的质量 | 力做的功；$C$ 闭合时是流体的**环量 (circulation)** |
| 反向走 | 不变 | 变号 |
| 计算 | $\int_a^bf(\mathbf r(t))\,\lvert\mathbf r'(t)\rvert\,dt$ | $\int_a^b\mathbf F(\mathbf r(t))\cdot\mathbf r'(t)\,dt$ |

- **They are one idea, not two.** Since $d\mathbf r=\mathbf T\,ds$, the vector line integral is the scalar line integral of the **tangential component**: $\int_C\mathbf F\cdot d\mathbf r=\int_C(\mathbf F\cdot\mathbf T)\,ds$. So $\int_C\mathbf F\cdot d\mathbf r$ only "sees" the part of $\mathbf F$ along the path; the part perpendicular to the path contributes nothing. 中文：向量场线积分就是把"切向分量 $\mathbf F\cdot\mathbf T$"当作被积函数的弧长积分，所以垂直于路径的分量完全不起作用。
- **Walking in the wind (顶风顺风的比喻)**：沿路径走，风就是 $\mathbf F$。顺风的路段贡献为正，顶风的路段贡献为负，横风（垂直于路径）贡献为零。$\int_C\mathbf F\cdot d\mathbf r$ 就是全程"被风推了多少"。
- *Example*：沿单位圆逆时针一圈，$\mathbf r(t)=\langle\cos t,\sin t\rangle$。旋转场 $\mathbf F=\langle-y,x\rangle$ 处处与路径同向，$\mathbf F\cdot\mathbf r'=\sin^2t+\cos^2t=1$，积分为 $2\pi$；径向场 $\mathbf G=\langle x,y\rangle$ 处处与路径垂直，$\mathbf G\cdot\mathbf r'=0$，积分为 $0$。两个场大小一样，线积分却完全不同：**线积分量的不是场有多强，而是场有多"顺着路径"**。

#### Theorem: independence of parametrization (与参数化无关)

!!! note "📌 Theorem"
    Let $\mathbf r(t)$, $a\le t\le b$, parametrize $C$, and let $\tilde{\mathbf r}(u)=\mathbf r(\varphi(u))$, $c\le u\le d$, where $\varphi$ is continuously differentiable with $\varphi'(u)\neq0$ and maps $[c,d]$ onto $[a,b]$. If $\varphi'>0$ (same orientation), then both $\int_Cf\,ds$ and $\int_C\mathbf F\cdot d\mathbf r$ are unchanged. If $\varphi'<0$ (reversed orientation), $\int_Cf\,ds$ is unchanged and $\int_C\mathbf F\cdot d\mathbf r$ changes sign.

**Proof.** By the Chain Rule, $\tilde{\mathbf r}'(u)=\mathbf r'(\varphi(u))\,\varphi'(u)$.

*Vector case.* $\int_c^d\mathbf F(\tilde{\mathbf r}(u))\cdot\tilde{\mathbf r}'(u)\,du=\int_c^d\mathbf F(\mathbf r(\varphi(u)))\cdot\mathbf r'(\varphi(u))\,\varphi'(u)\,du$. Substitute $t=\varphi(u)$, $dt=\varphi'(u)\,du$. If $\varphi'>0$ the limits become $a$ to $b$ and we recover $\int_a^b\mathbf F(\mathbf r(t))\cdot\mathbf r'(t)\,dt$. If $\varphi'<0$ the limits become $b$ to $a$, which is the negative of that integral.

*Arc-length case.* $|\tilde{\mathbf r}'(u)|=|\mathbf r'(\varphi(u))|\,|\varphi'(u)|$. If $\varphi'>0$ the same substitution gives $\int_a^bf(\mathbf r(t))\,|\mathbf r'(t)|\,dt$. If $\varphi'<0$, then $|\varphi'|=-\varphi'$ and the limits become $b$ to $a$; the two minus signs cancel, so the value is again $\int_a^bf(\mathbf r(t))\,|\mathbf r'(t)|\,dt$. $\blacksquare$

- 中文：参数 $t$ 只是一个"时钟"，记录你**怎么走**这条路；$ds$ 和 $d\mathbf r$ 量的是**路本身**。走得快，每一小段用的时间短，但速度因子 $|\mathbf r'|$ 或 $\mathbf r'$ 恰好补回来，这正是链式法则。只有方向会影响 $d\mathbf r$（位移有方向），不影响 $ds$（长度永远为正）。这条定理也解释了 §2.2 方向规则的来源。

#### The FTLI as adding up small changes (FTLI 的本质：小变化相加)

If $\mathbf F=\nabla f$, each piece contributes $\nabla f\cdot\Delta\mathbf r\approx\Delta f$, the change of $f$ across that piece (linear approximation, [§14.4](../Partial%20Derivatives/Partial%20Derivatives%20and%20Tangent%20Planes.md)). Adding the small changes along the path **telescopes**: $\sum\Delta f=f(\text{end})-f(\text{start})$. This is exactly the content of §4.

- 中文：对梯度场，每一小段的贡献就是 $f$ 在这一小段上的**增量**，全程加起来只剩"终点减起点"。就像爬山时累计的海拔变化只取决于起点和终点的海拔，和走哪条路无关。
- 非保守场没有这样的"海拔函数"。上面的旋转场 $\langle-y,x\rangle$ 绕一圈积出 $2\pi$，就像一座永远向上、却回到原地的旋转楼梯，所以它不可能是任何函数的梯度。

#### Beyond Math 11: differential forms (更高视角：微分形式)

!!! info "🔭 Line integrals integrate 1-forms"
    The expression $P\,dx+Q\,dy+R\,dz$ is a **differential 1-form**: a machine that takes a small displacement $\Delta\mathbf r$ and returns the number $P\,\Delta x+Q\,\Delta y+R\,\Delta z$. A line integral is the natural way to integrate a 1-form over an **oriented curve**, which is why orientation matters and parametrization does not. Conservative fields correspond to **exact** forms $df$, and the FTLI reads $\int_C df=f(\text{end})-f(\text{start})$. The FTC, the FTLI, Green's, Stokes' and the Divergence Theorems are all special cases of the **generalized Stokes theorem** $\int_{\partial M}\omega=\int_M d\omega$ (see the capstone table in [4. Stokes' Theorem and the Divergence Theorem](Stokes%27%20Theorem%20and%20the%20Divergence%20Theorem.md)). The vortex field in the FAQ below is "closed but not exact" on the plane minus the origin; measuring that failure is the starting point of de Rham cohomology. 课外拓展，证明略。

## 4. The Fundamental Theorem for Line Integrals — §16.3

#### Fundamental Theorem for Line Integrals (FTLI)

!!! note "📌 Theorem"
    Let $C$ be a smooth curve given by $\mathbf r(t)$, $a\le t\le b$, and let $f$ be a differentiable function of two or three variables whose gradient $\nabla f$ is continuous on $C$. Then

    $$\int_C\nabla f\cdot d\mathbf r=f\bigl(\mathbf r(b)\bigr)-f\bigl(\mathbf r(a)\bigr)$$

    - 中文：**曲线积分基本定理**——梯度场的曲线积分 $=$ 势函数在终点、起点的差，***与路径无关***。与 FTC $\int_a^b F'(x)\,dx=F(b)-F(a)$ 完全平行：$\nabla f$ 是「导数」，端点值之差是「答案」。

**Proof.** By the definition and the **Chain Rule (链式法则)** (§14.5),

$$\int_C\nabla f\cdot d\mathbf r=\int_a^b\nabla f(\mathbf r(t))\cdot\mathbf r'(t)\,dt=\int_a^b\left(\frac{\partial f}{\partial x}\frac{dx}{dt}+\frac{\partial f}{\partial y}\frac{dy}{dt}+\frac{\partial f}{\partial z}\frac{dz}{dt}\right)dt=\int_a^b\frac{d}{dt}\,f\bigl(\mathbf r(t)\bigr)\,dt.$$

The integrand is the derivative of the single-variable function $t\mapsto f(\mathbf r(t))$, so the **FTC** gives $f(\mathbf r(b))-f(\mathbf r(a))$. For a piecewise-smooth $C$, apply this on each smooth piece and telescope. $\blacksquare$

### 4.1 Path independence and closed curves

!!! note "📌 Definition"
    $\int_C\mathbf F\cdot d\mathbf r$ is **independent of path (与路径无关)** in a domain $D$ if $\int_{C_1}\mathbf F\cdot d\mathbf r=\int_{C_2}\mathbf F\cdot d\mathbf r$ for **any** two paths $C_1,C_2$ in $D$ with the same initial and terminal points. A curve is **closed (闭曲线)** if its terminal point coincides with its initial point: $\mathbf r(b)=\mathbf r(a)$.

#### Theorem — path independence $\iff$ zero on closed loops

!!! note "📌 Theorem"
    $\displaystyle\int_C\mathbf F\cdot d\mathbf r$ is independent of path in $D$ $\iff$ $\displaystyle\oint_C\mathbf F\cdot d\mathbf r=0$ for **every** closed path $C$ in $D$.

**Proof.** ($\Rightarrow$) Let $C$ be closed, from $A$ back to $A$. Pick any point $B$ on $C$, splitting $C$ into $C_1$ (from $A$ to $B$) and $C_2$ (from $B$ to $A$). Then $-C_2$ also runs from $A$ to $B$, so path independence gives

$$\oint_C\mathbf F\cdot d\mathbf r=\int_{C_1}\mathbf F\cdot d\mathbf r+\int_{C_2}\mathbf F\cdot d\mathbf r=\int_{C_1}\mathbf F\cdot d\mathbf r-\int_{-C_2}\mathbf F\cdot d\mathbf r=0.$$

($\Leftarrow$) Let $C_1,C_2$ both run from $A$ to $B$ in $D$. Then $C=C_1\cup(-C_2)$ is a closed path, so

$$0=\oint_C\mathbf F\cdot d\mathbf r=\int_{C_1}\mathbf F\cdot d\mathbf r-\int_{C_2}\mathbf F\cdot d\mathbf r,$$

i.e. the two integrals agree. $\blacksquare$

#### Theorem — path independence $\Rightarrow$ conservative

!!! note "📌 Theorem"
    Suppose $\mathbf F$ is continuous on an **open connected** region $D$. If $\int_C\mathbf F\cdot d\mathbf r$ is independent of path in $D$, then $\mathbf F$ is conservative on $D$: there exists $f$ with $\nabla f=\mathbf F$.

    - 中文：思路是***用积分造势函数***：固定基点 $A$，定义 $f(x,y)=\int_A^{(x,y)}\mathbf F\cdot d\mathbf r$（与路径无关故良定义），再用「最后一小段走水平/竖直线」证明 $f_x=P,\ f_y=Q$。证明略，详见 Stewart §16.3 Theorem 4。

- 合并三个定理：在 open connected $D$ 上，***conservative $\iff$ path independent $\iff$ 所有闭路积分为 $0$***。

### 4.2 A test for conservative fields

#### Theorem — necessity: $P_y=Q_x$

!!! note "📌 Theorem"
    If $\mathbf F=P\,\mathbf i+Q\,\mathbf j$ is conservative on $D$, where $P,Q$ have continuous first-order partial derivatives on $D$, then throughout $D$

    $$\frac{\partial P}{\partial y}=\frac{\partial Q}{\partial x}$$

**Proof.** Since $\mathbf F=\nabla f$, we have $P=f_x$ and $Q=f_y$. Because $P,Q$ have continuous first partials, $f$ has continuous second partials, so **Clairaut's Theorem** applies:

$$\frac{\partial P}{\partial y}=f_{xy}=f_{yx}=\frac{\partial Q}{\partial x}.\qquad\blacksquare$$

!!! note "📌 Definition — connected & simply-connected"

    - A **simple curve (简单曲线)** does not intersect itself between its endpoints.
    - An open region $D$ is **connected (连通)** if any two points of $D$ can be joined by a path lying in $D$.
    - A connected region $D$ is **simply-connected (单连通)** if every simple closed curve in $D$ encloses only points of $D$.
    - 中文：单连通 = **没有洞、不是几块拼的**。圆盘单连通；圆环 (annulus)、去掉一点的平面都***不***单连通。

#### Theorem — sufficiency on simply-connected regions

!!! note "📌 Theorem"
    Let $\mathbf F=P\,\mathbf i+Q\,\mathbf j$ on an **open simply-connected** region $D$, with $P,Q$ having continuous first-order partials and

    $$\frac{\partial P}{\partial y}=\frac{\partial Q}{\partial x}\quad\text{throughout }D.$$

    Then $\mathbf F$ is conservative.

    - 中文：这是上一定理的**逆命题**，多了「单连通」假设——***不可省略***（反例见易错点）。其证明要用 [Green's Theorem](Green%27s%20Theorem%2C%20Curl%20and%20Divergence.md)，故 Stewart 到 §16.4 才补证。三维版本（$\operatorname{curl}\mathbf F=\mathbf 0$ ⟹ 保守）见同一篇笔记 §16.5。

### 4.3 Reconstructing a potential function (求势函数的标准流程)

!!! example "✏️ Worked pattern — $\mathbf F=(3+2xy)\,\mathbf i+(x^2-3y^2)\,\mathbf j$"

    1. **Check**: $P_y=2x=Q_x$，且 $\mathbf F$ 定义在全平面 $\mathbb R^2$（open, simply-connected）⟹ conservative。
    2. **Integrate $P$ in $x$**: $f(x,y)=\int(3+2xy)\,dx=3x+x^2y+g(y)$ — ***积分“常数”是 $y$ 的函数 $g(y)$***。
    3. **Differentiate in $y$ and match $Q$**: $f_y=x^2+g'(y)\stackrel{!}{=}x^2-3y^2\Rightarrow g'(y)=-3y^2\Rightarrow g(y)=-y^3+K$。
    4. **Conclude**: $f(x,y)=3x+x^2y-y^3+K$。
    5. **Use it**: 沿任何从 $\mathbf r(0)$ 到 $\mathbf r(1)$ 的曲线，$\int_C\mathbf F\cdot d\mathbf r=f(\text{end})-f(\text{start})$，***完全不用参数化曲线***。
    - 三元情形同理：对 $x$ 积分得 $f=\cdots+g(y,z)$，再依次用 $f_y=Q$、$f_z=R$ 确定 $g$。若第 3 步出现含 $x$ 的项无法消去，说明场***不保守***。

### 4.4 Application — conservation of energy (能量守恒)

Let $\mathbf F$ be a force field moving an object along $C:\mathbf r(t)$, $a\le t\le b$, with $A=\mathbf r(a)$, $B=\mathbf r(b)$. By **Newton's Second Law** $\mathbf F(\mathbf r(t))=m\,\mathbf r''(t)$, the work is

$$W=\int_C\mathbf F\cdot d\mathbf r=\int_a^b m\,\mathbf r''\cdot\mathbf r'\,dt=\frac m2\int_a^b\frac{d}{dt}\bigl|\mathbf r'(t)\bigr|^2dt=\frac m2\Bigl(|\mathbf v(b)|^2-|\mathbf v(a)|^2\Bigr)=K(B)-K(A),$$

where $K=\tfrac12m|\mathbf v|^2$ is **kinetic energy (动能)**——***功 $=$ 动能变化***。

If moreover $\mathbf F$ is conservative, define **potential energy (势能)** $P=-f$ (so $\mathbf F=-\nabla P$); FTLI gives $W=f(B)-f(A)=P(A)-P(B)$. Equating the two expressions:

$$K(A)+P(A)=K(B)+P(B)$$

- 中文：保守力场中***动能 $+$ 势能守恒***——这就是 "conservative" 一词的来历。$\blacksquare$

## 常见易错点 / FAQ

!!! warning "⚠️ 易错点"

    - **算 $\int_C f\,ds$ 忘乘 $|\mathbf r'(t)|$**：$ds\neq dt$！必须 $ds=|\mathbf r'(t)|\,dt$。同理面积分里是 $|\mathbf r_u\times\mathbf r_v|$。
    - **只验 $P_y=Q_x$ 就断定保守**：还需定义域**单连通**。反例（涡旋场）：

        $$\mathbf F=\Bigl\langle\frac{-y}{x^2+y^2},\ \frac{x}{x^2+y^2}\Bigr\rangle\quad\text{满足 }P_y=Q_x\ \text{处处成立（}(0,0)\text{ 除外）},$$

        但沿单位圆 $\oint_C\mathbf F\cdot d\mathbf r=2\pi\neq0$，故在 $\mathbb R^2\setminus\{(0,0)\}$（有洞，非单连通）上***不保守***。

    - **方向**：$\int_{-C}f\,ds=\int_C f\,ds$，但 $dx,dy,dz$ 型与 $\mathbf F\cdot d\mathbf r$ 型**反向变号**。题目给「从 $(0,1)$ 到 $(1,2)$」时参数化方向必须一致。
    - **FTLI 只对梯度场成立**：一般场 $\int_C\mathbf F\cdot d\mathbf r$ 依赖路径，不能只代端点。先判保守，再享受捷径。
    - **势函数的积分常数**：对 $x$ 积分后的“常数”是 $g(y)$（或 $g(y,z)$），不是数字 $C$。

!!! question "❓ 常见问题"

    - *线积分和普通定积分什么关系？* 取 $C$ 为 $x$ 轴上区间 $[a,b]$（$\mathbf r(t)=\langle t,0\rangle$），则 $\int_C f\,ds=\int_a^b f(x,0)\,dx$——普通积分是曲线积分的特例。
    - *为什么功只用切向分量？* 位移方向是切向；法向分量不产生位移方向的贡献（$\mathbf F\cdot\mathbf T$ 是 $\mathbf F$ 在运动方向上的投影）。
    - *换参数化会改变答案吗？* 不会（同向、单次遍历时）：曲线积分的值只依赖曲线与定向，这是代换法则的直接推论。证明见 §3.1。
    - *怎么快速判断一个场不保守？* ① $P_y\neq Q_x$；② 找到一条闭路积分 $\neq0$；③ 图像上箭头「绕圈」（沿某闭环处处顺着走）都说明不保守。

## 推荐练习 (Recommended Exercises)

!!! info "✏️ Stewart *Calculus* 9e — §16.1 / §16.2 / §16.3（课程指定题目）"
    **基础 (Fundamentals)** — 认识向量场、掌握参数化计算

    - §16.1 **1–10**（画向量场，建立几何直觉）、**11–18**（场与图配对，练"看公式想图像"）
    - §16.1 **25–29**（梯度场：求 $\nabla f$ 并与图形对照）
    - §16.2 **1–8**（平面曲线上 $ds$ 型积分，练熟 $ds=|\mathbf r'|dt$）、**9–16**（空间曲线与 $dx,dy,dz$ 型）
    - §16.3 **3–10**（判定保守并求势函数——本节核心技能）

    **综合 (Consolidation)** — 向量场积分与 FTLI

    - §16.2 **17**、**21–24**（$\int_C\mathbf F\cdot d\mathbf r$ 的计算）
    - §16.2 **31a**、**32a**、**34a**（结合具体场景列式计算）
    - §16.3 **12–20**（求 $f$ 并用 FTLI 算积分，体会"免参数化"的捷径）
    - §16.3 **23–24**（验证与路径无关）

    **挑战 (Challenge)**

    - §16.2 **36**（细丝的质量与质心：物理应用）、**41**（变力做功）
    - §16.3 **25**（用 FTLI 求功）、**29–30**（connected / simply-connected 概念辨析）

**关联**：[2. Green's Theorem, Curl and Divergence](Green%27s%20Theorem%2C%20Curl%20and%20Divergence.md)（$\oint$ 与二重积分的桥梁）· [3. Surface Integrals](Surface%20Integrals.md) · [4. Stokes' Theorem and the Divergence Theorem](Stokes%27%20Theorem%20and%20the%20Divergence%20Theorem.md)（五大定理的统一图景）· [3. Arc Length, Curvature, and Motion in Space](../Vectors%20and%20Vector%20Functions/Arc%20Length%2C%20Curvature%2C%20and%20Motion%20in%20Space.md)（$ds$ 与弧长参数）· [Dot/Cross Products](../Vectors%20and%20Vector%20Functions/Vectors%2C%20the%20Dot%20Product%2C%20and%20the%20Cross%20Product.md)（$\mathbf F\cdot\mathbf T$ 与功）。
