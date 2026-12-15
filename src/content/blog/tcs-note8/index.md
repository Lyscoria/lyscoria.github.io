---
title: 'TCS 入门 | 计算复杂性理论 III: 难解性'
publishDate: 2026-12-12 14:46:06
description: 'TCS 个人笔记摘录'
tags:
  - 'TCS'
  - '数学'
heroImage: { src: '../tcs-note6/yuuki3.jpg', color: '#B4C6DA' }
language: '中文'
---

理论计算机科学基础（2026Fall）个人笔记。

## 前言

本次笔记介绍难解性。假设我们有两个复杂性性 $X \subseteq Y$，已知某个计算问题 $A \in Y$，我们自然希望改进 $A$ 的算法来降低复杂度，让 $A \in X$。如果能证明 $A \notin X$，那么 $A$ 就是相对于 $X$ “难解”的。不过，在多数语境下，**难解性**特指相对于 $\textsf{P}$ 难解。难解性可以分为两类，一类是**假设的**，比如，过去我们讨论过各种 $\textsf{NP}$-完全问题，假设 $\textsf{P}\neq\textsf{NP}$，那他们就是相对于 $\textsf{P}$ 难解的；各种 $\textsf{PSPACE}$-完全问题，假设 $\textsf{P}\neq\textsf{PSPACE}$，那它们也是相对于 $\textsf{P}$ 难解的。另一类是**可证的**，比如层次定理严格证明了不同复杂性类之间的层级，这是本文将介绍的主要内容。

## 层次定理

### 空间层次定理

空间证明起来相对容易，所以先介绍空间。回顾：给定 $f(n) \ge \log n$，如果 $f(n)$ 能在 $O(f(n))$ 空间内被计算（输入 $1^n$，输出 $f(n)$ 的二进制表示），就称 $f(n)$ **空间可构造**。从空间可构造可以推出：
1. 存在空间复杂度为 $f(n)$ 的图灵机（通过改变字母表把相邻格子合并，把 $O(f(n))$ 变成具体的 $f(n)$）；
2. $f(n)$ 可以作为“里程表”安装到另一个图灵机上，使得该图灵机的空间复杂度变为 $f(n)$（另一个图灵机先计算输入长度 $n = |w|$ 和 $f(n)$，在第 $f(n)$ 个格子上做标记，如果尝试越界就立刻拒绝；后面的证明过程用了这样的构造方法）。

**空间层次定理** 如果 $f(n) \ge \log n$ 空间可构造，那么对任何 $g(n) = o(f(n))$，存在语言 $A \in \textsf{SPACE}(f(n))$，但 $A \notin \textsf{SPACE}(g(n))$。

**证明** 构造图灵机 $D$，对于输入 $w$，
1. 计算长度 $n = |w|$；
2. 计算 $f(n)$ 并划出 $f(n)$ 个格子，如果后续计算超出了这些格子就拒绝；
3. 若 $w$ 不是以下形式：$\langle M\rangle 10^*$（$M$ 是任意图灵机），则拒绝；
4. 模拟 $M$ 在 $w$ 上计算至多 $2^{f(n)}$ 步，如果超出则拒绝；
5. 若 $M$ 接受 $w$，则拒绝，否则接受。

定义 $A = L(D)$。$D$ 的第一步需要 $\log n$ 空间来计数，第二步先需要 $O(f(n))$ 空间来计算 $f(n)$，然后需要 $\log f(n)$ 空间去数格子，之后的空间被限制为 $f(n)$，因此 $A \in \textsf{SPACE}(f(n))$。

