---
date: 2026-07-16
tags:
  - math
  - calculus
---

!!! abstract "Infinite Series & Convergence Tests (无穷级数与判敛) · Stewart §11.1–11.7"
    A series $\sum a_n$ **converges to $s$** iff its **sequence of partial sums** $s_n=a_1+\cdots+a_n$ converges to $s$. This note collects the definition and every standard **convergence test with a complete proof**, then a **strategy + FAQ**. Deep sequence-limit existence methods (单调有界 / 夹逼 / 拉链 / Stolz) are in [Existence of Sequence Limits](Existence%20of%20Sequence%20Limits.md).

## 1. Series, partial sums, geometric & telescoping (§11.1–11.2)

!!! note "✏️ + Definition"
    Given a sequence $\{a_n\}$, the **series** is $\sum_{n=1}^{\infty}a_n$. Its **partial sums** are $s_n=\sum_{k=1}^{n}a_k$. The series **converges to $s$** if $\lim_{n\to\infty}s_n=s$ (a finite number); otherwise it **diverges**. Thus *series convergence is defined as convergence of the sequence $\{s_n\}$*.

#### Geometric series

$\displaystyle\sum_{n=1}^{\infty}a\,r^{n-1}$ (with $a\neq0$) **converges iff $|r|<1$**, and then $\displaystyle\sum_{n=1}^{\infty}a\,r^{n-1}=\frac{a}{1-r}$.

**Proof.** If $r=1$, $s_n=na\to\pm\infty$, diverges. If $r\neq1$, multiply $s_n=a+ar+\cdots+ar^{n-1}$ by $r$ and subtract:

$$s_n-rs_n=a-ar^{n}\ \Rightarrow\ s_n=\frac{a(1-r^{n})}{1-r}.$$

If $|r|<1$ then $r^{n}\to0$, so $s_n\to\dfrac{a}{1-r}$. If $|r|>1$ or $r=-1$, $r^{n}\not\to0$, so $s_n$ has no finite limit and diverges. $\blacksquare$

#### Telescoping series

If $a_k=b_k-b_{k+1}$ then $s_n=b_1-b_{n+1}$, so the series converges iff $\{b_{n}\}$ converges. E.g. $\displaystyle\sum_{n=1}^{\infty}\frac{1}{n(n+1)}=\sum_{n=1}^{\infty}\Big(\frac1n-\frac1{n+1}\Big)=1-\lim_{n\to\infty}\frac1{n+1}=1.$

## 2. Test for Divergence (nth-term test) (§11.2)

#### Theorem

If $\displaystyle\sum a_n$ converges, then $\lim_{n\to\infty}a_n=0$. Contrapositive: **if $a_n\not\to0$, the series diverges.**

**Proof.** Let $s_n\to s$. Then $s_{n-1}\to s$ too, and $a_n=s_n-s_{n-1}\to s-s=0$. $\blacksquare$

!!! warning "⚠️ 逆命题不成立"
    $a_n\to0$ is **necessary but not sufficient**: the harmonic series $\sum\frac1n$ has $\frac1n\to0$ yet **diverges** (see §11.3). 这条判别法**只能判发散，永远不能判收敛**。

## 3. The Integral Test & p-series (§11.3)

#### Integral Test

Let $f$ be **positive, continuous, and decreasing** on $[1,\infty)$ with $a_n=f(n)$. Then $\displaystyle\sum_{n=1}^{\infty}a_n$ and $\displaystyle\int_{1}^{\infty}f(x)\,dx$ **either both converge or both diverge**.

**Proof.** Since $f$ is decreasing, for $x\in[k,k+1]$ we have $f(k+1)\le f(x)\le f(k)$; integrating over $[k,k+1]$,

$$a_{k+1}=f(k+1)\le\int_{k}^{k+1}f(x)\,dx\le f(k)=a_{k}.$$

