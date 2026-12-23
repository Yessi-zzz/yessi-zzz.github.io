---
date: 2026-06-24
tags:
  - math
  - calculus
  - tools
---

!!! abstract "数列极限存在性判定（三大基本方法）"

    - ***单调有界原理***：单调 $+$ 有界 $\Rightarrow$ 收敛
    - ***夹逼准则***：找上下界数列同时夹逼到同一极限
    - ***拉链定理***：奇、偶子列同时收敛到同一值 $\Rightarrow$ 原数列收敛

    另附常考的 $1^{\infty}$ 型极限处理与 $n$ 次根号的重要结论。

## $1^{\infty}$ 型极限

**原型（必背）：**

$$\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^{n}=e$$

处理思路：凑成 $\big[(1+\text{无穷小})^{1/\text{无穷小}}\big]^{\text{指数}}$，内层 $\to e$，再看外层指数的极限。

### 例 1

$$\left(\frac{n-5}{n}\right)^{n}=\left(1-\frac{5}{n}\right)^{n}=\left[\left(1-\frac{5}{n}\right)^{-\frac{n}{5}}\right]^{-5}\Rightarrow e^{-5}$$

### 例 2

$$\lim_{n\to\infty}\left(1-\frac{\cos\frac{a}{n}}{n}\right)^{n}=\left[\left(1-\frac{\cos\frac{a}{n}}{n}\right)^{-\frac{n}{\cos\frac{a}{n}}}\right]^{-\cos\frac{a}{n}}=e^{-\cos\frac{a}{n}}=e^{-1}$$

其中 $n\to\infty$ 时 $\cos\dfrac{a}{n}\to\cos 0=1$。

## 单调有界准则

!!! note "注"

    - 单调性与有界性通常**并不孤立**
    - 有时单调性可以**用有界性来证明**
    - 证明单调性通常**用到许多不等式**（eg. 均值不等式）；如无经典不等式可套，则试从**题目本身**出发

### 例 1

已知 $\dfrac{1}{n+1}<\ln\left(1+\dfrac{1}{n}\right)<\dfrac{1}{n}$，设

$$a_{n}=1+\frac{1}{2}+\frac{1}{3}+\cdots+\frac{1}{n}-\ln n$$

证：$\lim_{n\to\infty}a_{n}$ 存在。

#### ① 证单调（递减）

$$a_{n+1}-a_{n}=\frac{1}{n+1}-\ln(n+1)+\ln n=\frac{1}{n+1}-\ln\frac{n+1}{n}=\frac{1}{n+1}-\ln\left(1+\frac{1}{n}\right)<0$$

故 $\{a_{n}\}$ ***递减***（接下来需**找下界**）。

#### ② 放缩找下界

利用 $\ln\left(1+\dfrac{1}{k}\right)<\dfrac{1}{k}$ 逐项放缩：

$$a_{n}\geq \ln 2+\ln\frac{3}{2}+\cdots+\ln\frac{n+1}{n}-\ln n=\ln(n+1)-\ln n=\ln\left(1+\frac{1}{n}\right)$$

由于 $\lim_{n\to\infty}\ln\left(1+\dfrac{1}{n}\right)=0$，故 $\{a_{n}\}$ **有下界**。

由***单调有界定理***知，$\lim_{n\to\infty}a_{n}$ 存在。$\blacksquare$

### 例 2（22–23 学期期末 I 二、4）

设 $x_{n+1}=\dfrac{3x_{n}^{2}+10}{6x_{n}+1}$，判断 $x_{1}=\dfrac{1}{2}$、$x_{1}=-\dfrac{1}{2}$ 时其**收敛性与极限**。

!!! tip "★ 递推式数列的极限求法"
    先**假设极限存在**令 $\lim x_{n}=a$（此步**不必写出**），代入递推式求出候选极限；再用**单调有界**（或夹逼）证明确实收敛。

#### ① 求候选极限

设 $\lim_{n\to\infty}x_{n}=a$，则

$$a=\frac{3a^{2}+10}{6a+1}\;\Rightarrow\;3a^{2}+a-10=0\;\Rightarrow\;a=\frac{5}{3}\ \text{或}\ a=-2$$

#### ② 单调性

$$x_{n+1}-x_{n}=\frac{3x_{n}^{2}+10}{6x_{n}+1}-x_{n}=\frac{-(3x_{n}-5)(x_{n}+2)}{6x_{n}+1}$$

#### ③ 有界性 —— 求导！（★ 重要思想）

令 $f(x)=\dfrac{3x^{2}+10}{6x+1}$，则

