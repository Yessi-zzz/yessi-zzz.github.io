---
date: 2026-09-09
tags:
  - math
  - calculus
---

!!! abstract "⛰️ Maxima, Minima, and Lagrange Multipliers · Stewart §14.7–14.8"
    Local extrema of $f(x,y)$ can occur only at **critical points** ($\nabla f=\mathbf 0$ or a partial fails to exist); the **Second Derivatives Test** with $D=f_{xx}f_{yy}-f_{xy}^2$ classifies them — $D>0$ gives a local max/min (sign of $f_{xx}$ decides), $D<0$ gives a **saddle point**, $D=0$ decides nothing. On a **closed, bounded set** the Extreme Value Theorem guarantees absolute extrema, found by comparing interior critical values with the extrema of $f$ **on the boundary**. For extrema **subject to a constraint** $g(x,y,z)=k$, the method of **Lagrange multipliers** solves $\nabla f=\lambda\nabla g$ together with the constraint — geometrically, at a constrained extremum the level set of $f$ is **tangent to** the constraint set, so the two gradients are parallel.

    - 中文：多元极值三部曲——**内点驻点**（$\nabla f=\mathbf 0$）、**第二导数判别法**（$D$ 的符号）、**闭有界集上边界单独查**。带约束的极值交给**拉格朗日乘数法**：极值点处 $f$ 的等值线与约束曲线**相切**，故两个梯度平行 $\nabla f=\lambda\nabla g$。解那个非线性方程组是真正的战场——***绝不除以可能为零的量***。
    - 补充（2026-11-05）：§1.2 第二导数判别法补全为完整证明（化成一元、配方判号、逐条直线不够的反例、公共圆盘论证、鞍点），并加了几何图像与 Hessian 视角，以及 $D=0$ 为何无法下结论（二阶项与余项的比较、同一二次型三种结论的对比、处理方法、Morse 引理）。

## 1. Local Maxima and Minima (局部极值)

### 1.1 Definitions and the first-derivative criterion

!!! note "📌 Definition — local max/min"
    A function $f$ of two variables has a **local maximum** at $(a,b)$ if $f(x,y)\leq f(a,b)$ for all $(x,y)$ in some disk with center $(a,b)$; the number $f(a,b)$ is a **local maximum value**. (**Local minimum**: $f(x,y)\geq f(a,b)$.) If the inequality holds for ***all*** $(x,y)$ in the domain of $f$, then $f$ has an **absolute maximum (minimum)** at $(a,b)$.

    - 中文：局部极值只跟**一个小圆盘内**的比较有关；绝对（全局）极值要跟整个定义域比。

#### Theorem — Fermat-type: $\nabla f=\mathbf 0$ at interior local extrema

!!! note "📌 Theorem (Stewart §14.7 Thm 2)"
    If $f$ has a local maximum or minimum at $(a,b)$ and the first-order partial derivatives of $f$ exist there, then

    $$f_x(a,b)=0\quad\text{and}\quad f_y(a,b)=0,\qquad\text{i.e.}\quad \nabla f(a,b)=\mathbf 0.$$

**Proof.** Suppose $f$ has a local maximum at $(a,b)$（minimum 同理，或考虑 $-f$）。Define the single-variable function $g(x)=f(x,b)$。存在圆盘 $B((a,b),\delta)$ 使盘内 $f(x,y)\leq f(a,b)$；于是对 $|x-a|<\delta$ 有 $g(x)=f(x,b)\leq f(a,b)=g(a)$，即 $g$ 在 $x=a$ 处有局部极大。又 $g'(a)=f_x(a,b)$ 存在，由一元 Fermat 定理（[MVT](../Differentiation/The%20Mean%20Value%20Theorem.md) 一章的引理）得 $g'(a)=0$，故 $f_x(a,b)=0$。对 $h(y)=f(a,y)$ 重复同一论证得 $f_y(a,b)=0$。$\blacksquare$

- **几何**：此时切平面为水平面 $z=f(a,b)$——一元"水平切线"的直接推广。

!!! note "📌 Definition — critical point"
    A point $(a,b)$ is a **critical point (临界点)** of $f$ if $f_x(a,b)=0$ and $f_y(a,b)=0$, or if one of these partial derivatives **does not exist**.

    - 中文：定理说局部极值 $\Rightarrow$ 临界点；***逆命题不成立***——临界点可以是鞍点（如 $f=y^2-x^2$ 在原点：沿 $x$ 轴是极大、沿 $y$ 轴是极小，故非极值）。