Summing $k=1,\dots,n-1$: $\displaystyle\sum_{k=2}^{n}a_k\le\int_{1}^{n}f\le\sum_{k=1}^{n-1}a_k.$

- If $\int_1^\infty f=I<\infty$: then $s_n=a_1+\sum_{k=2}^{n}a_k\le a_1+\int_1^n f\le a_1+I$. So $\{s_n\}$ is increasing (terms $\ge0$) and bounded above, hence converges.
- If $\int_1^\infty f=\infty$: then $s_{n-1}=\sum_{k=1}^{n-1}a_k\ge\int_1^{n}f\to\infty$, so $s_n\to\infty$, diverges. $\blacksquare$

!!! success "Corollary — p-series"
    $\displaystyle\sum_{n=1}^{\infty}\frac{1}{n^{p}}$ **converges $\iff p>1$.** (Apply the integral test to $f(x)=x^{-p}$; the twin improper integral $\int_1^\infty x^{-p}\,dx$ converges iff $p>1$ — see [p-积分基准](../Integrals/Improper%20Integrals.md). For $p\le0$, $a_n\not\to0$, diverge by §11.2.)

^p-series

- **Remainder estimate**: if $\sum a_n=s$ converges with $s_n$ the $n$-th partial sum, then $\displaystyle\int_{n+1}^{\infty}f\le R_n=s-s_n\le\int_{n}^{\infty}f.$

## 4. The Comparison Tests (§11.4)

#### Direct Comparison Test

Suppose $0\le a_n\le b_n$ for all $n$. **If $\sum b_n$ converges, so does $\sum a_n$; if $\sum a_n$ diverges, so does $\sum b_n$.**

**Proof.** Let $s_n=\sum_{k\le n}a_k$, $t_n=\sum_{k\le n}b_k$. Both are increasing. If $\sum b_n=t$ converges then $s_n\le t_n\le t$, so $\{s_n\}$ is increasing and bounded above $\Rightarrow$ converges. The divergence statement is the contrapositive. $\blacksquare$

#### Limit Comparison Test

Let $a_n,b_n>0$ and $\displaystyle\lim_{n\to\infty}\frac{a_n}{b_n}=c$ with $0<c<\infty$. Then $\sum a_n$ and $\sum b_n$ **both converge or both diverge**.

**Proof.** Take $\varepsilon=\tfrac{c}{2}$. There is $N$ so that for $n\ge N$, $\tfrac{c}{2}<\tfrac{a_n}{b_n}<\tfrac{3c}{2}$, i.e.

$$\tfrac{c}{2}\,b_n<a_n<\tfrac{3c}{2}\,b_n.$$

If $\sum b_n$ converges, $a_n<\tfrac{3c}{2}b_n$ and direct comparison give $\sum a_n$ converges. If $\sum b_n$ diverges, $a_n>\tfrac{c}{2}b_n$ gives $\sum a_n$ diverges. $\blacksquare$

!!! note "✏️ 边界情形"
    If $c=0$ and $\sum b_n$ converges $\Rightarrow\sum a_n$ converges; if $c=\infty$ and $\sum b_n$ diverges $\Rightarrow\sum a_n$ diverges (one-directional only).

## 5. Alternating Series (§11.5)

#### Alternating Series Test (Leibniz)

If $b_n>0$, $b_{n+1}\le b_n$ (**decreasing**), and $b_n\to0$, then $\displaystyle\sum_{n=1}^{\infty}(-1)^{n-1}b_n$ **converges**.

**Proof.** Group the even partial sums in pairs:

$$s_{2n}=(b_1-b_2)+(b_3-b_4)+\cdots+(b_{2n-1}-b_{2n}).$$

Each bracket is $\ge0$ (decreasing), so $\{s_{2n}\}$ is **increasing**. Also

$$s_{2n}=b_1-(b_2-b_3)-\cdots-(b_{2n-2}-b_{2n-1})-b_{2n}\le b_1,$$

