---
date: 2026-09-09
tags:
  - math
  - calculus
---

!!! abstract "🗺️ Functions of Several Variables, Limits and Continuity · Stewart §14.1–14.2"
    A **function of two variables** assigns to each pair $(x,y)$ in a set $D\subseteq\mathbb R^2$ a unique real number $f(x,y)$; its graph is a **surface** in $\mathbb R^3$, and its **level curves** $f(x,y)=k$ project the surface onto a flat **contour map**. The limit $\lim_{(x,y)\to(a,b)}f(x,y)=L$ demands that $f$ approach $L$ along ***every*** path of approach — a single pair of paths with different limits kills existence (**Two-Path Test**), while proving existence requires the $\varepsilon$–$\delta$ definition, the Squeeze Theorem, or polar coordinates. Continuity is then defined exactly as in one variable: the limit equals the value.

    - 中文：二元函数的图像是三维空间中的**曲面**，等值线把曲面"压扁"成**等高线图**。二元极限比一元极限难得多：一元只有左右两个方向，二元有***无穷多条路径***——两条路径极限不同即可否定极限存在，但**证明存在必须对所有路径一网打尽**（$\varepsilon$–$\delta$、夹逼或极坐标）。连续性的定义与一元完全平行。
    - 补充（2026-09-23）：§1.1 表格函数与 Cobb-Douglas 生产函数（教材例 3、4）、§1.3 等产量线（例 13）、§1.4 双曲抛物面等值面（例 16）。
    - 补充（2026-10-14）：§2.4 $\varepsilon$-$\delta$ 证明的通用方法（核心引理、放大工具箱、六步流程、书写模板、分类例题、失败信号、更强的方法、自测题）；文末推荐练习按第 9 版题目内容更正了描述。

## 1. Functions of Two Variables (二元函数)

### 1.1 Definition, domain and range

!!! note "📌 Definition — function of two variables"
    A **function $f$ of two variables** is a rule that assigns to each ordered pair of real numbers $(x,y)$ in a set $D\subseteq\mathbb R^2$ a **unique** real number denoted by $f(x,y)$. The set $D$ is the **domain (定义域)** of $f$ and its **range (值域)** is the set of values that $f$ takes on, $\{f(x,y)\mid(x,y)\in D\}$.

    - 中文：写作 $z=f(x,y)$ 时，$x,y$ 是**自变量 (independent variables)**，$z$ 是**因变量 (dependent variable)**。若未明示定义域，则取使表达式有意义的**最大集合**（natural domain）。

- **Finding domains**：与一元同样的三条禁令——分母 $\neq0$、偶次根号内 $\geq0$、$\ln$ 内 $>0$；解出的不等式在 $xy$ 平面上画出一块**区域**。
- *Example*：$f(x,y)=\dfrac{\sqrt{x+y+1}}{x-1}$ 的定义域为 $\{(x,y)\mid x+y\geq-1,\ x\neq1\}$——直线 $y=-x-1$ 上方（含边界）挖去竖线 $x=1$。
- *Example*：$f(x,y)=x\ln(y^2-x)$ 的定义域为 $\{(x,y)\mid x<y^2\}$——抛物线 $x=y^2$ **左侧**（不含抛物线本身）。
- **Functions given by tables or fitted models (由表格或模型给出的函数)**：a function of two variables need not come from a formula. The **wind-chill index** $W=f(T,v)$ (Stewart 例 3) is given by a table indexed by air temperature $T$ and wind speed $v$; reading $f(-5,50)=-15$ off the table is the same act as evaluating a formula. The **Cobb-Douglas production function** (Stewart 例 4, 1928) models total production $P$ from labor $L$ and capital $K$ by

    $$P(L,K)=bL^{\alpha}K^{1-\alpha},$$

    fitted by least squares to US data for 1899 to 1922 as $P=1.01L^{0.75}K^{0.25}$. Because the exponents sum to $1$, $P(mL,mK)=mP(L,K)$: scaling both inputs by $m$ scales output by $m$ (constant returns to scale).<br>
    中文：表格函数会出现在偏导数的**差商估计**题里（[§14.3](Partial%20Derivatives%20and%20Tangent%20Planes.md)）；Cobb-Douglas 函数会在 §14.3 的边际产出和 [§14.8](Maxima%2C%20Minima%2C%20and%20Lagrange%20Multipliers.md) 的约束优化里反复出现。

### 1.2 Graphs (图像)

!!! note "📌 Definition — graph"
    If $f$ is a function of two variables with domain $D$, the **graph** of $f$ is the set of all points $(x,y,z)\in\mathbb R^3$ such that $z=f(x,y)$ and $(x,y)\in D$.

    - 中文：一元函数的图像是平面上的**曲线**，二元函数的图像是空间中的**曲面**——曲面悬在定义域 $D$ 的正上方/下方。

- **Linear function (线性函数)** $f(x,y)=ax+by+c$ 的图像是**平面** $z=ax+by+c$——它在多元微积分中的地位相当于一元里的直线（见 [§14.4 线性逼近](Partial%20Derivatives%20and%20Tangent%20Planes.md)）。
- $g(x,y)=\sqrt{9-x^2-y^2}$ 的图像是**上半球面**（值域 $[0,3]$）；$h(x,y)=4x^2+y^2$ 的图像是**椭圆抛物面**——各类二次曲面见 [§12.6](../Vectors%20and%20Vector%20Functions/Lines%2C%20Planes%2C%20and%20Quadric%20Surfaces.md)。

**常见图像速查 (frequently met graphs)**：