假设 $A \in \textsf{SPACE}(g(n))$，设图灵机 $M$ 在 $kg(n)$ 空间内判定 $A$。$D$ 在模拟 $M$ 时需要对 $M$ 的字母表编码，设 $D$ 的 $d$ 个格子表示 $M$ 的 $1$ 个格子，那么 $D$ 在模拟 $M$ 时需要的空间为 $kdg(n)$。由于 $g(n) = o(f(n))$，存在 $n_1$ 使得 $n > n_1$ 时 $g(n)/f(n) < 1/kd$。同时，$M$ 的格局数为 $2^{cg(n)}$，存在 $n_2$ 使 $n > n_2$ 时 $2^{cg(n)} < 2^{f(n)}$。取 $n_0 = \max\{n_1, n_2\}$，让 $w = \langle M\rangle 10^{n_0}$ 作为 $D$ 的输入，由于 $n = |\langle M\rangle 10^{n_0}| > n_0$，此时 $kdg(n) < f(n)$，所以 $D$ 在模拟 $M$ 时不会超出 $f(n)$ 的空间界限；同时，如果 $M$ 在 $w$ 上停机，由于 $M$ 的格局数不超过 $2^{cg(n)} < 2^{f(n)}$，所以 $M$ 一定会在 $2^{f(n)}$ 步内停机。这就说明 $D$ 能够完成对 $M$ 的模拟。然而，$D$ 和 $M$ 对 $w$ 给出相反的结果，但 $L(D)$ 和 $L(M)$ 是相同的语言（都是 $A$），矛盾！

**推论**

- 如果 $f(n) \ge \log n$ 空间可构造，$g(n) = o(f(n))$，那么 $\textsf{SPACE}(g(n)) \subsetneq \textsf{SPACE}(f(n))$。
- $\textsf{L} \subsetneq \textsf{PSPACE}$。
- $\textsf{PSPACE} \subsetneq \textsf{EXPSPACE}$。
- $\textsf{NL} \subsetneq \textsf{PSPACE}$，因为 $\textsf{NL} = \textsf{NSPACE}(\log n) \subseteq \textsf{SPACE}(\log^2 n) \subsetneq \textsf{SPACE}(n)$，用到之前的 Savitch 定理。

可以看到证明使用了熟悉的对角化方法。一般地，如果 $X \subseteq Y$，想要对角化的话需要两个条件：
1. $X \subseteq \{L(M_1), L(M_2), \dots\}$，其中 $M_1, M_2, \dots$ 是图灵机的枚举；
2. $Y$ 中存在通用机 $U$，能够模拟上述图灵机。

这样就可以让 $U$ 对 $M_i$ 的输出取反，使得 $U$ 的行为与所有的 $M_i$ 不同，推出 $X \subsetneq Y$。此外，证明过程还使用了 Padding 技术，在输入 $\langle M\rangle$ 后面填充足够长的字符，让通用机有充足的空间能够完成模拟。直观上，如果输入足够长，复杂性函数就会相对地足够小；如果输入被扩充到指数长度，那么原本的指数复杂度就会变成线性复杂度，这个想法很有用，可以被用来证明以下结论：

**定理** 如果 $\textsf{EXP} \neq \textsf{NEXP}$，那么 $\textsf{P} \neq \textsf{NP}$。

### 时间层次定理

如果 $f(n) \ge n\log n$，并且 $f(n)$ 可以在 $O(f(n))$ 时间内被计算（输入 $1^n$，输出 $f(n)$ 的二进制表示），就称 $f(n)$ **时间可构造**。

**时间层次定理** 如果 $f(n) \ge n\log n$ 时间可构造，那么对任何 $g(n) = o(f(n)/\log f(n))$，存在语言 $A \in \textsf{TIME}(f(n))$，但 $A \notin \textsf{TIME}(g(n))$。

**证明** 构造图灵机 $D$，对输入 $w$：

1. 计算 $n = |w|$。
2. 计算 $f(n)$，把值 $\lceil f(n)/\log f(n) \rceil$ 存放在一个二进制计数器中。
3. 若 $w$ 的形式不是 $\langle M \rangle 10^*$，其中 $M$ 是某个图灵机，则拒绝。
4. 在 $w$ 上模拟 $M$。模拟过程中每走一步，就将计数器减一，计数器减到 $0$ 之后拒绝。
5. 若 $M$ 接受，则拒绝；若 $M$ 拒绝，则接受。

