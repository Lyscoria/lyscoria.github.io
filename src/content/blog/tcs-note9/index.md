---
title: 'TCS 入门 | 复杂性理论专题 I: 近似与随机'
publishDate: 2026-12-15 20:42:20
description: 'TCS 个人笔记摘录'
tags:
  - 'TCS'
  - '数学'
heroImage: { src: '../tcs-note9/yuuki4.png', color: '#B4C6DA' }
language: '中文'
---

理论计算机科学基础（2026Fall）个人笔记。

## 近似算法

近似算法与**优化问题**相关，即给定 $x$，求最优的 $y$，比如以前讨论过的顶点覆盖问题

$$
\textsf{VERTEX-COVER} = \{\langle G,k\rangle \mid G\text{ 中存在 }k\text{-顶点覆盖}\}
$$

这是一个判定问题，其对应的优化问题就是：输入 $\langle G\rangle$，求 $G$ 最小（顶点数最少）的顶点覆盖。我们之前证明过 $\textsf{VERTEX-COVER} \in \textsf{NP-complete}$，不知道是否有多项式时间的算法，但是，我们可以给出一个多项式时间的算法，它求出的顶点覆盖大小不超过最小顶点覆盖大小的 $2$ 倍，这样的算法就称为 $2$-近似算法。

一般地，如果算法给出多项式时间近似解 $\text{AA}$，最优解为 $\text{OPT}$，定义
$$
\alpha = \max\left\{\frac{\text{AA}}{\text{OPT}}, \frac{\text{OPT}}{\text{AA}}\right\} \ge 1
$$
称为**近似比**，满足近似比要求的多项式时间算法就称为 $\alpha$-**近似算法**。

对于上面的问题，我们可以给出一个贪心算法。先选择图中的一条边，之后不断选择与之前选过的边没有公共顶点的边，直到没有边可以选择。这样，我们就得到了一个极大匹配 $M$（匹配：边的集合，其中任意两条边没有公共顶点），此时选择的所有边的顶点构成了顶点覆盖（否则还能继续选择边）。同时，由于 $M$ 是一个匹配，覆盖 $M$ 中的边至少需要选择 $|M|$ 个顶点，故最小顶点覆盖的大小至少是 $|M|$；我们选择的顶点个数为 $2|M|$，因此这个算法能做到 $2$ 的近似比。

> 实际上已经证明了，顶点覆盖问题是否有更优的近似算法是 NP-hard 的。对任意 ε > 0，如果存在 (2-ε)-近似算法，那么 P=NP。

上面是一个最小化问题，下面来看一个最大化问题。把图的顶点分成不相交的两部分，顶点分属两边的边称作割边。有最大割问题：给定图 $G$，求割边数的最大值。

这个问题同样有 $2$-近似算法，此时的近似比 $2$ 表示给出的近似解不小于最优解的 $1/2$。算法思路是局部改进（也叫局部搜索），先随便把图分成两部分，如果一个顶点连接的非割边数大于割边数，就把它移动到另一部分，直到不能移动为止。最终得到的割边集合记作 $C$，此时每个顶点连接的割边数都大于非割边数。此时，
$$
|C| = \frac{1}{2}\sum_{v \in V} d_\text{割}(v) \ge \frac{1}{2}\sum_{v \in V} \frac{1}{2}d(v) = \frac{1}{2}\frac{1}{2}\sum_{v \in V}d(v) = \frac{1}{2}|E|
$$
而最优解不可能超过边数 $|E|$，因为近似比为 $2$。

近似算法也有各种分类：
- 完全多项式时间近似方案 $\textsf{FPTAS}$，$\text{poly}(n, 1/\varepsilon)$ 时间，$1 + \varepsilon$ 近似比。典型代表是背包问题。
- 多项式时间近似方案 $\textsf{PTAS}$，$n^{f(1/\varepsilon)}$ 时间，$1 + \varepsilon$ 近似比。
- 常数近似比 $\textsf{APX}$。典型代表是上面的两个例子。
- 对数近似比 $\textsf{logAPX}$。典型代表是集合覆盖问题，顶点覆盖问题是它的特例，能做到常数近似比。
- 多项式近似比 $\textsf{polyAPX}$。典型代表是最大团问题。

