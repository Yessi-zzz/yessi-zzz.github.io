---
date: 2026-09-09
tags:
  - math
  - calculus
---

!!! abstract "🧊 Triple Integrals · Stewart §15.6–15.8"
    The **triple integral** $\iiint_E f(x,y,z)\,dV$ extends the Riemann-sum construction to solid regions: define it over a **box**, extend to general solids by **projecting** $E$ onto a coordinate plane (Type 1/2/3), and compute by a three-fold Fubini. Two change-of-variables workhorses follow: **cylindrical coordinates** with $dV=r\,dz\,dr\,d\theta$ (symmetry about an axis) and **spherical coordinates** with $dV=\rho^2\sin\phi\,d\rho\,d\theta\,d\phi$ (spheres and cones).

    - 中文：三重积分 $=$ 二重积分再升一维：**投影定限**（Type 1/2/3 对应投到三张坐标平面）→ 三层累次积分；轴对称用**柱坐标**（$dV$ 带 $r$），球与锥用**球坐标**（$dV$ 带 $\rho^2\sin\phi$）。
    - 中文：课程进度表里写的「15.5 Triple Integrals」按 Stewart 9e 的真实编号即本篇 **§15.6**（9e 的 §15.5 是 Surface Area）；本组笔记一律用 Stewart 原书编号。

## 1. Triple Integrals (§15.6)

### 1.1 Definition over a box

Divide the box $B=[a,b]\times[c,d]\times[r,s]$ into sub-boxes $B_{ijk}$ of volume $\Delta V=\Delta x\,\Delta y\,\Delta z$ and pick sample points $(x_{ijk}^*,y_{ijk}^*,z_{ijk}^*)$.

!!! note "📌 Definition — triple integral over a box"
    $$\iiint_B f(x,y,z)\,dV=\lim_{l,m,n\to\infty}\sum_{i=1}^{l}\sum_{j=1}^{m}\sum_{k=1}^{n}f(x_{ijk}^*,y_{ijk}^*,z_{ijk}^*)\,\Delta V$$

    if the limit exists (guaranteed for $f$ continuous).

    - 中文：三重黎曼和的极限。$f\equiv1$ 时每项就是小盒体积，故 $\iiint_E 1\,dV=V(E)$。

#### Fubini's Theorem for Triple Integrals

If $f$ is continuous on $B=[a,b]\times[c,d]\times[r,s]$, then

$$\iiint_B f\,dV=\int_r^s\!\!\int_c^d\!\!\int_a^b f(x,y,z)\,dx\,dy\,dz,$$

and likewise in any of the **six** orders of integration — 矩形盒上六种次序结果相同。证明略，详见 Stewart §15.6。

### 1.2 General regions: Type 1 / 2 / 3

The pattern: sandwich **one** variable between two surfaces, and let the other two range over the **projection (投影)** $D$ of $E$ onto the corresponding coordinate plane.

!!! note "📌 Definition — the three types"

    - **Type 1** (project onto the ***$xy$-plane***): $E=\{(x,y,z)\mid(x,y)\in D,\ u_1(x,y)\le z\le u_2(x,y)\}$, and

    $$\iiint_E f\,dV=\iint_D\left[\int_{u_1(x,y)}^{u_2(x,y)}f(x,y,z)\,dz\right]dA.$$

    - **Type 2** (project onto the ***$yz$-plane***): $x$ between $u_1(y,z)$ and $u_2(y,z)$, outer $\iint_D(\cdots)\,dA$ over $D\subset yz$-plane.
    - **Type 3** (project onto the ***$xz$-plane***): $y$ between $u_1(x,z)$ and $u_2(x,z)$.
    - 中文：**投到哪张平面，就先积"缺席"的那个变量**：投 $xy$ 面 → 先积 $z$（竖直测试线段从下表面 $u_1$ 进、上表面 $u_2$ 出）。剩下的 $\iint_D$ 再按 Type I/II 定限，于是三重积分**两步降维**：$3\to2\to1$。

!!! tip "💡 读限流程（先画图，再投影）"

    1. 画出立体 $E$ 的边界曲面，认清"上盖"与"下底"。
    2. 选投影平面：哪个方向的测试线段**一进一出不换面**，就先积那个变量。
    3. 求投影 $D$：常由两曲面的**交线**消去被积掉的变量得到（如 $z=u_1$ 与 $z=u_2$ 联立）。
    4. 内层限含两个外层变量、中层限含最外层变量、**最外层是纯常数**。