- **Saddle point (鞍点)** 的正式含义：$(a,b)$ 处 $f(a,b)$ 既非局部极大也非局部极小——每个圆盘内都有取值更大**和**更小的点。马鞍面 $z=y^2-x^2$（[§12.6 双曲抛物面](../Vectors%20and%20Vector%20Functions/Lines%2C%20Planes%2C%20and%20Quadric%20Surfaces.md)）是原型：骑马方向下凹、跨腿方向上凹。
- *Example*（Stewart 例 1 型）：$f=x^2+y^2-2x-6y+14=(x-1)^2+(y-3)^2+4$，唯一临界点 $(1,3)$，配方直接看出是**绝对极小** $4$——能配方时不必动用任何判别法。

### 1.2 The Second Derivatives Test (第二导数判别法)

#### Theorem — Second Derivatives Test

!!! note "📌 Theorem"
    Suppose the second partial derivatives of $f$ are **continuous on a disk with center $(a,b)$**, and suppose $f_x(a,b)=0$ and $f_y(a,b)=0$. Let

    $$D=D(a,b)=f_{xx}(a,b)\,f_{yy}(a,b)-\bigl[f_{xy}(a,b)\bigr]^2.$$

    - (a) If $D>0$ and $f_{xx}(a,b)>0$, then $f(a,b)$ is a **local minimum**.
    - (b) If $D>0$ and $f_{xx}(a,b)<0$, then $f(a,b)$ is a **local maximum**.
    - (c) If $D<0$, then $f(a,b)$ is **not** a local extremum — $(a,b)$ is a **saddle point (鞍点)**.
    - (d) If $D=0$, the test gives **no information**.
    - 记忆：$D=\begin{vmatrix}f_{xx}&f_{xy}\\ f_{yx}&f_{yy}\end{vmatrix}$（Hessian 行列式）。

**Proof.** Write the unit direction as $\mathbf u=\langle h,k\rangle$ ($h^2+k^2=1$) so that it does not clash with the point $(a,b)$, and put $A=f_{xx}(a,b)$, $B=f_{xy}(a,b)$, $C=f_{yy}(a,b)$, so that $D=AC-B^2$.

**Step 1: reduce to one variable (化成一元).** Fix $\mathbf u$ and let $g(t)=f(a+th,\ b+tk)$. Because the second partials are continuous near $(a,b)$, both $f$ and its first partials are differentiable there, so the Chain Rule ([§14.5](The%20Chain%20Rule%20and%20Directional%20Derivatives.md)) can be applied twice:

$$g'(t)=f_xh+f_yk=D_{\mathbf u}f,\qquad g''(t)=f_{xx}h^2+f_{xy}hk+f_{yx}kh+f_{yy}k^2=f_{xx}h^2+2f_{xy}hk+f_{yy}k^2,$$

with all partials evaluated at $(a+th,\ b+tk)$; the two mixed terms combine by Clairaut's Theorem. At $t=0$ we get $g'(0)=\nabla f(a,b)\cdot\mathbf u=0$ and

$$g''(0)=D_{\mathbf u}^2f(a,b)=Q(h,k):=Ah^2+2Bhk+Ck^2 .$$

- 中文：沿过 $(a,b)$ 的每条直线，$f$ 变成一元函数 $g$。驻点处每个方向都有 $g'(0)=0$，所以按一元二阶导数判别法，**二次型 $Q(h,k)$ 的符号决定这个方向是谷还是峰**。

**Step 2: the sign of $Q$ by completing the square (配方判号).** If $A\neq0$,

$$Q(h,k)=A\Bigl(h+\frac BA\,k\Bigr)^2+\frac{AC-B^2}{A}\,k^2=A\Bigl(h+\frac BA\,k\Bigr)^2+\frac DA\,k^2 .$$

(Expanding the right side gives $Ah^2+2Bhk+\frac{B^2}{A}k^2+Ck^2-\frac{B^2}{A}k^2=Q$.)

- $D>0,\ A>0$: both coefficients are positive. If $k\neq0$ the second term is $>0$; if $k=0$ then $h\neq0$ and $Q=Ah^2>0$. So $Q>0$ in **every** direction (positive definite 正定).
- $D>0,\ A<0$: both coefficients are negative, so $Q<0$ in every direction (negative definite 负定).
- $D<0$: the coefficients have opposite signs. $k=0$ gives $Q=Ah^2$, with the sign of $A$; $h=-\frac BA\,k$ with $k\neq0$ gives $Q=\frac DA\,k^2$, with the opposite sign. If $A=0$, then $D=-B^2<0$ forces $B\neq0$ and $Q=k(2Bh+Ck)$; taking $k=1$ and $h$ large positive or large negative produces both signs. So $Q$ is indefinite (不定).
- $D=0$: $Q$ is a constant times a perfect square ($A(h+\frac BA k)^2$ if $A\neq0$, $Ck^2$ if $A=0$), so some direction has $Q=0$ and second-order information says nothing there.