我们对 $D$ 的纸带进行分道，总共有 $3$ 条道（即将带字母表扩大为三元笛卡尔积，每个格子存一个三元组）：一条道存 $M$ 的纸带内容，一条道存 $M$ 的状态与转移函数，还有一条存二进制计数器。在模拟 $M$ 的时候，每次 $M$ 移动读写头时，$D$ 把第一条道上的内容平移一次，使得 $M$ 的状态和转移函数靠近 $M$ 的读写头位置；$D$ 在前述过程中每移动一次读写头，额外再把第三条道的内容平移一次，让计数器与 $D$ 模拟 $M$ 时的读写头位置靠近。这样，相比于把后两者存在纸带的固定位置，模拟过程中查转移函数、更新计数器就不用来回跑很长的距离了。

这样，第一步扫描需要 $O(n)$ 时间，加上计数就是 $O(n\log n)$ 时间，第二步的计算需要 $O(f(n))$ 时间，第三步的扫描需要 $O(n)$ 时间；第四步中，模拟每进行一小步就要修改计数器，而计数器长度为 $O(\log f(n))$ 且始终接近读写头，因此它的修改和搬运时间是 $O(\log f(n))$ 的，总共的时间就不会超过 $\lceil f(n)/\log f(n) \rceil \cdot O(\log f(n)) = O(f(n))$，因此 $D$ 的时间复杂度为 $O(f(n))$。定义 $A = L(D)$，那么 $A \in \textsf{TIME}(f(n))$。

假设 $A \in \textsf{TIME}(g(n))$，那么存在图灵机 $M$ 在 $kg(n)$ 时间内判定 $A$，那么 $D$ 可以在 $kdg(n)$ 步内完成模拟，其中 $d$ 是常数（固定 $M$ 后，第二条带的维护开销为 $O(1)$）。由于 $g(n) = o(f(n)/\log f(n))$，存在 $n_0$ 使得 $n > n_0$ 时 $g(n)/(f(n)/\log f(n)) < 1/kd$。让 $w = \langle M\rangle 10^{n_0}$ 作为 $D$ 的输入，此时 $n = |w| > n_0$，$kdg(n) < f(n)/\log f(n)$，可以完成对 $M$ 的模拟。然而，$D$ 和 $M$ 对 $w$ 给出相反的结果，但是 $L(D)$ 和 $L(M)$ 是相同的语言 $A$，矛盾！

**推论**
- 如果 $f(n) \ge n\log n$ 时间可构造，$g(n) = o(f(n)/\log f(n))$，那么 $\textsf{TIME}(g(n)) \subsetneq \textsf{TIME}(f(n))$。
- $\textsf{P} \subsetneq \textsf{EXP}$。

## 相对化

### 基本概念

回顾之前学过的**谕示图灵机**的概念：一个谕示 $A$ 相当于能够瞬间回答 $x \in A$ 还是 $x \notin A$ 的黑箱，接入谕示 $A$ 的图灵机 $M^A$ 可以在一步之内获取 $x \in A$ 还是 $x \notin A$ 的答案。进一步，设 $A$ 是一个语言，$C$ 和 $D$ 是两个复杂性类，可以定义

$$
\begin{aligned}
C^A &= \{L(M^A) \mid M \text{ 是 }C\text{ 类图灵机}\} \\
C^D &= \{L(M^B) \mid M \text{ 是 }C\text{ 类图灵机，语言 }B \in D\}
\end{aligned}
$$

举个例子，我们可以证明 $\textsf{NP} \subseteq \textsf{P}^\textsf{SAT}$。任取 $A \in \textsf{NP}$，由于 $\textsf{SAT}$ 是 $\textsf{NP}$-完全的，存在映射 $f$ 使得 $A \le_m^p \textsf{SAT} \text{ via }f$。构造谕示图灵机 $M^\textsf{SAT}$：对于输入 $x$，计算 $f(x)$ 并查询是否 $f(x) \in \textsf{SAT}$，如果是则接受，否则拒绝。显然，如果 $A$ （在某种合适的归约之下）是 $D$-完全语言，那么 $C^A = C^D$，因为 $D$ 中的任何语言都能归约到 $A$，只需要查询 $f(x) \in A$ 就能回答 $x \in B$。