近似算法也能建立归约，证明一些问题的难近似性，不过本门课对于近似算法点到为止，不再展开更深入的讨论。

## 随机算法

### 概率图灵机

**概率图灵机** PrTM 是一种非确定性图灵机，它的非确定步称为抛硬币步，抛硬币有等概率的 $0$ 和 $1$ 两种结果，产生两个不同分支。接受概率

$$
\Pr[M\text{ 接受 }w] = \sum_{b\text{ 是接受分支}}\Pr[b]
$$

其中 $\Pr[b] = 2^{-k}$，$k$ 是分支 $b$ 中抛硬币的次数。

概率图灵机可以认为是在普通图灵机模型上新增一条单向只读纸带作为随机数源，事先在这条纸带上生成好一个 01 随机串，图灵机每次抛硬币时去该纸带上读取一位随机数。

除了常规的接受拒绝，可以允许一定的**错误概率**：如果 $x \in L \Rightarrow \Pr[M$ 接受 $x] \ge 1 - \varepsilon$，$x \notin L \Rightarrow \Pr[M$ 接受 $x] \le \varepsilon$，就称 $M$ 以错误概率 $\varepsilon$ 判定 $L$。

### 概率复杂性类

常见的概率复杂性类如下：

- $\textsf{PP}$，即 Probabilistic Polynomial-time，多项式时间图灵机接受概率 $\ge 1/2$ 则接受，$< 1/2$ 则拒绝。
- $\textsf{BPP}$，即 Bounded-error PP，多项式时间图灵机接受概率 $\ge 2/3$ 则接受，$< 1/3$ 则拒绝。（注意这个类和下面的一些类是“带 Promise”的，可以认为我们讨论它的时候带有“接受概率要么 $\ge 2/3$ 要么 $<1/3$”这个前提。）
- $\textsf{RP}$，即 Randomized Polynomial-time，多项式时间图灵机接受概率 $\ge 1/2$ 则接受，$=0$ 则拒绝。
- $\textsf{coRP}$，多项式时间图灵机接受概率 $=1$ 则接受，$\le 1/2$ 则拒绝。
- $\textsf{ZPP}$，即 Zero-error PP，图灵机期望运行时间是多项式，接受概率 $=1$ 则接受，$=0$ 则拒绝。还有另一种等价的定义，运行时间是多项式，但是允许接受、拒绝和第三种输出“不知道”。

有时把前四种称作蒙特卡洛型算法，最后一种称作拉斯维加斯型算法。它们的基本关系是：

$$
\begin{aligned}
\textsf{P} &\subseteq \textsf{ZPP} \\
&= \textsf{RP} \cap \textsf{coRP} \\
&\subseteq \textsf{RP} \cup \textsf{coRP} \\
&\subseteq \textsf{BPP} \\
&\subseteq \textsf{PP} \\
&\subseteq \textsf{PSPACE}
\end{aligned}
$$

$\textsf{ZPP} = \textsf{RP} \cap \textsf{coRP}$ 的原因是：把 $\textsf{ZPP}$ 中回答“不知道”的问题修改成回答接受或拒绝，就分别得到了 $\textsf{RP}$ 和 $\textsf{coRP}$；反过来，在 $\textsf{RP}$ 拒绝而 $\textsf{coRP}$ 接受时回答“不知道”，就得到了 $\textsf{ZPP}$。其他包含关系都比较显然。

如果考虑 $\textsf{NP}$，有 $\textsf{RP} \subseteq \textsf{NP} \subseteq \textsf{PP}$，$\textsf{coRP} \subseteq \textsf{coNP} \subseteq \textsf{PP}$。$\textsf{RP}$ 和 $\textsf{NP}$ 之间的包含关系显然，一个是“有一个接受则接受”，一个是“有一半接受则接受”。$\textsf{NP} \subseteq \textsf{PP}$ 则可以构造计算树：在原计算树旁边加一个等深的计算树，初始时进入二者之一；新的计算树只有一个分支拒绝，其他分支全是接受。此时，只要原计算树中有接受分支，总的接受分支个数就会达到一半，否则达不到一半。