so $\{s_{2n}\}$ is **bounded above**. By the Monotone Convergence Theorem $s_{2n}\to L$. Then $s_{2n+1}=s_{2n}+b_{2n+1}\to L+0=L$. Both the even- and odd-indexed subsequences tend to $L$, hence $s_n\to L$. $\blacksquare$

#### Alternating Series Estimation Theorem

Under the same hypotheses, $\ |R_n|=|s-s_n|\le b_{n+1}$ (the first omitted term).

**Proof.** $s$ lies between any two consecutive partial sums $s_n,s_{n+1}$ (the sums oscillate with shrinking steps), so $|s-s_n|\le|s_{n+1}-s_n|=b_{n+1}$. $\blacksquare$

!!! warning "⚠️ 两个条件缺一不可"
    Needs **decreasing AND $\to0$**. $b_n\to0$ alone is not enough — if $\{b_n\}$ is not monotone the pairing argument fails and the series can diverge.

## 6. Absolute Convergence, Ratio & Root Tests (§11.6)

!!! note "✏️ + Definition"
    $\sum a_n$ is **absolutely convergent** if $\sum|a_n|$ converges; **conditionally convergent** if $\sum a_n$ converges but $\sum|a_n|$ diverges (e.g. $\sum\frac{(-1)^{n-1}}{n}$).

#### Theorem — absolute convergence $\Rightarrow$ convergence

**Proof.** For each $n$, $0\le a_n+|a_n|\le 2|a_n|$. Since $\sum 2|a_n|$ converges (hypothesis), direct comparison gives $\sum(a_n+|a_n|)$ convergent. Hence

$$\sum a_n=\sum\big(a_n+|a_n|\big)-\sum|a_n|$$

is a difference of two convergent series, so it converges. $\blacksquare$

#### Ratio Test

Let $\displaystyle L=\lim_{n\to\infty}\left|\frac{a_{n+1}}{a_n}\right|$. If $L<1$ the series is **absolutely convergent**; if $L>1$ (or $L=\infty$) it **diverges**; if $L=1$ the test is **inconclusive**.

**Proof.** *($L<1$)* Pick $r$ with $L<r<1$. There is $N$ with $\left|\frac{a_{n+1}}{a_n}\right|<r$ for $n\ge N$, so by induction $|a_{N+k}|\le r^{k}|a_N|$. Then $\sum_{k\ge0}|a_{N+k}|\le|a_N|\sum_{k\ge0}r^{k}=\dfrac{|a_N|}{1-r}<\infty$, so $\sum|a_n|$ converges (add the finite head). *($L>1$)* Then $|a_{n+1}|>|a_n|$ for large $n$, so $a_n\not\to0$ and the series diverges by the nth-term test. $\blacksquare$

#### Root Test

Let $\displaystyle L=\lim_{n\to\infty}\sqrt[n]{|a_n|}$. Same trichotomy as the Ratio Test.

**Proof.** *($L<1$)* Pick $L<r<1$; there is $N$ with $\sqrt[n]{|a_n|}<r$, i.e. $|a_n|<r^{n}$, for $n\ge N$. Since $\sum r^n$ converges, comparison gives absolute convergence. *($L>1$)* Then $|a_n|>1$ for infinitely many $n$, so $a_n\not\to0$, diverges. $\blacksquare$

## 7. Strategy for Testing Series (§11.7)

!!! tip "💡 + 判别法选择（决策顺序）"

    1. **$a_n\not\to0$?** → diverges immediately (nth-term test).
    2. **Geometric $\sum ar^{n}$ / p-series $\sum n^{-p}$?** → use the known result.
    3. **Looks like a p-series or geometric** (rational in $n$, or algebraic) → **Comparison / Limit Comparison** with $n^{-p}$.
    4. **Contains $n!$, $a^n$, products** → **Ratio Test**.
    5. **Term is $(\,b_n\,)^{n}$** → **Root Test**.
    6. **Alternating $(-1)^n b_n$** → check absolute convergence first; else **Alternating Series Test**.
    7. **Positive, decreasing, easy $\int f$** → **Integral Test**.

