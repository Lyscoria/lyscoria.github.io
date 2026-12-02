---
title: 'TCS 入门 | 计算复杂性理论 II: 空间复杂性'
publishDate: 2026-11-24 22:10:02
description: 'TCS 个人笔记摘录'
tags:
  - 'TCS'
  - '数学'
heroImage: { src: '../tcs-note6/yuuki3.jpg', color: '#B4C6DA' }
language: '中文'
---

理论计算机科学基础（2026Fall）个人笔记。

## 前言

本文介绍空间复杂性。空间和时间的一大区别是可以重复利用，所以能够使用更多的技巧、证明更好的结论。

## 空间复杂性

### 基本概念

仿照时间复杂性，我们可以定义**空间复杂性**：
- 假设图灵机 $M$ 在所有输入上都停机，如果 $M$ 在长度为 $n$ 的输入上至多使用 $s(n)$ 个不同的格子，就说 $M$ 的**空间复杂性**是 $s(n)$。
- 假设非确定性图灵机 $M$ 在所有输入的所有计算分支上停机，如果 $M$ 在长度为 $n$ 的输入的所有计算分支上至多使用 $s(n)$ 个格子，就说 $M$ 的**空间复杂性**是 $s(n)$。

类比 $\textsf{TIME}(t(n))$ 和 $\textsf{NTIME}(t(n))$，可以定义

$$
\begin{aligned}
\textsf{SPACE}(s(n)) &= \{L \mid \text{语言 }L\text{ 能被空间复杂性 }O(s(n))\text{ 的图灵机判定}\} \\
\textsf{NSPACE}(s(n)) &= \{L \mid \text{语言 }L\text{ 能被空间复杂性 }O(s(n))\text{ 的非确定性图灵机判定}\}
\end{aligned}
$$

这里，与时间复杂性不同，定义空间复杂性时使用单带还是多带图灵机是不重要的，因为单带图灵机通过“分道”的方式模拟多带图灵机时不需要多少空间开销，不会改变 $O(s(n))$ 的空间上界。

四个时空复杂性类之间的关系可以表示成如下的图：

<figure style="max-width: 24rem; margin-inline: auto">

![chain](./time-space-inclusions.svg)

</figure>

下层的四条包含关系是很显然的，主要是如何说明 

$$
\textsf{NSPACE}(t(n)) \subseteq \textsf{TIME}\left(2^{O(t(n))}\right)
$$

在时间上，我们通常使用计算树去描述非确定性计算，因为计算树的高度和时间相对应；而这里，我们引入**格局图**的概念。$O(t(n))$ 个格子至多有 $2^{O(t(n))}$ 种格局，将它们作为图的顶点，如果存在状态转移，就在相应的格局之间连有向边。同时，规定图灵机达到接受状态前清空纸带并将带头移动到最左侧，这样可以不失一般性地假设接受格局唯一。此时，判定非确定性图灵机是否接受只需要从初始格局开始做 BFS（标记算法），检查能否到达接受格局即可，只需要 $2^{O(t(n))}$ 的时间。

>  上图的关系还能再细化。Hopcroft 和 Ullman 在 1968 年就已证明
>  $$
>  \textsf{TIME}(t) \subseteq \textsf{SPACE}\left(O\left(\sqrt{t}\right)\right)
>  $$
>  MIT 的 Williams 在去年还证明了
>  $$
>  \textsf{TIME}_\text{多带}(t) \subseteq \textsf{SPACE}\left(O\left(\sqrt{t\log t}\right)\right)
>  $$
>  说明 $O(t)$ 时间并不需要用到 $O(t)$ 的空间。同时，今年 OpenAI 和 Anthropic 证伪 ETH（指数时间假设）所使用的算法实际上意味着
>  $$
>  \textsf{NTIME}(t) \subseteq \textsf{TIME}\left(2^{O\left(t\log \log t/\sqrt{\log t}\right)}\right)
>  $$
>  说明模拟非确定性计算也不需要用到 $2^{O(t)}$ 的时间。

类比常见时间复杂性类，可以定义

$$
\begin{aligned}
\textsf{PSPACE} &= \bigcup_{k} \textsf{SPACE}\left(n^k\right) \\
\textsf{NPSPACE} &= \bigcup_{k} \textsf{NSPACE}\left(n^k\right) \\
\textsf{EXPSPACE} &= \bigcup_{k} \textsf{SPACE}\left(2^{n^k}\right)
\end{aligned}
$$