| $f(x,y)$ | Graph | Range |
|---|---|---|
| $ax+by+c$ | 平面 plane | $\mathbb R$ |
| $x^2+y^2$ | 圆抛物面 circular paraboloid | $[0,\infty)$ |
| $\sqrt{x^2+y^2}$ | 上半锥面 upper cone | $[0,\infty)$ |
| $\sqrt{R^2-x^2-y^2}$ | 上半球面 upper hemisphere | $[0,R]$ |
| $y^2-x^2$ | 马鞍面 hyperbolic paraboloid | $\mathbb R$ |
| $\sin x$（缺 $y$） | 正弦柱面 cylinder | $[-1,1]$ |

### 1.3 Level curves and contour maps (等值线与等高线图)

!!! note "📌 Definition — level curves"
    The **level curves** of a function $f$ of two variables are the curves with equations $f(x,y)=k$, where $k$ is a constant **in the range of** $f$.

    - 中文：等值线是曲面 $z=f(x,y)$ 与水平面 $z=k$ 的**截痕 (trace)** 投影回 $xy$ 平面所得的曲线；一族等值线画在一起就是**等高线图 (contour map)**。

- **Reading a contour map**：等值线**密集**处曲面**陡峭**（相邻 $k$ 值间隔相同时，水平距离越短坡度越大）；等值线**稀疏**处平缓。地形图、等温线 (isothermals)、等压线 (isobars) 都是实例。
- *Example*：$h(x,y)=4x^2+y^2$ 的等值线 $4x^2+y^2=k$（$k>0$）是一族**椭圆**——椭圆抛物面的"俯视图"。
- *Example*（Stewart 例 13）：Cobb-Douglas 函数的等值线 $1.01L^{0.75}K^{0.25}=k$ 称为 **isoquants (等产量线)**：同一条线上的所有 $(L,K)$ 组合产出相同，线越靠外产量越高。
- ***曲面 vs 等高线图是同一函数的两种可视化***：graph 立体直观，contour map 便于读出增长方向与陡峭程度（为 [§14.6 梯度](The%20Chain%20Rule%20and%20Directional%20Derivatives.md) 埋下伏笔：梯度垂直于等值线、指向 $k$ 增大最快的方向）。

### 1.4 Functions of three or more variables (三元及多元函数)

- A **function of three variables** assigns to each triple $(x,y,z)$ in $D\subseteq\mathbb R^3$ a unique number $f(x,y,z)$. 其图像位于 $\mathbb R^4$，***无法直接画出***。
- 可视化工具改为 **level surfaces (等值面)**：$f(x,y,z)=k$ 的图形是 $\mathbb R^3$ 中的曲面。*Example*：$f(x,y,z)=x^2+y^2+z^2$ 的等值面是一族**同心球面**。
- *Example*（Stewart 例 16）：$f(x,y,z)=x^{2}-y-z^{2}$ 的等值面 $x^{2}-y-z^{2}=k$，即 $y=x^{2}-z^{2}-k$，是一族**双曲抛物面**（马鞍面），$k$ 变化只是沿 $y$ 轴平移。识别方法见 [§12.6](../Vectors%20and%20Vector%20Functions/Lines%2C%20Planes%2C%20and%20Quadric%20Surfaces.md)。
- 一般地，$f:D\subseteq\mathbb R^n\to\mathbb R$ 写作 $f(x_1,\dots,x_n)$ 或向量记号 $f(\mathbf x)$，$\mathbf x=\langle x_1,\dots,x_n\rangle$。
- *Example*：$f(x,y,z)=\ln(z-y)+xy\sin z$ 的定义域为 $\{(x,y,z)\mid z>y\}$——平面 $z=y$ **上方**的半空间（不含平面）。三元函数的定义域是 $\mathbb R^3$ 中的**立体区域**。

## 2. Limits (极限)

### 2.1 The precise definition

!!! note "📌 Definition — limit of $f(x,y)$ ($\varepsilon$–$\delta$)"
    Let $f$ be defined on a set $D$ containing points arbitrarily close to $(a,b)$. We say

    $$\lim_{(x,y)\to(a,b)}f(x,y)=L$$

    if for every number $\varepsilon>0$ there is a corresponding number $\delta>0$ such that

    $$\text{if }(x,y)\in D\ \text{ and }\ 0<\sqrt{(x-a)^2+(y-b)^2}<\delta\ \text{ then }\ |f(x,y)-L|<\varepsilon.$$

    - 中文：$\sqrt{(x-a)^2+(y-b)^2}$ 是点 $(x,y)$ 到 $(a,b)$ 的**距离**——条件说的是：只要 $(x,y)$ 落在以 $(a,b)$ 为心、半径 $\delta$ 的**去心圆盘**内（不论方向！），函数值就落入 $(L-\varepsilon,L+\varepsilon)$。与一元定义唯一的区别：邻域从**区间**变成**圆盘**。

- ***The crucial consequence***：if the limit exists, then $f(x,y)\to L$ along ***every*** path of approach to $(a,b)$ within the domain — 直线、抛物线、螺线……一条都不能例外。
- 极限的四则运算法则、Squeeze Theorem 与一元情形完全平行地成立（证明与一元相同，把 $|x-a|$ 换成距离即可）。
- *Worked $\varepsilon$–$\delta$ example*（Stewart 例 6 解法 1）：证明 $\displaystyle\lim_{(x,y)\to(0,0)}\frac{3x^2y}{x^2+y^2}=0$。任给 $\varepsilon>0$，取 $\delta=\varepsilon/3$。当 $0<\sqrt{x^2+y^2}<\delta$ 时，