$$f'(x)=\frac{6(3x-5)(x+2)}{(6x+1)^{2}}$$

- $1^{\circ}$　当 $x_{1}=\dfrac{1}{2}$ 时，$x_{2}=\dfrac{43}{16}>\dfrac{5}{3}$，且此后 $x_{n+1}-x_{n}<0$，故 ***递减***。由于 $f(x)$ 在 $\left(0,\frac{5}{3}\right)$ 递减、在 $\left(\frac{5}{3},+\infty\right)$ 递增，则 $f(x)\geq f\!\left(\frac{5}{3}\right)=\frac{5}{3}$，故**有下界**。则极限为 $\dfrac{5}{3}$。

- $2^{\circ}$　当 $x_{1}=-\dfrac{1}{2}$ 时，$x_{2}=-\dfrac{43}{8}<-2$，故 ***递增***。由于 $f(x)$ 在 $(-\infty,-2)$ 递增、在 $(-2,0)$ 递减，则 $f(x)\leq f(-2)=-2$，故**有上界**。则极限为 $-2$。

## 夹逼准则

!!! tip "适用场景与思路"
    某些数列**单调性、有界性都很难判断**，甚至**根本不单调**。<br>
    思路：先假设极限存在、由递推式求出候选极限值 $a$，再构造 $|x_{n}-a|\leq(\text{某个}\in(0,1))^{n-1}\to 0$，用***夹逼准则***逼出极限。

### 例 1

$x_{1}=1$，$x_{n+1}=\dfrac{1}{x_{n}+1}$，求 $\lim_{n\to\infty}x_{n}$。

- 试算：$x_{2}=\dfrac{1}{2},\ x_{3}=\dfrac{2}{3},\ x_{4}=\dfrac{3}{5},\ x_{5}=\dfrac{5}{8}$（**无单调性**，Fibonacci 比值）。
- 候选极限：$a=\dfrac{1}{1+a}\Rightarrow a^{2}+a-1=0\Rightarrow a=\dfrac{\sqrt{5}-1}{2}$。

**证明**：

$$|x_{n}-a|=\left|\frac{1}{1+x_{n-1}}-\frac{1}{1+a}\right|=\left|\frac{x_{n-1}-a}{(1+x_{n-1})(1+a)}\right|$$

由于 $x_{n+1}=\dfrac{1}{1+x_{n}}\leq 1$，又 $x_{n}\leq 1\Rightarrow x_{n+1}=\dfrac{1}{1+x_{n}}\geq\dfrac{1}{2}$，故 $\dfrac{1}{2}\leq x_{n}\leq 1$。从而 $(1+x_{n-1})(1+a)\geq\dfrac{3}{2}\cdot\dfrac{3}{2}=\dfrac{9}{4}$，于是

$$|x_{n}-a|\leq\frac{4}{9}\,|x_{n-1}-a|\leq\cdots\leq\left(\frac{4}{9}\right)^{n-1}|x_{1}-a|\to 0$$

由夹逼准则，$\lim_{n\to\infty}x_{n}=\dfrac{\sqrt{5}-1}{2}$。$\blacksquare$

!!! abstract "目的"
    把误差控制成 $(\underbrace{\text{小于}1,\ \text{大于}0}_{\in(0,1)})^{n-1}\to 0$ 的形式，即为夹逼的**目的**。

### 例 2（$n$ 次根号的最大值结论）

设 $A=\max\{a_{1},a_{2},a_{3},\ldots,a_{m}\}$，且 $a_{k}>0\,(k=1,2,\ldots,m)$，证：

$$\lim_{n\to\infty}\sqrt[n]{a_{1}^{n}+a_{2}^{n}+\cdots+a_{m}^{n}}=A$$

**证明**（夹逼）：

$$\underbrace{A=\sqrt[n]{A^{n}}}_{①}\;\leq\;\sqrt[n]{a_{1}^{n}+\cdots+a_{m}^{n}}\;\leq\;\underbrace{\sqrt[n]{\,\underbrace{A^{n}+\cdots+A^{n}}_{m\ \text{项}}\,}=A\sqrt[n]{m}}_{②}$$

由于 $n\to\infty$ 时 $\sqrt[n]{m}\to 1$，故由夹逼准则原式 $=A$。$\blacksquare$

### 例 3

求 $\lim_{n\to\infty}x_{n}$，$x_{n+1}=\dfrac{1+x_{n}}{1+x_{n}^{2}}$。

- 候选极限：$a=\dfrac{1+a}{1+a^{2}}\Rightarrow a^{3}=1\Rightarrow a=1$。