## 常见易错点 / FAQ

!!! warning "⚠️ + 易错点"

    - **nth-term test 只判发散**：$a_n\to0$ 得不出收敛（调和级数反例）。
    - **Comparison 要正项且方向对**：比收敛的**大**、或比发散的**小**，都判不了。
    - **Ratio/Root 得 $L=1$ 一律换判别法**（$\sum1/n$ 与 $\sum1/n^2$ 都给 $L=1$）。
    - **绝对 vs 条件**：$\sum\frac{(-1)^n}{n}$ 收敛但非绝对（条件收敛）；重排可改变其和（Riemann）。
    - **别混数列与级数**：$\{a_n\}$ 收敛 $\neq$ $\sum a_n$ 收敛。

!!! question "常见问题"

    - *为什么积分判别法要"递减"？* 只有单调才能用矩形一致地把级数和夹在两个积分之间；否则不等式链断裂。
    - *交错级数为什么误差 $\le b_{n+1}$？* 部分和左右横跳、步长递减，真值被夹在相邻两项之间。
    - *选比较对象怎么挑？* 取 $a_n$ 的**主导项**（最高次幂比），凑一个 $n^{-p}$。

## 8. 总览：级数的用处、判别法的分类与选用

!!! abstract "🗺️ + 本节导读"
    前面 §1–§7 是**定理与证明**；本节是**认知地图**——为什么需要级数、为什么需要判别法、十个判别法如何归为五类原理、以及每一个的**适用场景**。先懂分类再看证明，比硬背十条规则牢得多。

### 8.1 级数的用处与目的 (Why series)

#### ① 给"无限项相加"一个严格意义

加法本身只对**有限项**有定义，$1+\tfrac12+\tfrac14+\cdots$ 凭什么等于 $2$？级数的做法是**转化为极限**：

$$\sum_{n=1}^{\infty}a_n:=\lim_{n\to\infty}s_n,\qquad s_n=a_1+\cdots+a_n.$$

- ***这是整个理论的地基***：级数问题 $=$ 部分和**数列**的极限问题。所以 Ch 11 必须先讲数列（见 [Sequences](Sequences.md)）。

#### ② 把函数变成"无限次多项式"（最大用处）

多项式最好算——能加减乘、能逐项微积分、能代值。幂级数让 $e^{x},\sin x,\ln(1+x)$ 全变成多项式：

$$e^{x}=1+x+\frac{x^{2}}{2!}+\frac{x^{3}}{3!}+\cdots$$

由此获得四项能力：

| 能力 | 例子 |
|---|---|
| **算不可积的积分** | $\int_0^1 e^{-x^{2}}dx$ 无初等原函数 → 展开逐项积分 |
| **算超越函数的值** | 计算器算 $\sin 1,\ e,\ \ln 2$ 本质就是求级数部分和 |
| **求极限** | $\lim_{x\to0}\dfrac{\sin x-x}{x^{3}}$ 代级数直接读出 $-\tfrac16$，比洛必达三次快 |
| **解微分方程** | 幂级数解法（如 Airy 方程，无初等解） |

#### ③ 判断"无限过程"是否有意义

芝诺悖论、永续年金现值、分形长度、迭代算法收敛性——本质都是问某个级数收不收敛。

### 8.2 中心问题：判敛 $\neq$ 求和

!!! tip "💡 + 最关键的认知"
    ***绝大多数收敛级数，我们求不出它的和。***<br>
    能精确求和的只有三类：**几何级数**、**裂项 (telescoping)**、**已知 Taylor 级数取特值**。<br>
    $\sum\frac1{n^{2}}=\frac{\pi^{2}}{6}$ 是欧拉的成名作（用了远超微积分的技巧），而 $\sum\frac1{n^{3}}$ 至今没有封闭形式。

