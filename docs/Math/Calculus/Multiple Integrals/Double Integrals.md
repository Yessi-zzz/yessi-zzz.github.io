---
date: 2026-09-09
tags:
  - math
  - calculus
---

!!! abstract "🧮 Double Integrals · Stewart §15.1–15.3"
    The **double integral** $\iint_R f(x,y)\,dA$ is defined as a **limit of Riemann sums** and represents the (signed) **volume** under the surface $z=f(x,y)$. **Fubini's Theorem** turns it into an **iterated integral**, computed one variable at a time. Over a **general region** $D$ we describe $D$ as **Type I** or **Type II** and read the bounds off a sketch; when the region or integrand has **circular symmetry** we change to **polar coordinates**, where the area element picks up the crucial extra factor $r$: $dA=r\,dr\,d\theta$.

    - 中文：二重积分 $=$ 黎曼和的极限 $=$ 曲面下的**带号体积**。计算三板斧：**Fubini 化为累次积分** → **一般区域按 Type I/II 画图定限** → **圆对称就换极坐标**（面积元多出一个 $r$，最易忘）。

## 1. Double Integrals over Rectangles (§15.1)

### 1.1 Definition via Riemann sums

Divide $R=[a,b]\times[c,d]$ into $mn$ subrectangles $R_{ij}$ of area $\Delta A=\Delta x\,\Delta y$, and choose a **sample point (样本点)** $(x_{ij}^*,y_{ij}^*)$ in each $R_{ij}$.

!!! note "📌 Definition — double integral over a rectangle"
    The **double integral** of $f$ over the rectangle $R$ is

    $$\iint_R f(x,y)\,dA=\lim_{m,n\to\infty}\sum_{i=1}^{m}\sum_{j=1}^{n}f(x_{ij}^*,y_{ij}^*)\,\Delta A$$

    if this limit exists (it does whenever $f$ is **continuous**, and more generally whenever $f$ is bounded and discontinuous only on finitely many smooth curves).

    - 中文：**二重积分 $=$ 双重黎曼和的极限**。每一项 $f(x_{ij}^*,y_{ij}^*)\Delta A$ 是一根细柱的体积（高 $\times$ 底面积）；极限与样本点取法无关。

- ***Volume interpretation***: if $f(x,y)\ge0$, then the volume of the solid above $R$ and below $z=f(x,y)$ is $V=\iint_R f\,dA$. Where $f<0$, the integral counts volume **negatively** — 二重积分是**带号体积**，与单变量定积分的带号面积完全类比。
- **Midpoint Rule (中点法)**: taking each sample point to be the **center** $(\bar x_i,\bar y_j)$ of $R_{ij}$ gives the approximation $\iint_R f\,dA\approx\sum_i\sum_j f(\bar x_i,\bar y_j)\,\Delta A$ — the standard hand-estimation method（与单变量中点法类比，通常比取角点准得多）。

### 1.2 Average value

!!! note "📌 Definition — average value"
    $$f_{\text{avg}}=\frac{1}{A(R)}\iint_R f(x,y)\,dA$$

    - 中文：**平均值**。等价说法：以 $f_{\text{avg}}$ 为高的平顶盒子与曲面下的立体**体积相同**（"把山铲平"）。与单变量 $f_{\text{avg}}=\frac1{b-a}\int_a^b f\,dx$ 完全平行：***除以定义域的"大小"***（长度 → 面积）。

!!! tip "💡 Notation：$\iint_R f\,dA$ 与累次积分不是一回事"
    $\iint_R f\,dA$ 是**一个数**（黎曼和的极限），$dA$ 不指定次序；$\int_a^b\!\int_c^d f\,dy\,dx$ 是**计算它的一种流程**。二者由下面的 Fubini 定理搭桥——先有定义，后有算法。

### 1.3 Iterated integrals

!!! note "📌 Definition — iterated integral"
    $$\int_a^b\!\!\int_c^d f(x,y)\,dy\,dx=\int_a^b\left[\int_c^d f(x,y)\,dy\right]dx$$

    The inner integral is a **partial integration (偏积分)**: integrate with respect to $y$ **holding $x$ fixed**, obtaining a function of $x$ alone; then integrate that in $x$.

    - 中文：**累次积分：由内向外，一次积一个变量**，内层积分时把外层变量当常数——与偏导数的精神一致。