$$\left|\frac{3x^2y}{x^2+y^2}-0\right|=3|y|\,\frac{x^2}{x^2+y^2}\leq3|y|\leq3\sqrt{x^2+y^2}<3\delta=\varepsilon.\qquad\blacksquare$$

    套路：把 $|f-L|$ **放大成距离 $\sqrt{x^2+y^2}$ 的整幂**，$\delta$ 随之读出。完整方法、工具箱和分类例题见 [§2.4](#24-how-to-write-an-epsilon-delta-proof)。

### 2.2 The Two-Path Test (双路径判别法)

#### Theorem — Two-Path Test for non-existence

!!! note "📌 Theorem"
    If $f(x,y)\to L_1$ as $(x,y)\to(a,b)$ along a path $C_1$ and $f(x,y)\to L_2$ as $(x,y)\to(a,b)$ along a path $C_2$, where $L_1\neq L_2$, then $\displaystyle\lim_{(x,y)\to(a,b)}f(x,y)$ **does not exist**.

    - 中文：这是 §2.1 中"沿一切路径极限都相同"的**逆否命题**——它只能用来***否定***极限存在，永远不能用来证明存在。

**Proof.** Suppose the limit exists and equals $L$. By the definition, for every $\varepsilon>0$ there is $\delta>0$ making $|f(x,y)-L|<\varepsilon$ on the punctured disk; points of $C_1$ and $C_2$ inside that disk satisfy it too, so the limit along each path must equal $L$, forcing $L_1=L=L_2$ — contradicting $L_1\neq L_2$. $\blacksquare$

- ***Classic Example 1***（Stewart 例 2）：$f(x,y)=\dfrac{xy}{x^2+y^2}$ as $(x,y)\to(0,0)$。沿直线 $y=mx$：

$$f(x,mx)=\frac{m x^2}{x^2+m^2x^2}=\frac{m}{1+m^2},$$

    极限**随斜率 $m$ 而变**（$m=0$ 给 $0$，$m=1$ 给 $\tfrac12$），故极限不存在。

- ***Classic Example 2***（Stewart 例 3，更阴险）：$f(x,y)=\dfrac{xy^2}{x^2+y^4}$ as $(x,y)\to(0,0)$。沿***每一条***直线 $y=mx$：$f(x,mx)=\dfrac{m^2x^3}{x^2+m^4x^4}=\dfrac{m^2x}{1+m^4x^2}\to0$；沿 $y$ 轴也得 $0$。但沿抛物线 $x=y^2$：

$$f(y^2,y)=\frac{y^2\cdot y^2}{y^4+y^4}=\frac12\neq0.$$

    故极限不存在——***所有直线路径都同意，仍然可以不存在***。

!!! warning "⚠️ 路径检验只能证"不存在""
    有限条（甚至全部直线）路径给出同一个值，**绝不构成极限存在的证明**——Example 2 就是反例。要证存在，必须用 $\varepsilon$–$\delta$、Squeeze 或极坐标给出对***一切***接近方式一致的估计。

### 2.3 Proving a limit exists: Squeeze & polar coordinates

- **Squeeze method**：找 $g(x,y)\to0$ 使 $|f(x,y)-L|\leq g(x,y)$。常用不等式：$x^2\leq x^2+y^2$、$y^2\leq x^2+y^2$、$2|xy|\leq x^2+y^2$（AM–GM），故 $\dfrac{x^2}{x^2+y^2}\leq1$，$\dfrac{|xy|}{x^2+y^2}\leq\dfrac12$。
- *Example*（Stewart 例 6，夹逼写法）：$0\leq\left|\dfrac{3x^2y}{x^2+y^2}\right|=3|y|\,\dfrac{x^2}{x^2+y^2}\leq3|y|\to0$，由 Squeeze Theorem 极限为 $0$——与 §2.1 的 $\varepsilon$–$\delta$ 证明是同一件事的两种记账。
- **Polar coordinates**：当 $(x,y)\to(0,0)$ 时令 $x=r\cos\theta,\ y=r\sin\theta$，则 $(x,y)\to(0,0)\iff r\to0^+$。若能估计出 $|f-L|\leq(\text{只含 }r\text{ 且}\to0\text{ 的量})$ 且该界**与 $\theta$ 无关**，则极限为 $L$。上例：$\left|\dfrac{3r^3\cos^2\theta\sin\theta}{r^2}\right|=3r|\cos^2\theta\sin\theta|\leq3r\to0$。
- *Example*：$\displaystyle\lim_{(x,y)\to(0,0)}\frac{x^3+y^3}{x^2+y^2}$。极坐标：$\left|\dfrac{r^3(\cos^3\theta+\sin^3\theta)}{r^2}\right|\leq2r\to0$，极限为 $0$。**分子总次数高于分母**是这类成功的共同特征。

!!! tip "💡 极坐标的隐藏陷阱"
    换极坐标后必须得到**对 $\theta$ 一致**的估计。若"极限"表达式仍依赖 $\theta$（如 $\dfrac{xy}{x^2+y^2}=\cos\theta\sin\theta$，与 $r$ 无关），那正说明沿不同方向值不同——极限不存在。

!!! tip "🔑 Decision workflow — 拿到一个二元极限怎么办"

    1. **点在定义域内且函数连续？** → 直接代入（§3）。
    2. **$\tfrac00$ 型？先猜**：分子总次数 $>$ 分母 → 猜存在（$=0$）；$\leq$ → 猜不存在。
    3. **猜不存在** → 找两条路径（坐标轴 → $y=mx$ → 贴合分母结构的曲线如 $x=y^2$）。
    4. **猜存在** → 夹逼 / 极坐标给出与方向无关的上界，或直接 $\varepsilon$–$\delta$。
    5. 代数化简（约分、有理化）有时能把 $\tfrac00$ 化成可代入的形式，别忘了这条捷径。

### 2.4 How to write an epsilon-delta proof (通用方法与模板)

!!! abstract "🧭 The whole method in one line"
    An $\varepsilon$-$\delta$ proof is a **recipe that turns any tolerance $\varepsilon$ into a radius $\delta$**. All the real work is one inequality: bound $|f(x,y)-L|$ by $C\,d^{\,k}$, where $d=\sqrt{(x-a)^2+(y-b)^2}$ is the distance from $(x,y)$ to $(a,b)$; then $\delta=(\varepsilon/C)^{1/k}$ works.

    - 中文：$\varepsilon$-$\delta$ 证明就是给出一个"**由 $\varepsilon$ 算出 $\delta$ 的配方**"。真正的功夫只有一个不等式：把 $|f-L|$ **放大**成 $C\,d^{\,k}$（$d$ 是到 $(a,b)$ 的距离），然后取 $\delta=(\varepsilon/C)^{1/k}$。下面依次讲：定义怎么读、为什么这样就够（核心引理）、怎么放大（工具箱）、六步流程、书写模板、分类例题、失败信号、更强的方法、自测。

#### 2.4.1 Read the definition as a game (把定义读成一场博弈)

The definition in §2.1 has the logical shape

$$\forall\,\varepsilon>0\ \ \exists\,\delta>0\ \ \forall\,(x,y)\in D:\qquad 0<d<\delta\ \Longrightarrow\ |f(x,y)-L|<\varepsilon .$$

- **The opponent moves first**: they pick any $\varepsilon>0$, as small as they like. **You answer** with a $\delta>0$. You win if every point of the punctured disk of radius $\delta$ (inside $D$) satisfies $|f(x,y)-L|<\varepsilon$.
- 中文：对手先出一个任意小的误差 $\varepsilon$，你回应一个半径 $\delta$，要求去心圆盘里**每一个点**的函数值都离 $L$ 不到 $\varepsilon$。证明就是写下"无论对手出什么 $\varepsilon$，我都这样选 $\delta$，而且一定赢"。
- $\delta$ may depend on $\varepsilon$ and on the fixed numbers $a,b,L$, but **never on $(x,y)$**: you must choose $\delta$ before seeing the point. 中文：$\delta$ 的表达式里出现 $x$ 或 $y$ 就是错的。
- You need **some** $\delta$ that works, not the best one; any smaller $\delta$ also works. 中文：常数放得粗一点完全没关系。
- "$0<d$" removes the center, so $f(a,b)$ plays no role and may even be undefined. 中文：极限与该点本身的函数值无关。

#### 2.4.2 The core lemma (核心引理)

!!! note "📌 Lemma (bounding lemma)"
    Let $d=\sqrt{(x-a)^2+(y-b)^2}$. Suppose there are constants $C>0$, $k>0$ and $r_0>0$ such that

    $$|f(x,y)-L|\le C\,d^{\,k}\qquad\text{for all }(x,y)\in D\text{ with }0<d<r_0 .$$

    Then $\displaystyle\lim_{(x,y)\to(a,b)}f(x,y)=L$, and for a given $\varepsilon$ one may take $\delta=\min\{r_0,\ (\varepsilon/C)^{1/k}\}$.

**Proof.** Let $\varepsilon>0$ and put $\delta=\min\{r_0,(\varepsilon/C)^{1/k}\}>0$. Take $(x,y)\in D$ with $0<d<\delta$. Since $d<r_0$, the hypothesis applies. Since $0<d<(\varepsilon/C)^{1/k}$ and $t\mapsto t^{k}$ is strictly increasing on $[0,\infty)$ for $k>0$, we get $d^{\,k}<\varepsilon/C$. Hence $|f(x,y)-L|\le C\,d^{\,k}<C\cdot\dfrac{\varepsilon}{C}=\varepsilon$. $\blacksquare$

- 中文：这条引理把所有 $\varepsilon$-$\delta$ 题统一成**一件事：找出 $C$ 和 $k$**。$r_0$ 只在"估计只在点附近成立"时才需要（见类型 D）；原点处的齐次型题目里估计处处成立，直接取 $\delta=(\varepsilon/C)^{1/k}$。
- More generally, if $|f(x,y)-L|\le g(d)$ for a one-variable function with $\lim_{t\to0^+}g(t)=0$, the limit is $L$: choose $\delta$ so that $g(t)<\varepsilon$ whenever $0<t<\delta$, which is exactly what $\lim_{t\to0^+}g(t)=0$ provides. 中文：二元极限由此化归为一元极限。

#### 2.4.3 The inequality toolbox (放大工具箱)

| # | Tool | Inequality | Typical use |
|---|---|---|---|
| 1 | Coordinate $\le$ distance 坐标不超过距离 | $\lvert x-a\rvert\le d$，$\lvert y-b\rvert\le d$ | 把任何"会变小的因子"换成 $d$ |
| 2 | Part $\le$ whole 部分不超过整体 | $\dfrac{x^2}{x^2+y^2}\le1$，$\dfrac{y^2}{3x^2+y^2}\le1$，$\dfrac{y^4}{x^4+y^4}\le1$ | 分母里含有分子那一项的分式 |
| 3 | AM-GM 均值不等式 | $\lvert xy\rvert\le\tfrac12(x^2+y^2)=\tfrac12d^2$ | 两个坐标的乘积 |
| 4 | Triangle inequality 三角不等式 | $\lvert A+B\rvert\le\lvert A\rvert+\lvert B\rvert$ | 把和拆开逐项放大 |
| 5 | Bounded functions 有界函数 | $\lvert\sin u\rvert\le1$，$\lvert\cos u\rvert\le1$，$0\le\sin^2u\le1$，$\lvert\arctan u\rvert<\tfrac\pi2$ | $\sin\frac1{x^2+y^2}$ 这类振荡因子 |
| 6 | Monomials 单项式 | $\lvert x\rvert^m\lvert y\rvert^n\le d^{\,m+n}$（在原点） | 任何单项式 |
| 7 | Smaller denominator, bigger fraction 分母变小分式变大 | $0<B'\le B\Rightarrow\dfrac{\lvert A\rvert}{B}\le\dfrac{\lvert A\rvert}{B'}$ | 例如 $\dfrac1{x^2+y^2+1}\le1$ |
| 8 | Polar coordinates 极坐标 | $x-a=r\cos\theta$，$y-b=r\sin\theta$，$d=r$ | 表达式在 $r,\theta$ 下更简单时 |