虽然 $\textsf{P}$ 和 $\textsf{NP}$ 是否相等尚且未知，但 $\textsf{PSPACE} = \textsf{NPSPACE}$ 是早已证明的事实，它来自于后文会介绍的 Savitch 定理：

$$
\textsf{NSPACE}(s(n)) \subseteq \textsf{SPACE}\left(s(n)^2\right)
$$

$\textsf{NP}$ 和 $\textsf{coNP}$ 是否相等也未知，但是 $\textsf{NPSPACE} = \textsf{coNPSPACE}$ 也已经被证明，它来自于后文将介绍的 Immerman–Szelepcsényi 定理，实际上各种非确定性空间复杂度类都是对补封闭的：

$$
\textsf{NSPACE}(s(n)) = \textsf{coNSPACE}(s(n))
$$

### 亚线性空间

在讨论时间复杂性的时候，我们一般只考虑 $t(n) \ge n$。而对于空间来说，我们希望放宽到 $s(n) \ge \log n$ 来把“亚线性”的空间复杂度纳入讨论范围。但是对于图灵机来说，输入就已经使用了 $n$ 个格子了，在读完输入的前提下空间复杂性不可能在 $O(n)$ 以下。这就需要引入**离线图灵机**的模型，也就是允许图灵机使用两条或三条纸带：
1. 一条双向只读的输入带；
2. 一条双向读写的工作带；
3. *一条单向只写的输出带。

作为判定器的时候通常省略输出带。对于离线图灵机来说，输入带长度恒为 $n$，空间复杂性只考虑工作带。以语言 $\{ww \mid w \in \Sigma^*\}$ 为例，它的工作带上只需要放置若干计数器，借助计数器去逐位比较输入串的前后两部分，这样就只使用 $O(\log n)$ 的工作带空间。$\{0^n1^n2^n\mid n\in \mathbb{N}\}$ 同理。

下面可以定义对数空间复杂性类：

$$
\begin{aligned}
\textsf{L} &= \textsf{SPACE}(\log n) \\
\textsf{NL} &= \textsf{NSPACE}(\log n) \\
\end{aligned}
$$

类似 $\textsf{NP}$，$\textsf{NL}$ 也有另一种等价的定义，但是会有一些额外的要求。对于确定性图灵机 $V$ 和语言 $L = \{x \mid \exists c \in \Sigma^*, V\text{ 接受 }\langle x,c\rangle\}$，如果满足以下条件：
1. $V$ 有两条独立只读输入带，一个是存放 $x$ 的正常双向输入带，另一个是存放 $c$ 的单向的证书带；
2. $V$ 的空间复杂度为 $O(\log n)$；
3. $|c|$ 是 $|x|$ 的多项式；

就称 $L$ 对数空间只读一次可验证，$V$ 是验证器，$c$ 是证书。可以证明这两种定义等价：
- 如果 $L \in \textsf{NL}$，可以把最短的接受路径中每一步选择记录成证书 $c$，由于 $O(\log n)$ 空间图灵机运行的总时长为 $n^{O(1)}$，$c$ 一定是多项式长度，让 $V$ 根据 $c$ 去逐步模拟，模拟过程也是 $O(\log n)$ 空间并且只需要单向扫描 $c$；
- 反过来，如果已有验证器 $V$，构造非确定性图灵机去模拟 $V$，每次 $V$ 想要读取证书带上新的一位时，就猜测一个字符 $b$ 继续模拟（也可以猜测达到了证书右边界而结束证书）。由于 $V$ 的证书带单向只读，每次猜新的字符就可以丢弃之前的字符，不需要存储整个证书，因此空间仍是 $O(\log n)$ 的。

不同语言类之间的关系：

<div class=list-spaced>