!!! example "✏️ Worked example — tetrahedron（Stewart §15.6 例 2 型）"
    Evaluate $\iiint_E z\,dV$, where $E$ is the tetrahedron bounded by the planes $x=0,\ y=0,\ z=0,\ x+y+z=1$.

    - Type 1：竖直线段从 $z=0$ 进、$z=1-x-y$ 出；投影 $D$（令 $z=0$）是三角形 $0\le x\le1,\ 0\le y\le1-x$。

    $$\iiint_E z\,dV=\int_0^1\!\!\int_0^{1-x}\!\!\int_0^{1-x-y} z\,dz\,dy\,dx=\int_0^1\!\!\int_0^{1-x}\frac{(1-x-y)^2}{2}\,dy\,dx=\int_0^1\frac{(1-x)^3}{6}\,dx=\frac{1}{24}.$$

    - 中文：三重积分的**每一层都是前面学过的东西**：内层是普通定积分，剩下的两层就是 §15.2 的二重积分定限。图要画两张：立体 $E$ 一张、投影 $D$ 一张。

### 1.3 Applications

- **Volume**: $V(E)=\iiint_E 1\,dV$.
- **Mass** with density $\rho(x,y,z)$: $m=\iiint_E\rho\,dV$.
- **Moments about the coordinate planes (对坐标平面的矩)**: $M_{yz}=\iiint_E x\rho\,dV$, $M_{xz}=\iiint_E y\rho\,dV$, $M_{xy}=\iiint_E z\rho\,dV$；**center of mass**

    $$(\bar x,\bar y,\bar z)=\left(\frac{M_{yz}}{m},\ \frac{M_{xz}}{m},\ \frac{M_{xy}}{m}\right).$$

- 中文：三维里矩是**对平面**取的（力臂 $=$ 到平面的距离），下标写"哪张平面"，被积函数乘"剩下那个坐标"——与二维的交叉配对一脉相承（见 [§15.4](Applications%20of%20Double%20Integrals%20and%20Surface%20Area.md)）。
- **Moments of inertia about the axes (对轴的转动惯量)**: $I_x=\iiint_E(y^2+z^2)\rho\,dV$, $I_y=\iiint_E(x^2+z^2)\rho\,dV$, $I_z=\iiint_E(x^2+y^2)\rho\,dV$——被积函数是**到该轴距离的平方**（三维里到一根轴的距离由另两个坐标给出）。

!!! example "✏️ Volume as a triple integral"
    The tetrahedron above（$x,y,z\ge0,\ x+y+z\le1$）:

    $$V=\iiint_E 1\,dV=\int_0^1\!\!\int_0^{1-x}\!\!\int_0^{1-x-y}dz\,dy\,dx=\int_0^1\!\!\int_0^{1-x}(1-x-y)\,dy\,dx=\int_0^1\frac{(1-x)^2}{2}\,dx=\frac16.$$

    - 中文：与几何公式 $\frac13\times$ 底面积 $\times$ 高 $=\frac16$ 吻合 ✓。内层 $\int dz$ 积完得到"高度函数"，正好退化回 §15.2 的体积二重积分——***三重积分与二重积分算体积殊途同归***。

## 2. Cylindrical Coordinates (§15.7)

!!! note "📌 Definition — cylindrical coordinates $(r,\theta,z)$"
    Polar coordinates in the $xy$-plane plus the ordinary $z$:

    $$x=r\cos\theta,\qquad y=r\sin\theta,\qquad z=z\qquad\bigl(r^2=x^2+y^2,\ \tan\theta=y/x\bigr)$$

    - 中文：**柱坐标 $=$ 极坐标 $+z$**（见 [§10.3](../Parametric%20and%20Polar/Polar%20Coordinates.md)）。$r=c$ 是圆柱面，$\theta=c$ 是竖直半平面，$z=c$ 是水平面。

The volume element comes from a polar base times a height: $\Delta V\approx(r\,\Delta r\,\Delta\theta)\,\Delta z$, so

!!! tip "🔑 Triple integral in cylindrical coordinates"
    $$\iiint_E f\,dV=\int_\alpha^\beta\!\!\int_{h_1(\theta)}^{h_2(\theta)}\!\!\int_{u_1(r\cos\theta,\,r\sin\theta)}^{u_2(r\cos\theta,\,r\sin\theta)} f(r\cos\theta,\,r\sin\theta,\,z)\;r\,dz\,dr\,d\theta$$

    - 中文：$dV=r\,dz\,dr\,d\theta$——仍是那个极坐标 Jacobian $r$。**适用信号**：立体关于 ***$z$ 轴对称***（圆柱、圆锥、抛物面旋转体），或被积函数含 $x^2+y^2$。