**Why they hold (依据)**：

- Tool 1: $(x-a)^2\le(x-a)^2+(y-b)^2=d^2$; take square roots.
- Tool 2: the numerator is one of the nonnegative terms of the denominator, so numerator $\le$ denominator.
- Tool 3: $0\le(|x|-|y|)^2=x^2-2|xy|+y^2$.
- Tool 6: by Tool 1, $|x|^m|y|^n\le d^{\,m}d^{\,n}$.

!!! warning "⚠️ 放大的方向"

    - 要让分式**变大**，只能让分母**变小**或分子变大；把分母放大是反方向。
    - 绝对值从头到尾都要带着。
    - 不能除以可能为 $0$ 的量：把 $\dfrac{xy^2}{x^2+y^2}$ 改写成 $\dfrac{x}{x^2/y^2+1}$ 在 $y=0$ 处无意义。

#### 2.4.4 The six-step procedure (六步流程)

1. **Know $L$.** Usually given. Otherwise guess it: substitute if $f$ is continuous there; for $\tfrac00$ forms, count degrees (§2.3) or try a few paths.
2. **Form $f-L$ and simplify** into one fraction, then factor. 中文：先减 $L$ 再化简；sample 第 5(b) 题必须先算出 $f-1=\dfrac{xy^2}{x^2+y^2}$。
3. **Shift to the origin** if $(a,b)\ne(0,0)$: put $u=x-a$, $v=y-b$, so that $d=\sqrt{u^2+v^2}$.
4. **Split and bound**: write $|f-L|$ as (a factor bounded by a constant) $\times$ (a factor bounded by $C\,d^{\,k}$), using the toolbox. 中文：拆成"有界部分 × 会变小的部分"，前者用工具 2、5 压成常数，后者用工具 1、3、6 化成 $d$ 的幂。
5. **Solve $C\,\delta^{k}=\varepsilon$**, i.e. $\delta=(\varepsilon/C)^{1/k}$. If step 4 used "$d<1$", take $\delta=\min\{1,(\varepsilon/C)^{1/k}\}$.
6. **Write the proof** with the template below, then check three things: $\delta$ contains only $\varepsilon$; every inequality points the right way; the chain ends with "$<\varepsilon$".