- 正则语言 $\subsetneq \textsf{L}$。正则语言是零空间的，只需要 DFA 就能识别。
- $\textsf{L} \subseteq \textsf{NL}$，至于是否相等仍然未知。
- 同样基于 Immerman–Szelepcsényi 定理，$\textsf{NL} = \textsf{coNL}$。
- $\textsf{NL} \subseteq \textsf{P}$。假设 $L \in \textsf{NL}$，非确定性离线图灵机 $M$ 在 $O(\log n)$ 空间内判定 $L$，考虑 $M$ 的“格局”大小：状态数是常数，记录输入带带头位置需要 $O(\log n)$ 空间，记录工作带内容需要 $O(\log n)$ 空间，记录工作带带头位置需要 $O(\log\log n)$ 空间，因此它的格局大小是 $O(\log n)$ 的，格局总数就是 $2^{O(\log n)} = n^{O(1)}$ 的，让图灵机在格局图上 BFS 即可在多项式时间内模拟 $M$。至于 $\textsf{NL}$ 和 $\textsf{P}$ 是否相等仍然未知。
- $\textsf{P} \subseteq \textsf{NP}, \textsf{P} \subseteq \textsf{coNP}$，三者是否相等未知。
- $\textsf{NP} \subseteq \textsf{PSPACE}, \textsf{coNP} \subseteq \textsf{PSPACE}$，是否相等未知。$\textsf{NP}$ 的计算树高度是多项式的，可以让图灵机在计算树上做 DFS，递归深度是多项式的，格局大小也是多项式的，因此总共只需要多项式的空间。
- $\textsf{PSPACE} = \textsf{NPSPACE} = \textsf{coNPSPACE}$，上文已经提到。
- $\textsf{PSPACE} \subseteq \textsf{EXP}$，是否相等仍然未知。
- 但是有一些跨层级的包含关系是严格的：
  - $\textsf{L} \subsetneq \textsf{PSPACE}$，上文已经有例子；
  - $\textsf{P} \subsetneq \textsf{EXP}$，下一篇笔记会证明。
- 上下文无关语言类 $\textsf{CFL} \subsetneq \textsf{P}$。$\textsf{L}$ 中有非上下文无关语言，例如上面的 $\{0^n1^n2^n\mid n\in\mathbb{N}\}$，所以 $\textsf{L}$ 和 $\textsf{NL}$ 都不包含于 $\textsf{CFL}$。$\textsf{CFL}$ 是否包含于 $\textsf{L}$ 或 $\textsf{NL}$ 仍然未知。

</div>

整个关系链可以表示为下图，时间和空间在其中交错分布：

<figure style="max-width: 36rem; margin-inline: auto">

![hic](./complexity-class-hierarchy.svg)

</figure>

### Savitch 定理

下面来证明上文提到的定理。

**定理** 对任意 $s(n) \ge \log n$，那么
$$
\textsf{NSPACE}(s(n)) \subseteq \textsf{SPACE}\left(s(n)^2\right)
$$

**证明** 设 $L \in \textsf{NSPACE}(s(n))$，非确定性图灵机 $N$ 在 $O(s(n))$ 空间内判定 $L$。从格局图的视角来看，原问题等价于给定一个 $2^{k\cdot s(n)}$ 顶点的图，给出一个算法，在 $O(s(n)^2)$ 空间内判断是否有起始格局到接受格局的路径。

直接存储整个格局图需要指数空间，肯定不可行。这里的技巧是**递归**，构造一个递归函数 $f(x, y, l)$ 判断图中是否有 $x$ 到 $y$ 的、长度不超过 $l$ 的路径。这样的路径存在等价于存在一个中点 $m$，使得 $x$ 到 $m$ 经过 $l/2$ 步，$m$ 到 $y$ 再走 $l/2$ 步，即

```
def f(x, y, l):
  if l == 1:
    return (有边 x -> y) or (x == y)
  else:
    for 每一个顶点 z:
      if f(x, z, l / 2) and f(z, y, l / 2):
        return true
    return false
```

调用 `f(c_start, c_accept, 2^(ks(n)))` 即可。算法递归深度为 $\log 2^{ks(n)} = O(s(n))$，每一步递归时需要存储三个参数 `x`, `y` 和 `l` 以及枚举的 `z`，需要 $O(s(n))$ 空间，因此总的空间复杂度是 $O(s(n)) \times O(s(n)) = O(s(n)^2)$。

### Immerman–Szelepcsényi 定理

**定理** 对任意 $s(n) \ge \log n$，
$$
\textsf{NSPACE}(s(n)) = \textsf{coNSPACE}(s(n))
$$

**证明** 这里的核心技巧是**归纳计数**。设 $L \in \textsf{NSPACE}(s(n))$，非确定性图灵机 $M$ 在 $O(s(n))$ 空间内判定 $L$，我们希望构造一个非确定性的算法来判定 $\overline{L}$。仍然从 $M$ 的格局图的角度来考虑，总格局数 $N = 2^{O(s(n))}$，设 $R_i$ 为从 $c_\text{start}$ 出发至多 $i$ 步所能到达的格局集合，令 $r_i = |R_i|$，易见 $R_0 = \{c_\text{start}\}$ 且 $R_i \subseteq R_{i+1}$，故 $r_0 = 1$ 且 $r_i$ 单调不减。