**证明**：

$$|x_{n}-1|=\left|\frac{1+x_{n-1}}{1+x_{n-1}^{2}}-1\right|=\left|\frac{x_{n-1}}{1+x_{n-1}^{2}}\right|\cdot|x_{n-1}-1|$$

令 $g(x)=\dfrac{x}{1+x^{2}}$，$g'(x)=\dfrac{1-x^{2}}{(1+x^{2})^{2}}$，在 $(0,1)$ 递增、$(1,+\infty)$ 递减，则 $g(x)\leq g(1)=\dfrac{1}{2}$。从而

$$|x_{n}-1|\leq\frac{1}{2}|x_{n-1}-1|\leq\cdots\leq\left(\frac{1}{2}\right)^{n-1}|x_{1}-1|\to 0$$

由夹逼准则，$\lim_{n\to\infty}x_{n}=1$。$\blacksquare$

## 重要结论（$n$ 次根号）

!!! success "常用极限"

    - $\lim_{n\to\infty}\sqrt[n]{f(n)}=1$（$f(n)$ 为多项式等"非指数级"增长）
    - $\lim_{n\to\infty}\sqrt[n]{a_{1}^{n}+a_{2}^{n}+\cdots+a_{m}^{n}}=\max\{a_{1},a_{2},\ldots,a_{m}\}$（$a_{k}>0$）

^nth-root-limits

## Summary

!!! abstract "三大基本方法"
    判定数列极限**存在性**的三大基本方法：

    1. ***单调有界原理***
    2. ***夹逼定理***
    3. ***拉链定理***（奇、偶子列收敛于同一极限）

## 拓展 Extensions

### ① 拉链定理（子列法）

!!! note "拉链定理（Subsequence Theorem）"
    数列 $\{x_{n}\}$ 收敛于 $L$ $\iff$ 其**奇子列** $\{x_{2k-1}\}$ 与**偶子列** $\{x_{2k}\}$ **都收敛且极限同为** $L$。<br>
    适用：递推 $x_{n+1}=f(x_{n})$ 中 $f$ ***单调递减***，导致数列振荡（不单调），但奇、偶子列各自单调。

**例**（即 夹逼准则 例 1 的子列法重做）：$x_{1}=1,\ x_{n+1}=\dfrac{1}{1+x_{n}}$。

- $f(x)=\dfrac{1}{1+x}$ 单调***递减***，故复合 $h(x)=f(f(x))=\dfrac{1+x}{2+x}$ 单调***递增***（$h'(x)=\dfrac{1}{(2+x)^{2}}>0$）。
- 奇子列 $x_{1}=1,\ x_{3}=\dfrac{2}{3},\ x_{5}=\dfrac{5}{8},\ldots$ 单调**递减有下界**；偶子列 $x_{2}=\dfrac{1}{2},\ x_{4}=\dfrac{3}{5},\ x_{6}=\dfrac{8}{13},\ldots$ 单调**递增有上界**；二者皆收敛。
- 两子列极限都满足 $h(L)=L\Rightarrow L^{2}+L-1=0\Rightarrow L=\dfrac{\sqrt{5}-1}{2}$，**极限相同**。由拉链定理，$\lim_{n\to\infty}x_{n}=\dfrac{\sqrt{5}-1}{2}$。$\blacksquare$

### ② Stolz 定理（Stolz–Cesàro）

!!! note "Stolz 定理（$\frac{*}{\infty}$ 型）"
    设 $\{b_{n}\}$ ***严格单调递增*** 且 $b_{n}\to+\infty$。若

    $$\lim_{n\to\infty}\frac{a_{n}-a_{n-1}}{b_{n}-b_{n-1}}=L\quad(L\ \text{有限或}\ \pm\infty),$$

    则

    $$\lim_{n\to\infty}\frac{a_{n}}{b_{n}}=L.$$

    可视作数列版的「洛必达」。

#### 例 1（Cesàro 均值）

若 $\lim_{n\to\infty}a_{n}=a$，则 $\lim_{n\to\infty}\dfrac{a_{1}+\cdots+a_{n}}{n}=a$。取 $b_{n}=n$（严格增 $\to\infty$）：

$$\frac{(a_{1}+\cdots+a_{n})-(a_{1}+\cdots+a_{n-1})}{n-(n-1)}=\frac{a_{n}}{1}\to a$$

#### 例 2