#### Fubini's Theorem

If $f$ is continuous on $R=[a,b]\times[c,d]$, then

$$\iint_R f(x,y)\,dA=\int_a^b\!\!\int_c^d f(x,y)\,dy\,dx=\int_c^d\!\!\int_a^b f(x,y)\,dx\,dy.$$

More generally this holds if $f$ is bounded on $R$, discontinuous only on finitely many smooth curves, and the iterated integrals exist.

- **Why it is plausible (切片直觉)**：对 $f\ge0$，体积可按 Cavalieri 切片原理算：固定 $x$，截面积为 $A(x)=\int_c^d f(x,y)\,dy$，于是 $V=\int_a^b A(x)\,dx$，这正是第一个累次积分；沿 $y$ 切片同理得第二个。***两种切法切的是同一块体积***，故二者相等。
- 证明略，详见 Stewart §15.2（严格证明需要一致连续性，超出本课程范围）。

!!! example "✏️ Both orders give the same answer"
    $R=[0,3]\times[1,2]$, $f(x,y)=x^2y$:

    $$\int_0^3\!\!\int_1^2 x^2y\,dy\,dx=\int_0^3 x^2\left[\tfrac{y^2}{2}\right]_1^2dx=\int_0^3\tfrac32x^2\,dx=\tfrac{27}{2};\qquad \int_1^2\!\!\int_0^3 x^2y\,dx\,dy=\int_1^2 9y\,dy=\tfrac{27}{2}.\ \checkmark$$

    - 中文：实战中两个次序**难度可以天差地别**（如 $\iint y\sin(xy)\,dA$：先积 $x$ 一步凑微分，先积 $y$ 要分部积分）——***Fubini 给了选择权，选次序是一门手艺***。

##### Factorization for product integrands

If $f(x,y)=g(x)\,h(y)$ on $R=[a,b]\times[c,d]$, then

$$\iint_R g(x)h(y)\,dA=\left(\int_a^b g(x)\,dx\right)\left(\int_c^d h(y)\,dy\right).$$

**Justification.** By Fubini, $\iint_R f\,dA=\int_a^b\!\left[\int_c^d g(x)h(y)\,dy\right]dx$. In the inner integral $x$ is fixed, so the constant $g(x)$ pulls out: the bracket equals $g(x)\int_c^d h(y)\,dy$. That integral is itself a **constant**, so it pulls out of the outer integral, giving the product. $\blacksquare$

!!! warning "⚠️ 只对「矩形 $+$ 可分离被积函数」成立"
    区域不是矩形、或 $f$ 不能写成 $g(x)h(y)$ 时，***绝不能***把二重积分拆成两个单积分之积。例如 $\iint_D xy\,dA$ 在三角形 $D$ 上不能拆。

## 2. Double Integrals over General Regions (§15.2)

To integrate over a bounded region $D$, extend $f$ by $0$ outside $D$ and integrate the extension over any rectangle $R\supseteq D$; the added region contributes nothing. In practice everything reduces to two shapes:

!!! note "📌 Definition — Type I and Type II regions"

    - **Type I (上下型)**: $D=\{(x,y)\mid a\le x\le b,\ g_1(x)\le y\le g_2(x)\}$ — between two **continuous functions of $x$**. Then

    $$\iint_D f\,dA=\int_a^b\!\!\int_{g_1(x)}^{g_2(x)} f(x,y)\,dy\,dx.$$

    - **Type II (左右型)**: $D=\{(x,y)\mid c\le y\le d,\ h_1(y)\le x\le h_2(y)\}$ — between two **continuous functions of $y$**. Then

    $$\iint_D f\,dA=\int_c^d\!\!\int_{h_1(y)}^{h_2(y)} f(x,y)\,dx\,dy.$$

    - 中文：Type I $=$ 「竖条区域」（$x$ 走常数区间，$y$ 被上下两条曲线夹住）；Type II $=$ 「横条区域」（$y$ 走常数区间，$x$ 被左右两条曲线夹住）。