现在假设已知 $r_i$，我们可以用下面的算法计算 $r_{i+1}$：
1. 初始化 $r_{i+1} = 0$，枚举每个格局 $v$。
2. 初始化计数 $d = 0$，枚举所有格局 $u$。
3. 对每个 $u$，非确定性地选择是否跳过。
4. 若不跳过，非确定性地猜一条从 $c_\text{start}$ 到 $u$ 的、长度不超过 $i$ 的路径，并且逐步核对路径的每次转移是否合法。如果验证失败，拒绝当前分支。否则，将计数器 $d$ 加一，同时检查是否 $u = v$ 或有边 $u \to v$；若成立，则说明 $v \in R_{i+1}$，将 $r_{i+1}$ 加一，开始枚举下一个 $v$；若不成立，继续枚举下一个 $u$。
5. 所有 $u$ 枚举完后，验证 $d = r_i$，若相等，说明 $R_i$ 中的每个格局都已经验证过，可以断言 $v \notin R_{i+1}$，枚举下一个 $v$；否则拒绝当前分支。

在此基础上，从 $r_0 = 1$ 开始逐个计算 $r_1, r_2, \dots, r_{N-1}$，最后 $r_{N-1}$ 就是可达格局的总个数。用之前的方式就能枚举出全部可达格局，枚举的过程中如果发现存在可达接受格局就立刻拒绝：
1. 初始化计数器 $d=0$ 并枚举全部格局 $u$。
2. 对每个 $u$，非确定性地选择是否跳过。
3. 若不跳过，非确定性地猜一条从 $c_\text{start}$ 到 $u$ 的、长度不超过 $N-1$ 的路径，并且逐步核对路径的每次转移是否合法。如果验证失败，拒绝当前分支。如果 $u$ 是接受格局，拒绝当前分支。验证成功且不是接受格局时，将计数器 $d$ 加一。
4. 如果 $d = r_{N-1}$，接受，否则拒绝当前分支。

如果没有可达接受结局，就有一条分支能够验证全部可达结局并通过计数检查；如果有，那么验证它的分支会直接拒绝，跳过它的分支会因为凑不齐数量而被拒绝。这样，最终只有 $\overline{L}$ 能够接受。全过程只需要存储 $O(1)$ 个格局（每个 $O(s(n))$）和计数器（$O(\log N) = O(s(n))$），因此只使用 $O(s(n))$ 的空间。

既然 $\textsf{NSPACE}(s(n)) \subseteq \textsf{coNSPACE}(s(n))$ 已经证明，假设 $L \in \textsf{coNSPACE}(s(n))$，则 $\overline{L} \in \textsf{NSPACE}(s(n)) \Rightarrow \overline{L} \in \textsf{coNSPACE}(s(n)) \Rightarrow L \in \textsf{NSPACE}(s(n))$，反向的包含关系自动成立，这样就完成了证明。

## NL-完全理论

### 对数空间归约、NL-完全性

**定义** 对于语言 $A$ 和 $B$，如果存在函数 $f$，
- $x \in A \Leftrightarrow f(x) \in B$，
- $f(x)$ 可以在 $O(\log n)$ 空间内计算，

就记 $A \le_m^L B \text{ via } f$。

对于空间复杂度 $O(\log n)$ 的离线图灵机来说，输出长度 $|f(x)|$ 一定是 $n$ 的多项式，因为之前讨论过，内部格局总数是 $n^{O(1)}$ 的，因此最多也只能输出 $n^{O(1)}$ 个字符。因此，

$$
A \le_m^L B \Rightarrow A \le_m^p B
$$

至于反过来，$A \le_m^p B \Rightarrow A \le_m^L B$ 是否成立还是未知的，因为它等价于 $\textsf{P} = \textsf{L}$。（可以验证上篇笔记里用的多项式时间归约大部分都是对数空间的。）对数空间归约具有以下的性质：

