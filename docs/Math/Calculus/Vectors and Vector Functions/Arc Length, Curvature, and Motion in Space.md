---
date: 2026-08-08
tags:
  - math
  - calculus
---

!!! abstract "🌀 Arc Length, Curvature, and Motion in Space · Stewart §13.3–13.4"
    §13.3 studies the **intrinsic geometry** of a space curve — quantities that depend only on the curve itself, **not** on how it is parametrized: **arc length**, **curvature** $\kappa$, and the moving **TNB frame**. §13.4 then reads the same derivatives as **physics**: $\mathbf r'$ is velocity, $\mathbf r''$ is acceleration, and the acceleration splits into a tangential part (change of speed) and a normal part (turning).

    - 中文：§13.3 研究曲线的**内蕴几何**——弧长、曲率、活动标架，这些量***只取决于曲线本身，与参数化方式无关***；§13.4 把同样的导数解释为物理量：速度、加速度，并把加速度分解为"变快慢"与"转弯"两部分。
    - **一句话贯穿**：把曲线看成一条**路**，参数化看成**你怎么走这条路**——路的长度和弯曲程度不因走法而变，但你的速度和加速度会。
    - 补充（2026-09-23）：§3.1 挠率（定义 13、公式 14、定理 15、螺旋线例 10）、§4.3 教材例 7、§4.4 开普勒定律（第一定律完整推导、第二定律证明、第三定律陈述）。

## 1. Arc Length (弧长)