### Baker-Gill-Solovay 定理

接上文，可以看到对角化方法是很强大的工具，我们已经用它证明了层次定理，那么能否更进一步，解决 $\textsf{P} \text{ vs } \textsf{NP}$ 呢？有一点观察是，使用对角化方法时，如果给所用到的全部图灵机加上同一个谕示，证明过程依旧成立（也就是**可相对化**）。也就是说，如果对角化方法能证明 $\textsf{P} = \textsf{NP}$，就能说明对所有谕示 $A$ 均有 $\textsf{P}^A = \textsf{NP}^A$，反之亦然。然而，下面的结论推翻了这种可能性：

**定理** 存在谕示 $A, B$，分别使得
1. $\textsf{P}^A \neq \textsf{NP}^A$；
2. $\textsf{P}^B = \textsf{NP}^B$。

**证明** $B$ 的构造是很简单的，任取一个 $\textsf{PSPACE}$-完全问题，比如说 $\textsf{TQBF}$，就有

$$
\textsf{PSPACE} \subseteq \textsf{P}^\textsf{TQBF} \subseteq \textsf{NP}^\textsf{TQBF} \subseteq \textsf{PSPACE}^\textsf{TQBF} \subseteq \textsf{PSPACE}
$$

因此 $\textsf{P}^\textsf{TQBF} = \textsf{NP}^\textsf{TQBF}$。重点在于如何构造 $A$。对任意语言 $A$，定义 $L_A = \{w \in \Sigma^* \mid \exists x \in A, |x| = |w|\}$，换言之只要 $A$ 中有某个长度的串，$L_A$ 中就有该长度的所有串。可以证明总是有 $L_A \in \textsf{NP}^A$：构造非确定性谕示图灵机 $M^A$，对于任意输入 $w$，非确定性猜测一个等长的串 $x$，然后查询是否 $x \in A$ 即可。下面的任务就是构造一个语言 $A$ 使得 $L_A \notin \textsf{P}^A$。

方法还是对角化。设 $M_1, M_2, \dots$ 是图灵机的枚举，在图灵机上添加时钟使得 $M_i$ 的运行时间不超过 $n^i$（$i \ge 2$ 时 $n^i$ 都是时间可构造的，可以使用类似时间层次定理证明过程中的方式增加计数器，超时就终止。$i=1$ 时不妨设 $M_1$ 就是一个立刻停机的机器）。我们断言此时 $\textsf{P} = \{L(M_1), L(M_2), \dots\}$：右侧 $\subseteq$ 左侧显然，只需要看左侧 $\subseteq$ 右侧，$\forall L \in \textsf{P}$，设 $L$ 可以在 $n^k$ 时间内识别，我们可以给识别它的图灵机中增加任意多无用状态、无用转移得到无穷多功能不变的图灵机，也就是说识别 $L$ 的图灵机 $M_j$ 的下标 $j$ 可以任意大，$j$ 足够大时就能在 $n^j$ 时间限制内完成对 $L$ 的识别。

下面递归地构造 $A$。初始 $A = \varnothing$，
1. for $i = 1, 2, 3, \dots:$
2. 选取 $n$ 使得 $n$ 大于 $A$ 中所有串的长度、大于过去所有被查询过的串的长度并且 $2^n > n^i$。
3. 在 $1^n$ 上运行图灵机 $M_i^A$，运行过程中可能会查询若干个串是否 $\in A$。
   
   如果 $M_i^A$ 停机接受，什么都不做，进入下一轮循环。

   如果 $M_i^A$ 停机拒绝，由于长为 $n$ 的字符串共有 $2^n$ 个，而 $M_i^A$ 运行时间不超过 $n^i<2^n$，这些长为 $n$ 的串中必定存在没有被查询的串 $y$。将 $y$ 加入 $A$，进入下一轮循环。

