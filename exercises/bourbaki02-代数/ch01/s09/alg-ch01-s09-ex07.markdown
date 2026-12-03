## 题面

设 A 是一个交换环。

(a) 每个素理想都是不可约的（§ 8，习题 11）。

(b) 素理想的集合对于关系 $\subset$ 与 $\supset$ 是归纳的。

(c) 设 $\mathfrak{a}$ 为 $\mathbf{A}$ 的一个异于 $\mathbf{A}$ 的理想；令 $\mathfrak{b}$ 为由这样的 $x \in \mathbf{A}$ 组成的集合：存在一个整数 $n \geqslant 0$ 使得 $x^n \in \mathfrak{a}$ （$n$ 依赖于 $x$）。证明 $\mathfrak{b}$ 是一个理想，且等于 $\mathbf{A}$ 的包含 $\mathfrak{a}$ 的素理想之交。

## 解答

**(a)** 设素理想 $\mathfrak p=\mathfrak b\cap\mathfrak c$。若 $\mathfrak b,\mathfrak c$ 都严格包含 $\mathfrak p$，取 $u\in\mathfrak b\setminus\mathfrak p$、$v\in\mathfrak c\setminus\mathfrak p$。则 $uv\in\mathfrak b\cap\mathfrak c=\mathfrak p$，与素性矛盾。所以 $\mathfrak p$ 不可约。

**(b)** 非空素理想链的并是理想且不含 $1$。若 $xy$ 属于该并，就属于链中某个素理想，因而 $x$ 或 $y$ 属于该并。这给出按包含关系的上界。交也是理想且不含 $1$。若 $x,y$ 均不在交中，可找两个链中的素理想分别不含 $x$、$y$。其中较小者两者都不含，故也不含 $xy$。因此交为素理想，给出按反包含关系的上界。若定义还要求处理空链，在非零环中可任选一个极大理想作为其上界。零环没有素理想。

**(c)** 任何包含 $\mathfrak a$ 的素理想都包含 $\mathfrak b$，因为包含 $x^n$ 就包含 $x$。反过来，给定 $x\notin\mathfrak b$，则 $S=\{x^n:n\ge0\}$ 与 $\mathfrak a$ 不交。包含 $\mathfrak a$ 且与 $S$ 不交的理想按包含关系应用佐恩引理，得到极大者 $\mathfrak p$，链的并仍与 $S$ 不交。它是素理想。否则可取 $u,v\notin\mathfrak p$ 而 $uv\in\mathfrak p$。极大性迫使 $\mathfrak p+(u)$ 与 $\mathfrak p+(v)$ 都遇到 $S$，而两理想中所取的幂相乘会落入 $\mathfrak p$，与 $\mathfrak p\cap S=\varnothing$ 矛盾。因此 $\mathfrak p$ 包含 $\mathfrak a$ 却不含 $x$。两边包含关系给出 $\mathfrak b$ 等于所求的交，特别地它是理想。

---