所以数学分两步走：

$$\underbrace{\text{这个和存在吗？}}_{\text{定性 —— 判别法}}\ \longrightarrow\ \underbrace{\text{大概是多少？}}_{\text{定量 —— 部分和}+\text{误差估计}}$$

- **判别法的全部目的**：在**不知道和是多少**的前提下，判断和是否存在（有限）。
- 这解释了常见困惑——*为什么判别法只说"收敛"却不给答案？* 它压根不是为求和设计的。

### 8.3 判别法分类地图（按原理，不按名字）

十个判别法只有 **5 类原理**：

| 类别 | 原理 | 成员 |
|---|---|---|
| ① **必要条件** | 收敛 $\Rightarrow a_n\to0$ | nth-term (Divergence) Test |
| ② **认识模型** | 直接套已知结论 | Geometric · p-series · Telescoping |
| ③ **与外部模型比较** | 拿已知级数当尺子 | Direct Comparison · Limit Comparison · Integral Test |
| ④ **与自身比较** | 相邻项之比 → 近似几何级数 | Ratio Test · Root Test |
| ⑤ **结构特殊 / 归约** | 利用符号结构 | Alternating (Leibniz) · Absolute Convergence |

!!! tip "🔑 + 两个统一性洞察（理解了就不用死记）"

    - **③④ 本质都是和几何级数 / p-级数比**。比值判别法其实在问"大 $n$ 时这级数像公比多少的几何级数"——所以 $L=1$ **必然**失效：几何级数在 $r=1$ 附近**分辨不出** $\frac1n$（发散）与 $\frac1{n^{2}}$（收敛），工具太粗糙。
    - **积分判别法是"级数 $\leftrightarrow$ 反常积分"的桥**。$\sum\frac1{n^{p}}$ 与 $\int_1^{\infty}\frac{dx}{x^{p}}$ 同为 $p>1$ 收敛，是同一件事的两副面孔（见 [Improper Integrals](../Integrals/Improper%20Integrals.md)）。

### 8.4 逐个详解：原理 · 信号 · 场景 · 陷阱

#### ① nth-term Test — 第一道筛子

| 项目 | 内容 |
|---|---|
| **原理** | $a_n=s_n-s_{n-1}\to s-s=0$ |
| **用处** | ***只能判发散***，永远不能判收敛 |
| **信号** | 先扫一眼 $\lim a_n$ |
| **场景** | $\sum\frac{n}{2n+1}\ (\to\tfrac12)$、$\sum(-1)^{n}$、$\sum\frac{n^{2}}{n^{2}+1}$ |
| **陷阱** | $a_n\to0$ **什么都说明不了**（调和级数反例） |

#### ② 三个"能求和"的模型

| 模型 | 判据 | 特殊价值 | 信号 |
|---|---|---|---|
| **Geometric** $\sum ar^{n-1}$ | $\lvert r\rvert<1$ | **能求和** $\dfrac{a}{1-r}$ | 形如 $(\text{常数})^{n}$ |
| **p-series** $\sum n^{-p}$ | $p>1$ | 比较判别法的**标准尺** | 幂函数 |
| **Telescoping** $a_n=b_n-b_{n+1}$ | 看 $b_n$ | **能精确求和** | 分母是**连续整数相乘** |

!!! note "📌 + 为什么 p-级数如此重要"
    它是一把**连续可调的尺子**：$p$ 从 $1$ 往上一点点就收敛，往下就发散——***$p=1$（调和级数）正是发散与收敛的临界线***。比较判别法就是拿待测级数去和这把尺子比。

#### ③ Integral Test