虽然算法是不终止的，但是结果 $A$ 是良定义的，它的每个元素都会在有限时间被确定（或者说每一步确定 $A_i$，最终 $A = \bigcup_{i \ge 1}A_i$）。同时，过程中 $1^n \in L(M_i^A)$（或 $\notin$），最终仍有 $1^n \in L(M_i^A)$（或 $\notin$），因为我们每一步选取的 $n$ 超过过去所有被查询过的串长度，不会改变过去步骤的查询结果。此时，如果 $1^n \in L(M_i^A)$，那么 $A$ 中不会被加入长为 $n$ 的串，$L_A$ 也就不包含任何长为 $n$ 的串，故 $1^n \notin L_A$；如果 $1^n \notin L(M_i^A)$，那么 $A$ 中会被加入一个长为 $n$ 的串 $y$，$L_A$ 就会包含全部长为 $n$ 的串，故 $1^n \in L_A$。总之，对于步骤中选取过的 $n$，$1^n \in L(M_i^A) \Leftrightarrow 1^n \notin L_A$，所以 $\forall i$，$L_A \neq L(M_i^A)$。由于 $\textsf{P} = \{L(M_1), L(M_2), \dots\}$，自然也有 $\textsf{P}^A = \{L(M_1^A), L(M_2^A), \dots\}$，上面的讨论便说明 $L_A \notin \textsf{P}^A$，证毕。

## 电路复杂性

### 基本概念

上文说明了对角化方法难以解决 $\textsf{P}$ vs $\textsf{NP}$ 的问题，计算机科学家们尝试寻找其他途径，**电路复杂性**就是一个新的工具。一个电路指的由导线连接的输入、输出和门的集合，其中不允许出现循环。本质上是有向无环图，其中的“门”可以进行运算，如果输入输出是 0 或 1，门包括与门、或门、非门，就称为**布尔电路**。下面把布尔电路简称为电路。

规定输出门只有一个，布尔电路也可以判定 01 字符串，输出为 0 视作拒绝，输出为 1 视作接受。不过，与图灵机不同，一台图灵机可以判定一个语言（一致的），但是一个有 $n$ 位输入的布尔电路只能判定长为 $n$ 的串，需要无穷多电路来配合（非一致的）。定义**电路族** $C = (C_0, C_1, C_2, \dots)$ 是无穷个电路的集合，其中 $C_n$ 有 $n$ 个输入变量。如果对每个字符串 $w$，$w \in A \Leftrightarrow C_{|w|}(w) = 1$，就称 $C$ **判定** $A$。

电路也有相应的复杂性度量：
- 一个电路中的门的个数称为**规模**，函数 $f: \mathbb{N} \to \mathbb{N}$，$f(n) =$ “ $C_n$ 的规模” 称为电路族的**规模复杂性**。
- 一个电路从输入到输出的最长路径的长度称为**深度**，函数 $f: \mathbb{N} \to \mathbb{N}$，$f(n) =$ “ $C_n$ 的深度” 称为电路族的**深度复杂性**。

进而可以定义
$$
\begin{aligned}
\textsf{SIZE}(f(n)) &= \{L \mid L\text{ 可以被规模复杂性 }O(f(n))\text{ 的电路族判定}\} \\
\textsf{DEPTH}(f(n)) &= \{L \mid L\text{ 可以被深度复杂性 }O(f(n))\text{ 的电路族判定}\}
\end{aligned}
$$

我们还会关注
$$
\textsf{PSIZE} = \bigcup_{k \ge 0} \textsf{SIZE}(n^k)
$$

另外，图灵机也可以扩展为非一致的版本，这里不过多展开。给图灵机新增一条双向只读带，上面的内容称为建议，建议作为额外的信息，只依赖于输入长度，这样的图灵机就能与电路族相对应。例如，一个重要的复杂度类是 $\textsf{P/poly}$，也就是在 $\textsf{P}$ 中的图灵机的基础上增加多项式长度的建议。带建议的图灵机和电路族可以互相模拟，实际上 $\textsf{P/poly} = \textsf{PSIZE}$。

### 用电路模拟图灵机

