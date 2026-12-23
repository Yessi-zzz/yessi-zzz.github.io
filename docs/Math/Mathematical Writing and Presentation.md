---
tags:
  - math
  - writing
  - presentation
  - tools
date: 2026-06-29
---

!!! abstract "用途 (Overview)"
    数学**论文写作**与**学术演讲**的常用英文表达（可直接套用的句型）+ 背后的技巧与法则。<br>
    排版约定：**英文句型** — 中文说明；数学符号一律用 $...$ 包裹。<br>
    心法一句话：***Write for the reader, speak for the listener.*** 写作把逻辑写死、演讲把动机讲活。

## 一、数学论文写作 (Mathematical Writing)

### 1. 引言与动机 (Introduction & Motivation)

- *In this paper, we study / investigate / establish …* — 开门见山交代主题。
- *The main goal of this paper is to show that …* — 点明主结果。
- *It is well known that …* — 引入公认背景（后接引用）。
- *A natural question is whether …* — 抛出核心问题。
- *Motivated by …, we consider …* — 说明动机来源。
- *Our main result can be stated as follows.* — 引出定理陈述。
- *The paper is organized as follows. In Section 2 we …; in Section 3 we …* — 结构预告（几乎必写）。

### 2. 定义 (Definitions)

!!! note "✏️ + Definition"
    写定义的通用句型：*A set $S$ is said to be **compact** if every open cover has a finite subcover.*

    - *We say that … if …* / *… is called … if …* / *By … we mean …*
    - *Throughout this paper, we assume / fix / denote …* — 设定全局约定。
    - *Unless otherwise stated, … denotes …* — 记号声明。

- **先定义后使用**：任何符号 $x,\varepsilon,f$ 首次出现都要交代类型（*let $\varepsilon>0$*, *let $f\colon X\to Y$ be continuous*）。

### 3. 定理、引理、命题 (Theorems / Lemmas / Propositions)

- **Theorem**（定理）：核心结论。**Lemma**（引理）：为定理服务的辅助结论。**Proposition**（命题）：次要但独立的结果。**Corollary**（推论）：由定理直接得到。**Remark**（注记）：补充说明。
- 陈述句型：*Let $X$ be … . Then $Y$.* / *Suppose that … . Then … .* / *If … , then … .*
- *The following are equivalent:* $(1)\dots\ (2)\dots\ (3)\dots$ — 等价命题（缩写 **TFAE**）。

### 4. 证明用语 (Proof Phrases)

#### 开头 (Opening)

- *Proof.* / *We argue by contradiction.* / *We proceed by induction on $n$.*
- *Without loss of generality, we may assume …* — 缩写 **WLOG**，去掉对称/无关情形。
- *It suffices to show that …* — 把目标归约到更小的命题（极常用）。
- *Fix $\varepsilon>0$. We will find $\delta>0$ such that …* — $\varepsilon$–$\delta$ 起手式。

#### 逻辑连接 (Logical flow)

- *Hence / Thus / Therefore / It follows that …* — 因此（结论）。
- *Since / Because / As … , we have …* — 因为（理由）。
- *Indeed, …* — "事实上"，展开上一句的理由。
- *Conversely, …* — 反过来（证等价的另一方向）。
- *On the one hand … ; on the other hand …* — 一方面…另一方面…。
- *Combining $(1)$ and $(2)$, we obtain …* — 合并已有结果。
- *Recall that …* — 提醒读者已知事实。

#### 常见手法 (Standard techniques)

- **Cases（分类讨论）**：*We distinguish two cases. Case 1: … . Case 2: … .*
- **Contradiction（反证）**：*Suppose, for contradiction, that … . This contradicts … , a contradiction.*
- **Induction（归纳）**：*Base case: … . Inductive step: assume the claim holds for $n$; we show it for $n+1$.*
- **Construction（构造）**：*Define … . We claim that this … has the desired property.*

#### 结束 (Ending)

- *This completes the proof.* / *as desired.* / *which is what we wanted to show.*
- 结束符号：$\square$（空心）或 $\blacksquare$（实心），LaTeX 里 `\qed` / `\blacksquare`。