#### 2.4.5 The written proof template (书写模板)

!!! tip "💡 Template（考试照这个骨架写）"
    **Scratch work.** $|f(x,y)-L|=\cdots\le C\,d^{\,k}$, so choose $\delta=(\varepsilon/C)^{1/k}$.

    **Proof.** Let $\varepsilon>0$ be given. Choose $\delta=\underline{\qquad}$. Suppose $(x,y)\in D$ and $0<\sqrt{(x-a)^2+(y-b)^2}<\delta$. Then

    $$|f(x,y)-L|=\cdots\le C\Big(\sqrt{(x-a)^2+(y-b)^2}\Big)^{k}<C\,\delta^{k}=\varepsilon .$$

    Therefore, by the definition of a limit, $\displaystyle\lim_{(x,y)\to(a,b)}f(x,y)=L$. $\blacksquare$

    - 中文：草稿是**倒着找 $\delta$**（从 $|f-L|$ 出发往大放），正式证明是**正着验证**（从 $0<d<\delta$ 出发推到 $<\varepsilon$）。题目写 "Format your proof as shown in class" 时按课堂格式排版，骨架不变。链条里那个严格的"$<$"来自假设 $d<\delta$。

#### 2.4.6 Worked examples by type (分类例题)

**Type A: homogeneous, numerator degree above denominator degree (齐次型，分子次数高于分母)**，在原点，直接用工具 1、2、6：

- *A1*（sample 第 5(a) 题，即 §14.2 #32）$\displaystyle\lim_{(x,y)\to(0,0)}\frac{xy}{\sqrt{x^2+y^2}}=0$：$\left|\dfrac{xy}{\sqrt{x^2+y^2}}\right|=\dfrac{|x|}{d}\,|y|\le|y|\le d$，取 $\delta=\varepsilon$。
- *A2*（Stewart 例 6，见 §2.1）$\dfrac{3x^2y}{x^2+y^2}\to0$：$\le3|y|\le3d$，取 $\delta=\varepsilon/3$。
- *A3*（§14.2 #51 改写成 $\varepsilon$-$\delta$）$\dfrac{x^3+y^3}{x^2+y^2}\to0$：$|x^3+y^3|\le|x|\,x^2+|y|\,y^2\le d\,(x^2+y^2)=d^{3}$，所以 $|f|\le d$，取 $\delta=\varepsilon$。
- *A4*（§14.2 #33）$\dfrac{xy^4}{x^4+y^4}\to0$：$|f|=|x|\cdot\dfrac{y^4}{x^4+y^4}\le|x|\le d$，取 $\delta=\varepsilon$。

**Type B: a constant plus a small part (常数加小量)**，先减 $L$：