**定理**
$$
\textsf{TIME}(t(n)) \subseteq \textsf{SIZE}\left(t(n)^2\right)
$$

**证明** 可以类比先前的 Cook-Levin 定理，之前通过引入许多变元，把画面表示成布尔公式，让画面是接受计算当且仅当布尔公式可满足，现在可以引入输入变量和门，把画面表示成电路，让画面是接受计算当且仅当电路输出 1。

设 $M = (Q, \Sigma, \Gamma, \delta, q_0, q_\text{accept}, q_\text{reject})$ 在时间 $t(n)$ 内判定 $A$。设 $w$ 是长度为 $n$ 的输入。下面为了方便，我们更改一下图灵机格局的写法，以前写作 $uqv$，现在把当前状态 $q$ 和后面紧邻的字母合并成一个字母，新的带字母表变成 $\Gamma \cup (Q \times \Gamma)$。约定 $M$ 进入接受状态后把读写头移动到最左端的格子并且清空该格子，并且 $M$ 一旦停机后就呆在同一个格局中。后文用 $\sqcup$ 表示空白符。

将 $M$ 的计算历史可以写成一个 $t(n) \times t(n)$ 的表格，第一行为初始格局，之后第 $i$ 行为计算历史中的第 $i$ 个格局。我们用 $\text{cell}[i, j]$ 表示 $(i,j)$ 位置的字母，并定义 $\text{light}[i, j, s] = 1$ 当且仅当 $\text{cell}[i,j]$ 是字母 $s$，否则 $\text{light}[i,j,s] = 0$。出于之前的约定，只需要查看 $\text{cell}[t(n),1]$ 就可以判断 $M$ 是否接受。

下面开始构造电路。我们希望 $\text{light}$ 是安装在导线上的一些灯，如果导线传递的是 $1$，灯就亮，反之不亮。先看第一行，我们把第一位输入 $w_1$ 直接连接到 $\text{light}[1,1,\underline{q_01}]$，同时把 $w_1$ 通过一个非门连接到 $\text{light}[1,1,\underline{q_00}]$。之后，对于 $2 \le i \le n$，把 $w_i$ 连接到 $\text{light}[1,i,1]$，同时把 $w_i$ 通过一个非门连接到 $\text{light}[1,i,0]$；对于 $n + 1 \le i \le t(n)$，让 $\text{light}[1,i,\sqcup]$ 恒为 $1$。第一行没有提到的灯恒为 $0$。

之后，按照转移函数连接后面的灯。根据转移函数，$\text{cell}[i,j]$ 完全由 $\text{cell}[i-1,j-1]$、$\text{cell}[i-1,j]$ 和 $\text{cell}[i-1,j+1]$ 确定（如果是边界就是两个）。假如，上一行三个分别是 $a,b,c$ 时，$\text{cell}[i,j]$ 为 $d$，就可以把 $\text{light}[i-1,j-1,a]$、$\text{light}[i-1,j,b]$ 和 $\text{light}[i-1,j+1,c]$ 先通过与门连接，再连接到 $\text{light}[i,j,d]$。如果还有其他的组合能让 $\text{cell}[i,j]$ 为 $d$，就再通过或门把不同组合连接起来。$\text{light}[t(n),1,\underline{q_\text{accept}\sqcup}]$ 为输出。这样就完成了构造。每个格子只涉及到 $O(1)$ 个组合，每盏灯只需要 $O(1)$ 个门，因此最终只需要 $O(t(n)^2)$ 个门。

<figure style="max-width: 44rem; margin-inline: auto">

![电路构造](./turing-machine-circuit.svg)

</figure>

**推论** $\textsf{P} \subseteq \textsf{PSIZE}$。