一个重要的猜想是 $\textsf{P} = \textsf{BPP}$。$\textsf{BPP}$ 和 $\textsf{PP}$ 之间是否相等也未知，一般猜想它们不相等，著名的 Toda 定理表明 $\textsf{PH} \subseteq \textsf{P}^\textsf{PP}$，说明 $\textsf{PP}$ 具有很强的能力。

$\textsf{BPP}$ 类有一个特别好的性质，它可以把错误概率压得很低：

**加强引理**（Amplification Lemma）设 $0 < \varepsilon < 1/2$，$M_1$ 是错误概率 $\varepsilon$ 的多项式时间概率图灵机，则对任意多项式 $p(n)$，存在与 $M_1$ 等价的、错误概率 $2^{-p(n)}$ 的多项式时间概率图灵机 $M_2$。

**证明** 思路很直接，就是多次测量。构造 $M_2$，对于输入 $x$：
1. 计算 $k$，计算方法稍后给出；
2. 在 $x$ 上独立模拟 $M_1$ $2k$ 次；
3. 若有至少 $k+1$ 次接受则接受，否则拒绝，

设步骤二模拟的结果序列为 $S$，正确的次数为 $c$，错误的次数为 $w$，$c + w = 2k$。设 $M_1$ 在 $x$ 上的错误概率为 $\varepsilon_x \le \varepsilon < 1/2$，则 $\Pr[S] = \varepsilon_x^w(1-\varepsilon_x)^c$。如果 $M_2$ 对 $x$ 的计算是错误的，那么 $c \le k \le w$，有
$$
\begin{aligned}
\Pr[S] &= \varepsilon_x^w(1-\varepsilon_x)^c \\
&= (\varepsilon_x(1-\varepsilon_x))^c \varepsilon_x^{w-c} \\
&\le (\varepsilon(1-\varepsilon))^c\varepsilon^{w-c} \\
&=\varepsilon^w(1-\varepsilon)^c \\
&=\varepsilon^k(1-\varepsilon)^k\frac{\varepsilon^{w-k}}{(1-\varepsilon)^{k-c}}\\
&=\varepsilon^k(1-\varepsilon)^k\left(\frac{\varepsilon}{1-\varepsilon}\right)^{w-k}\\
&\le \varepsilon^k(1-\varepsilon)^k
\end{aligned}
$$

于是
$$
\begin{aligned}
\Pr[M_2\text{ 在 }x\text{ 上犯错}] &= \sum_{S,c\le k}\Pr[S] \\
&\le 2^{2k}\varepsilon^k(1-\varepsilon)^k \\
&= (4\varepsilon(1-\varepsilon))^k
\end{aligned}
$$

$4\varepsilon(1-\varepsilon) < 1$，因而只要 $k$ 足够大，$M_2$ 的错误概率就可以充分小。只要让 
$(4\varepsilon(1-\varepsilon))^k < 2^{-p(n)}$ 即可，即取
$$
k = \left\lceil -\frac{p(n)}{\log_2 (4\varepsilon(1-\varepsilon))} \right\rceil
$$

**推论** $\textsf{BPP} \subseteq \textsf{PSIZE}$。取 $p(n) = n + 1$，那么使 $M_2$ 犯错误概率不超过 $2^{-(n+1)}$。长度 $n$ 的随机串共有 $2^n$ 个，因此导致 $M_2$ 犯错误的随机串所占比例不可能超过 $2^n \times 2^{-(n+1)} = 1/2$，因此存在随机串让 $M_2$ 在所有输入上不会犯错。将该串硬编码进模拟图灵机的多项式规模电路中即可。

除此之外，加强引理还说明定义 $\textsf{BPP}$ 类时的错误概率 $1/3$ 可以换成任何 $0 < \varepsilon < 1/2$。

### 例子：素数检验

回顾一些知识：