**传递性** $A \le_m^L B, B \le_m^L C \Rightarrow A \le_m^L C$。证明依旧是把两个图灵机 $M_1$ 和 $M_2$ 合成一个，朴素的想法是让 $M_1$ 的输出带当作 $M_2$ 的输入带，把这条带和两条工作带合成成新的工作带（如左图）。但这样会产生一个问题：输出带长度是 $n^{O(1)}$ 的，合起来就不再是 $O(\log n)$ 的了。我们调整一下构造，在工作带开头加一个计数器 $i$，表示“$M_2$ 现在需要读第 $i$ 位”，$M_2$ 的带头左移就把 $i$ 减一，右移就加一。然后 $M_1$ 内部也加入一个计数器，算出需要的第 $i$ 位后就停止，只把这一位交给 $M_2$。这样不需要存储中间结果，需要的空间仍是 $O(\log n)$ 的（如右图）：

<figure style="max-width: 44rem; margin-inline: auto">

![log](./logspace-reduction-composition.svg)

</figure>

**封闭性** 上面提到的各种时空复杂性类都对其封闭，比如 $A \le_m^L B, B \in \textsf{L} \Rightarrow A \in \textsf{L}$，对 $\textsf{NL}, \textsf{P}, \textsf{NP}, \textsf{PSPACE}$ 等等同理。证明方法和传递性相同。注意，上下文无关语言类 $\textsf{CFL}$ 对 $\le_m^L$ 不封闭，可以定义

$$
\textsf{LogCFL} = \{A \mid \exists B \in \textsf{CFL}, A \le_m^L B\}
$$

可以证明 $\textsf{NL} \subseteq \textsf{LogCFL}$，二者是否相等目前也未知。

现在可以定义：

$$
\begin{aligned}
&\textsf{NL-hard} = \{L \mid \forall A \in \textsf{NL}, A \le_m^L L\} \\
&\textsf{NL-complete} = \textsf{NL} \cap \textsf{NL-hard}
\end{aligned}
$$

### PATH 问题

回忆
$$
\textsf{PATH} = \{\langle G,s,t\rangle \mid \text{有向图 }G\text{ 中有从 }s\text{ 到 }t\text{ 的路径}\}
$$

**定理** $\textsf{PATH} \in \textsf{NL-complete}$。

**证明** 先说明 $\textsf{PATH} \in \textsf{NL}$。构造非确定性图灵机：
1. 令当前顶点为 $s$；
2. 重复下面的步骤 $|V|$ 步：如果当前顶点为 $t$，则接受；否则猜下一个顶点 $v$，检查是否有从当前顶点到 $v$ 的边，如果是则将当前顶点变为 $v$，否则拒绝；
3. 执行完 $|V|$ 步还没接受，那么拒绝。

过程中只需要保存当前顶点、候选顶点和计数器，所需要的空间为 $\log |V|$。

下面说明 $\textsf{PATH} \in \textsf{NL-hard}$。对任意 $L \in \textsf{NL}$，需要构造对数空间可计算的函数 $f$ 使得 $x \in L \Leftrightarrow f(x) = \langle G,s,t\rangle \in \textsf{PATH}$。设非确定性图灵机 $M$ 判定 $L$，令 $G$ 为 $M$ 的格局图，$s$ 为初始格局，$t$ 为唯一的接受格局，这样就满足了 $x \in L \Leftrightarrow f(x) \in \textsf{PATH}$。计算 $f$ 的方式为：
1. 对数空间图灵机的格局大小为 $O(\log n)$，固定格局大小上界为 $c\log n$，然后枚举全部长度不超过 $c\log n$ 的串并检查是否是合法格局，如果合法就输出到输出带，作为图的顶点；
2. 再枚举全部长度不超过 $c\log n$ 的字符串对 $(w_1, w_2)$，检查是否都是合法格局和能否通过转移函数一步转移，如果是则输出，作为图的边。

这样过程只需要 $O(\log n)$ 的空间。

## PSPACE-完全问题

### PSPACE-完全性

使用上次笔记介绍的多项式时间归约 $\le_m^p$ 定义：

$$
\begin{aligned}
&\textsf{PSPACE-hard} = \{L \mid \forall A \in \textsf{PSPACE}, A \le_m^p L\} \\
&\textsf{PSPACE-complete} = \textsf{PSPACE} \cap \textsf{PSPACE-hard}
\end{aligned}
$$

### TQBF 问题