$\lim_{n\to\infty}\dfrac{1^{k}+2^{k}+\cdots+n^{k}}{n^{k+1}}=\dfrac{1}{k+1}\ (k\in\mathbb{N})$。取 $a_{n}=\sum_{j=1}^{n}j^{k},\ b_{n}=n^{k+1}$：

$$\frac{a_{n}-a_{n-1}}{b_{n}-b_{n-1}}=\frac{n^{k}}{n^{k+1}-(n-1)^{k+1}}\xrightarrow{n\to\infty}\frac{n^{k}}{(k+1)n^{k}}=\frac{1}{k+1}$$

!!! tip "与本节「均值」呼应"
    单调有界·例 1 注里提到的*均值不等式*，与这里的*均值极限*（Cesàro / Stolz）是两条常见的"均值"考点，勿混。

### ③ 方法选择 & 易错点

!!! tip "方法选择（决策提示）"

    - 递推 $x_{n+1}=f(x_{n})$，$f$ **单调递增** $\to$ 数列单调，配有界 $\Rightarrow$ ***单调有界***。
    - $f$ **单调递减**（数列振荡）$\to$ 看 $f\circ f$ 或 ***拉链定理***（奇偶子列）。
    - 单调性难判但能估误差 $|x_{n}-a|$ $\to$ ***夹逼***，把误差压成 $r^{\,n-1}\ (r\in(0,1))$。
    - 和式 / 均值 / $\dfrac{\text{幂和}}{\text{幂}}$ $\to$ ***Stolz***。
    - $1^{\infty}$ $\to$ 凑 $e$；$\sqrt[n]{\text{和}}$ $\to$ 取 $\max$ $+$ 夹逼。

!!! warning "易错点"

    - ***先证存在，再求值***：直接令 $\lim x_{n}=a$ 代入求 $a$，只说明"**若**收敛则极限是谁"，**未证收敛不算完**（递推题最常见扣分点）。
    - 用 $f$ 的单调性推数列单调时，注意 $f$ **递减会反转**单调性，数列可能振荡 $\to$ 转 $f\circ f$ 或拉链。
    - 夹逼的上、下界数列必须**收敛到同一极限**。
    - Stolz 要求 $\{b_{n}\}$ **严格单调且趋于无穷**，否则不可用。
    - $1^{\infty}$ 型**不能**"底 $\to 1$ 故极限为 $1$"，必须凑 $e$。

### ④ 重要结论补证 & $1^{\infty}$ 变式练习

**补证 $\lim_{n\to\infty}\sqrt[n]{f(n)}=1$**（$f$ 为正系数多项式，$\deg f=d$）：存在常数 $C>0$ 与 $N$，使 $n\geq N$ 时 $1\leq f(n)\leq C n^{d}$，故

$$1\leq\sqrt[n]{f(n)}\leq\sqrt[n]{C}\,\big(\sqrt[n]{n}\big)^{d}\to 1\cdot 1^{d}=1$$

其中 $\sqrt[n]{C}\to 1$、$\sqrt[n]{n}=e^{\frac{\ln n}{n}}\to e^{0}=1$。由夹逼得证。另一条 $\sqrt[n]{a_{1}^{n}+\cdots+a_{m}^{n}}\to\max$ 的证明见上文 重要结论（夹逼·例 2）。

!!! question "$1^{\infty}$ / 递推 变式练习（先自己做）"

    1. $\displaystyle\lim_{n\to\infty}\left(\frac{n+3}{n-1}\right)^{n}=\ ?$
    2. $\displaystyle\lim_{n\to\infty}\left(\cos\frac{1}{n}\right)^{n^{2}}=\ ?$
    3. $x_{1}=2,\ x_{n+1}=\dfrac{1}{2}\!\left(x_{n}+\dfrac{2}{x_{n}}\right)$，求 $\lim_{n\to\infty}x_{n}$。

??? success "答案"

    1. $\left(1+\dfrac{4}{n-1}\right)^{n}\to e^{4}$。
    2. $\cos\dfrac{1}{n}\approx 1-\dfrac{1}{2n^{2}}$，故 $\left(1-\dfrac{1}{2n^{2}}\right)^{n^{2}}\to e^{-1/2}$。
    3. 牛顿迭代求 $\sqrt{2}$：由均值不等式 $x_{n}\geq\sqrt{2}$，且 $x_{n+1}-x_{n}=\dfrac{2-x_{n}^{2}}{2x_{n}}\leq 0$，***递减有下界*** $\Rightarrow$ 极限 $L=\dfrac{1}{2}\!\left(L+\dfrac{2}{L}\right)\Rightarrow L=\sqrt{2}$。