- *B1*（sample 第 5(b) 题）$\dfrac{x^2+y^2+xy^2}{x^2+y^2}\to1$：$f-1=\dfrac{xy^2}{x^2+y^2}$，$|f-1|=|x|\,\dfrac{y^2}{x^2+y^2}\le|x|\le d$，取 $\delta=\varepsilon$。

**Type C: a bounded oscillating factor (有界振荡因子)**：

- *C1*（§14.2 #31）$xy\sin\dfrac1{x^2+y^2}\to0$：工具 5 加工具 3 给出 $|f|\le|xy|\le\tfrac12d^{2}$，这里 $k=2$，由 $\tfrac12\delta^2=\varepsilon$ 得 $\delta=\sqrt{2\varepsilon}$。

**Type D: a point other than the origin (非原点)**，先平移；有非线性项时还要先把 $\delta$ 限制在 $1$ 以内：

- *D1* $\displaystyle\lim_{(x,y)\to(1,2)}(3x+y)=5$：令 $u=x-1$，$v=y-2$，$|3x+y-5|=|3u+v|\le3|u|+|v|\le4d$，取 $\delta=\varepsilon/4$。
- *D2* $\displaystyle\lim_{(x,y)\to(1,2)}xy=2$：$xy-2=(1+u)(2+v)-2=2u+v+uv$，所以 $|xy-2|\le2d+d+d^2=3d+d^2$。若 $d<1$ 则 $d^2<d$，于是 $|xy-2|<4d$。

    *Proof.* Let $\varepsilon>0$. Choose $\delta=\min\{1,\ \varepsilon/4\}$. Suppose $0<d=\sqrt{(x-1)^2+(y-2)^2}<\delta$. Then $d<1$, so $d^2<d$ and $|xy-2|\le3d+d^2<4d<4\delta\le\varepsilon$. Hence $\displaystyle\lim_{(x,y)\to(1,2)}xy=2$. $\blacksquare$

    - 中文：$d^2$ 这一项在 $d$ 较大时会超过 $4d$（去掉 $d<1$ 后这个界确实会失效），所以先限制 $\delta\le1$，它就是引理里的 $r_0$。也可以用"加一项减一项"：$xy-2=x(y-2)+2(x-1)$，同样要先保证 $|x|<2$。

**Type E: three variables (三元)**，同一个引理，距离换成 $d=\sqrt{x^2+y^2+z^2}$：

- *E1*（§14.2 #34）$\dfrac{x^2y^2z^2}{x^2+y^2+z^2}\to0$：$\le y^2z^2\le d^{4}$，取 $\delta=\varepsilon^{1/4}$。

#### 2.4.7 When the bound will not shrink (失败信号：该改用路径法)

If the best bound you can find is a **constant** rather than a power of $d$, stop: the limit very likely does not exist, and the Two-Path Test (§2.2) is the right tool.