上次笔记中，我们证明了布尔公式的可满足性问题 $\textsf{SAT} \in \textsf{NP-complete}$。在布尔公式中加入量词 $\forall$ 和 $\exists$，就得到了量化布尔公式（Quantified Boolean Formulas, QBF）。这里，我们考虑特殊的 QBF，形如
$$
Q_1x_1 \dots Q_nx_n \psi(x_1, \dots, x_n)
$$

其中 $Q_i \in \{\forall, \exists\}$，$\psi$ 是不含量词的布尔公式，即：
1. 所有布尔变量均被量词绑定，没有自由变量；
2. 所有量词都集中在公式的开头（“前束范式”）。

$\textsf{TQBF}$ 问题就是对于满足上述要求的 QBF，判断其真假，即

$$
\textsf{TQBF} = \{\langle \varphi\rangle \mid \varphi \text{ 是满足上述要求的真 QBF}\}
$$

**定理** $\textsf{TQBF} \in \textsf{PSPACE-complete}$。

**证明** 先证明 $\textsf{TQBF} \in \textsf{PSPACE}$，算法思路对布尔公式递归求值。构造图灵机 $T$，对于输入 $\varphi$：
1. 若 $\varphi$ 无量词，直接计算，结果为真则接受，结果为假则拒绝；
2. 若 $\varphi = \forall x\psi$，计算 $T(\psi|_{x=0}) \land T(\psi|_{x=1})$；
3. 若 $\varphi = \exists x\psi$，计算 $T(\psi|_{x=0}) \lor T(\psi|_{x=1})$。

递归的深度为变量个数，每次递归只需要入栈当前 $x$ 的取值，需要 $O(k)$ 的空间，$k$ 为变量个数，$k \le n$。

下面再证明 $\textsf{TQBF} \in \textsf{PSPACE-hard}$。对任意 $L \in \textsf{PSPACE}$，需要构造一个多项式时间可计算的函数 $f$，使得 $x \in L \Leftrightarrow f(x) = \varphi \in \textsf{TQBF}$。这里的思路也是递归，设图灵机 $M$ 在 $O(n^k)$ 空间内判定 $L$，固定上界为 $d\cdot n^k$，那么格局总数不超过 $2^{dn^k}$。我们希望构造 $\varphi(c_1, c_2, t)$，表示“$M$ 在 $x$ 上能在 $t$ 步内从 $c_1$ 到达 $c_2$”，最终令 $f(x) = \varphi(c_\text{start}, c_\text{accept}, 2^{dn^k})$ 即可。$\varphi$ 的构造方式如下：

<div class=list-spaced>

1. $\varphi(c_1, c_2, 1)$ 即为 $c_1 = c_2$ 或 $c_1$ 能通过转移函数一步到达 $c_2$，模仿上次笔记中 Cook 定理的写法即可（“合法窗口”）。
2. 对 $t > 1$，直观的构造方式为 $\varphi(c_1, c_2, t) = \exists m, \varphi(c_1, m, t/2) \land \varphi(m, c_2, t/2)$，但是这样会导致公式长度翻倍，递归深度为 $O(\log t)$，空间会膨胀到 $2^{O(\log t)} = O(t)$，初始 $t = 2^{O(n^k)}$，不可行。一种巧妙的做法是，
  $$
  \begin{aligned}
  \varphi(c_1, c_2, t) &= \exists m, \forall (c_3, c_4) \in \{(c_1, m), (m, c_2)\}, \varphi(c_3, c_4, t/2) \\
  &= \exists m \forall (c_3, c_4) [(c_3, c_4) = (c_1, m) \lor (c_3, c_4) = (m, c_2) \rightarrow \varphi(c_3, c_4, t/2)] \\
  &= \exists m \forall (c_3, c_4) \{\lnot [(c_3, c_4) = (c_1, m) \lor (c_3, c_4) = (m, c_2)] \lor \varphi(c_3, c_4, t/2)\}
  \end{aligned}
  $$

  $(c_3, c_4) = (c_1, m)$ 还可以进一步展开成逐位比较。这样，公式长度变成线性增长，每次递归时增加 $O(|c|) = O(n^k)$ 的长度（$|c|$ 指的是格局大小），递归深度为 $O(\log 2^{dn^k}) = O(n^k)$，因此总空间和总时间均为 $O(n^{2k})$，仍为 $n$ 的多项式。

</div>

### 广义地理学游戏