!!! tip "💡 定限三步法（必画图）"

    1. **Sketch $D$**：画出所有边界曲线，求出交点。
    2. **画一条测试线段**：Type I 画***竖直***线段——它从哪条曲线**进**（下限 $g_1$）、从哪条曲线**出**（上限 $g_2$）；Type II 画***水平***线段，左进（$h_1$）右出（$h_2$）。
    3. **外层永远是常数区间**：$x$（或 $y$）在 $[a,b]$ 内扫过整个区域。
    - ***内层限可以含外层变量；外层限必须是纯常数***——这是设限对错的第一检查。

!!! example "✏️ Worked example — Type I setup（Stewart §15.2 例 1）"
    Evaluate $\iint_D(x+2y)\,dA$, where $D$ is bounded by the parabolas $y=2x^2$ and $y=1+x^2$.

    - 交点：$2x^2=1+x^2\Rightarrow x=\pm1$；在 $[-1,1]$ 上 $1+x^2\ge2x^2$，竖直线段**从 $y=2x^2$ 进、$y=1+x^2$ 出**（Type I）。

    $$\iint_D(x+2y)\,dA=\int_{-1}^{1}\!\!\int_{2x^2}^{1+x^2}(x+2y)\,dy\,dx=\int_{-1}^{1}\bigl(x-x^3+1+2x^2-3x^4\bigr)dx=\frac{32}{15}.$$

    - 中文：奇函数项 $x-x^3$ 在对称区间上积成 $0$——**对称区间 $+$ 奇偶性**是省算利器。有些区域既是 Type I 又是 Type II（如本例三角形/抛物线弓形），两种描述都合法，选好算的那种；两种都不是的区域用**可加性**剖开。

### 2.1 Properties of double integrals

- **Linearity (线性)**: $\iint_D(f+g)\,dA=\iint_D f\,dA+\iint_D g\,dA$, $\iint_D cf\,dA=c\iint_D f\,dA$.
- **Monotonicity (保序性)**: if $f(x,y)\ge g(x,y)$ on $D$, then $\iint_D f\,dA\ge\iint_D g\,dA$.
- **Additivity (区域可加性)**: if $D=D_1\cup D_2$ where $D_1,D_2$ don't overlap except perhaps on their boundaries, $\iint_D f\,dA=\iint_{D_1}f\,dA+\iint_{D_2}f\,dA$（用于把复杂区域**剖成**若干 Type I/II 块）。
- **Area (面积)**:

    $$\iint_D 1\,dA=A(D)$$

    — 高为 $1$ 的柱体体积在数值上就是底面积。

- **Bounds (估值不等式)**: if $m\le f\le M$ on $D$, then $m\,A(D)\le\iint_D f\,dA\le M\,A(D)$.

### 2.2 Reversing the order of integration

Some iterated integrals are **impossible in the given order** but easy after reversing — the key skill of §15.2.

!!! example "✏️ Worked example — $\displaystyle\int_0^1\!\!\int_x^1 e^{y^2}\,dy\,dx$"
    The inner integral $\int e^{y^2}dy$ has **no elementary antiderivative**, so this order fails. **Re-sketch the region from the bounds**: $0\le x\le1,\ x\le y\le1$ is the triangle above the line $y=x$, below $y=1$. Described as Type II（水平测试线段：左边从 $x=0$ 进，右边从 $x=y$ 出）:

    $$\int_0^1\!\!\int_x^1 e^{y^2}\,dy\,dx=\int_0^1\!\!\int_0^{y} e^{y^2}\,dx\,dy=\int_0^1 e^{y^2}\Bigl[x\Bigr]_0^{y}\,dy=\int_0^1 y\,e^{y^2}\,dy=\left[\tfrac12 e^{y^2}\right]_0^1=\frac{e-1}{2}.$$

    - 中文：交换次序的流程是***由限画图 → 换个方向重新描述 → 重新定限***，绝不能只把 $dx\,dy$ 的位置对调而不改上下限。

## 3. Double Integrals in Polar Coordinates (§15.3)