### 5. 引用公式与结果 (Referencing)

- *by $(3.2)$* / *from Equation $(1)$* / *by Theorem 2.1* / *in view of Lemma 3* — 引用编号。
- *as shown above / below* — 如上/下所示。
- *see [Rudin, Thm 7.16]* — 引用文献（书名 + 定理号）。

### 6. 结论与展望 (Conclusion & Future Work)

- *In summary, we have shown that …* — 总结主结果。
- *These results suggest that …* — 结果的启示。
- *It would be interesting to extend this to …* — 未来方向。
- *We leave this as an open problem.* — 留作公开问题。

## 二、学术演讲 (Mathematical Presentations)

### 1. 开场与提纲 (Opening & Outline)

- *Thank you for the introduction. Today I'll talk about …*
- *Let me start with some motivation / background.*
- *Here is the outline of my talk: first …, then …, and finally …*
- *The main message of this talk is: …* — 一句话主旨（强烈推荐）。

### 2. 过渡 (Transitions)

- *Let's move on to …* / *This brings us to …* / *With that in mind, …*
- *Before I state the theorem, let me build some intuition.*
- *So far we've seen … . Now I want to …*
- *Let me come back to the question I raised at the beginning.*

### 3. 呈现结果与直觉 (Results & Intuition)

- *Here is our main result.* / *Roughly speaking, it says that …*
- *The intuition behind this is …* / *The key idea is …*
- *To see why, consider the following example.*
- *You can think of $X$ as …* — 打比方降低理解门槛。
- *The hard part of the proof is … ; the rest is routine.*

### 4. 黑板与记号 (Board & Notation)

