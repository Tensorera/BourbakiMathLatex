## 题面

**第 17 题**

设 M 是 A-模，N 是 M 中的 p-准素子模。

**(a)** 设 F 是 M 的不含于 N 的子模。证明传递子 N:F 是 A 中含于 p 的理想。

**(b)** 设 $\mathfrak{a}$ 是 $\mathbf{A}$ 的理想。证明：若 $\mathfrak{a} \subset \mathbb{N}: \mathbb{M}$ ，则 $\mathbb{N}: a = \mathbb{M}$ ；若 $\mathfrak{a} \notin \mathbb{N}: \mathbb{M}$ ，则 $\mathbb{N}: \mathfrak{a}$ 是一个 $\mathfrak{p}$ -准素子模，位于 $\mathbb{M}$ 中；若 $\mathfrak{a} \notin \mathfrak{p}$ ，则 $\mathbb{N}: \mathfrak{a} = \mathbb{N}$ 。

## 解答

**(a)** $N:F=\{a:aF\subseteq N\}$ 是理想。若 $a\notin\mathfrak p$，其在 $M/N$ 上乘法单射，因此 $aF\subseteq N$ 会迫使 $F\subseteq N$。故 $N:F\subseteq\mathfrak p$。

**(b)** 若 $\mathfrak a$ 零化 $M/N$，则 $N:\mathfrak a=M$。否则其为真子模。若 $s\notin\mathfrak p$ 且 $s x\in N:\mathfrak a$，则对每个 $a\in\mathfrak a$，$s a x\in N$，由 $s$ 在 $M/N$ 上单射得 $a x\in N$，即 $x\in N:\mathfrak a$。而 $\mathfrak p$ 的每个元素在 $M/(N:\mathfrak a)$ 上仍殆幂零，因为这是 $M/N$ 的商。故 $N:\mathfrak a$ 为 $\mathfrak p$-准素。最后若 $\mathfrak a$ 含某个 $s\notin\mathfrak p$，由 $s x\in N$ 即得 $x\in N$，所以 $N:\mathfrak a=N$。

---