**Step 3: one line at a time is not enough (为什么不能逐条直线下结论).**

!!! warning "⚠️ 每条直线上都是极小 $\neq$ 局部极小"
    Knowing that $g$ has a local minimum at $t=0$ for **every** direction does not yet give a local minimum of $f$: each direction may need its own radius, and these radii can shrink to $0$.

    - 反例：$f(x,y)=(y-x^2)(y-2x^2)$。沿 $y=mx$（$m\neq0$）有 $f=x^2(m-x)(m-2x)>0$（$x$ 很小时两个括号都接近 $m$）；沿两条坐标轴 $f=2x^4\geq0$、$f=y^2\geq0$。所以原点在每条直线上都是极小。但沿抛物线 $y=\tfrac32x^2$：$f=\tfrac12x^2\cdot\bigl(-\tfrac12x^2\bigr)=-\tfrac14x^4<0$，原点任意近处都有更小的值，**不是**局部极小。
    - 这个函数在原点 $f_{xx}=f_{xy}=0$、$f_{yy}=2$，所以 $D=0$。Step 4 说明：$D>0$ 时可以用一个**公共圆盘**排除这种情况。

**Step 4: proof of (a) and (b) on a whole disk (公共圆盘).** Assume $D>0$ and $A>0$. The functions $f_{xx}$ and $D(x,y)=f_{xx}f_{yy}-f_{xy}^2$ are continuous near $(a,b)$ (products and differences of continuous functions) and positive at $(a,b)$, so there is a disk $B_r$ with center $(a,b)$ on which $f_{xx}>0$ and $D>0$ (a continuous function that is positive at a point stays positive nearby). Applying Step 2 **at every point of $B_r$** shows that $D_{\mathbf u}^2f>0$ at every point of $B_r$ and in every direction.

Now take $(x,y)\in B_r$ with $(x,y)\neq(a,b)$, let $s>0$ be its distance from $(a,b)$ and $\mathbf u$ the unit vector pointing to it, and set $g(t)=f((a,b)+t\mathbf u)$ for $0\leq t\leq s$. The whole segment lies in $B_r$, so $g''(t)>0$ on $[0,s]$. Hence $g'$ is strictly increasing there and $g'(t)>g'(0)=0$ for $0<t\leq s$; therefore $g$ is strictly increasing on $[0,s]$ (Mean Value Theorem), and

$$f(x,y)=g(s)>g(0)=f(a,b).$$

So $f(a,b)$ is a (strict) local minimum. For (b), apply this to $-f$, which has the same $D$ and $-f_{xx}(a,b)>0$. $\blacksquare$

- 中文：关键在于连续性把"在中心点为正"扩展成"**在整个小圆盘内为正**"，所有方向因此共用同一个半径 $r$，Step 3 那种半径缩到 $0$ 的情形不会出现。整个证明只用到一元微积分（[MVT](../Differentiation/The%20Mean%20Value%20Theorem.md)）。

**Step 5: proof of (c), saddle point (鞍点).** If $D<0$, Step 2 gives unit directions $\mathbf u_1,\mathbf u_2$ with $Q(\mathbf u_1)>0>Q(\mathbf u_2)$. Along $\mathbf u_1$, $g_1(t)=f((a,b)+t\mathbf u_1)$ has $g_1'(0)=0$ and $g_1''(0)>0$, so by the one-variable Second Derivative Test $g_1$ has a strict local minimum at $0$: there are points arbitrarily close to $(a,b)$ with $f>f(a,b)$. In the same way $\mathbf u_2$ gives points arbitrarily close to $(a,b)$ with $f<f(a,b)$. Every disk around $(a,b)$ contains both kinds of points, so $(a,b)$ is a saddle point. $\blacksquare$

- 中文：否定极值只需要两条反例方向，不需要公共圆盘。情形 (d) 见下面 $D=0$ 的三个例子。