注：上述证明改进一下也可以用来说明 $\textsf{P/poly} \subseteq \textsf{PSIZE}$，输入长度为 $n$ 时建议是固定的，可以硬编码进电路。反过来，把电路 $C_n$ 编码为建议 $a_n$ 即可让图灵机模拟电路，说明 $\textsf{PSIZE} \subseteq \textsf{P/poly}$。实际上，$\textsf{P} \subsetneq \textsf{P/poly}$，$\textsf{P/poly}$ 比 $\textsf{P}$ 要大得多，其中还包含了许多不可计算的问题，比如一元停机问题
$$
U = \{ 1^n \mid \text{第 } n \text{ 台图灵机 } M_n \text{ 在 } \varepsilon \text{ 上停机} \}
$$

只需要提供长度为 $1$ 的建议：如果 $M_n$ 在 $\varepsilon$ 上停机，则建议为 $1$，否则为 $0$，就能轻易解决这个问题。但是，$\textsf{NP} \subseteq \textsf{P/poly}$ 是 open 的，如果能找到无法用多项式规模电路计算的 $\textsf{NP}$ 问题，也就证明了 $\textsf{P} \neq \textsf{NP}$。然而，虽然受限制的电路的复杂性有许多成果，一般电路的复杂性下界至今没有较好的突破。此外，之前学习可计算性时介绍过的 Kleene 谱系在计算复杂性理论中可以推广为多项式层级 $\textsf{PH}$，也是由 $\Sigma_1^P, \Pi_1^P, \Sigma_2^P, \Pi_2^P\dots$ 等等构成的层次结构，区别是 Kleene 谱系是层与层之间严格包含的无穷层级，但是我们尚不知道多项式层级是否是无穷层级。著名的 Karp-Lipton 定理表明，如果 $\textsf{NP} \subseteq \textsf{P/poly}$，那么整个多项式层级就等于它的第二层：
$$
\textsf{NP} \subseteq \textsf{P/poly} \Rightarrow \textsf{PH} = \Sigma_2^P
$$
有关多项式层级和 Karp-Lipton 定理的内容会在后面更详细地讨论。 

### 电路可满足性问题

有了电路的概念之后，我们可以得到一个新的 $\textsf{NP}$-完全问题。我们说一个电路是可满足的当且仅当存在一个输入使它输出 $1$。定义

$$
\textsf{CIRCUIT-SAT} = \{\langle C\rangle \mid C\text{ 是可满足的布尔电路}\}
$$

**定理** $\textsf{CIRCUIT-SAT} \in \textsf{NP-complete}$。

**证明** 显然 $\textsf{CIRCUIT-SAT} \in \textsf{NP}$。下证 $\forall A \in \textsf{NP}$，$A \le_m^p \textsf{CIRCUIT-SAT}$。我们需要构造多项式时间可计算的 $f(w) = \langle C\rangle$ 使得 $w \in A$ 当且仅当 $C$ 可满足。设 $V$ 是 $A$ 的多项式时间验证机，其输入形如 $\langle x,c\rangle$，$c$ 是证书。我们按照上文的方法构造出模拟 $V$ 的电路，然后把 $w$ 填进 $x$ 的位置中，只留下 $c$ 的部分作为输入（可以把证书编码为固定长度），这样得到的电路即为 $C$。$w \in A \Leftrightarrow$ 存在证书 $c$ 使得 $V$ 接受 $\langle w,c\rangle$ $\Leftrightarrow$ 存在 $c$ 使得 $C$ 接受 $c$ $\Leftrightarrow$ $C$ 可满足。如果 $V$ 的时间是 $n^k$，那么电路规模是 $O(n^{2k})$，并且电路的结构简单，容易机械地构造。

这还为证明 $\textsf{SAT}$ 问题的 $\textsf{NP}$-完全性给出了另一种方式。我们可以证明 $\textsf{CIRCUIT-SAT} \le_m^p \textsf{3SAT}$，做法是用 3CNF 来模拟电路：

1. 非门：$(w_i \lor w_j) \land (\neg w_i \lor \neg w_j)$；
2. 与门：$(w_i \lor w_j \lor \neg w_k) \land (w_i \lor \neg w_j \lor \neg w_k) \land (\neg w_i \lor w_j \lor \neg w_k) \land (\neg w_i \lor \neg w_j \lor w_k)$;
3. 或门：$(w_i \lor w_j \lor \neg w_k) \land (w_i \lor \neg w_j \lor w_k) \land (\neg w_i \lor w_j \lor w_k) \land (\neg w_i \lor \neg w_j \lor w_k)$。