Recall from [§10.3](../Parametric%20and%20Polar/Polar%20Coordinates.md): $x=r\cos\theta,\ y=r\sin\theta,\ r^2=x^2+y^2$.

### 3.1 The area element $dA=r\,dr\,d\theta$

A **polar rectangle (极坐标矩形)** $R=\{(r,\theta)\mid a\le r\le b,\ \alpha\le\theta\le\beta\}$ is split into small polar subrectangles. Using the area $\frac12 r^2\theta$ of a circular sector, the piece between radii $r_{i-1},r_i$ and rays spanning $\Delta\theta$ has area

$$\Delta A_i=\tfrac12 r_i^2\,\Delta\theta-\tfrac12 r_{i-1}^2\,\Delta\theta=\tfrac12(r_i+r_{i-1})(r_i-r_{i-1})\,\Delta\theta=r_i^*\,\Delta r\,\Delta\theta,$$

where $r_i^*=\frac12(r_{i-1}+r_i)$ is the **mid-radius**. Hence in the Riemann sum, $\Delta A$ is **not** $\Delta r\,\Delta\theta$ but $r\,\Delta r\,\Delta\theta$.

- 中文：**多出的 $r$ 是几何事实**：同样的 $\Delta r\,\Delta\theta$，离原点越远的小块**弧长越长**（$\approx r\,\Delta\theta$），面积 $\approx(\Delta r)(r\,\Delta\theta)$。这个 $r$ 就是极坐标变换的 **Jacobian（雅可比因子）**。

#### Change to Polar Coordinates in a Double Integral

If $f$ is continuous on the polar rectangle $R:\ 0\le a\le r\le b,\ \alpha\le\theta\le\beta$ with $0\le\beta-\alpha\le2\pi$, then

$$\iint_R f(x,y)\,dA=\int_\alpha^\beta\!\!\int_a^b f(r\cos\theta,\,r\sin\theta)\;r\,dr\,d\theta.$$

For a **polar region** $D=\{(r,\theta)\mid\alpha\le\theta\le\beta,\ h_1(\theta)\le r\le h_2(\theta)\}$（类比 Type I，测试线段换成从原点射出的**射线**）:

$$\iint_D f(x,y)\,dA=\int_\alpha^\beta\!\!\int_{h_1(\theta)}^{h_2(\theta)} f(r\cos\theta,\,r\sin\theta)\;r\,dr\,d\theta.$$

### 3.2 When to use polar

- **区域**是圆、圆环、扇形、心形线等由 $r,\theta$ 描述更简单的图形；
- **被积函数**含 ***$x^2+y^2$***（变成干净的 $r^2$）——例如 $e^{-x^2-y^2}$、$\sqrt{x^2+y^2}$、$\dfrac1{x^2+y^2}$；
- 直角坐标下限里出现 $\sqrt{1-x^2}$ 之类的**圆弧边界**——这是"该换极坐标"的最强信号。

!!! example "✏️ Two classics in polar"
    **(a)** $\displaystyle\iint_{x^2+y^2\le1}e^{-x^2-y^2}dA=\int_0^{2\pi}\!\!\int_0^1 e^{-r^2}\,r\,dr\,d\theta=2\pi\left[-\tfrac12e^{-r^2}\right]_0^1=\pi\bigl(1-e^{-1}\bigr).$

    - 中文：直角坐标下 $e^{-x^2}$ **没有初等原函数**，逐层积不出；恰是 Jacobian 那个 $r$ 使 $re^{-r^2}$ 可凑微分。（把半径推到 $\infty$ 就得到著名的 $\int_{-\infty}^{\infty}e^{-x^2}dx=\sqrt\pi$。）

    **(b)** Volume under the paraboloid $z=1-x^2-y^2$ above the $xy$-plane:

    $$V=\iint_{x^2+y^2\le1}(1-x^2-y^2)\,dA=\int_0^{2\pi}\!\!\int_0^1(1-r^2)\,r\,dr\,d\theta=2\pi\left[\tfrac{r^2}{2}-\tfrac{r^4}{4}\right]_0^1=\frac{\pi}{2}.$$

    - 中文：区域是圆盘、被积函数含 $x^2+y^2$——**双重信号**，极坐标三行搞定。