| 项目 | 内容 |
|---|---|
| **原理** | 矩形夹住曲线：$\int_1^{n+1}f\le\sum\le a_1+\int_1^{n}f$ |
| **条件** | 正、连续、**递减**（三者缺一不可） |
| **信号** | $a_n=f(n)$ 且 $f$ **好积分** |
| **场景** | $\sum\frac1{n^{p}}$、$\sum\frac1{n\ln n}$、$\sum ne^{-n^{2}}$、$\sum\frac{\ln n}{n^{2}}$ |
| **独家价值** | **给余项估计** $\int_{n+1}^{\infty}f\le R_n\le\int_{n}^{\infty}f$ |
| **为何要递减** | 递减才能让矩形一致地在曲线上/下方，不等式链才成立 |

#### ④ Direct Comparison

| 项目 | 内容 |
|---|---|
| **信号** | 通项能**放缩**到已知级数 |
| **场景** | 含**有界因子**：$\frac{\cos^{4}n}{n^{4}-5}$、$\frac{2+\sin n}{n^{2}}$ |
| **陷阱** | ***方向必须对***：比收敛的**小** $\Rightarrow$ 收敛；比发散的**大** $\Rightarrow$ 发散。反之**无结论** |

#### ⑤ Limit Comparison

| 项目 | 内容 |
|---|---|
| **信号** | 有理式 / 代数式，**主导项清楚但放缩麻烦** |
| **用法** | 取分子分母**最高次**之比，凑 $b_n=n^{-p}$ |
| **场景** | $\sum\frac{2n^{2}+3n}{\sqrt{5+n^{5}}}$ → 主导 $\frac{n^{2}}{n^{5/2}}=n^{-1/2}$ → 发散 |
| **优势** | **不用管不等式方向**，比直接比较好用得多 |

!!! success "✅ + 实战心法"
    正项级数里凡是**有理式 / 带根号的代数式**，第一反应就是 ***极限比较 $+$ p-级数***，成功率最高。

#### ⑥ Ratio Test

| 项目 | 内容 |
|---|---|
| **原理** | 大 $n$ 时 $\lvert a_{n+1}\rvert\approx L\lvert a_n\rvert$ → **近似公比 $L$ 的几何级数** |
| **信号** | **阶乘 $n!$**、**指数 $a^{n}$**、连乘、组合数 |
| **场景** | $\sum\frac{(n!)^{3}}{(3n)!}$、$\sum\frac{2^{n}}{n!}$、$\sum\frac{n!}{n^{n}}$ |
| **头号用途** | **求幂级数收敛半径 $R$**（几乎必用，见 [Power Series](Power%20Series%20and%20Taylor%20Series.md)） |
| **$L=1$** | $\sum\frac1n$ 与 $\sum\frac1{n^{2}}$ 都给 $L=1$ → 分辨率不够，**换 p-级数/积分判别法** |

!!! tip "判别法失效 $\neq$ 题目无解"
    $L=1$ 是"**换工具**"的信号，不是死路。

#### ⑦ Root Test

| 项目 | 内容 |
|---|---|
| **信号** | 整体被 $n$ 次方包住 $(\cdots)^{n}$ |
| **场景** | $\sum\left(\frac{n}{n+1}\right)^{n^{2}}$、$\sum\frac{(2n+3)^{n}}{n^{n}}$ |
| **理论地位** | ***比 Ratio Test 更强***（见 §8.6） |

#### ⑧ Alternating Series Test (Leibniz)

| 项目 | 内容 |
|---|---|
| **条件** | $b_n$ **递减** 且 $b_n\to0$（缺一不可） |
| **原理** | 部分和左右横跳、步长递减 → 套住极限 |
| **独家价值** | ***误差 $\lvert R_n\rvert\le b_{n+1}$***（第一个舍弃项）——所有判别法中**最简单的误差界** |
| **场景** | $\sum\frac{(-1)^{n}}{n}$、$\sum\frac{(-1)^{n}}{\ln n}$ |

- 为何好用：要精确到 $0.001$，只需找第一个 $b_{n+1}<0.001$——**不用估任何积分或导数**。