## EXPSPACE-完全问题

最后来看一个难解性的例子，即带指数的正则表达式等价性问题。我们已经知道 $\textsf{P} \subsetneq \textsf{EXPSPACE}$，所以多项式时间归约下的 $\textsf{EXPSPACE}$-完全问题一定是难解的。普通正则表达式的等价性问题 $\textsf{EQ}_\text{REX}$ 是 $\textsf{PSPACE}$ 的，可以先把正则表达式转成 NFA，判断 NFA 的等价性；由于 $\textsf{PSPACE} = \textsf{NPSPACE}$，这里只需要给出非确定性算法即可。下面给正则表达式扩充一种新运算：

$$
R^k = R \uparrow k = \underbrace{RR\cdots R}_{k \text{ 个}}
$$

加入指数运算的正则表达式记作 REX $\uparrow$。定义

$$
\textsf{EQ}_{\text{REX}\uparrow} = \{\langle Q,R\rangle \mid Q,R \in \text{REX}\uparrow, L(Q) = L(R)\}
$$

**定理** $\textsf{EQ}_{\text{REX}\uparrow} \in \textsf{EXPSPACE-complete}$。

**证明** 显然 $\textsf{EQ}_{\text{REX}\uparrow} \in \textsf{EXPSPACE}$。对任意 $A \in \textsf{EXPSPACE}$，下面构造归约 $f(w) = \langle R_1, R_2\rangle$，使得 $w \in A \Leftrightarrow L(R_1) = L(R_2)$。我们的思路还是利用计算历史，设图灵机 $M$ 在 $2^{n^k}$ 空间内判定 $A$，则 $w \in A \Leftrightarrow M$ 在 $w$ 上没有拒绝计算历史。用记号 $B$ 表示空白符，$\#$ 表示右侧边界，为了方便，定义 $\Delta = \Gamma \cup Q \cup \{\#\}$，$\Delta_{-a} = \Delta \backslash \{a\}$。具体的构造是：

$$
\begin{aligned}
R_1 &= \Delta^* \\
R_2 &= R_\text{bad\_start} \cup R_\text{bad\_window} \cup R_\text{bad\_reject}
\end{aligned}
$$

设初始格局 $C_1 = q_0 w_1 w_2 \dots w_n B^{2^{n^k} - n - 1} \#$，则 $R_{\text{bad-start}} = S_0 \cup S_1 \cup \dots \cup S_n \cup S_b \cup S_\#$ 表示开头不是初始格局，其中：

- $S_0 = \Delta_{-q_0} \Delta^*$ 表示开头不是 $q_0$；
- $S_i = \Delta^i \Delta_{-w_i} \Delta^*$ 表示第 $i+1$ 位不是 $w_i$，$1 \le i \le n$；
- $S_b = \Delta^{n+1}(\Delta \cup \epsilon)^{2^{n^k}-n-2}\Delta_{-B}\Delta^*$ 表示第 $n+2$ 位到 $2^{n^k}$ 位不全是 $B$；
- $S_\# = \Delta^{2^{n^k}}\Delta_{-\#}\Delta^*$，第 $2^{n^k}+1$ 位不是 $\#$。

$R_{\text{bad-reject}} = (\Delta_{-q_{\text{reject}}})^*$ 表示没有出现拒绝状态，$R_{\text{bad-window}} = \bigcup_{\substack{\text{abc} \\ \text{def}}\text{ 不是合法转移“窗口”}} \Delta^* \text{abc} \Delta^{2^{n^k}-2} \text{def} \Delta^*$ 表示中间不符合转移函数，abc 和 def 中间相隔 $2^{n^k} - 2$ 个符号，恰好是前后两个格局的相同位置。

**推论** $\textsf{EQ}_{\text{REX}\uparrow} \notin \textsf{P}$。