!!! example "✏️ Worked setup — paraboloid and plane"
    Volume of the solid bounded below by the paraboloid $z=x^2+y^2$ and above by the plane $z=4$.

    - 投影：联立 $z=r^2$ 与 $z=4$ 得交线 $r=2$，故 $D:\ 0\le r\le2,\ 0\le\theta\le2\pi$；竖直线段从 $z=r^2$ 进、$z=4$ 出。

    $$V=\int_0^{2\pi}\!\!\int_0^2\!\!\int_{r^2}^{4} r\,dz\,dr\,d\theta=\int_0^{2\pi}\!\!\int_0^2(4-r^2)\,r\,dr\,d\theta=2\pi\left[2r^2-\tfrac{r^4}{4}\right]_0^2=8\pi.$$

    - 中文：注意 $z$ 的上下限来自**曲面**（含 $r$），$r$ 的限来自**投影边界**，$\theta$ 的限是常数——层层向外"降维"。

!!! example "✏️ Recognizing "hidden cylindrical" bounds（Stewart §15.7 例 4 型）"
    $$\int_{-2}^{2}\!\!\int_{-\sqrt{4-x^2}}^{\sqrt{4-x^2}}\!\!\int_{\sqrt{x^2+y^2}}^{2}\bigl(x^2+y^2\bigr)\,dz\,dy\,dx$$

    直角坐标下几乎积不动。**由限还原图形**：投影是圆盘 $x^2+y^2\le4$，$z$ 从锥面 $z=\sqrt{x^2+y^2}$ 到平面 $z=2$——冰淇淋锥外形。换柱坐标：

    $$=\int_0^{2\pi}\!\!\int_0^2\!\!\int_r^2 r^2\cdot r\,dz\,dr\,d\theta=2\pi\int_0^2 r^3(2-r)\,dr=2\pi\left[\tfrac{r^4}{2}-\tfrac{r^5}{5}\right]_0^2=\frac{16\pi}{5}.$$

    - 中文：限里出现 ***$\sqrt{4-x^2}$ 与 $\sqrt{x^2+y^2}$*** 就是"换柱坐标"的招牌信号，与二重积分"见圆换极"同一条本能。

## 3. Spherical Coordinates (§15.8)

!!! note "📌 Definition — spherical coordinates $(\rho,\theta,\phi)$"
    For a point $P$: ***$\rho=|OP|\ge0$*** is the distance to the origin; ***$\theta$*** is the same polar angle as in cylindrical coordinates; ***$\phi$*** is the angle from the **positive $z$-axis** down to $OP$, with

    $$\rho\ge0,\qquad 0\le\phi\le\pi.$$

    Conversions（由 $z=\rho\cos\phi$ 与平面半径 $r=\rho\sin\phi$ 推出）:

    $$x=\rho\sin\phi\cos\theta,\qquad y=\rho\sin\phi\sin\theta,\qquad z=\rho\cos\phi,\qquad \rho^2=x^2+y^2+z^2.$$

    - 中文：$\phi$ 是**从正 $z$ 轴量下来的"纬角"**：$\phi=0$ 正上方、$\phi=\pi/2$ 赤道面、$\phi=\pi$ 正下方，故只需 $[0,\pi]$。$\rho=c$ 是球面，$\phi=c$ 是以 $z$ 轴为轴的**锥面**，$\theta=c$ 是半平面。

### 3.1 The volume element (spherical wedge)

A small **spherical wedge (球楔)** with increments $\Delta\rho,\Delta\theta,\Delta\phi$ is approximately a rectangular box with three edge lengths:

- 径向边长 $\Delta\rho$;
- 沿 $\phi$ 方向是半径 $\rho$ 的圆弧，长 ***$\rho\,\Delta\phi$***;
- 沿 $\theta$ 方向是半径 $r=\rho\sin\phi$（到 $z$ 轴的距离）的圆弧，长 ***$\rho\sin\phi\,\Delta\theta$***。

$$\Delta V\approx(\Delta\rho)(\rho\,\Delta\phi)(\rho\sin\phi\,\Delta\theta)=\rho^2\sin\phi\;\Delta\rho\,\Delta\theta\,\Delta\phi.$$