许多双人游戏的必胜策略问题都可以建模成 $\textsf{TQBF}$ 问题。比如下面的 $\textsf{FORMULA-GAME}$ 问题：给定布尔公式 $\psi(x_1, x_2, x_3, x_4\dots)$，玩家一和玩家二交替对 $x_1, x_2, x_3, x_4, \dots$ 赋值，最终 $\psi$ 为真玩家一就胜利，$\psi$ 为假玩家二就胜利，问玩家一是否存在必胜策略。这就等同于去问，玩家一是否存在对 $x_1$ 的一种选择，使得无论玩家二对 $x_2$ 选什么，玩家一都存在对 $x_3$ 的一种选择，使得玩家二无论对 $x_4$ 做什么，......，$\psi$ 都能为真。因此，这个问题便可以建模成 $\exists x_1 \forall x_2 \exists x_3 \forall x_4 \dots \psi$ 是否为真，从而转化到 $\textsf{TQBF}$ 问题。

广义地理学游戏就是一个例子。先给出一个地名，然后 Alice 和 Bob 轮流说出地名，要求所出的地名的首字母必须是之前的地名的末字母，谁先说不上来谁就输。这个问题可以扩展为，给定一个图 $G$ 和顶点 $b$，两个选手从 $b$ 开始轮流选择下一个顶点，不能选择已被选择的顶点，谁先无法选择谁就输，问第一位选手是否有必胜策略，即

$$
\textsf{GG} = \{\langle G,b\rangle \mid \text{在图 }G\text{ 的 }b\text{ 点开始的广义地理学游戏中，选手 1 有必胜策略}\}
$$

**定理** $\textsf{GG} \in \textsf{PSPACE-complete}$。

**证明** 先证明 $\textsf{GG} \in \textsf{PSPACE}$。构造图灵机 $M$，对于输入 $\langle G, b\rangle$：
1. 如果 $b$ 出度为 $0$，拒绝，因为选手 1 立刻输。
2. 删除 $b$ 和所有与 $b$ 相连的边得到新图 $G_1$。
3. 对于每个原来 $b$ 的出边连接的顶点 $b_i$，在 $\langle G_1,b_i\rangle$ 上递归调用 $M$。
4. 如果所有调用都接受，则选手 2 必胜，故拒绝；否则接受。

下面证明 $\textsf{GG} \in \textsf{PSPACE-hard}$。我们来证明 $\textsf{FORMULA-GAME} \le_m^p \textsf{GG}$，需要构造映射 $f$ 把 $\exists x_1 \forall x_2 \dots \varphi$ 映射到 $\langle G,b\rangle$，这里可以不失一般性地假设 $\varphi$ 前以 $\exists$ 结尾（加一个哑变量即可）并且 $\varphi$ 是合取范式（用上次笔记中讲了多项式时间内转化到合取范式的算法，引入的辅助变量的 $\exists$ 量词放在全部量词之后，并引入哑变量恢复量词交替）。$G$ 构造时，每个变量对应一个类似哈密顿路径问题的赋值选择菱形，每个子句对应一个子句顶点，每个文字出现时对应一个文字顶点，并连回菱形。以 $\exists x_1 \forall x_2 \exists x_3 [ (x_1 \lor \lnot x_2 \lor x_3) \land (\lnot x_1 \lor \lnot x_2 \lor \lnot x_3) ]$ 为例：

<figure style="max-width: 44rem; margin-inline: auto">

![从公式博弈到广义地理学游戏的归约构造图](./formula-game-to-geography.svg)

</figure>

类似上次的哈密顿路径问题，菱形往左/往右对应 $x_i$ 赋值为真/假。过程如下：
1. 初始顶点 $b = b_1$ 处，选手 1 先选择 $x_1$ 为真或 $\lnot x_1$ 为真；
2. 再过两步后到达 $b_2$，轮到选手 2 选择 $x_2$ 为真或 $\lnot x_2$ 为真；
3. 再过两步后到达 $b_3$，轮到选手 1 选择 $x_3$ 为真或 $\lnot x_3$ 为真；
4. 再过两步后到达 $c$，轮到选手 2 声称 $c_1$ 或 $c_2$ 中有一个子句为假；
5. 到达 $c_1$ 或 $c_2$，选手 1 反驳该子句中有一个文字为真；
6. 如果选手 1 选择的这个文字确实为真，那么这个顶点与前三步选择的顶点之一相连，选手 2 无法继续选择，输掉游戏；如果这个文字为假，选手 2 可以继续选择尚未选择的菱形顶点，选手 1 输掉游戏。