- *Example*（Stewart 例 3）：$f=x^4+y^4-4xy+1$。$\nabla f=\langle4x^3-4y,\,4y^3-4x\rangle=\mathbf 0$ 给 $y=x^3,\ x=y^3\Rightarrow x^9=x$，实解 $x=0,\pm1$：临界点 $(0,0),(1,1),(-1,-1)$。$D=(12x^2)(12y^2)-16$：在 $(0,0)$，$D=-16<0$ **鞍点**；在 $(\pm1,\pm1)$，$D=128>0,\ f_{xx}=12>0$ **局部极小** $f=-1$。
- **$D=0$ 时判别法确实哑火**——三个函数 $f=x^4+y^4$（极小）、$f=-x^4-y^4$（极大）、$f=x^4-y^4$（鞍点）在原点都有 $D=0$，结论各不相同：只能回到定义，沿不同路径比较函数值。原因与处理方法见下文 Why $D=0$ gives no information。

!!! tip "💡 The picture behind $D$ (几何图像与更一般的方法)"

    - **Quadric approximation**: applying the one-variable [Taylor's Theorem](../Differentiation/Taylor%27s%20Theorem.md) to $g$ with step $(h,k)$ gives $f(a+h,\ b+k)\approx f(a,b)+\tfrac12\bigl(Ah^2+2Bhk+Ck^2\bigr)$ near a critical point. 配方后 $D>0$ 是"平方 $+$ 平方"，即椭圆抛物面（碗或倒扣的碗）；$D<0$ 是"平方 $-$ 平方"，即双曲抛物面（马鞍）。配方就是把二次曲面化成标准型，和 [§12.6](../Vectors%20and%20Vector%20Functions/Lines%2C%20Planes%2C%20and%20Quadric%20Surfaces.md) 识别二次曲面是同一个动作。
    - **Hessian matrix**: $Q(h,k)=\begin{bmatrix}h&k\end{bmatrix}\begin{bmatrix}A&B\\B&C\end{bmatrix}\begin{bmatrix}h\\k\end{bmatrix}$. Its eigenvalues satisfy $\lambda_1\lambda_2=D$ and $\lambda_1+\lambda_2=A+C$, so "$D>0,\ A>0$" means both eigenvalues are positive and "$D<0$" means they have opposite signs.
    - **$n$ variables**: a critical point is a local minimum if the Hessian is positive definite, a local maximum if it is negative definite, and a saddle if it has eigenvalues of both signs. Positive definiteness can be checked by Sylvester's criterion (all leading principal minors positive); for a $2\times2$ Hessian that is exactly $A>0$ and $D>0$. 线性代数的主轴定理与这里的配方是同一件事（见 [Linear Algebra](../../Linear%20Algebra/Vectors%20and%20Matrices.md)）。

#### Why $D=0$ gives no information (为什么判别法在此失效)

Assume in addition that the third partial derivatives are continuous near $(a,b)$. Applying the one-variable [Taylor's Theorem](../Differentiation/Taylor%27s%20Theorem.md) with remainder to $g$ along the step $(h,k)$ gives

$$f(a+h,\ b+k)=f(a,b)+\tfrac12\,Q(h,k)+R(h,k),\qquad |R(h,k)|\le M\,r^{3},\quad r=\sqrt{h^2+k^2},$$

for some constant $M$ and all small $r$. The test is a contest between $\tfrac12Q$, of order $r^2$, and the remainder $R$, of order $r^3$.

- **$D\neq0$, definite case**: $Q(h,k)=r^2\,Q\!\left(\tfrac hr,\tfrac kr\right)$, and $Q$ is continuous and never $0$ on the unit circle, so by the Extreme Value Theorem $|Q|\ge m\,r^2$ for some $m>0$. Then $\bigl|f-f(a,b)-\tfrac12Q\bigr|\le Mr^3<\tfrac12mr^2$ once $r<\tfrac{m}{2M}$, so $f-f(a,b)$ has the sign of $Q$: **the quadratic term wins**. (The indefinite case $D<0$ is Step 5.)
- **$D=0$**: by Step 2, $Q$ is a constant times a perfect square, so it vanishes along some direction and $m=0$. Nothing forces $\tfrac12Q$ to beat $R$; along that direction the sign of $f-f(a,b)$ is decided by third or fourth order terms, which the test never looks at.
- 中文：判别法本质上是在比较"二阶项 $\tfrac12Q$（量级 $r^2$）"和"高阶余项 $R$（量级 $r^3$）"。$D\neq0$ 时二阶项在每个方向上都至少有 $m\,r^2$ 那么大，$r$ 足够小就压得住余项；$D=0$ 时二阶项在退化方向上**恰好为零**，结论交给了判别法根本没看的高阶项。

**Same second-order data, three different answers (二阶数据相同，结论完全不同).** All three functions below have $A=2$, $B=C=0$ at the origin, so $D=0$ and $Q=2h^2$; the degenerate direction is the $y$-axis ($h=0$):

| $f(x,y)$ | Along the $y$-axis | At the origin |
|---|---|---|
| $x^2+y^4$ | $y^4\ge0$ | **local minimum**，因为 $f\ge0=f(0,0)$ |
| $x^2-y^4$ | $-y^4\le0$ | **saddle**：沿 $x$ 轴取正值，沿 $y$ 轴取负值 |
| $x^2+y^3$ | $y^3$，正负都有 | **neither**：$y<0$ 时 $f(0,y)<0$，$x$ 轴上 $f>0$ |

- 中文：三个函数的 $f_{xx},f_{xy},f_{yy}$ 在原点完全一样，决定胜负的是 $y^4$、$-y^4$、$y^3$ 这些高阶项。所以**任何只用二阶偏导数的判别法在这里都不可能给出结论**，这不是判别法设计得不好，而是信息本身不够。上面 $x^4+y^4$、$-x^4-y^4$、$x^4-y^4$ 是更极端的情形：二阶项整个为零。

**The one-variable analogue (一元类比).** If $f'(0)=f''(0)=0$, then $x^4$ (minimum), $-x^4$ (maximum) and $x^3$ (neither) all fit. $D=0$ is the two-variable form of "the second derivative vanishes". Two variables add one more difficulty: checking higher-order terms along every **line** can still fail, because near the degenerate direction $Q$ is as small as the quartic terms and a curved path can slip through. Step 3's counterexample $(y-x^2)(y-2x^2)$ has $D=0$ for exactly this reason.

**What to do when $D=0$ (遇到 $D=0$ 怎么办)**：回到定义，直接比较 $f(x,y)$ 与 $f(a,b)$：

- **能直接看出符号就看**：$x^4+y^4\ge0=f(0,0)$，极小。
- **沿退化方向检查高阶项**：先找出 $Q=0$ 的方向，看高阶项在该方向上的符号；奇次项（如 $y^3$）正负都能取到，就不是极值。
- **配方或因式分解**，把 $f-f(a,b)$ 写成能看出符号的形式。
- **找符号相反的两条路径**证明不是极值；直线都同号时，试抛物线这类贴合高阶项结构的曲线。

!!! info "🔭 Beyond Math 11 (更深一层)"
    A critical point with $D\neq0$ is called **nondegenerate (非退化)**. The **Morse Lemma** says that near a nondegenerate critical point of a smooth $f$ there are local coordinates $(u,v)$ in which $f$ is **exactly** $f(a,b)\pm u^2\pm v^2$, so the second-order terms determine everything. Degenerate critical points ($D=0$) have no such normal form and are studied with higher-order Taylor expansions and the tools of singularity theory (for example the Newton polygon). 证明略，属于微分拓扑。

### 1.3 Absolute extrema on closed, bounded sets (闭有界集上的最值)

!!! note "📌 Theorem — Extreme Value Theorem (二元版)"
    If $f$ is **continuous** on a **closed, bounded** set $D\subseteq\mathbb R^2$, then $f$ attains an absolute maximum value $f(x_1,y_1)$ and an absolute minimum value $f(x_2,y_2)$ at some points $(x_1,y_1),(x_2,y_2)\in D$.

    - 中文：**closed (闭)** $=$ 含全部边界点；**bounded (有界)** $=$ 装得进某个圆盘。两个条件与连续性缺一不可（一元 EVT 中"闭区间"的推广）。证明略，属于高等分析。

**Procedure (三步流程)**：

1. 求 $f$ 在 $D$ **内部**的临界点处的函数值；
2. 求 $f$ 在 $D$ 的**边界**上的最值——把边界曲线**参数化**（或分段化成一元函数），逐段做一元最值问题（含端点！）；
3. 所有候选值中**最大者为绝对最大，最小者为绝对最小**。（第 2 步也可用 §2 的拉格朗日乘数法。）

!!! example "✏️ Example (Stewart 例 7)"
    $f(x,y)=x^2-2xy+2y$ on the rectangle $D=\{0\leq x\leq3,\ 0\leq y\leq2\}$。

    - **内部**：$f_x=2x-2y=0,\ f_y=-2x+2=0\Rightarrow(1,1)$，$f(1,1)=1$。
    - **边界四段**：$L_1\,(y=0)$：$f=x^2$，值域 $[0,9]$；$L_2\,(x=3)$：$f=9-4y$，值域 $[1,9]$；$L_3\,(y=2)$：$f=x^2-4x+4=(x-2)^2$，值域 $[0,4]$；$L_4\,(x=0)$：$f=2y$，值域 $[0,4]$。
    - **比较**：absolute maximum $f(3,0)=9$，absolute minimum $f(0,0)=f(2,2)=0$。注意最小值一个在**角点**、一个在**边上**，内部临界点 $(1,1)$ 两头都不是——不查边界就全军覆没。

!!! tip "💡 Applied optimization (应用最值题的套路)"
    "求体积最大的盒子/到平面最近的点"类：**写目标函数 → 用约束消元降成二元 → 求临界点 → 论证该临界点确为所求**（第二导数判别法，或"物理上最值必存在且内部唯一临界点"的论证）。距离问题永远***先最小化距离平方*** $d^2$，避免根号。

    - *Sketch*（Stewart 例 5）：无盖盒子用 $12\ \text{m}^2$ 纸板求最大体积。约束 $xy+2xz+2yz=12$ 解出 $z=\dfrac{12-xy}{2(x+y)}$，代入 $V=xyz$ 降成二元；$V_x=V_y=0$ 与对称性给 $x=y=2,\ z=1$，$V_{\max}=4\ \text{m}^3$。同一题用 §2 的 Lagrange 做约束 $g=xy+2xz+2yz=12$ 更对称（§14.8 练习 23 正是此对照）。

## 2. Lagrange Multipliers (拉格朗日乘数法)

### 2.1 Geometric derivation (几何来源)

问题：maximize/minimize $f(x,y)$ **subject to** $g(x,y)=k$。

- 想象等值线族 $f(x,y)=c$ 随 $c$ 增大扫过平面，找与约束曲线 $g=k$ **仍有交点**的最大 $c$。极值发生时，等值线 $f=c$ 与曲线 $g=k$ 必**相切**——若横穿 (cross)，则沿约束曲线继续走 $f$ 还能变大/变小，未到极值。
- 相切 $\Rightarrow$ 两曲线在该点法向量平行。由 [§14.6](The%20Chain%20Rule%20and%20Directional%20Derivatives.md)，$\nabla f\perp$ $f$ 的等值线、$\nabla g\perp$ 约束曲线（$g$ 的等值线），故 $\nabla f\parallel\nabla g$。
- **严格论证（三元版）**：设极值在 $P(x_0,y_0,z_0)$，$C$ 是约束曲面 $g=k$ 上过 $P$ 的任一曲线 $\mathbf r(t)$，$\mathbf r(t_0)=P$。则一元函数 $h(t)=f(\mathbf r(t))$ 在 $t_0$ 处取极值，故 $h'(t_0)=\nabla f(P)\cdot\mathbf r'(t_0)=0$。即 $\nabla f(P)$ 垂直于曲面 $g=k$ 上过 $P$ 的***每一个***切向量——$\nabla f(P)$ 与该曲面的法向量 $\nabla g(P)$ 平行。若 $\nabla g(P)\neq\mathbf 0$，则存在 $\lambda$（**Lagrange multiplier 拉格朗日乘数**）使 $\nabla f(P)=\lambda\nabla g(P)$。$\blacksquare$

### 2.2 The method (方法)

!!! tip "🔑 Method of Lagrange Multipliers — one constraint"
    To find the extreme values of $f$ subject to $g(\mathbf x)=k$（assuming they exist and $\nabla g\neq\mathbf 0$ on the constraint set）:<br>
    **(a)** Solve the system

    $$\nabla f=\lambda\,\nabla g\qquad\text{and}\qquad g(\mathbf x)=k$$

    for all $(\mathbf x,\lambda)$（二元 $3$ 个方程 $3$ 个未知数，三元 $4$ 个方程 $4$ 个未知数）。<br>
    **(b)** Evaluate $f$ at all solution points; the largest is the maximum, the smallest is the minimum.

    - 中文：乘数 $\lambda$ 本身通常不必求出（它的经济学含义是"约束放松一单位时最优值的边际变化率" $\lambda=df_{\max}/dk$——**影子价格 shadow price**）。

- **分量形式**（三元单约束）：

    $$f_x=\lambda g_x,\qquad f_y=\lambda g_y,\qquad f_z=\lambda g_z,\qquad g(x,y,z)=k.$$

- ⚠️ **$\nabla g\neq\mathbf 0$ 的检查**不是摆设：若约束集上有 $\nabla g=\mathbf 0$ 的点（约束曲线的尖点等），该点须**单独列为候选**——乘数方程在那里可能无解却仍是极值点。
- 与 §1.3 的接口：闭有界区域的**边界**是 $g=k$ 型曲线时，第 2 步"边界最值"正好交给 Lagrange 做，两法在此汇合。

!!! example "✏️ Example (Stewart 例 2 型)"
    Extremize $f(x,y)=x^2+2y^2$ on the circle $x^2+y^2=1$。方程组 $\nabla f=\lambda\nabla g$：

    $$\begin{equation}\left\{\begin{array}{lr}2x=2\lambda x & (1)\\ 4y=2\lambda y & (2)\\ x^2+y^2=1 & (3)\end{array}\right.\end{equation}$$

    - $(1)$ 即 $2x(1-\lambda)=0$：分 **$x=0$** 或 **$\lambda=1$** 两支（***不许直接除以 $x$***）。
    - $x=0$：由 $(3)$ 得 $y=\pm1$，候选 $(0,\pm1)$，$f=2$。$\lambda=1$：$(2)$ 变 $4y=2y\Rightarrow y=0$，由 $(3)$ 得 $x=\pm1$，候选 $(\pm1,0)$，$f=1$。
    - 圆是闭有界集、$f$ 连续，EVT 保证最值存在：**maximum $2$ at $(0,\pm1)$, minimum $1$ at $(\pm1,0)$**。

- **Two constraints**：extremize $f$ subject to $g=k$ **and** $h=c$（几何上：在两约束曲面的**交线**上找极值）。极值点处 $\nabla f$ 垂直于交线的切向量，而 $\nabla g,\nabla h$ 张成交线的法平面，故

$$\nabla f=\lambda\,\nabla g+\mu\,\nabla h,$$

    连同两个约束共 $5$ 个方程解 $x,y,z,\lambda,\mu$。

!!! tip "💡 Solving the system (解方程组的战术)"
    方程组是**非线性**的，没有万能算法，但有固定战术：

    - **消 $\lambda$**：由两个方程各解出 $\lambda$ 并令相等（如 $\lambda=\dfrac{f_x}{g_x}=\dfrac{f_y}{g_y}$，需 $g_x,g_y\neq0$）；或交叉相乘 $f_xg_y=f_yg_x$ 避免分母。
    - **因式分解 $+$ 分类讨论**：形如 $x(2\lambda-1)=0$ 的方程分 $x=0$ 与 $\lambda=\tfrac12$ **两支**，每支单独走到底，最后合并所有候选点。
    - ***绝不除以可能为零的表达式***——要除先证非零，否则丢解（丢的往往恰是极值点）。
    - 对称性利用：$f,g$ 对某些变量对称时，解也常成对出现（$x=\pm y$ 等），可减少工作量。
    - 最后一步永远是**把所有候选点代入 $f$ 比大小**——$\lambda$ 的符号/大小不判别极大极小。

**Lagrange vs substitution (何时用哪个)**：

- **代入消元**适合：约束能**显式解出**一个变量（如 $z=k-x-y$）且代入后定义域简单——降元后用 §1 的无约束方法。
- **Lagrange** 适合：约束解不出（如 $x^3+y^3+xyz=5$）、解出后表达式破坏对称/引入根号、或消元后**定义域边界**难处理（消元把"闭曲线上的问题"变成"带边界区间的问题"，端点极易漏查）。
- 闭有界约束集（椭圆、球面）上连续函数必有最值（EVT），Lagrange 找出的候选点比较后即为答案；**开放/无界**约束集上则须先论证最值存在，否则候选点可能只是"最接近的失败者"。

## 常见易错点 / FAQ

!!! warning "⚠️ 易错点"

    - **$D<0$ 是鞍点（有结论！），$D=0$ 才是"无结论"**——两者最常被记反。$D=0$ 时须回到定义沿路径比较函数值。原因见 §1.2 的 Why $D=0$ gives no information。
    - **每条过驻点的直线上都是极小，不等于局部极小**：反例 $(y-x^2)(y-2x^2)$（§1.2 Step 3）；$D>0$ 的证明靠的是连续性给出的公共圆盘。
    - **绝对最值忘查边界**：闭有界集上的三步流程里，边界一步工作量最大也最常被跳过；边界分段时**每段的端点**（角点）还要单独列入候选。
    - **临界点 $\neq$ 极值点**：$\nabla f=\mathbf 0$ 只是必要条件（鞍点反例 $y^2-x^2$）；同时"偏导数不存在的点"也是临界点，别只解方程组。
    - **Lagrange 方程组中除以可能为零的量**：由 $2x\lambda=x$ 直接约去 $x$ 会丢掉 $x=0$ 一支的全部解——必须分类讨论。
    - **忘记约束方程本身也是方程组的一员**：$\nabla f=\lambda\nabla g$ 有无穷多解，是 $g=k$ 把它钉死。
    - **把 $\lambda$ 的值当成极值**、或试图用 $\lambda$ 的符号判定极大/极小——判定只能靠代入比较（或问题的几何/物理背景）。
    - **无界区域上直接宣布"临界点即最小值"**：须补论证（如 $f\to\infty$ as $|\mathbf x|\to\infty$），EVT 在无界集上不适用。

!!! question "❓ 常见问题"

    - *$D$ 为什么长成 $f_{xx}f_{yy}-f_{xy}^2$？* 它是 Hessian 矩阵 $\begin{pmatrix}f_{xx}&f_{xy}\\ f_{xy}&f_{yy}\end{pmatrix}$ 的行列式：二阶方向导数是二次型 $f_{xx}h^2+2f_{xy}hk+f_{yy}k^2$（方向 $\langle h,k\rangle$），$D>0$ 恰是该二次型**定号**（各方向同凹凸）的判据，$D<0$ 则不定号（鞍）。来源正是二元 [Taylor's Theorem](../Differentiation/Taylor%27s%20Theorem.md) 的二阶项。完整证明见 §1.2 的 Step 1 到 Step 5。
    - *第二导数判别法为何还要 $f_{xx}$ 的符号？* $D>0$ 只保证"各方向凹凸一致"，$f_{xx}$ 的符号才说明一致地凹向上（极小）还是向下（极大）；$D>0$ 时 $f_{xx}$ 与 $f_{yy}$ 必同号，看谁都行。
    - *边界上的最值用参数化还是 Lagrange？* 都行：边界是 $g=k$ 型曲线时 Lagrange 更整洁；边界是线段拼成的（矩形、三角形）时逐段代入降成一元更快。
    - *两个约束时为什么是 $\nabla f=\lambda\nabla g+\mu\nabla h$？* 交线的切向量 $\mathbf T$ 同时垂直于 $\nabla g,\nabla h$；极值点处 $\nabla f\cdot\mathbf T=0$，故 $\nabla f$ 落在 $\mathbf T$ 的正交补——即 $\nabla g,\nabla h$ 张成的平面内，从而是二者的线性组合。
    - *Lagrange 解出的点里怎么区分最大最小？* 闭有界约束下：全部代入 $f$，最大值最小值各归其主；若候选点个数是奇数或出现重复值，检查是否漏了分类讨论的分支。
    - *不等式约束（如 $x^2+y^2\leq1$）怎么办？* 拆成两块：**内部**（$<1$）用无约束方法（§1），**边界**（$=1$）用 Lagrange，最后合并比较——这正是 §1.3 三步流程的乘数法版本。
    - *应用题里怎么"论证唯一临界点就是答案"？* 标准句式：目标函数连续、由几何/物理知最值存在且不在退化边界（体积趋 $0$ 等）取得，故必在内部临界点取得；临界点唯一，即为所求。

## 推荐练习 (Recommended Exercises)

!!! info "✏️ Stewart *Calculus* 9e — §14.7 / §14.8"
    **基础 (Fundamentals)** — 判别法与乘数法的标准操作

    - §14.7 **1**（由等高线图读极值与鞍点，先建直觉）
    - §14.7 **5–19**（求临界点 $+$ 第二导数判别法完整分类，核心题型必须全会）
    - §14.8 **3, 5, 9**（单约束 Lagrange：椭圆/圆上的极值）

    **综合 (Consolidation)** — 闭集最值与应用题

    - §14.7 **33–39 odd**（闭有界集上的绝对最值：内部 $+$ 边界三步流程）
    - §14.7 **47**（应用最值：距离/体积类建模）
    - §14.8 **11**（三元单约束）、**23**（用 Lagrange 重做 §14.7 的应用题，对比两种方法）

    **挑战 (Challenge)**

    - §14.8 **31, 33**（进阶：多变量对称约束 / 双约束 $\nabla f=\lambda\nabla g+\mu\nabla h$，分类讨论的综合演练）

**关联**：[§14.5–14.6](The%20Chain%20Rule%20and%20Directional%20Derivatives.md)（"梯度 $\perp$ 等值线"是 Lagrange 的全部几何；链式法则支撑 §2.1 的严格论证）· [§14.3–14.4](Partial%20Derivatives%20and%20Tangent%20Planes.md)（二阶偏导与 Clairaut → Hessian 对称）· [§14.1–14.2](Functions%20of%20Several%20Variables%2C%20Limits%20and%20Continuity.md)（EVT 的连续性前提；等值线图读极值）· [Taylor's Theorem](../Differentiation/Taylor%27s%20Theorem.md)（第二导数判别法的二次型来源）· [MVT](../Differentiation/The%20Mean%20Value%20Theorem.md)（一元 Fermat 定理，§1.1 证明的支点）。