!!! tip "🔑 Triple integral in spherical coordinates"
    For $E:\ a\le\rho\le b,\ \alpha\le\theta\le\beta,\ c\le\phi\le d$,

    $$\iiint_E f\,dV=\int_c^d\!\!\int_\alpha^\beta\!\!\int_a^b f(\rho\sin\phi\cos\theta,\ \rho\sin\phi\sin\theta,\ \rho\cos\phi)\;\rho^2\sin\phi\;d\rho\,d\theta\,d\phi$$

    extended to $\rho$-bounds depending on $\theta,\phi$ as usual. **When to use**: regions bounded by **spheres and cones** centered on the $z$-axis, or integrands built from ***$x^2+y^2+z^2$***.

    - 中文：$dV=\rho^2\sin\phi\,d\rho\,d\theta\,d\phi$——**两个因子都不能丢**：$\rho^2$ 来自两条弧各带一个 $\rho$，$\sin\phi$ 来自 $\theta$ 方向的转轴半径。

### 3.2 The classic example

!!! example "✏️ $\displaystyle\iiint_B e^{(x^2+y^2+z^2)^{3/2}}\,dV$, $B$ the unit ball $x^2+y^2+z^2\le1$"
    直角坐标下限是 $\pm\sqrt{1-x^2-y^2}$ 且被积函数无初等原函数——**只有球坐标可行**：$(x^2+y^2+z^2)^{3/2}=\rho^3$，

    $$\iiint_B e^{\rho^3}\,dV=\int_0^{\pi}\!\!\int_0^{2\pi}\!\!\int_0^1 e^{\rho^3}\rho^2\sin\phi\;d\rho\,d\theta\,d\phi=\left(\int_0^\pi\sin\phi\,d\phi\right)\!\left(\int_0^{2\pi}d\theta\right)\!\left(\int_0^1\rho^2e^{\rho^3}d\rho\right)=2\cdot2\pi\cdot\frac{e-1}{3}=\frac{4\pi}{3}(e-1).$$

    - 中文：$\rho^2\sin\phi$ 恰好使 $\rho^2e^{\rho^3}$ 可积（凑微分 $d(\rho^3)=3\rho^2d\rho$）；且因为限全为常数、被积函数可分离，**拆成三个单积分之积**（矩形盒版本的乘积拆分）。
    - 再一例（Stewart 例 4）：锥面 $z=\sqrt{x^2+y^2}$ 之上、球面 $x^2+y^2+z^2=z$ 之下的体积——球坐标下锥面是 $\phi=\pi/4$、球面是 $\rho=\cos\phi$，$V=\int_0^{2\pi}\!\int_0^{\pi/4}\!\int_0^{\cos\phi}\rho^2\sin\phi\,d\rho\,d\phi\,d\theta=\dfrac{\pi}{8}$：***锥定 $\phi$ 限、球定 $\rho$ 限***。

## 4. Choosing a Coordinate System (三套坐标系速查)

| 坐标系 | Volume element $dV$ | 天然曲面（$=c$） | 适用信号 |
|---|---|---|---|
| **Rectangular** $(x,y,z)$ | $dz\,dy\,dx$ | 三族平面 | 平面/盒状边界；无对称性 |
| **Cylindrical** $(r,\theta,z)$ | ***$r$***$\,dz\,dr\,d\theta$ | 圆柱面、半平面、水平面 | 绕 ***$z$ 轴***对称（圆柱、锥、抛物面）；含 $x^2+y^2$ |
| **Spherical** $(\rho,\theta,\phi)$ | ***$\rho^2\sin\phi$***$\,d\rho\,d\theta\,d\phi$ | 球面、半平面、锥面 | 以**原点为中心**（球、锥$+$球）；含 $x^2+y^2+z^2$ |

- 中文：判断口诀——**看边界曲面在哪套坐标下都变成"坐标 $=$ 常数"**。抛物面 $z=x^2+y^2$ 在柱坐标是干净的 $z=r^2$、在球坐标是难看的 $\rho=\cos\phi/\sin^2\phi$，故选柱；球面配锥面则球坐标双双变常数，必选球。

## 常见易错点 / FAQ