- $\mathbb{Z}_p = \{0,1,2,\dots,p-1\}$，模 $p$ 的剩余类环；
- $\mathbb{Z}_p^* = \{x \in \mathbb{Z}_p \mid \gcd(x,p)=1\}$，模 $p$ 的乘法群；
- 中国剩余定理：如果 $\gcd(p,q)=1$，那么有环同构 $\mathbb{Z}_{pq} \cong \mathbb{Z}_p \times \mathbb{Z}_q$；
- 费马小定理：若 $p$ 是素数，$a \in \mathbb{Z}_p \backslash \{0\}$，则 $a^{p-1} \equiv 1 \pmod{p}$；

我们借助费马小定理进行素数检验：如果 $a^{p-1} \equiv 1 \pmod{p}$，就说 $p$ 通过了 $a$ 处的**费马检验**。特别地，如果 $p$ 对所有 $a \in \mathbb{Z}_p^*$ 满足 $a^{p-1} \equiv 1 \pmod{p}$，就称 $p$ 是伪素数；是伪素数但不是素数的数称为卡米切尔数。借助费马检验的伪素数算法如下：对于输入 $p$，
  1. 在 $Z_p\backslash \{0\}$ 中随机选择 $a_1, a_2, \dots, a_k$；
  2. 对每个 $i$，计算 $a_i^{p-1} (\bmod\ p)$；
  3. 如果计算出来的值都等于 $1$，则接受；否则拒绝。

如果 $p$ 是伪素数，以概率 $1$ 接受；如果 $p$ 不是伪素数，以概率至多 $(1/2)^k$ 接受。注意计算 $a_i^{p-1}$ 时，指数 $p-1$ 是二进制，可以拆成若干 $2$ 的幂的和，通过反复平方、每一次都取模的方式计算，可以做到关于 $\log p$，也就是输入长度的多项式时间。

为了在伪素数中找到真正的素数，还需要**平方根检验**。若 $p$ 是素数，那么 $x^2 \equiv 1 \pmod{p} \Leftrightarrow x \equiv \pm 1 \pmod{p}$，因为 $p \mid (x+1)(x-1) \Rightarrow p \mid x + 1$ 或 $p \mid x - 1$；因此如果存在 $x \not\equiv \pm 1 \pmod{p}$ 使 $x^2 \equiv 1 \pmod{p}$，就说明 $p$ 不是素数。

结合费马检验和平方根检验，可以提出素数算法：对于输入 $p$，
1. 若 $p$ 是偶数，则若 $p=2$，则接受；否则拒绝；
2. 在 $Z_p \backslash \{0\}$ 中随机选择 $a_1, a_2, \dots, a_k$；
3. 对 $i=1, \dots, k$：
4. 计算 $a_i^{p-1} (\mathrm{mod}\ p)$，若非 $1$，则拒绝；
5. 令 $p-1=st$，$s$ 是奇数，$t=2^h$；
6. 计算序列 $a_i^{s2^0}, a_i^{s2^1}, \dots, a_i^{s2^{h-1}} (\mathrm{mod}\ p)$，若序列中最后一个不是 $1$ 的数不是 $-1$，则拒绝；
7. 接受。

显然，如果 $p$ 是素数，算法一定接受；如果 $p$ 是非 $2$ 的偶数，算法一定拒绝。我们希望证明，在 $p$ 是奇合数时，算法接受的概率不超过 $(1/2)^k$。

为了分析方便，我们把导致步骤 4 拒绝的 $a_i$ 称作第一类见证，把导致步骤 4 通过但步骤 6 拒绝的 $a_i$ 称作第二类见证。下面证明 $\mathbb{Z}_p\backslash\{0\}$ 中至少一半是见证。容易验证，见证和非见证的乘积一定是见证，我们希望构造非见证集到见证集的单射 $d \mapsto dt$，$t$ 是某个事先选取的见证，来说明非见证的个数 $\le$ 见证的个数。

<div class=list-spaced>