#### ⑨ Absolute Convergence — 归约工具

| 项目 | 内容 |
|---|---|
| **定理** | $\sum\lvert a_n\rvert$ 收敛 $\Rightarrow\sum a_n$ 收敛 |
| **用处** | 把**任意项**级数变成**正项**级数，从而能用上面所有工具 |
| **典型** | $\sum\frac{(-1)^{n}}{n^{3}}$ 绝对收敛；$\sum\frac{(-1)^{n}}{n}$ 条件收敛 |

!!! danger "⚠️ + 为什么要区分绝对/条件 —— Riemann 重排定理"
    ***条件收敛***级数**重新排列各项，可以收敛到任何指定的数，甚至发散**；而***绝对收敛***级数怎么排和都不变。所以"绝对收敛"才是真正稳固的收敛。

### 8.5 决策流程（考场用）

!!! tip "🎯 + Signal → Test"

    1. $a_n\not\to0$？ → **发散，收工**
    2. 认得出模型？（几何 $a^{n}$ / p-级数 $n^{-p}$ / 裂项：分母连续整数相乘）→ 直接下结论
    3. 有 $(-1)^{n}$？ → **先测绝对收敛**；不绝对再用 **Leibniz** 判条件收敛
    4. 有 $n!$ / $a^{n}$ / 连乘？ → **Ratio Test**
    5. 整体 $(\ )^{n}$ 次方？ → **Root Test**
    6. 有理式 / 带根号代数式？ → **Limit Comparison**（配 p-级数）
    7. 有 $\sin,\cos$ 等**有界因子**？ → **Direct Comparison**
    8. 含 $\ln n$、$e^{-n}$ 且 $f$ 好积分？ → **Integral Test**

!!! quote "一句话口诀"
    ***阶乘用比值，$n$ 次方用根值，有理式用极限比较，有界因子用直接比较，含 $\ln$ 用积分，交错先看绝对。***

### 8.6 更强 / 更一般的方法（超出 Calc 2）

现在这套是"入门工具箱"，每件都有更强的版本：

| 已学 | 更强的推广 | 强在哪 |
|---|---|---|
| Ratio vs Root | **Root Test 严格更强** | Ratio 极限存在 $\Rightarrow$ Root 存在且相等；反之不然（公比交替的级数 Ratio 失效、Root 有效） |
| Ratio（$L=1$ 失效） | **Raabe 判别法**：$n\!\left(\frac{a_n}{a_{n+1}}-1\right)\to R$，$R>1$ 收敛 | 专门抢救 $L=1$ |
| Integral Test | **Cauchy 凝聚判别法**：$\sum a_n$ 与 $\sum 2^{n}a_{2^{n}}$ 同敛散 | $\sum\frac1{n(\ln n)^{p}}$ 一行搞定，不用积分 |
| Leibniz | **Dirichlet / Abel 判别法** | 能处理 $\sum\frac{\sin n}{n}$ 这类**非交错**振荡级数 |
| 判敛 | **Riemann 重排定理** | 揭示条件收敛的本质脆弱性 |
| 实数级数 | **一致收敛 + Weierstrass $M$-判别法** | 才能严格证明"幂级数可逐项微积分"（现在是引用结论） |

!!! example "🧭 + 工具边界的好例子"
    $\sum\frac{\sin n}{n}$ **收敛**，但用本篇全部工具都证不了——它**不绝对收敛、不交错、不是正项**。需要 **Dirichlet 判别法** $+$ 三角和有界性。这说明工具箱是有边界的。

**关联**：[Existence of Sequence Limits](Existence%20of%20Sequence%20Limits.md)（数列极限存在性）· [Improper Integrals](../Integrals/Improper%20Integrals.md)（积分判别法/p-基准的孪生）· 幂级数与泰勒见 [Power Series and Taylor Series](Power%20Series%20and%20Taylor%20Series.md)。