- $\dfrac{xy}{x^2+y^2}$: Tool 3 only gives $\le\tfrac12$. In polar form it equals $\cos\theta\sin\theta$, a function of direction alone, so the limit does not exist (Stewart 例 2).
- $\dfrac{xy^2}{x^2+y^4}$: AM-GM on the denominator, $x^2+y^4\ge2|x|y^2$, only gives $\le\tfrac12$; the path $x=y^2$ gives $\tfrac12$ while the axes give $0$, so it does not exist (Stewart 例 3; §14.2 #23 同型，书后答案为"不存在")。

**Degree count as a predictor (次数判断，配合 §2.3)**：if $f-L=P/Q$ with $P,Q$ homogeneous of degrees $p,q$ and $Q(\cos\theta,\sin\theta)\ne0$ for every $\theta$, then in polar coordinates $f-L=r^{\,p-q}g(\theta)$ with $g$ bounded (both $P(\cos\theta,\sin\theta)$ and $Q(\cos\theta,\sin\theta)$ are continuous in $\theta$ and $Q$ never vanishes, so $|g|$ attains a maximum by the Extreme Value Theorem).

- $p>q$: the limit is $L$ and $|f-L|\le M\,d^{\,p-q}$, which is exactly the lemma with $k=p-q$.
- $p=q$: $f-L=g(\theta)$ depends only on the direction, so the limit does not exist unless $g$ is constant.
- 中文：分子次数比分母高 $k$，就能放大成 $C\,d^{\,k}$；次数相等就只剩方向的函数，极限一般不存在。若分母有零方向（如 $x^2-y^2$）或不齐次（如 $x^2+y^4$），这个判断不能直接用，要回到路径法或下面的"加权次数"。

#### 2.4.8 Beyond the toolbox (更强的方法)

- **Cauchy-Schwarz for linear parts**: $|\alpha u+\beta v|\le\sqrt{\alpha^2+\beta^2}\,d$. In D1 it gives the sharp constant $\sqrt{10}$ instead of $4$. More generally, if $f$ has continuous partial derivatives near $(a,b)$ and $|\nabla f|\le M$ there, the Mean Value Theorem along the segment from $(a,b)$ to $(x,y)$ gives $|f(x,y)-f(a,b)|\le M\,d$, so $\delta=\varepsilon/M$ works for every such function at once (a **Lipschitz bound**; gradient in [§14.6](The%20Chain%20Rule%20and%20Directional%20Derivatives.md)).
- **Taylor expansion with an error bound** handles transcendental functions. With $u=x^2+y^2$: $\left|1-\cos u-\tfrac{u^2}{2}\right|\le\tfrac{u^4}{24}$ gives $\left|\dfrac{1-\cos(x^2+y^2)}{(x^2+y^2)^2}-\dfrac12\right|\le\dfrac{d^{4}}{24}$, so $\delta=(24\varepsilon)^{1/4}$. §14.2 #53 $\dfrac{e^{-x^2-y^2}-1}{x^2+y^2}\to-1$ is the same idea. 见 [Taylor's Theorem](../Differentiation/Taylor%27s%20Theorem.md)。
- **Weighted degrees** for non-homogeneous denominators: in $\dfrac{xy^2}{x^2+y^4}$ give $x$ weight $2$ and $y$ weight $1$; every term then has weight $4$ ("weighted $p=q$"), and the curves $x=my^2$ give $\dfrac{m}{m^2+1}$, different for different $m$. 中文：这样就能**算出**该走哪条路径，而不是靠猜。
- **Norm equivalence**: since $\max\{|u|,|v|\}\le d\le|u|+|v|\le\sqrt2\,d$, you may work with squares $|u|,|v|<\delta$ instead of disks; all norms on $\mathbb R^n$ give the same limits.
- **Sequential criterion**: $\lim_{(x,y)\to(a,b)}f=L$ if and only if $f(p_n)\to L$ for every sequence $p_n\to(a,b)$ with $p_n\in D$, $p_n\ne(a,b)$. The Two-Path Test is a special case of the "only if" direction. 中文：实分析课会在度量空间里推广这一整套定义，今天练的放大技巧会一直用下去。

#### 2.4.9 Self-test (自测题)

Prove with $\varepsilon$-$\delta$ and state your $\delta$:

1. $\displaystyle\lim_{(x,y)\to(0,0)}\frac{x^2y}{x^2+y^2}=0$
2. $\displaystyle\lim_{(x,y)\to(0,0)}\frac{x^4+y^4}{x^2+y^2}=0$
3. $\displaystyle\lim_{(x,y)\to(0,0)}\frac{2x^2+2y^2+x^3}{x^2+y^2}=2$
4. $\displaystyle\lim_{(x,y)\to(2,1)}(x+2y)=4$
5. $\displaystyle\lim_{(x,y)\to(1,1)}x^2y=1$
6. $\displaystyle\lim_{(x,y,z)\to(0,0,0)}\frac{xy+yz+zx}{\sqrt{x^2+y^2+z^2}}=0$
7. Explain why no $\delta$ can work for $\dfrac{x^2}{x^2+y^2}$ at the origin, whatever $L$ is.

??? example "答案（点开再看）"

    1. $|f|=|y|\,\frac{x^2}{x^2+y^2}\le|y|\le d$，$\delta=\varepsilon$。
    2. $x^4+y^4\le(x^2+y^2)^2$，所以 $|f|\le d^{2}$，$\delta=\sqrt\varepsilon$。
    3. $f-2=\frac{x^3}{x^2+y^2}$，$|f-2|=|x|\,\frac{x^2}{x^2+y^2}\le|x|\le d$，$\delta=\varepsilon$。
    4. $u=x-2$，$v=y-1$：$|u+2v|\le|u|+2|v|\le3d$，$\delta=\varepsilon/3$（Cauchy-Schwarz 给出更紧的常数 $\sqrt5$）。
    5. $x^2y-1=(1+u)^2(1+v)-1=2u+v+u^2+2uv+u^2v$，当 $d\le1$ 时 $|x^2y-1|\le3d+3d^2+d^3\le7d$，$\delta=\min\{1,\varepsilon/7\}$。
    6. $|xy+yz+zx|\le|xy|+|yz|+|zx|\le3d^{2}$，所以 $|f|\le3d$，$\delta=\varepsilon/3$（更精细的 $|xy+yz+zx|\le d^{2}$ 给出 $\delta=\varepsilon$）。
    7. 沿 $x$ 轴函数值恒为 $1$，沿 $y$ 轴恒为 $0$。任何 $L$ 都至少离其中一个值 $\ge\tfrac12$，所以对 $\varepsilon=\tfrac12$ 没有 $\delta$ 能赢，极限不存在。

## 3. Continuity (连续性)

!!! note "📌 Definition — continuity"
    A function $f$ of two variables is **continuous at $(a,b)$** if

    $$\lim_{(x,y)\to(a,b)}f(x,y)=f(a,b).$$

    $f$ is **continuous on $D$** if it is continuous at every point $(a,b)$ of $D$.

    - 中文：三个要求一次说完——极限存在、函数值有定义、二者相等。直观：曲面在该点**没有洞、没有裂缝、没有跳跃**。

**Properties (性质)**：

- Sums, differences, products, quotients (分母非零处) of continuous functions are continuous——由极限法则立得。
- **Polynomials** in $x,y$（如 $x^4+5x^3y^2-6xy^4$）are continuous on all of $\mathbb R^2$；**rational functions (有理函数)** are continuous **on their domains**。
- **Composition**：if $f$ is continuous at $(a,b)$ and $g$ (one variable) is continuous at $f(a,b)$, then $h=g\circ f$，$h(x,y)=g(f(x,y))$ is continuous at $(a,b)$。*Example*：$h(x,y)=\arctan(y/x)$ 在 $\{x\neq0\}$ 上连续。
- *Example*：$f(x,y)=\begin{cases}\dfrac{3x^2y}{x^2+y^2}, &(x,y)\neq(0,0)\\[2pt] 0, &(x,y)=(0,0)\end{cases}$ 在**整个 $\mathbb R^2$** 上连续——原点处由 §2.3 的极限计算补上定义即可；而 $\dfrac{xy}{x^2+y^2}$ 无论在原点补什么值都不连续（极限不存在）。
- 三元及以上情形的极限与连续性定义完全类似：把距离换成 $|\mathbf x-\mathbf a|=\sqrt{(x-a)^2+(y-b)^2+(z-c)^2}$。

!!! tip "💡 连续性是"直接代入"的许可证"
    求 $\displaystyle\lim_{(x,y)\to(1,2)}\frac{x^2y^3-x^3y^2+3x+2y}{1+x^2}$ 不需要任何技巧：这是有理函数且 $(1,2)$ 在定义域内（分母恒正），**代入即得** $11$。先问"函数在这一点连续吗"，能省下 §2 的全部火力——那些武器只为 $\tfrac00$ 型不定点而备。

## 常见易错点 / FAQ

!!! warning "⚠️ 易错点"

    - **两条（甚至无穷多条直线）路径极限相同 $\neq$ 极限存在**：$\dfrac{xy^2}{x^2+y^4}$ 沿所有直线都 $\to0$，沿 $x=y^2$ 却是 $\tfrac12$。路径法只能**否定**。
    - **证明存在必须一致地控制所有方向**：极坐标估计里若 $\theta$ 没被消掉/控制住，证明无效。
    - **定义域的边界要单独想清楚**：$\sqrt{x+y+1}$ 允许 $=0$（闭边界），$\ln$ 不允许（开边界）；画图时实线/虚线要区分。
    - **level curve 的 $k$ 必须在值域内**：给 $\sqrt{9-x^2-y^2}$ 画 $k=-1$ 的等值线是空集。
    - **$z=f(x,y)$ 的图像是曲面不是曲线**；等值线在 $xy$ **平面**内，截痕在曲面上——两者相差一次"投影"。
    - **分段定义函数在衔接点的连续性必须用极限验证**，不能只看表达式各自连续。
    - **$\delta$ 里不能出现 $x,y$**：$\delta$ 必须在看到点之前就选好，只能依赖 $\varepsilon$（见 §2.4.1）。
    - **先减 $L$ 再放大，非原点要用 $\sqrt{(x-a)^2+(y-b)^2}$**：不减 $L$ 或用错距离，整条不等式链都不成立（见 §2.4.4）。

!!! question "❓ 常见问题"

    - *为什么一元只查左右极限就够，二元却要查所有路径？* 一元中趋近 $a$ 的方式本质只有左右两侧；二元中去心圆盘内的点可以沿**任意曲线**逼近，路径有无穷多条，且"方向"本身还可以旋转变化（如螺线）。
    - *先代入试试可以吗？* 可以：若函数在该点**连续**（多项式、定义域内的有理函数等），直接代入就是答案；只有代入得 $\tfrac00$ 型不定式时才需要动用路径/夹逼/极坐标。
    - *怎么猜极限存不存在？* 数分子分母的**次数**：分子总次数 $>$ 分母（如 $\tfrac{3x^2y}{x^2+y^2}$，$3>2$）倾向存在且为 $0$；次数相等（$\tfrac{xy}{x^2+y^2}$）倾向不存在。这只是猜测方向，结论仍需证明。
    - *不存在时路径怎么找？* 优先试坐标轴与 $y=mx$；若都同值，再让路径"贴合"分母的结构（$x^2+y^4$ 提示 $x=y^2$，使两项同次）。
    - *$\varepsilon$-$\delta$ 证明、夹逼和极坐标是什么关系？* 三者共用同一个不等式 $|f-L|\le C\,d^{\,k}$：夹逼写成 $0\le|f-L|\le C\,d^{\,k}\to0$，$\varepsilon$-$\delta$ 写成 $\delta=(\varepsilon/C)^{1/k}$，极坐标里 $d=r$。题目指定哪种方法就写哪种（§2.4）。

## 推荐练习 (Recommended Exercises)

!!! info "✏️ Stewart *Calculus* 9e — §14.1 / §14.2"
    **基础 (Fundamentals)** — 定义域、图像与等高线的基本功

    - §14.1 **7-16**（求定义域并画出区域，必练）
    - §14.1 **23–32**（画/识别定义域与图像，建立"方程 → 曲面"直觉）
    - §14.2 **5-11 odd**（连续函数直接代入求极限）

    **综合 (Consolidation)** — 等高线图与双路径判别

    - §14.1 **53-54**（同一函数画等高线图与图像并对照）
    - §14.1 **61–70**（曲面、等高线图与函数三方配对，考前必刷）
    - §14.2 **13-18**（双路径证明极限不存在，练找路径的手感）、**19-23 odd**（先判断存在与否再求值）
    - §14.2 **25**（有理化后代入，答案 $2$）、**29**（三元极限，答案为不存在）
    - §14.2 **31-34**（夹逼求极限，再各写一遍 $\varepsilon$-$\delta$ 证明；§2.4 的例 A4、C1、E1 给出了 $\delta$）
    - Stewart §14.2 **例 6**（p.994-995）：解法 1（$\varepsilon$-$\delta$）与解法 2（夹逼）对照重做
    - §14.2 **41–47 odd**（确定连续的点集）

    **挑战 (Challenge)**

    - §14.2 **49**（分段函数在原点的连续性判定）
    - §14.2 **51-53**（用极坐标求极限；#51 再按 §2.4 写一遍 $\varepsilon$-$\delta$ 证明）

**关联**：[§14.3–14.4 偏导数与切平面](Partial%20Derivatives%20and%20Tangent%20Planes.md)（连续与可微的分水岭在此展开）· [§14.5–14.6 链式法则与方向导数](The%20Chain%20Rule%20and%20Directional%20Derivatives.md)（梯度 $\perp$ 等值线）· [§14.7–14.8 极值与拉格朗日乘数](Maxima%2C%20Minima%2C%20and%20Lagrange%20Multipliers.md)（EVT 需要连续性）· 曲面识别见 [§12.6 Quadric Surfaces](../Vectors%20and%20Vector%20Functions/Lines%2C%20Planes%2C%20and%20Quadric%20Surfaces.md)。