!!! note "📌 Definition"
    If a curve $\mathbf r(t)=\langle f(t),g(t),h(t)\rangle$, $a\le t\le b$, has continuous $f',g',h'$ and is **traversed exactly once**, its length is

    $$L=\int_a^b\sqrt{[f'(t)]^2+[g'(t)]^2+[h'(t)]^2}\;dt=\int_a^b\sqrt{\Bigl(\frac{dx}{dt}\Bigr)^{2}+\Bigl(\frac{dy}{dt}\Bigr)^{2}+\Bigl(\frac{dz}{dt}\Bigr)^{2}}\;dt$$

    which compresses to the memorable form

    $$\boxed{\,L=\int_a^b|\mathbf r'(t)|\,dt\,}$$

    - 中文：与平面参数曲线（[§10.2](../Parametric%20and%20Polar/Calculus%20with%20Parametric%20Curves.md)）完全同构，只是多了一个 $z$ 分量。由于 $|\mathbf r'(t)|$ 就是**速率**，该式说的是 ***distance $=$ 对速率积分***。

!!! tip "🔑 Arc length is independent of parametrization"
    The same curve can be written with different parameters — e.g. the twisted cubic $\mathbf r_1(t)=\langle t,t^2,t^3\rangle,\ 1\le t\le2$ and $\mathbf r_2(u)=\langle e^u,e^{2u},e^{3u}\rangle,\ 0\le u\le\ln2$ (via $t=e^u$) — yet Formula $L=\int|\mathbf r'|$ gives the **same answer**.

    - 中文：***弧长是曲线的几何属性，与所用参数化无关。*** 这是本章"内蕴"思想的第一个体现。

### 1.1 The arc length function (弧长函数)

!!! note "📌 Definition"
    $$s(t)=\int_a^t|\mathbf r'(u)|\,du$$

    is the length of the part of $C$ between $\mathbf r(a)$ and $\mathbf r(t)$. Differentiating by the **FTC Part 1**:

    $$\frac{ds}{dt}=|\mathbf r'(t)|$$

### 1.2 Reparametrization by arc length (以弧长为参数)

Solve $s=s(t)$ for $t=t(s)$ and substitute: $\mathbf r=\mathbf r(t(s))$. Then $\mathbf r(t(3))$ is the point **3 units of length along the curve** from the start.

- **Why bother**：弧长是曲线**自身**的属性，不依赖坐标系或参数选取，所以用它当参数最"自然"——曲率的定义正需要这种不依赖性。

!!! example "🧪 Reparametrize the helix"
    $\mathbf r(t)=\cos t\,\mathbf i+\sin t\,\mathbf j+t\,\mathbf k$，起点 $(1,0,0)$ 对应 $t=0$。<br>
    由 $|\mathbf r'(t)|=\sqrt{\sin^2t+\cos^2t+1}=\sqrt2$ 得 $s=\int_0^t\sqrt2\,du=\sqrt2\,t$，故 $t=s/\sqrt2$：

    $$\mathbf r(t(s))=\cos\Bigl(\frac{s}{\sqrt2}\Bigr)\mathbf i+\sin\Bigl(\frac{s}{\sqrt2}\Bigr)\mathbf j+\frac{s}{\sqrt2}\,\mathbf k$$

## 2. Curvature (曲率)

!!! note "📌 Definition — smooth curve"
    A parametrization $\mathbf r(t)$ is **smooth (光滑)** on $I$ if $\mathbf r'$ is continuous and $\mathbf r'(t)\neq\mathbf 0$ on $I$.

    - 中文：光滑曲线**没有尖点或角**；切向量转动时是连续地转。

The unit tangent $\mathbf T(t)=\mathbf r'(t)/|\mathbf r'(t)|$ indicates the **direction** of the curve. It changes direction slowly where the curve is nearly straight and rapidly where the curve bends sharply — this observation *is* the definition of curvature.

!!! note "📌 Definition — curvature"
    $$\kappa=\Bigl|\frac{d\mathbf T}{ds}\Bigr|$$

    the magnitude of the rate of change of the unit tangent **with respect to arc length**.

    - 中文：**曲率**衡量曲线"转向的快慢"。***必须对弧长求导***，这样定义才与参数化无关。因为 $|\mathbf T|\equiv1$，只有**方向**的变化才贡献到 $d\mathbf T/ds$，长度变化不贡献。

### 2.1 Computable formulas

Since computing with $s$ is awkward, use the Chain Rule $\dfrac{d\mathbf T}{dt}=\dfrac{d\mathbf T}{ds}\dfrac{ds}{dt}$ together with $\dfrac{ds}{dt}=|\mathbf r'(t)|$:

$$\kappa(t)=\frac{|\mathbf T'(t)|}{|\mathbf r'(t)|}$$

#### Theorem — the cross-product formula

$$\boxed{\;\kappa(t)=\frac{|\mathbf r'(t)\times\mathbf r''(t)|}{|\mathbf r'(t)|^{3}}\;}$$

**Proof.** From $\mathbf T=\mathbf r'/|\mathbf r'|$ and $|\mathbf r'|=ds/dt$ we get $\mathbf r'=|\mathbf r'|\,\mathbf T=\dfrac{ds}{dt}\mathbf T$. Differentiating with the product rule,

$$\mathbf r''=\frac{d^2s}{dt^2}\,\mathbf T+\frac{ds}{dt}\,\mathbf T'.$$

Taking the cross product with $\mathbf r'=\dfrac{ds}{dt}\mathbf T$ and using $\mathbf T\times\mathbf T=\mathbf 0$:

$$\mathbf r'\times\mathbf r''=\frac{ds}{dt}\frac{d^2s}{dt^2}(\mathbf T\times\mathbf T)+\Bigl(\frac{ds}{dt}\Bigr)^{2}(\mathbf T\times\mathbf T')=\Bigl(\frac{ds}{dt}\Bigr)^{2}(\mathbf T\times\mathbf T').$$

Now $|\mathbf T(t)|=1$ for all $t$, so by the constant-length theorem ([§13.2](Vector%20Functions%20and%20Their%20Calculus.md)) $\mathbf T\perp\mathbf T'$, whence $|\mathbf T\times\mathbf T'|=|\mathbf T||\mathbf T'|=|\mathbf T'|$. Therefore

$$|\mathbf r'\times\mathbf r''|=\Bigl(\frac{ds}{dt}\Bigr)^{2}|\mathbf T'|=|\mathbf r'|^{2}\,|\mathbf T'| \quad\Longrightarrow\quad |\mathbf T'|=\frac{|\mathbf r'\times\mathbf r''|}{|\mathbf r'|^{2}}.$$

Substituting into $\kappa=|\mathbf T'|/|\mathbf r'|$ gives $\kappa=\dfrac{|\mathbf r'\times\mathbf r''|}{|\mathbf r'|^{3}}$. $\blacksquare$

#### Corollary — curvature of a plane curve $y=f(x)$

$$\kappa(x)=\frac{|f''(x)|}{\bigl[1+(f'(x))^{2}\bigr]^{3/2}}$$

（取 $\mathbf r(x)=\langle x,f(x),0\rangle$ 代入上式即得。）

### 2.2 Two benchmark results

!!! success "✅ 必记结论"

    - **Straight line**：$\mathbf T$ 恒定 $\Rightarrow\ \kappa=0$。
    - **Circle of radius $a$**：$\kappa=\dfrac1a$（**半径越大越平直**，与直觉一致）。

**Proof for the circle.** Take $\mathbf r(t)=a\cos t\,\mathbf i+a\sin t\,\mathbf j$. Then $\mathbf r'(t)=-a\sin t\,\mathbf i+a\cos t\,\mathbf j$ and $|\mathbf r'(t)|=a$, so

$$\mathbf T(t)=-\sin t\,\mathbf i+\cos t\,\mathbf j,\qquad \mathbf T'(t)=-\cos t\,\mathbf i-\sin t\,\mathbf j,\qquad|\mathbf T'(t)|=1.$$

Hence $\kappa=\dfrac{|\mathbf T'(t)|}{|\mathbf r'(t)|}=\dfrac1a$. $\blacksquare$

## 3. The TNB Frame (活动标架)

!!! note "📌 Definition — unit normal and binormal"
    At a point where $\kappa\neq0$:

    $$\mathbf N(t)=\frac{\mathbf T'(t)}{|\mathbf T'(t)|}\qquad\text{(principal unit normal 主单位法向量)}$$

    $$\mathbf B(t)=\mathbf T(t)\times\mathbf N(t)\qquad\text{(binormal 副法向量)}$$

    - $\mathbf N$ is a **unit vector orthogonal to $\mathbf T$** (since $|\mathbf T|\equiv1\Rightarrow\mathbf T'\perp\mathbf T$), pointing in the direction ***the curve is turning***.
    - $\mathbf B$ is a unit vector **perpendicular to both** $\mathbf T$ and $\mathbf N$.
    - 中文：$\{\mathbf T,\mathbf N,\mathbf B\}$ 构成一个**随曲线移动的right-handed正交标架**——每一点都自带一套"局部坐标系"。$\mathbf T$ 指前进方向，$\mathbf N$ 指转弯方向，$\mathbf B$ 垂直于两者。

### Two associated planes

| Plane | Spanned by | Normal vector | 中文 |
|---|---|---|---|
| **Normal plane** | $\mathbf N,\mathbf B$ | $\mathbf T$ | **法平面**：与切线垂直 |
| **Osculating plane** | $\mathbf T,\mathbf N$ | $\mathbf B$ | **密切平面**：最"贴合"曲线的平面 |

- 写方程时用 [§12.5](Lines%2C%20Planes%2C%20and%20Quadric%20Surfaces.md) 的点法式：以曲线上该点为 $P_0$，以上表的法向量为 $\mathbf n$。
- **Osculating circle (密切圆 / curvature circle)**：位于密切平面内、与曲线相切、半径 $\rho=1/\kappa$（称**曲率半径**）、圆心在 $\mathbf N$ 方向上——它是曲线在该点的**最佳圆近似**。

### 3.1 Torsion (挠率)

Curvature $\kappa=|d\mathbf T/ds|$ measures how fast the **normal plane** turns as $P$ moves along $C$ (because $\mathbf T$ is the normal of that plane). A space curve can also lift or twist out of its **osculating plane**; since $\mathbf B$ is normal to that plane, $d\mathbf B/ds$ records how the osculating plane changes.

- 中文：曲率描述曲线在密切平面内"弯"得多快，挠率描述曲线"扭"出密切平面有多快。

#### Lemma: $d\mathbf B/ds$ is parallel to $\mathbf N$

**Proof.** $|\mathbf B|\equiv1$, so by the constant-length theorem ([§13.2](Vector%20Functions%20and%20Their%20Calculus.md)) $\dfrac{d\mathbf B}{ds}\perp\mathbf B$. Also $\mathbf B=\mathbf T\times\mathbf N$ and $\dfrac{d\mathbf T}{ds}=\kappa\mathbf N$ (by the definitions of $\kappa$ and $\mathbf N$), so

$$\frac{d\mathbf B}{ds}=\frac{d\mathbf T}{ds}\times\mathbf N+\mathbf T\times\frac{d\mathbf N}{ds}=\kappa\,\mathbf N\times\mathbf N+\mathbf T\times\frac{d\mathbf N}{ds}=\mathbf T\times\frac{d\mathbf N}{ds},$$

which is orthogonal to $\mathbf T$. A vector orthogonal to both $\mathbf T$ and $\mathbf B$ in the orthonormal frame $\{\mathbf T,\mathbf N,\mathbf B\}$ must be a multiple of $\mathbf N$. $\blacksquare$

Hence there is a scalar $\tau$ with

$$\frac{d\mathbf B}{ds}=-\tau\,\mathbf N,$$

where the minus sign is the customary convention.

!!! note "📌 Definition · torsion (Stewart Definition 13)"
    The **torsion (挠率)** of a curve is

    $$\tau=-\frac{d\mathbf B}{ds}\cdot\mathbf N.$$

    - 中文：把 $d\mathbf B/ds=-\tau\mathbf N$ 两边与 $\mathbf N$ 作点积并用 $\mathbf N\cdot\mathbf N=1$ 即得。$\tau>0$ 时曲线向 $\mathbf B$ 的方向扭出密切平面，$\tau<0$ 时向反方向扭。

**Computing with the parameter $t$ (Stewart Formula 14).** By the Chain Rule $\dfrac{d\mathbf B}{ds}=\dfrac{d\mathbf B/dt}{ds/dt}=\dfrac{\mathbf B'(t)}{|\mathbf r'(t)|}$, so

$$\tau(t)=-\frac{\mathbf B'(t)\cdot\mathbf N(t)}{|\mathbf r'(t)|}.$$

#### Theorem 15: torsion from $\mathbf r$ alone

$$\tau(t)=\frac{[\mathbf r'(t)\times\mathbf r''(t)]\cdot\mathbf r'''(t)}{|\mathbf r'(t)\times\mathbf r''(t)|^{2}}$$

证明略，详见 Stewart §13.3 Exercise 72（思路：把 $\mathbf r',\mathbf r'',\mathbf r'''$ 用 $\mathbf T,\mathbf N,\mathbf B$ 展开，再用文末拓展里的 Frenet-Serret 公式）。

!!! example "🧪 Torsion of the helix (Stewart 例 10)"
    $\mathbf r(t)=\langle\cos t,\sin t,t\rangle$. From the TNB computation of this helix: $|\mathbf r'(t)|=\sqrt2$, $\mathbf N(t)=\langle-\cos t,-\sin t,0\rangle$, $\mathbf B(t)=\tfrac{1}{\sqrt2}\langle\sin t,-\cos t,1\rangle$, hence $\mathbf B'(t)=\tfrac{1}{\sqrt2}\langle\cos t,\sin t,0\rangle$ and Formula 14 gives

    $$\tau(t)=-\frac{\mathbf B'(t)\cdot\mathbf N(t)}{|\mathbf r'(t)|}=-\frac{1}{\sqrt2}\cdot\frac{\langle\cos t,\sin t,0\rangle\cdot\langle-\cos t,-\sin t,0\rangle}{\sqrt2}=\frac12.$$

    - Check with Theorem 15: $\mathbf r'=\langle-\sin t,\cos t,1\rangle$, $\mathbf r''=\langle-\cos t,-\sin t,0\rangle$, $\mathbf r'''=\langle\sin t,-\cos t,0\rangle$; $\mathbf r'\times\mathbf r''=\langle\sin t,-\cos t,1\rangle$, $|\mathbf r'\times\mathbf r''|^{2}=2$, $(\mathbf r'\times\mathbf r'')\cdot\mathbf r'''=\sin^{2}t+\cos^{2}t=1$, so $\tau=\tfrac12$ again.
    - 中文：单位圆 $\langle\cos t,\sin t,0\rangle$ 与这条螺旋线都是**常曲率**曲线，但圆的挠率恒为 $0$（只弯不扭），螺旋线的挠率恒为 $\tfrac12$（一边弯一边向上扭）。教材指出：在适当条件下，曲率与挠率在每一点的值**完全决定**空间曲线的形状。

## 4. Motion in Space (空间运动)

!!! note "📌 Definition — velocity, speed, acceleration"
    For a particle with position vector $\mathbf r(t)$:

    $$\mathbf v(t)=\mathbf r'(t),\qquad |\mathbf v(t)|=|\mathbf r'(t)|=\frac{ds}{dt},\qquad \mathbf a(t)=\mathbf v'(t)=\mathbf r''(t)$$

    - 中文：**速度向量 $=$ 切向量**，指向切线方向；**速率 (speed) $=$ 速度的模 $=$ 弧长对时间的变化率**；**加速度 $=$ 速度的导数**。

!!! tip "🔑 几何量 vs 运动量"
    ***Arc length, curvature, torsion are independent of the parametrization; velocity, speed, acceleration are NOT.***

    - 中文：把曲线想成一条**路**，参数化想成**你怎么走**。路的长度与弯曲程度与走法无关，但你的速度和加速度完全取决于你怎么走。

### 4.1 Recovering motion by integration

$$\mathbf v(t)=\mathbf v(t_0)+\int_{t_0}^{t}\mathbf a(u)\,du,\qquad \mathbf r(t)=\mathbf r(t_0)+\int_{t_0}^{t}\mathbf v(u)\,du$$

- 已知加速度反求速度、位置：每积分一次出现一个**常向量**，由初始条件（$\mathbf v(0),\mathbf r(0)$）定出。
- **Newton's Second Law (vector form)**：$\mathbf F(t)=m\,\mathbf a(t)$。

!!! example "🧪 Centripetal force（向心力）"
    匀角速度圆周运动 $\mathbf r(t)=a\cos\omega t\,\mathbf i+a\sin\omega t\,\mathbf j$：

    $$\mathbf a(t)=-a\omega^{2}\cos\omega t\,\mathbf i-a\omega^{2}\sin\omega t\,\mathbf j\ \Longrightarrow\ \mathbf F(t)=m\mathbf a(t)=-m\omega^{2}\,\mathbf r(t).$$

    力与位置向量**方向相反**，即恒指向原点——这就是**向心力 (centripetal force)**。

### 4.2 Projectile motion (抛体运动)

With gravity the only force, $\mathbf a=-g\,\mathbf j$. Integrating twice with $\mathbf r(0)=\mathbf 0$:

$$\mathbf r(t)=-\tfrac12gt^{2}\,\mathbf j+t\,\mathbf v_0.$$

Writing $v_0=|\mathbf v_0|$ and launch angle $\alpha$, so $\mathbf v_0=v_0\cos\alpha\,\mathbf i+v_0\sin\alpha\,\mathbf j$:

$$x=(v_0\cos\alpha)t,\qquad y=(v_0\sin\alpha)t-\tfrac12gt^{2}$$

- Eliminating $t$ shows $y$ is a **quadratic in $x$** — the path is a **parabola**.
- **Range**：令 $y=0$ 得 $t=\dfrac{2v_0\sin\alpha}{g}$，代入得

    $$d=\frac{v_0^{2}\sin2\alpha}{g},$$

    故 ***$\alpha=45^\circ$ 时射程最大***（此时 $\sin2\alpha=1$）。

### 4.3 Tangential and normal components of acceleration

!!! note "📌 Theorem — decomposition of acceleration"
    $$\mathbf a=a_{\mathbf T}\,\mathbf T+a_{\mathbf N}\,\mathbf N,\qquad a_{\mathbf T}=v',\quad a_{\mathbf N}=\kappa v^{2}$$

    where $v=|\mathbf v|$ is the speed.

**Proof.** Write $\mathbf v=v\,\mathbf T$. Differentiating with the product rule,

$$\mathbf a=\mathbf v'=v'\,\mathbf T+v\,\mathbf T'.$$

Since $\mathbf T'=|\mathbf T'|\,\mathbf N$ and $\kappa=\dfrac{|\mathbf T'|}{|\mathbf r'|}=\dfrac{|\mathbf T'|}{v}$, we have $|\mathbf T'|=\kappa v$, so $\mathbf T'=\kappa v\,\mathbf N$. Therefore

$$\mathbf a=v'\,\mathbf T+\kappa v^{2}\,\mathbf N.\qquad\blacksquare$$

!!! tip "🔑 这个分解在说什么"

    - **$\mathbf B$ 不出现**！无论物体怎么运动，***加速度永远落在 $\mathbf T$ 与 $\mathbf N$ 张成的密切平面内***。
    - **切向分量 $a_{\mathbf T}=v'$**：速率的变化率——"踩油门/刹车"。
    - **法向分量 $a_{\mathbf N}=\kappa v^{2}$**：曲率 $\times$ 速率平方——"转弯"。
    - 中文直觉：开车急转弯时 $\kappa$ 大，法向加速度大，人被甩向车门；***速度加倍则 $a_{\mathbf N}$ 变为 4 倍***（平方关系），这解释了为什么弯道限速如此重要。

**Formulas in terms of $\mathbf r$ only**：

$$a_{\mathbf T}=\frac{\mathbf r'(t)\cdot\mathbf r''(t)}{|\mathbf r'(t)|},\qquad a_{\mathbf N}=\frac{|\mathbf r'(t)\times\mathbf r''(t)|}{|\mathbf r'(t)|}$$

**Derivation of $a_{\mathbf T}$.** Dot $\mathbf v=v\mathbf T$ with $\mathbf a=v'\mathbf T+\kappa v^2\mathbf N$, using $\mathbf T\cdot\mathbf T=1$ and $\mathbf T\cdot\mathbf N=0$:

$$\mathbf v\cdot\mathbf a=vv'(\mathbf T\cdot\mathbf T)+\kappa v^{3}(\mathbf T\cdot\mathbf N)=vv'\ \Longrightarrow\ a_{\mathbf T}=v'=\frac{\mathbf v\cdot\mathbf a}{v}=\frac{\mathbf r'\cdot\mathbf r''}{|\mathbf r'|}.$$

**And $a_{\mathbf N}$** follows from $\kappa=\dfrac{|\mathbf r'\times\mathbf r''|}{|\mathbf r'|^{3}}$: $\ a_{\mathbf N}=\kappa v^{2}=\dfrac{|\mathbf r'\times\mathbf r''|}{|\mathbf r'|^{3}}\cdot|\mathbf r'|^{2}=\dfrac{|\mathbf r'\times\mathbf r''|}{|\mathbf r'|}$. $\blacksquare$

!!! example "🧪 Tangential and normal components (Stewart 例 7)"
    $\mathbf r(t)=\langle t^{2},t^{2},t^{3}\rangle$, $t>0$. Then $\mathbf r'=\langle2t,2t,3t^{2}\rangle$, $\mathbf r''=\langle2,2,6t\rangle$, $|\mathbf r'|=\sqrt{8t^{2}+9t^{4}}=t\sqrt{8+9t^{2}}$, and

    $$a_{\mathbf T}=\frac{\mathbf r'\cdot\mathbf r''}{|\mathbf r'|}=\frac{8t+18t^{3}}{t\sqrt{8+9t^{2}}}=\frac{8+18t^{2}}{\sqrt{8+9t^{2}}},\qquad \mathbf r'\times\mathbf r''=\langle6t^{2},-6t^{2},0\rangle,\qquad a_{\mathbf N}=\frac{|\mathbf r'\times\mathbf r''|}{|\mathbf r'|}=\frac{6\sqrt2\,t^{2}}{t\sqrt{8+9t^{2}}}=\frac{6\sqrt2\,t}{\sqrt{8+9t^{2}}}.$$

    - 中文：不必先求 $\mathbf T,\mathbf N$，两个分量直接由 $\mathbf r',\mathbf r''$ 得到；这是作业 §13.4 的 37 到 42 的标准做法。

### 4.4 Kepler's Laws of Planetary Motion (开普勒行星运动定律)

!!! note "📌 Kepler's Laws"

    1. A planet revolves around the sun in an **elliptical orbit** with the sun at one focus.
    2. The line joining the sun to a planet sweeps out **equal areas in equal times**.
    3. The **square of the period** of revolution of a planet is proportional to the **cube of the length of the major axis** of its orbit.
    - 中文：椭圆定律、面积定律、周期定律。Kepler 在整理 Tycho Brahe 二十年的观测数据后归纳出这三条；Newton 在 1687 年的《原理》中证明它们是**第二运动定律**与**万有引力定律**的推论。下面按 Stewart 的思路完整推导第一定律，并证明第二定律。

**Setup.** Put the sun at the origin, let $\mathbf r=\mathbf r(t)$ be the position vector of the planet, $r=|\mathbf r|$, $\mathbf u=\mathbf r/r$ the unit radial vector, $\mathbf v=\mathbf r'$ and $\mathbf a=\mathbf r''$. Ignoring all other bodies, Newton's two laws read

$$\mathbf F=m\mathbf a,\qquad \mathbf F=-\frac{GMm}{r^{3}}\,\mathbf r=-\frac{GMm}{r^{2}}\,\mathbf u,$$

so $\mathbf a=-\dfrac{GM}{r^{3}}\mathbf r$: ***the acceleration is always parallel to $\mathbf r$*** (a central force field).

#### Step 1: the orbit lies in a plane

**Proof.** Since $\mathbf a\parallel\mathbf r$, $\mathbf r\times\mathbf a=\mathbf 0$. By the cross-product rule (Rule 5 in [§13.2](Vector%20Functions%20and%20Their%20Calculus.md)),

$$\frac{d}{dt}(\mathbf r\times\mathbf v)=\mathbf r'\times\mathbf v+\mathbf r\times\mathbf v'=\mathbf v\times\mathbf v+\mathbf r\times\mathbf a=\mathbf 0+\mathbf 0=\mathbf 0,$$

so $\mathbf r\times\mathbf v=\mathbf h$ is a **constant vector** (we assume $\mathbf h\neq\mathbf 0$, i.e. $\mathbf r$ and $\mathbf v$ are not parallel). Then $\mathbf r\perp\mathbf h$ for every $t$, so the planet always lies in the plane through the origin perpendicular to $\mathbf h$. $\blacksquare$

- 中文：$\mathbf h=\mathbf r\times\mathbf v$ 是单位质量的**角动量**；中心力场下它守恒，轨道因此是一条**平面曲线**。

#### Step 2: Kepler's First Law

**Proof.** Write $\mathbf r=r\mathbf u$. Then

$$\mathbf h=\mathbf r\times\mathbf r'=r\mathbf u\times(r\mathbf u)'=r\mathbf u\times(r\mathbf u'+r'\mathbf u)=r^{2}(\mathbf u\times\mathbf u')+rr'(\mathbf u\times\mathbf u)=r^{2}(\mathbf u\times\mathbf u').$$

Using the identity $\mathbf a\times(\mathbf b\times\mathbf c)=(\mathbf a\cdot\mathbf c)\mathbf b-(\mathbf a\cdot\mathbf b)\mathbf c$ (Property 6 of the cross product, [§12.4](Vectors%2C%20the%20Dot%20Product%2C%20and%20the%20Cross%20Product.md)),

$$\mathbf a\times\mathbf h=-\frac{GM}{r^{2}}\,\mathbf u\times\bigl(r^{2}\,\mathbf u\times\mathbf u'\bigr)=-GM\,\mathbf u\times(\mathbf u\times\mathbf u')=-GM\bigl[(\mathbf u\cdot\mathbf u')\mathbf u-(\mathbf u\cdot\mathbf u)\mathbf u'\bigr].$$

Now $\mathbf u\cdot\mathbf u=|\mathbf u|^{2}=1$, and since $|\mathbf u|\equiv1$ the constant-length theorem gives $\mathbf u\cdot\mathbf u'=0$. Therefore $\mathbf a\times\mathbf h=GM\,\mathbf u'$. Because $\mathbf h$ is constant,

$$(\mathbf v\times\mathbf h)'=\mathbf v'\times\mathbf h+\mathbf v\times\mathbf h'=\mathbf a\times\mathbf h=GM\,\mathbf u',$$

and integrating both sides,

$$\mathbf v\times\mathbf h=GM\,\mathbf u+\mathbf c\qquad(\mathbf c\ \text{a constant vector}).$$

Choose the axes so that $\mathbf k$ points along $\mathbf h$; the planet then moves in the $xy$-plane. Both $\mathbf v\times\mathbf h$ and $\mathbf u$ are perpendicular to $\mathbf h$, so $\mathbf c$ lies in the $xy$-plane and we may take $\mathbf i$ along $\mathbf c$. Let $\theta$ be the angle between $\mathbf c$ and $\mathbf r$; then $(r,\theta)$ are polar coordinates of the planet. Put $c=|\mathbf c|$ and dot the last equation with $\mathbf r$:

$$\mathbf r\cdot(\mathbf v\times\mathbf h)=GM\,\mathbf r\cdot\mathbf u+\mathbf r\cdot\mathbf c=GMr\,(\mathbf u\cdot\mathbf u)+rc\cos\theta=GMr+rc\cos\theta.$$

On the other hand, by the scalar triple product, $\mathbf r\cdot(\mathbf v\times\mathbf h)=(\mathbf r\times\mathbf v)\cdot\mathbf h=\mathbf h\cdot\mathbf h=h^{2}$ with $h=|\mathbf h|$. Hence

$$r=\frac{h^{2}}{GM+c\cos\theta}=\frac{h^{2}/(GM)}{1+e\cos\theta}=\frac{ed}{1+e\cos\theta},\qquad e=\frac{c}{GM},\quad d=\frac{h^{2}}{c}.$$

This is the polar equation of a **conic section with a focus at the origin and eccentricity $e$** (Stewart Theorem 10.6.6; the focus-directrix description is in [§4 Conic sections review](Lines%2C%20Planes%2C%20and%20Quadric%20Surfaces.md) and [Polar Coordinates](../Parametric%20and%20Polar/Polar%20Coordinates.md)). A planetary orbit is a closed curve, so the conic must be an **ellipse**, and the sun sits at a focus. $\blacksquare$

- 中文：整个推导只用了本章的三样工具：**叉积求导法则、常长度定理、混合积与三重叉积恒等式**。最后把 $r=\dfrac{ed}{1+e\cos\theta}$ 认出是极坐标下的圆锥曲线，闭合轨道对应 $e<1$ 的椭圆；$e\ge1$ 则是只掠过太阳一次的彗星（抛物线或双曲线轨道）。

#### Kepler's Second Law

**Proof.** In the orbital plane use polar coordinates $(r,\theta)$: $\mathbf r=r\langle\cos\theta,\sin\theta,0\rangle$ and $\mathbf v=r'\langle\cos\theta,\sin\theta,0\rangle+r\theta'\langle-\sin\theta,\cos\theta,0\rangle$, so a direct computation gives $\mathbf r\times\mathbf v=r^{2}\theta'\,\mathbf k$, i.e. $h=r^{2}\theta'$ is constant. The area swept out by the radius vector from angle $\theta_0$ to $\theta$ is $A=\tfrac12\int_{\theta_0}^{\theta}r^{2}\,d\theta$ (area in polar coordinates, [§10.4](../Parametric%20and%20Polar/Areas%20and%20Lengths%20in%20Polar%20Coordinates.md)), so by the Fundamental Theorem and the Chain Rule

$$\frac{dA}{dt}=\frac12 r^{2}\frac{d\theta}{dt}=\frac{h}{2}=\text{constant}.$$

Equal areas are swept out in equal times. $\blacksquare$

- 中文：靠近太阳时 $r$ 小，$\theta'$ 就必须大，行星走得快；远离时走得慢。这正是角动量守恒的几何表述。

#### Kepler's Third Law

$$T^{2}=\frac{4\pi^{2}}{GM}\,a^{3},\qquad a=\text{semi-major axis 半长轴}.$$

证明略，Stewart 在 §13.4 之后的 Applied Project 中给出引导（思路：一个周期内扫过整个椭圆面积 $\pi ab$，由第二定律得 $T=2\pi ab/h$，再用 $b^{2}=a^{2}(1-e^{2})$ 与 $ed=h^{2}/(GM)$ 消去 $b,h$）。它把"看得见"的周期与"看不见"的中心质量 $M$ 联系起来，是测量太阳、地球、系外恒星质量的基本工具。

## 常见易错点 / FAQ

!!! warning "⚠️ 易错点"

    - **弧长要求曲线只被走一次**：参数区间让曲线重复经过会把长度算重（同 [§10.2](../Parametric%20and%20Polar/Calculus%20with%20Parametric%20Curves.md) 的坑）。
    - **曲率对弧长求导，不是对 $t$**：直接写 $|d\mathbf T/dt|$ 是错的，会依赖参数化。
    - **$\kappa=\dfrac{|\mathbf r'\times\mathbf r''|}{|\mathbf r'|^{3}}$ 的分母是三次方**，不是平方。
    - **$\mathbf N$ 由 $\mathbf T'$ 单位化得到，不是由 $\mathbf r''$**：$\mathbf r''$ 一般**不**垂直于 $\mathbf T$。
    - **$\mathbf B=\mathbf T\times\mathbf N$ 顺序不能反**（反了差一个负号）。
    - **法平面 vs 密切平面**：法平面的法向量是 $\mathbf T$，密切平面的法向量是 $\mathbf B$——***别记反***。
    - **速度、加速度依赖参数化**，弧长、曲率不依赖。
    - **挠率定义里的负号是约定**：$d\mathbf B/ds=-\tau\mathbf N$，$\tau=-(d\mathbf B/ds)\cdot\mathbf N$；漏掉负号会把螺旋线的挠率算成 $-\tfrac12$。用定理 15 的公式则不会碰到这个符号。

!!! question "❓ 常见问题"

    - *为什么曲率定义里要用弧长参数？* 因为要让曲率成为曲线**自身**的性质。若对 $t$ 求导，同一条曲线走快走慢会得到不同的值，那就不是几何量了。
    - *什么时候用哪个曲率公式？* 已知 $\mathbf r(t)$ 且易求 $\mathbf r',\mathbf r''$ → 用**叉积公式**（最常用）；已有 $\mathbf T(t)$ → 用 $\kappa=|\mathbf T'|/|\mathbf r'|$；曲线是 $y=f(x)$ → 用**推论公式**。
    - *$\kappa=0$ 时 $\mathbf N$ 怎么办？* $\mathbf T'=\mathbf 0$ 时 $\mathbf N$ **无定义**（如直线）。TNB 标架只在 $\kappa\neq0$ 处有定义。
    - *为什么加速度里没有 $\mathbf B$ 分量？* 由推导可见 $\mathbf a=v'\mathbf T+\kappa v^2\mathbf N$ 只含两项——加速度**恒在密切平面内**，这是一个很强的几何事实。
    - *曲率半径是什么？* $\rho=1/\kappa$，即**密切圆**的半径。$\kappa$ 越大圆越小，弯得越急。
    - *$\tau\equiv0$ 意味着什么？* $d\mathbf B/ds=\mathbf 0$，即 $\mathbf B$ 是常向量，曲线始终落在同一张密切平面内，因此是**平面曲线**；反过来平面曲线的 $\tau\equiv0$。圆是"只弯不扭"的典型。
    - *开普勒定律为什么放在这一章？* 因为它的推导只需要本章的工具：$\mathbf h=\mathbf r\times\mathbf v$ 守恒（叉积求导法则）给出平面轨道，$\mathbf v\times\mathbf h=GM\mathbf u+\mathbf c$（常长度定理与三重叉积恒等式，积分一次）给出极坐标下的圆锥曲线方程，见 §4.4。

## 推荐练习 (Recommended Exercises)

!!! info "✏️ Stewart *Calculus* 9e — §13.3 / §13.4"
    **基础 (Fundamentals)** — 弧长、曲率、速度加速度

    - §13.3 **3–8**（求曲线长度，最基本题型）
    - §13.3 **25–27**（用叉积公式 Theorem 10 求曲率）、**31–33**（用推论公式求 $y=f(x)$ 的曲率）
    - §13.4 **3–8**（平面运动的速度、加速度、速率）、**9–14**（空间运动同上）

    **综合 (Consolidation)** — 标架、平面、反求运动

    - §13.3 **15–16**（求从给定点起算的**弧长函数**）、**17–18**（**以弧长重新参数化**）
    - §13.3 **51–52**（求给定点处的 $\mathbf T,\mathbf N,\mathbf B$，***本节核心题型***）
    - §13.3 **53–54**（求**法平面与密切平面**的方程）
    - §13.3 **34–35**（曲率最大值出现在何处）
    - §13.4 **15–16**（已知加速度与初始条件，反求速度与位置）
    - §13.4 **37–40**、**41–42**（求加速度的**切向与法向分量**，高频考点）

    **挑战 (Challenge)**

    - §13.3 **46–49**（平面参数曲线的曲率公式，需自行推导）
    - §13.3 **57**、**59**（曲率与密切平面的综合应用）
    - §13.3 **66–70**（**挠率 torsion** $\tau$，TNB 标架的第三个不变量）
    - §13.3 **71–72**（**Frenet–Serret 公式**——把 $\mathbf T',\mathbf N',\mathbf B'$ 用 $\kappa,\tau$ 统一表达，微分几何的入口）

## 拓展 Extensions

!!! note "🚀 更深一层：Frenet–Serret 与挠率"
    曲率 $\kappa$ 刻画曲线在密切平面内**弯**的程度；**挠率 (torsion)** $\tau$ 刻画曲线**离开**密切平面（即"扭"出平面）的程度。二者（$\tau$ 的定义、公式 14 与定理 15 见 §3.1）由 **Frenet–Serret 公式**统一：

    $$\frac{d\mathbf T}{ds}=\kappa\mathbf N,\qquad \frac{d\mathbf N}{ds}=-\kappa\mathbf T+\tau\mathbf B,\qquad \frac{d\mathbf B}{ds}=-\tau\mathbf N$$

    - **曲线论基本定理**：给定 $\kappa(s)>0$ 与 $\tau(s)$，空间曲线在**刚体运动意义下唯一确定**——即 $(\kappa,\tau)$ 是曲线的**完全不变量**。
    - $\tau\equiv0\iff$ 曲线是**平面曲线**。这是判定平面性的干净判据。

**关联**：[Vector Functions and Their Calculus](Vector%20Functions%20and%20Their%20Calculus.md)（§13.1–13.2，$\mathbf T$ 与常长度定理的来源）· [Lines, Planes, and Quadric Surfaces](Lines%2C%20Planes%2C%20and%20Quadric%20Surfaces.md)（§12.5，写法平面/密切平面方程）· 平面曲线弧长见 [§10.2](../Parametric%20and%20Polar/Calculus%20with%20Parametric%20Curves.md) 与 [§8.1](../Integrals/Arc%20Length.md)。