- 情形一：$p=qr$，$\gcd(q,r)=1$。设 $h$ 是非见证中 $-1$ 位置最靠后的，并设 $h s^{2^j} \equiv -1 \pmod p$。由中国剩余定理，设 $t \equiv h \pmod q$ 且 $t \equiv 1 \pmod r$ 的唯一解为 $t$。则 $t$ 是第二类见证：$t s^{2^j} \equiv h s^{2^j} \equiv -1 \pmod q$ 且 $t s^{2^j} \equiv 1 \pmod r$，于是 $t s^{2^j} \not\equiv \pm 1 \pmod p$ 且 $t s^{2^{j+1}} \equiv 1 \pmod p$。这样就可以推出 $d \to dt \pmod p$ 是单射：$d_1 t \equiv d_2 t \pmod p \Rightarrow d_1 t t^{s 2^{j+1}-1} \equiv d_2 t t^{s 2^{j+1}-1} \pmod p \Rightarrow d_1 \equiv d_2 \pmod p$。
- 情形二：$p = q^e$，$q$ 是素数。直接取 $t=1+q^{e-1}$，则 $t$ 是第一类见证：$t^{p-1}\neq 1 \pmod p$（否则 $t^p\equiv t\neq 1 \pmod p$）且 $t^p=(1+q^{e-1})^p=1+pq^{e-1}+\dots\equiv 1 \pmod p$。因此 $d\to dt \pmod p$ 是单射：$d_1t\equiv d_2t \pmod p\Rightarrow d_1t\ t^{p-1}\equiv d_2t\ t^{p-1} \pmod p\Rightarrow d_1\equiv d_2 \pmod p$。

</div>

### 例子：多项式恒等检验

回顾一些知识：

- 有限域 $\mathbb{F}_q$，$q$ 是素数幂；
- 一元 $d$ 次多项式要么至多 $d$ 个根，要么恒为 $0$。

我们可以推广到多元多项式：

**引理** 在 $q$ 个元素的有限域上，$m$ 元多项式 $P$ 每个变元次数不超过 $d$，则
$$
\Pr[P(a_1, a_2, \dots, a_m)=0] \le md/q
$$

**证明** 对 $m$ 归纳。$m=1$ 时已知成立。$m>1$ 时，将 $P$ 整理成关于 $x_1$ 的多项式 $P = p_0 + p_1 x_1 + p_2 x_1^2 + \dots + p_d x_1^d$，那么
$$
\begin{aligned}
&\Pr[P(a_1, a_2, \dots, a_m)=0] \\
&= \Pr[\forall i, p_i(a_2, \dots, a_m)=0] + \Pr[P(a_1)=0 \text{ 且 } \exists i, p_i(a_2, \dots, a_m)\neq 0] \\
&\le \Pr[p_j(a_2, \dots, a_m)=0] + \Pr[p(a_1)=0] \\
&\le (m-1)d/q + d/q = md/q
\end{aligned}
$$

于是可以得到判定多项式恒等的算法：对于输入 $\langle P_1, P_2\rangle$：
1. 设 $P_1$ 和 $P_2$ 是 $m$ 元多项式，每个变元次数至多是 $d$；
2. 选取至少有 $3md$ 个元素的有限域 $F$；
3. 在 $F$ 中随机选择 $m$ 个元素 $a_1, a_2, \dots, a_m$；
4. 计算 $P_1$ 和 $P_2$ 在 $a_1, a_2, \dots, a_m$ 的值；
5. 如果 $P_1(a_1, a_2, \dots, a_m)=P_2(a_1, a_2, \dots, a_m)$，则接受；否则，拒绝。

如果 $P_1 = P_2$，那么算法一定接受；如果不恒等，根据之前的引理，算法接受的概率不超过 $1/3$。重复 $k$ 次就能让错误概率降低到 $(1/3)^k$。

另外，多项式恒等检验还与分支程序等价性检验相关。设程序的每次分支依赖于布尔变量 $x_1, \dots, x_n$，限定所有路径上的每个变量只能访问一次，那么程序可以建模成多项式。比如说，如果只能通过 $x_1 = 0, x_2 = 0$ 到达，那么可以表示成 $(1 - x_1)(1 - x_2)$；如果可以通过 $x_1 = 1, x_2 = 0$ 或 $x_1 = 0, x_2 = 1$ 到达，那么可以表示成 $(1-x_1)x_2 + x_1(1-x_2)$。这样，程序的等价性检验就等价于多项式恒等检验。