- *Let me write this down.* / *I'll denote this by $\alpha$.*
- *Bear with me for the notation.* — 记号有点多，请耐心。
- *For simplicity, I'll drop the subscript.* — 为简洁省去下标。
- 符号读法见 [五、数学符号读法 (Reading Math Symbols Aloud)](#reading-math-symbols-aloud)。

### 5. 应对提问 (Handling Questions)

- *That's a great question.* — 缓冲 + 显得从容。
- *Let me make sure I understand your question. You're asking whether …?* — 复述确认。
- *Good point — I'll come back to that in a few slides.* — 暂缓。
- *I don't know the answer off the top of my head, but my guess is …* — 诚实但给方向。
- *I'm not sure that's true in general; it holds at least when …* — 谨慎限定。

### 6. 时间与收尾 (Timing & Closing)

- *In the interest of time, let me skip the details and just state …*
- *To wrap up, let me summarize the main points.*
- *That's all I have. Thank you! I'm happy to take questions.*

## 三、写作技巧与法则 (Writing Principles)

!!! tip "💡 + 通用法则 (General rules)"

    - ***Define before you use.*** 任何符号先声明类型再使用。
    - ***One idea per sentence.*** 一句话只讲一件事，长证明拆成小步。
    - ***Use "we", present tense.*** 数学惯用 *we show / it follows*，主要用一般现在时。
    - ***Words carry the logic, symbols carry the objects.*** 逻辑关系用英文词（*hence, since, if*），别滥用 $\Rightarrow,\therefore$ 当连词。
    - ***State the target first.*** 每段先说"要证什么"，再展开。
    - ***Be consistent.*** 同一对象全篇同一记号；$\varepsilon$ 永远是小正数。

!!! warning "⚠️ + 易犯错误 (Common pitfalls)"

    - 句子以数学符号开头：写 *Note that $f$ is …*，别写 *$f$ is …* 直接顶格接上一句。
    - 用 $\Rightarrow$ 代替 "therefore" 塞进正文句子里（正式写作应少用）。
    - "显然 (clearly / obviously)"滥用——只有真显然才用，否则给一句理由。
    - 记号与自然语言混排歧义：*Since $x>0, y<0$…* 应加词 *Since $x>0$ and $y<0$, …*。

## 四、演讲技巧与法则 (Presentation Principles)

!!! tip "💡 + 法则 (Rules)"

    - ***One main message.*** 全场只让听众记住一件事，反复回扣。
    - ***Motivate before you formalize.*** 先讲为什么值得做，再上定义定理。
    - ***Don't put full proofs on slides.*** 幻灯片给"想法"，细节口头带过或留 appendix。
    - ***Know your audience.*** 面向非专家多给图与例子，专家可加速。
    - ***Signpost constantly.*** 时刻告诉听众"我们在哪、下一步去哪"。
    - ***Board technique.*** 边写边说、字够大、写完停顿让听众抄。
    - ***Rehearse for time.*** 宁可少讲一个结果，也不要超时赶场。

## 五、数学符号读法 (Reading Math Symbols Aloud)

!!! example "为什么重要"
    演讲、答疑、口试时必须能把符号"念"出来。下面按类别给英文读法。

### 逻辑与集合 (Logic & Sets)

- $\forall x$ — "for all $x$" / "for every $x$"
- $\exists x$ — "there exists an $x$" / "for some $x$"；$\exists!\,x$ — "there exists a **unique** $x$"
- $\neg P$ — "not $P$"；$P\land Q$ — "$P$ and $Q$"；$P\lor Q$ — "$P$ or $Q$"
- $P \Rightarrow Q$ — "$P$ implies $Q$" / "if $P$ then $Q$"
- $P \iff Q$ — "$P$ if and only if $Q$"（缩写 **iff**）
- $x \in A$ — "$x$ is in / belongs to $A$"；$x\notin A$ — "$x$ is not in $A$"
- $A \subseteq B$ — "$A$ is a subset of $B$"；$A\subsetneq B$ — "a **proper** subset"
- $A \cup B$ — "$A$ union $B$"；$A \cap B$ — "$A$ intersect $B$"；$A\setminus B$ — "$A$ minus $B$"
- $\varnothing$ — "the empty set"；$A\times B$ — "$A$ cross $B$" (Cartesian product)
- $|A|$ — "the cardinality / size of $A$"
- $\mathbb{N},\mathbb{Z},\mathbb{Q},\mathbb{R},\mathbb{C}$ — "the naturals / integers / rationals / reals / complex numbers"

### 运算与关系 (Operators & Relations)

- $a+b$ "plus"，$a-b$ "minus"，$a\cdot b$ 或 $ab$ "times"，$a/b$ "over" / "divided by"
- $\pm$ "plus or minus"；$\mp$ "minus or plus"
- $a=b$ "equals"；$a\neq b$ "is not equal to"
- $a<b$ "less than"；$a\le b$ "less than or equal to"（$>,\ge$ 同理）
- $a\approx b$ "is approximately equal to"；$a\equiv b$ "is identically equal / congruent to"
- $a\propto b$ "is proportional to"；$a\sim b$ "is asymptotic to / scales like"
- $a\ll b$ "much less than"；$a\gg b$ "much greater than"
- $:=$ "is defined to be"；$\mapsto$ "maps to"；$f\colon X\to Y$ "$f$ from $X$ to $Y$"
- $|x|$ "the absolute value of $x$"；$\|x\|$ "the norm of $x$"
- $\lfloor x\rfloor$ "the floor of $x$"；$\lceil x\rceil$ "the ceiling of $x$"
- $n!$ "$n$ factorial"；$\binom{n}{k}$ "$n$ choose $k$"
- $a\mid b$ "$a$ divides $b$"；$a\equiv b \pmod n$ "$a$ is congruent to $b$ modulo $n$"
- $\langle u,v\rangle$ "the inner product of $u,v$"；$u\cdot v$ "$u$ dot $v$"；$u\times v$ "$u$ cross $v$"
- $f\circ g$ "$f$ composed with $g$" / "$f$ after $g$"
- $a\oplus b$ "direct sum / XOR"；$a\otimes b$ "$a$ tensor $b$"

### 幂、根、上下标 (Powers, Roots, Indices)

- $x^{2}$ "$x$ squared"；$x^{3}$ "$x$ cubed"；$x^{n}$ "$x$ to the $n$ / to the power $n$"
- $x^{-1}$ "$x$ inverse / to the minus one"
- $\sqrt{x}$ "the (square) root of $x$"；$\sqrt[n]{x}$ "the $n$-th root of $x$"
- $x_i$ "$x$ sub $i$"；$x_{ij}$ "$x$ sub $i$ $j$"
- $\dfrac{a}{b}$ "$a$ over $b$"；$\dfrac{dy}{dx}$ "d y d x" / "the derivative of $y$ with respect to $x$"
- $A^{T}$ "$A$ transpose"；$A^{-1}$ "$A$ inverse"；$A^{*}$ "$A$ star / adjoint"

### 微积分与分析 (Calculus & Analysis)

- $\sum_{n=1}^{\infty}a_{n}$ "the sum from $n$ equals one to infinity of $a$ sub $n$"
- $\prod$ "the product"；$\lim_{x\to a}$ "the limit as $x$ approaches $a$"
- $\int_{a}^{b}f\,dx$ "the integral from $a$ to $b$ of $f$, d x"；$\oint$ "the contour integral"
- $\iint,\iiint$ "the double / triple integral"
- $\to$ "tends to / approaches"；$\infty$ "infinity"
- $f'(x)$ "$f$ prime of $x$"；$f''$ "$f$ double prime"；$\dot{x}$ "$x$ dot"
- $\partial$ "partial"（$\partial f/\partial x$ "partial $f$ partial $x$"）
- $\nabla f$ "grad / del $f$"；$\nabla\cdot F$ "divergence of $F$"；$\nabla\times F$ "curl of $F$"

### 记号装饰 (Decorations / Accents)

- $\bar{x}$ "$x$ bar"；$\hat{x}$ "$x$ hat"；$\tilde{x}$ "$x$ tilde"；$x'$ "$x$ prime"；$x^{*}$ "$x$ star"
- $\vec{v}$ 或 $\mathbf{v}$ "the vector $v$"
- $\overline{AB}$ "the segment $AB$"；$\overrightarrow{AB}$ "the vector from $A$ to $B$"

### 几何与其它 (Geometry & Misc)

- $\angle ABC$ "the angle $ABC$"；$\perp$ "is perpendicular to"；$\parallel$ "is parallel to"
- $\cong$ "is congruent to"；$\sim$ "is similar to"
- $\therefore$ "therefore"；$\because$ "because"
- $\cdots$ "dot dot dot / and so on"；$\ldots$ "ellipsis"
- $\square$ / $\blacksquare$ — "Q.E.D. / this completes the proof"

### 希腊字母 (Greek Letters, 近似读音)

- $\alpha$ AL-fa · $\beta$ BAY-ta · $\gamma$ GAM-a · $\delta$ DEL-ta · $\epsilon$ EP-si-lon
- $\zeta$ ZAY-ta · $\eta$ AY-ta · $\theta$ THAY-ta · $\iota$ eye-OH-ta · $\kappa$ KAP-a
- $\lambda$ LAM-da · $\mu$ "mew" · $\nu$ "new" · $\xi$ "ksee / zigh" · $\pi$ "pie"
- $\rho$ "row" · $\sigma$ SIG-ma · $\tau$ "taw / tow" · $\phi$ "fie / fee" · $\chi$ "kigh (like *kite*)"
- $\psi$ "sigh / p-sigh" · $\omega$ oh-MAY-ga
- 大写常用：$\Gamma,\ \Delta,\ \Theta,\ \Lambda,\ \Xi,\ \Pi,\ \Sigma,\ \Phi,\ \Psi,\ \Omega$

## 六、完整范例 (A Worked Template)

!!! example "样板：定理陈述 + 证明（把上文句型串起来）"
    **Theorem.** *$\sqrt{2}$ is irrational.*

    **Proof.** Suppose, for contradiction, that $\sqrt{2}$ is rational. Then we may write $\sqrt{2}=\dfrac{p}{q}$ with $p,q\in\mathbb{Z}$, $q\neq0$, and, without loss of generality, $\gcd(p,q)=1$. Squaring gives $p^{2}=2q^{2}$, so $p^{2}$ is even; hence $p$ is even, say $p=2k$. Substituting, $2q^{2}=4k^{2}$, so $q^{2}=2k^{2}$, and therefore $q$ is even as well. But then $2\mid\gcd(p,q)$, contradicting $\gcd(p,q)=1$. This contradiction completes the proof. $\blacksquare$

- 用到的句型：*Suppose, for contradiction* → *we may write* → *without loss of generality* → *hence / therefore* → *This contradiction completes the proof* + 结束符 $\blacksquare$。

## 七、LaTeX 排版约定 (LaTeX Conventions)

- **定理环境**（`amsthm`）：`\newtheorem{theorem}{Theorem}`、`\newtheorem{lemma}[theorem]{Lemma}`；证明用 `\begin{proof} … \end{proof}`（自动补 $\square$）。
- **公式对齐**：`equation`（单行带号）、`align` / `align*`（多行，`&` 对齐点、`\\` 换行）。
- **公式内插字**：`\text{…}`，如 `$x_n>0 \text{ for all } n$`。
- **自适应括号**：`\left( … \right)`、`\left[\ \right]`、`\left\{\ \right\}`。
- **字体**：`\mathbb{R}`（黑板粗）、`\mathcal{F}`（花体）、`\mathbf{v}`（粗体向量）、`\mathrm{d}x`（正体微分）。
- **命名算子**：`\operatorname{rank}`，或前导声明 `\DeclareMathOperator{\rank}{rank}`。
- **函数箭头**：`f\colon X\to Y`（用 `\colon` 而非 `:`，间距更好）。
- **交叉引用**：`\label{eq:key}` 配 `\eqref{eq:key}`、`\ref{}`、`\cite{}`。
- **标点**：句末标点放在**行间公式内部**（`\]` 之前），正文才连贯。
- **省略号**：列表 `\ldots`（$1,\ldots,n$），运算 `\cdots`（$a_1+\cdots+a_n$）。

```latex
\begin{align}
  (a+b)^2 &= a^2 + 2ab + b^2 \\
          &= a^2 + b^2 + 2ab .
\end{align}
```

## 八、审稿、Rebuttal 与学术 Email

**回复审稿意见 (author response / rebuttal)**

- *We thank the referee for the careful reading and constructive comments.*
- *We have revised the manuscript accordingly; changes are highlighted in blue.*
- *As suggested, we now … (see Section 3).*
- *We respectfully disagree, for the following reason: …*
- *We have clarified this point and added a reference.*

**撰写审稿报告 (writing a referee report)**

- *The paper studies … . The results are interesting and, to my knowledge, new.*
- *Major comments: … Minor comments: …*
- *I recommend acceptance after minor / major revisions.*

**学术 email (to advisor / collaborator)**

- *I hope you are doing well.*
- *I am writing to ask whether … / to follow up on …*
- *Please find attached the draft; I would greatly appreciate your feedback.*
- *Thank you for your time and consideration. Best regards, …*

## 九、Beamer 幻灯片模板 (Beamer Talk Skeleton)

!!! note "✏️ + 一场 ~20 分钟 talk 的骨架"

    1. **Title** — 题目、作者、机构
    2. **Outline** — 3–4 条提纲
    3. **Motivation / Problem** — 为什么重要（图 $>$ 公式）
    4. **Main Result** — 一条核心 Theorem（口头讲直觉）
    5. **Idea of Proof** — 只讲关键一步，细节略
    6. **Example / Picture** — 一个具体例子落地
    7. **Conclusion & Future Work**
    8. **Thank you + References**

- 法则：***one idea per slide***；用 `\pause` / overlay 分步显示；`\frametitle` 一句话概括本页；幻灯片上**公式尽量少**，细节留给口头。

```latex
\begin{frame}{Main Result}
  \begin{theorem}
    If $f$ is continuous on $[a,b]$, then $f$ attains its maximum.
  \end{theorem}
  \pause
  \emph{Idea:} compactness $+$ continuity.
\end{frame}
```

## 十、速查 Cheat Sheet

!!! abstract "万能三句"

    - 写作归约：***It suffices to show that …***（把大问题变小）
    - 写作省力：***Without loss of generality, we may assume …***（去对称情形）
    - 演讲主旨：***The main message of this talk is …***（一句话点题）