!!! warning "⚠️ 易错点"

    - **$\phi$ 的范围是 $[0,\pi]$ 不是 $[0,2\pi]$**：$\phi$ 从**正 $z$ 轴**量起，转到负 $z$ 轴即扫完整个空间；写 $2\pi$ 会把区域算两遍（且 $\sin\phi$ 在 $(\pi,2\pi)$ 为负，符号也错）。
    - **球坐标 $dV$ 因子写错**：是 $\rho^2\sin\phi$——不是 $\rho^2$、$\rho\sin\phi$，更不是 $\sin\phi$；柱坐标则是 $r$。忘 Jacobian 是本章头号扣分点。
    - **积分次序与限不匹配**：写了 $d\rho\,d\theta\,d\phi$ 就必须**由内向外**依次给 $\rho,\theta,\phi$ 的限；换次序时限要跟着换位置，最外层仍须纯常数。
    - **柱坐标/球坐标选择错误**：抛物面 $z=r^2$、圆柱 $r=c$ → **柱坐标**（球坐标下抛物面很丑）；球面 $\rho=c$、锥面 $\phi=c$ → **球坐标**。判据：对称轴 vs 对称中心。
    - **锥面误当 $\phi=\pi/2$**：$z=\sqrt{x^2+y^2}$ 是 $\phi=\pi/4$（代换算一次：$\rho\cos\phi=\rho\sin\phi$）；$\phi=\pi/2$ 是 $xy$ 平面。
    - **投影求错**：Type 1 的投影 $D$ 来自上下两曲面的**交线**，不是随手把方程里的 $z$ 扔掉。

!!! question "❓ 常见问题"

    - *六种次序怎么选？* 找"一进一出"的方向：哪个变量被两张**单值曲面**夹住就先积它；再看剩下的投影哪个方向定限不用拆块。被积函数也有话语权（如含 $e^{z^2}$ 则 $z$ 必须放外层或换序）。
    - *柱坐标里 $z$ 的限能含 $r,\theta$ 吗？* 能且常见（如例中 $r^2\le z\le4$）；规则同二重积分：**内层限可含外层变量，反之不行**。
    - *球坐标的 $\theta$ 与柱坐标的 $\theta$ 一样吗？* 一样，都是 $xy$ 平面内的极角；两套坐标由 $r=\rho\sin\phi,\ z=\rho\cos\phi$ 互换。
    - *怎么检查 $dV$ 记没记对？* 用它算已知体积：$\int_0^\pi\!\int_0^{2\pi}\!\int_0^a\rho^2\sin\phi\,d\rho\,d\theta\,d\phi=\frac{4}{3}\pi a^3$ ✓。考场上 10 秒自检。
    - *为什么物理书里 $\theta,\phi$ 是反的？* 物理/工程惯例常记极角为 $\theta$、方位角为 $\phi$（与 Stewart **恰好互换**）。本课程一律按 Stewart：***$\theta$ 在 $xy$ 平面转，$\phi$ 从 $z$ 轴往下量***；查别的资料先核对符号约定。
    - *$\rho$ 的限可以依赖 $\phi$ 吗？* 可以且常见：偏心球面 $x^2+y^2+z^2=z$ 即 $\rho=\cos\phi$，此时 $\rho\in[0,\cos\phi]$，$d\rho$ 必须放在 $d\phi$ **内层**——次序与限位置要一致。

## 推荐练习 (Recommended Exercises)

!!! info "✏️ Stewart *Calculus* 9e — §15.6 / §15.7 / §15.8（课程指定题目；课程表中的"15.5"即 §15.6）"
    **基础 (Fundamentals)** — 定义、坐标转换、基本累次积分

    - §15.6 **3–17 odd**（三层累次积分与盒/简单区域上的三重积分，练"由内向外"）
    - §15.7 **1–13 odd**（柱坐标点/曲面互转与基本计算——先认得 $r=c,\ \theta=c$ 是什么面）
    - §15.8 **1–13 odd**（球坐标互转与识别 $\rho=c,\ \phi=c$ 曲面）

    **综合 (Consolidation)** — 投影定限与两大坐标系

    - §15.6 **19–25 odd, 31**（一般区域定限与体积：先画图、再投影）
    - §15.7 **17–25 odd, 29（只做 mass）**（柱坐标求体积/质量：抛物面、圆柱类区域）
    - §15.8 **15–29 odd**（球坐标计算：球、锥、球壳——每题自检 $\rho^2\sin\phi$）

    **挑战 (Challenge)**

    - §15.6 **43（只做 mass）**（三维质量综合）
    - §15.7 **31**（柱坐标综合应用）
    - §15.8 **43–45**（球坐标难题：需要同时选对次序与限）

**关联**：[Double Integrals](Double%20Integrals.md)（§15.1–15.3，定限思想与极坐标 Jacobian 的来源）· [Applications of Double Integrals and Surface Area](Applications%20of%20Double%20Integrals%20and%20Surface%20Area.md)（§15.4–15.5，质量/质心的二维原型）· [Polar Coordinates](../Parametric%20and%20Polar/Polar%20Coordinates.md)（§10.3，柱/球坐标共用的极角 $\theta$）。
