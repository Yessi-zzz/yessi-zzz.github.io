---
date: 2026-09-09
tags:
  - math
  - calculus
---

!!! abstract "📐 Partial Derivatives and Tangent Planes · Stewart §14.3–14.4"
    The **partial derivative** $f_x$ differentiates $f(x,y)$ with respect to $x$ while **holding $y$ fixed** — geometrically the slope of the trace curve in the plane $y=b$. Mixed second partials agree under a continuity hypothesis (**Clairaut's Theorem**). §14.4 builds the **tangent plane** $z=f(a,b)+f_x(a,b)(x-a)+f_y(a,b)(y-b)$ and the induced **linear approximation**; the honest license for both is **differentiability**, defined by $\Delta z=f_x\Delta x+f_y\Delta y+\varepsilon_1\Delta x+\varepsilon_2\Delta y$ with $\varepsilon_1,\varepsilon_2\to0$. Unlike the one-variable case, ***existence of partials does NOT imply differentiability or even continuity*** — but continuous partials do.

    - 中文：偏导数 = **固定其余变量**后的一元导数，几何上是坐标方向截痕曲线的斜率。切平面与线性逼近的"合法性证书"是**可微性**：$\Delta z$ 能写成线性主部 $+$ 高阶小量。一元里"可导 $\Rightarrow$ 连续"的好日子结束了——***偏导数存在推不出可微、推不出连续***；救星是"偏导数连续 $\Rightarrow$ 可微"。

## 1. Partial Derivatives (偏导数)

### 1.1 Definition and interpretations

!!! note "📌 Definition — partial derivatives"
    If $f$ is a function of two variables, its **partial derivatives** are the functions $f_x$ and $f_y$ defined by

    $$f_x(x,y)=\lim_{h\to0}\frac{f(x+h,\,y)-f(x,\,y)}{h},\qquad f_y(x,y)=\lim_{h\to0}\frac{f(x,\,y+h)-f(x,\,y)}{h}$$

    (wherever the limits exist).

    - 中文：$f_x$ 就是**把 $y$ 当常数**、对 $x$ 求的一元导数：令 $g(x)=f(x,b)$，则 $f_x(a,b)=g'(a)$。计算规则因此完全沿用一元求导法则。

**Notation (记号)**：$f_x=f_1=\dfrac{\partial f}{\partial x}=\dfrac{\partial z}{\partial x}=D_xf=D_1f$，对 $y$ 同理。

!!! example "✏️ Example (Stewart 例 1)"
    $f(x,y)=x^3+x^2y^3-2y^2$，求 $f_x(2,1)$ 与 $f_y(2,1)$。

    - 视 $y$ 为常数：$f_x=3x^2+2xy^3$，故 $f_x(2,1)=12+4=16$。
    - 视 $x$ 为常数：$f_y=3x^2y^2-4y$（注意 $x^3$ 整项归零），故 $f_y(2,1)=12-4=8$。

**Two interpretations (两种解读)**：

- **Slope (斜率)**：平面 $y=b$ 截曲面 $z=f(x,y)$ 得截痕曲线 $C_1$（$z=g(x)=f(x,b)$），$f_x(a,b)$ 是 $C_1$ 在 $(a,b,f(a,b))$ 处**切线的斜率**；$f_y(a,b)$ 是 $x=a$ 方向截痕 $C_2$ 的切线斜率。
    - *Example*（Stewart 例 3）：$f(x,y)=4-x^2-2y^2$ 在 $(1,1)$：$f_x=-2x\Rightarrow f_x(1,1)=-2$——抛物面被 $y=1$ 截出的抛物线 $z=2-x^2$ 在该点切线斜率为 $-2$；$f_y(1,1)=-4$ 同理（$x=1$ 截痕更陡）。
- **Rate of change (变化率)**：$f_x(a,b)$ 是 *z* 关于 *x* 在 $y=b$ 固定时的瞬时变化率——如 heat index $I(T,H)$ 对温度的敏感度 $\partial I/\partial T$（表格题用相邻列的差商估计）、等高线图上沿正东方向的爬升率。
- **More variables**：$f(x,y,z)$ 有三个偏导数 $f_x,f_y,f_z$，各自固定其余两个变量；一般 $u=f(x_1,\dots,x_n)$ 有 $n$ 个偏导数 $\partial u/\partial x_i$。
- **Implicit partials**：若 $z$ 由方程隐式确定（如 $x^3+y^3+z^3+6xyz=1$），对 $x$ 求偏导时视 $y$ 为常数、$z$ 为 $x,y$ 的函数：$3x^2+3z^2\dfrac{\partial z}{\partial x}+6yz+6xy\dfrac{\partial z}{\partial x}=0\Rightarrow\dfrac{\partial z}{\partial x}=-\dfrac{x^2+2yz}{z^2+2xy}$（系统方法见 [§14.5 隐函数定理](The%20Chain%20Rule%20and%20Directional%20Derivatives.md)）。

### 1.2 Higher derivatives (高阶偏导数)

- $f_x,f_y$ 本身是二元函数，可继续求偏导，得四个**second partial derivatives**：

$$f_{xx}=\frac{\partial^2f}{\partial x^2},\qquad f_{xy}=(f_x)_y=\frac{\partial^2f}{\partial y\,\partial x},\qquad f_{yx}=(f_y)_x=\frac{\partial^2f}{\partial x\,\partial y},\qquad f_{yy}=\frac{\partial^2f}{\partial y^2}.$$

- ⚠️ **记号顺序**：下标记号 $f_{xy}$ **从左往右**读（先 $x$ 后 $y$）；$\dfrac{\partial^2f}{\partial y\,\partial x}$ **从右往左**读（先 $\partial x$ 后 $\partial y$）。两套记号方向相反但指同一对象。

#### Clairaut's Theorem (混合偏导相等定理)

!!! note "📌 Theorem — Clairaut"
    Suppose $f$ is defined on a disk $D$ that contains the point $(a,b)$. If the functions $f_{xy}$ and $f_{yx}$ are **both continuous on $D$**, then

    $$f_{xy}(a,b)=f_{yx}(a,b).$$

    - 中文：混合偏导数**连续**时求导次序可交换。假设不可省略：存在 $f_{xy}(0,0)\neq f_{yx}(0,0)$ 的反例（混合偏导在原点不连续）。证明略，详见 Stewart Appendix F。

- *Verification example*：$f(x,y)=x^3+x^2y^3-2y^2$。$f_x=3x^2+2xy^3\Rightarrow f_{xy}=6xy^2$；$f_y=3x^2y^2-4y\Rightarrow f_{yx}=6xy^2$。✔（多项式的各阶偏导数处处连续，Clairaut 保证这不是巧合。）
- 由归纳可推广到高阶：如 $f_{xyy}=f_{yxy}=f_{yyx}$（只要相应偏导数都连续）——实际计算时可**自选最省力的次序**。*Example*（Stewart 例 8）：$f=\sin(3x+yz)$，则 $f_x=3\cos(3x+yz)$，$f_{xx}=-9\sin(3x+yz)$，$f_{xxy}=-9z\cos(3x+yz)$，最后 $f_{xxyz}=-9\cos(3x+yz)+9yz\sin(3x+yz)$。

### 1.3 Partial differential equations (偏微分方程)

- **Laplace's equation (拉普拉斯方程)**：

    $$\frac{\partial^2u}{\partial x^2}+\frac{\partial^2u}{\partial y^2}=0.$$

    解称为 **harmonic functions (调和函数)**，刻画稳态温度分布、静电势。*Check*：$u=e^x\sin y$ 满足（$u_{xx}=e^x\sin y$，$u_{yy}=-e^x\sin y$，相加为 $0$）。

- **Wave equation (波动方程)**：

    $$\frac{\partial^2u}{\partial t^2}=a^2\,\frac{\partial^2u}{\partial x^2}.$$

    描述弦振动/声波；$u(x,t)=\sin(x-at)$ 是解：$u_{tt}=-a^2\sin(x-at)=a^2u_{xx}$ ✔。更一般地 $u=f(x-at)+g(x+at)$（两列反向行波）都满足——验证只需 [链式法则](The%20Chain%20Rule%20and%20Directional%20Derivatives.md)。

- ***"解 PDE" vs "验证解"***：本课程只要求**验证**给定函数满足方程（求偏导 $+$ 代入），不要求求解——但 PDE 是偏导数存在的头号理由：物理定律天然是关于"各变量分别怎么变"的陈述。

## 2. Tangent Planes and Linear Approximations (切平面与线性逼近)

### 2.1 Tangent planes

**Derivation.** 设 $f$ 有连续偏导数，$P(a,b,f(a,b))$ 在曲面 $S:z=f(x,y)$ 上。切平面若存在，必含截痕曲线 $C_1$（$y=b$）与 $C_2$（$x=a$）在 $P$ 处的两条切线。过 $P$ 的非竖直平面形如 $z-f(a,b)=A(x-a)+B(y-b)$；令 $y=b$ 得直线 $z=f(a,b)+A(x-a)$，它要作 $C_1$ 的切线必须 $A=f_x(a,b)$；同理 $B=f_y(a,b)$。故：

!!! note "📌 Theorem — tangent plane"
    Suppose $f$ has continuous partial derivatives. An equation of the **tangent plane (切平面)** to the surface $z=f(x,y)$ at the point $(a,b,f(a,b))$ is

    $$z=f(a,b)+f_x(a,b)\,(x-a)+f_y(a,b)\,(y-b).$$

    - 中文：对比一元切线 $y=f(a)+f'(a)(x-a)$——每个自变量贡献一项"偏导数 $\times$ 增量"。放大曲面上该点附近，曲面**看起来越来越像**这张平面（local linearity）。

- 法向量随手可得：改写为 $f_x(a,b)(x-a)+f_y(a,b)(y-b)-(z-f(a,b))=0$，故 $\mathbf n=\langle f_x(a,b),\,f_y(a,b),\,-1\rangle$（对照 [§12.5 平面方程](../Vectors%20and%20Vector%20Functions/Lines%2C%20Planes%2C%20and%20Quadric%20Surfaces.md)；一般曲面 $F(x,y,z)=k$ 的版本见 [§14.6](The%20Chain%20Rule%20and%20Directional%20Derivatives.md)）。

!!! example "✏️ Example (Stewart 例 1)"
    求椭圆抛物面 $z=2x^2+y^2$ 在 $(1,1,3)$ 处的切平面。

    - $f_x=4x,\ f_y=2y\Rightarrow f_x(1,1)=4,\ f_y(1,1)=2$（多项式偏导连续，切平面确实存在）。
    - $z=3+4(x-1)+2(y-1)$，即 $z=4x+2y-3$。逐级放大 $(1,1,3)$ 附近，曲面与这张平面**无法区分**——这就是下节"线性逼近"的几何。

### 2.2 Linear approximation (线性逼近)

!!! note "📌 Definition — linearization"
    The **linearization** of $f$ at $(a,b)$ is the linear function

    $$L(x,y)=f(a,b)+f_x(a,b)(x-a)+f_y(a,b)(y-b),$$

    and the approximation $f(x,y)\approx L(x,y)$ (for $(x,y)$ near $(a,b)$) is the **linear (tangent plane) approximation** of $f$ at $(a,b)$.

    - 中文：$L$ 的图像正是切平面——"用切平面代替曲面"。这是 [Taylor's Theorem](../Differentiation/Taylor%27s%20Theorem.md) 一次项在二元的对应物。

- *Example*（Stewart 例 2）：$f(x,y)=xe^{xy}$ at $(1,0)$：$f_x=e^{xy}+xye^{xy},\ f_y=x^2e^{xy}$，都连续 $\Rightarrow f$ 可微；$f(1,0)=1,\ f_x(1,0)=1,\ f_y(1,0)=1$，故 $L(x,y)=1+(x-1)+y=x+y$。于是 $f(1.1,-0.1)\approx1$（真值 $\approx0.98542$）。
- ***可微性是逼近质量的保证***：对 §2.3 反例 $\tfrac{xy}{x^2+y^2}$ 在 $(0,0)$ 硬套公式得 $L\equiv0$，但沿 $y=x$ 有 $f=\tfrac12$——"逼近"错得离谱，因为 $f$ 在那里不可微。

### 2.3 Differentiability (可微性)

写增量 $\Delta z=f(a+\Delta x,\,b+\Delta y)-f(a,b)$。

!!! note "📌 Definition — differentiable"
    If $z=f(x,y)$, then $f$ is **differentiable at $(a,b)$** if $\Delta z$ can be expressed in the form

    $$\Delta z=f_x(a,b)\,\Delta x+f_y(a,b)\,\Delta y+\varepsilon_1\,\Delta x+\varepsilon_2\,\Delta y,$$

    where $\varepsilon_1,\varepsilon_2\to0$ as $(\Delta x,\Delta y)\to(0,0)$.

    - 中文：可微 $=$ 增量能分解为**线性主部**（切平面给出的预测）$+$ **高阶误差**（比 $\Delta x,\Delta y$ 更快趋于零）。这才是"切平面是好逼近"的严格含义；它是一元"可导"的正确推广，而**偏导数存在不是**。

#### Theorem — continuous partials $\Rightarrow$ differentiable

!!! note "📌 Theorem (Stewart §14.4 Thm 8)"
    If the partial derivatives $f_x$ and $f_y$ **exist near $(a,b)$ and are continuous at $(a,b)$**, then $f$ is differentiable at $(a,b)$.

    - 中文：这是实践中验证可微的主要工具——初等函数在偏导数连续处都可微。证明用 [MVT](../Differentiation/The%20Mean%20Value%20Theorem.md) 把 $\Delta z$ 拆成两段一元增量再逐段估计；证明略，详见 Stewart Appendix F。

**Logical chain (逻辑链)**：

$$f_x,f_y\ \text{continuous}\ \Longrightarrow\ f\ \text{differentiable}\ \Longrightarrow\ f\ \text{continuous},\quad\text{and}\quad f\ \text{differentiable}\ \Longrightarrow\ f_x,f_y\ \text{exist}.$$

每个箭头都***不可逆***：

- 可微 $\not\Rightarrow$ 偏导连续：一元反例 $x^2\sin(1/x)$ 的二元版即可。
- 连续 $\not\Rightarrow$ 可微：$f(x,y)=\sqrt{x^2+y^2}$（锥面）在原点连续但两个偏导数都不存在。
- 偏导存在 $\not\Rightarrow$ 连续：见下方著名反例——这是与一元世界**最刺眼的分歧**。

!!! warning "⚠️ The famous counterexample — 偏导数存在 $\neq$ 可微/连续"
    $$f(x,y)=\begin{equation}\left\{\begin{array}{lr}\dfrac{xy}{x^2+y^2}, & (x,y)\neq(0,0)\\[4pt] 0, & (x,y)=(0,0)\end{array}\right.\end{equation}$$

    在原点：$f_x(0,0)=\lim_{h\to0}\dfrac{f(h,0)-f(0,0)}{h}=\lim_{h\to0}\dfrac{0-0}{h}=0$，同理 $f_y(0,0)=0$——**两个偏导数都存在**。但由 [§14.2](Functions%20of%20Several%20Variables%2C%20Limits%20and%20Continuity.md)，$\lim_{(x,y)\to(0,0)}f$ 沿 $y=mx$ 为 $\tfrac{m}{1+m^2}$，极限不存在，故 $f$ 在原点**不连续**，更谈不上可微。偏导数只探测了**两个坐标方向**，管不住其余方向的行为。

### 2.4 Differentials (微分)

- For a differentiable $z=f(x,y)$, the **differential (全微分)** is

$$dz=f_x(x,y)\,dx+f_y(x,y)\,dy=\frac{\partial z}{\partial x}\,dx+\frac{\partial z}{\partial y}\,dy,$$

    其中 $dx=\Delta x,\ dy=\Delta y$ 是自变量的任意增量。

- $\Delta z$ 是曲面上的**真实增量**，$dz$ 是**切平面上的增量**；可微性恰好说 $\Delta z\approx dz$，误差为高阶小量。用途：**误差估计**（测量误差 $dx,dy$ 传播到 $dz$）与**近似计算**。
- *Example*（Stewart 例 4）：$z=x^2+3xy-y^2$，$(x,y)$ 从 $(2,3)$ 变到 $(2.05,2.96)$：$dz=(2x+3y)dx+(3x-2y)dy=13(0.05)+0(-0.04)=0.65$，而真实 $\Delta z=0.6449$——$dz$ 好算得多，误差是二阶小量。
- *Error-propagation example*（Stewart 例 5 型）：圆锥体积 $V=\tfrac13\pi r^2h$，若 $r,h$ 各有最多 $0.1$ cm 的测量误差（$r=10,h=25$）：

$$dV=\frac{\partial V}{\partial r}\,dr+\frac{\partial V}{\partial h}\,dh=\frac{2\pi rh}{3}\,dr+\frac{\pi r^2}{3}\,dh\ \Rightarrow\ |dV|\leq\frac{500\pi}{3}(0.1)+\frac{100\pi}{3}(0.1)=20\pi\approx63\ \text{cm}^3.$$

    ***各变量的误差通过对应偏导数加权后叠加***——这就是全微分的工程学意义。

- 三元同理：$dw=\dfrac{\partial w}{\partial x}dx+\dfrac{\partial w}{\partial y}dy+\dfrac{\partial w}{\partial z}dz$。

## 常见易错点 / FAQ

!!! warning "⚠️ 易错点"

    - **搞混"谁被固定"**：求 $f_y$ 时把含 $x$ 的整块当常数——如 $f(x,y)=x^3+x^2y^3$ 的 $f_y=3x^2y^2$，$x^3$ 整项消失；反过来 $f_x=3x^2+2xy^3$ 中 $y^3$ 是"系数"不是变量。
    - **$f_{xy}$ 与 $\partial^2f/\partial x\,\partial y$ 的求导顺序相反**（下标从左到右，分母从右到左）；混合偏导可交换要以**连续性**为前提。
    - **切平面公式的合法性来自可微，不是"偏导数存在"**：偏导数存在时公式能写出来，但那张平面可能根本不贴合曲面（见反例，曲面在原点甚至不连续）。
    - **$dz$ 与 $\Delta z$ 不是一回事**：一个在切平面上、一个在曲面上；作近似时别把 $dz$ 当精确值报告。
    - **一元直觉"可导 $\Rightarrow$ 连续"在二元只对"可微"成立**，对"偏导数存在"失效。
    - **线性逼近只在基点附近有效**：$(x,y)$ 离 $(a,b)$ 越远误差越大，考题问"用 $L$ 估计"时基点选在能整算的邻近点。
    - **求高阶偏导时中途忘记"谁是常数"会连锁翻车**：每一步重新默念一遍当前固定的变量，尤其在乘积/链式与偏导混用时（如 $f=x\ln(xy)$ 的 $f_{xy}$）。
    - **误差估计里 $|dV|$ 要对各项取绝对值后相加**（最坏情形），不能让正负误差"自动抵消"。

!!! question "❓ 常见问题"

    - *为什么偏导数存在还不够可微？* 偏导数只沿两条坐标轴取极限；可微要求误差沿**所有方向一致**是高阶小量。$\tfrac{xy}{x^2+y^2}$ 在两轴上恒为 $0$（偏导存在），但对角方向上函数值是 $\tfrac12$，切平面 $z=0$ 完全不贴合。
    - *怎么快速验证一个函数可微？* 算出 $f_x,f_y$ 并确认它们**连续**（初等函数在其定义域内部通常如此），引用 Thm 8 即可，几乎从不直接用 $\varepsilon_1,\varepsilon_2$ 定义。
    - *Clairaut 定理实际怎么用？* 两个方向：(1) 检验计算——$f_{xy}\neq f_{yx}$ 说明算错了（光滑函数上）；(2) 换次序偷懒——$f_{xyy}$ 难算就算 $f_{yyx}$。
    - *heat index / 等高线表格题怎么估偏导？* 用**中心差商**：$f_x(a,b)\approx\dfrac{f(a+h,b)-f(a-h,b)}{2h}$，取表格相邻两列/两行。
    - *为什么 $dz$ 用起来"像"等式却只是近似？* $dz$ 在**切平面上**是精确的线性关系；把它当作 $\Delta z$ 用时误差恰为 $\varepsilon_1\Delta x+\varepsilon_2\Delta y$——可微性保证这部分比增量本身高阶，所以增量越小近似越好。
    - *偏导数的几何图像记不住怎么办？* 记"**切曲面如切面包**"：$y=b$ 那一刀切出的截痕是一条平面曲线，$f_x$ 就是它的普通一元斜率——偏导数从来不是新运算，只是"固定别人、求导自己"。

## 推荐练习 (Recommended Exercises)

!!! info "✏️ Stewart *Calculus* 9e — §14.3 / §14.4"
    **基础 (Fundamentals)** — 求偏导的手感

    - §14.3 **5–13 odd**（表格/图像/物理语境中解读偏导数的含义）
    - §14.3 **15–39 odd**（各类函数求一阶偏导，题量是硬道理）
    - §14.3 **41–51 odd**（三元及多元、指定点求值）
    - §14.4 **1–5 odd**（求切平面方程）

    **综合 (Consolidation)** — 高阶偏导、可微与微分

    - §14.3 **53–59 odd**（二阶偏导 $+$ 验证 Clairaut）
    - §14.3 **65**（高阶混合偏导，选最优求导次序）
    - §14.3 **77a**（隐式求偏导）
    - §14.4 **7–9 odd**（线性化）、**15–21 odd**（线性逼近估值）
    - §14.4 **27, 31**（求全微分）、**39**（用微分做误差估计）

    **挑战 (Challenge)**

    - §14.3 **97**（偏导数的极限定义与分段函数，直逼可微性反例的机制）
    - §14.4 **43**（可微性定义 $\Delta z=f_x\Delta x+f_y\Delta y+\varepsilon_1\Delta x+\varepsilon_2\Delta y$ 的直接验证）

**关联**：[§14.1–14.2 极限与连续](Functions%20of%20Several%20Variables%2C%20Limits%20and%20Continuity.md)（不连续 $\Rightarrow$ 不可微的判定来源）· [§14.5–14.6](The%20Chain%20Rule%20and%20Directional%20Derivatives.md)（链式法则的证明正建立在本篇可微性定义上）· [§14.7–14.8](Maxima%2C%20Minima%2C%20and%20Lagrange%20Multipliers.md)（二阶偏导 $\to$ 第二导数判别法）· [MVT](../Differentiation/The%20Mean%20Value%20Theorem.md)（Thm 8 证明的核心工具）· [Taylor's Theorem](../Differentiation/Taylor%27s%20Theorem.md)（线性逼近 $=$ 一次 Taylor 多项式）· 平面与法向量见 [§12.5](../Vectors%20and%20Vector%20Functions/Lines%2C%20Planes%2C%20and%20Quadric%20Surfaces.md)。