## 常见易错点 / FAQ

!!! warning "⚠️ 易错点"

    - **忘写极坐标的 Jacobian $r$**：$dA=r\,dr\,d\theta$，不是 $dr\,d\theta$——本章第一大错。
    - **外层积分限含变量**：外层限必须是**纯常数**；出现 $\int_0^y(\cdots)dy$ 这种"外层带内层变量"的式子必错。
    - **交换次序不重画区域**：只交换 $dx\,dy$ 而照抄上下限，积的已经不是原来的区域。必须***由限还原图形，再重新定限***。
    - **误拆非矩形区域上的乘积被积函数**：$\iint f=\left(\int g\right)\left(\int h\right)$ 仅当区域是**矩形**且 $f=g(x)h(y)$。
    - **忽略带号体积**：$f$ 变号时 $\iint_R f\,dA$ 不是体积；求"体积"要对 $|f|$ 或分块处理。
    - **极坐标 $\theta$ 范围重复覆盖**：整圆是 $0\le\theta\le2\pi$（或 $-\pi$ 到 $\pi$），写成 $0$ 到 $4\pi$ 会把区域算两遍。

!!! question "❓ 常见问题"

    - *先积 $x$ 还是先积 $y$？* 理论上 Fubini 说无所谓，实际上看两点：**区域**哪个方向的测试线段"一进一出"不换边界（否则要拆块）；**被积函数**哪个次序有初等原函数（如 $e^{y^2}$ 只能先对 $x$）。
    - *内层积分结果里还有外层变量，正常吗？* 正常且必须：内层积完得到**外层变量的函数**，再由外层积掉；若内层积完还剩内层变量，说明忘了代上下限。
    - *怎么判断该不该换极坐标？* 看两处：区域边界是否是圆/射线；被积函数是否含 $x^2+y^2$。两者占一即可考虑，两者都占必换。
    - *$\iint_D 1\,dA=A(D)$ 有什么用？* 它把**面积问题**变成二重积分（尤其配合极坐标求心形线等面积），也是后面 $\iiint_E 1\,dV=V(E)$ 的原型。
    - *极坐标下 $r$ 的下限一定是 $0$ 吗？* 不是：圆环 $1\le x^2+y^2\le4$ 的 $r$ 限是 $[1,2]$；心形线内部之类则 $r$ 上限是 $h(\theta)$。仍用"射线测试"：**从原点方向射出，何处进、何处出**。

## 推荐练习 (Recommended Exercises)

!!! info "✏️ Stewart *Calculus* 9e — §15.1 / §15.2 / §15.3（课程指定题目）"
    **基础 (Fundamentals)** — 定义、累次积分、基本定限

    - §15.1 **9–33 odd**（累次积分：由内向外逐层计算，练熟 Fubini 与"外层变量当常数"）
    - §15.2 **1–9 odd**（一般区域上的第一批二重积分，配合画图）
    - §15.3 **3, 7–15 odd**（极坐标基本计算——每一题都检查有没有写 $r$）

    **综合 (Consolidation)** — 定限、体积、乘积拆分

    - §15.1 **35–43 odd, 47–49**（矩形上的二重积分与体积，含可分离被积函数）
    - §15.2 **13–31 odd, 35, 39**（Type I/II 设限与体积计算——本章核心功夫）
    - §15.3 **29, 39**（极坐标求体积 / 把直角坐标累次积分转成极坐标）

    **挑战 (Challenge)**

    - §15.2 **47, 61–65 odd, 71**（体积综合；**交换积分次序**——先由限画图；用性质估计积分）
    - §15.3 **49**（极坐标综合应用）

**关联**：[Applications of Double Integrals and Surface Area](Applications%20of%20Double%20Integrals%20and%20Surface%20Area.md)（§15.4–15.5，质量/质心/曲面面积）· [Triple Integrals](Triple%20Integrals.md)（§15.6–15.8，升维到三重积分）· [Polar Coordinates](../Parametric%20and%20Polar/Polar%20Coordinates.md)（§10.3 极坐标基础）。
